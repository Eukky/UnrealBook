# 第21.2节 UGameplayAbility 生命周期

## 源码位置

```
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/Abilities/GameplayAbility.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/Abilities/GameplayAbility.cpp
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/Abilities/Tasks/AbilityTask.h
```

## 概述

`UGameplayAbility`（简称 GA）是 GAS 中"能力"的基类，定义了一个可被激活、执行和结束的完整能力单元。它封装了能力的激活条件、执行逻辑、消耗验证和结束清理的完整生命周期，并通过 AbilityTask 系统支持异步的、跨帧的复杂逻辑。

## 核心生命周期流程

```
                  CanActivateAbility()
                        |
                   [条件检查通过]
                        |
                        v
              ActivateAbility()
                   /          \
                  /            \
         CommitAbility()    [AbilityTasks...]
         (消耗/冷却确认)         |
                  \            /
                   \          /
                        v
                 EndAbility()
                   /        \
           bWasCancelled     正常结束
           = true            = false
```

## 能力激活：ActivateAbility

### 激活前检查

```cpp
virtual bool CanActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayTagContainer* SourceTags,
    const FGameplayTagContainer* TargetTags,
    OUT FGameplayTagContainer* OptionalRelevantTags) const;
```

CanActivateAbility 执行以下检查链：

```
CanActivateAbility()
  ├── CheckCooldown()           // 检查冷却是否结束
  ├── CheckCost()               // 检查资源是否足够
  ├── DoesAbilitySatisfyTagRequirements()  // 检查 Tag 条件
  │     ├── ActivationRequiredTags     // 必须拥有的 Tags
  │     ├── ActivationBlockedTags      // 不能拥有的 Tags
  │     ├── SourceRequiredTags         // Source 必须的 Tags
  │     └── TargetRequiredTags         // Target 必须的 Tags
  └── 自定义检查（子类重写）
```

### ActivateAbility 入口

```cpp
// GameplayAbility.h
virtual void ActivateAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    const FGameplayEventData* TriggerEventData);
```

这是能力逻辑的主入口。蓝图中对应 `ActivateAbility` 事件，C++ 子类中重写此函数。

## CommitAbility：消耗确认

```cpp
virtual bool CommitAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo);
```

CommitAbility 在能力真正"生效"时调用，负责：

1. **CommitCheck** —— 最终确认 Cost 和 Cooldown 是否可以应用
2. **ApplyCost** —— 扣除资源消耗（应用 CostGameplayEffect）
3. **ApplyCooldown** —— 应用冷却（应用 CooldownGameplayEffect）

```cpp
bool UGameplayAbility::CommitAbility(...)
{
    if (!CommitCheck(Handle, ActorInfo, ActivationInfo))
    {
        return false;
    }
    CommitExecute(Handle, ActorInfo, ActivationInfo);
    return true;
}

void UGameplayAbility::CommitExecute(...)
{
    ApplyCooldown(Handle, ActorInfo, ActivationInfo);
    ApplyCost(Handle, ActorInfo, ActivationInfo);
}
```

### Cost 和 Cooldown 的 GameplayEffect

```cpp
// 消耗效果 —— 通常是 Instant 类型，扣除属性
UPROPERTY(EditDefaultsOnly, Category = Costs)
TSubclassOf<UGameplayEffect> CostGameplayEffectClass;

// 冷却效果 —— 通常是 Duration 类型，通过 Tag 标记冷却状态
UPROPERTY(EditDefaultsOnly, Category = Cooldowns)
TSubclassOf<UGameplayEffect> CooldownGameplayEffectClass;
```

## EndAbility：能力结束

```cpp
virtual void EndAbility(
    const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    bool bReplicateEndAbility,
    bool bWasCancelled);
```

EndAbility 的清理工作：

```
EndAbility()
  ├── 结束所有活跃的 AbilityTask
  ├── 移除绑定的 GameplayCue
  ├── 通知 ASC 能力已结束（AbilityEndedCallbacks）
  ├── 清理 Prediction Key
  └── 根据 InstancingPolicy 处理实例生命周期
```

## AbilityTask 系统

AbilityTask 是 GA 中实现异步操作的核心机制。它允许能力在激活后等待某个条件（延迟、事件、属性变化等），而不阻塞游戏线程。

### UAbilityTask 基类

```cpp
UCLASS(Abstract)
class UAbilityTask : public UGameplayTask
{
    GENERATED_UCLASS_BODY()

    // 关联的能力
    TWeakObjectPtr<UGameplayAbility> Ability;

    // 关联的 ASC
    TWeakObjectPtr<UAbilitySystemComponent> AbilitySystemComponent;
};
```

### 常用内置 AbilityTask

```
AbilityTask 类型                          功能
----------------------------------------------
AbilityTask_WaitDelay                     等待指定时间
AbilityTask_WaitGameplayEvent             等待 Gameplay Event
AbilityTask_WaitGameplayTag               等待 Tag 变化
AbilityTask_WaitAttributeChange           等待属性变化
AbilityTask_WaitInputPress/Release        等待输入按下/释放
AbilityTask_WaitConfirmCancel             等待确认/取消
AbilityTask_PlayMontageAndWait            播放 Montage 并等待完成
AbilityTask_WaitTargetData                等待 TargetActor 提供的目标数据
AbilityTask_WaitMovementModeChange        等待移动模式变化
AbilityTask_SpawnActor                    生成 Actor
AbilityTask_WaitOverlap                   等待碰撞重叠
AbilityTask_ApplyRootMotionConstantForce  应用根骨骼运动力
```

### AbilityTask 生命周期

```
CreateTask<T>()          // 静态工厂方法创建 Task
     |
     v
ReadyForActivation()     // Task 被注册到 GameplayTasksComponent
     |
     v
Activate()               // Task 开始执行
     |
  [异步等待...]
     |
     v
OnDestroy() / EndTask()  // 宿主 Ability 结束或 Task 主动结束
```

### 在 C++ 中使用 AbilityTask

```cpp
void UMyAbility::ActivateAbility(...)
{
    // 创建并启动 WaitDelay Task
    UAbilityTask_WaitDelay* DelayTask = UAbilityTask_WaitDelay::WaitDelay(
        this,       // Owning Ability
        2.0f        // Delay in seconds
    );
    DelayTask->OnFinish.AddDynamic(this, &UMyAbility::OnDelayFinished);
    DelayTask->ReadyForActivation();
}
```

## 实例化策略（Instancing Policy）

GA 支持三种实例化策略，极大影响内存和性能：

```cpp
UENUM(BlueprintType)
namespace EGameplayAbilityInstancingPolicy
{
    enum Type : int
    {
        NonInstanced,          // 不实例化，使用 CDO 执行
        InstancedPerActor,     // 每个 Actor 一个实例
        InstancedPerExecution, // 每次激活一个实例
    };
}
```

### 对比分析

```
+------------------------+----------+-------------------+-------------------+
| 策略                   | 内存占用 | 可存储状态        | 适用场景          |
+------------------------+----------+-------------------+-------------------+
| NonInstanced           | 最低     | 不可以            | 简单/无状态能力   |
|                        |          | (使用 CDO)        |                   |
+------------------------+----------+-------------------+-------------------+
| InstancedPerActor      | 中等     | 每个 Actor 独立   | 大部分能力        |
|                        |          | 的持久状态        | (推荐默认策略)    |
+------------------------+----------+-------------------+-------------------+
| InstancedPerExecution  | 最高     | 每次激活独立      | 需要并发实例      |
|                        |          | 的临时状态        | 的特殊能力        |
+------------------------+----------+-------------------+-------------------+
```

### NonInstanced 的限制

- 不能使用成员变量存储状态（所有执行共享 CDO）
- 不能使用蓝图实现（蓝图总是 InstancedPerActor）
- 不能使用 AbilityTask（Task 需要绑定到实例）
- 不能使用 Replication（需要实例来存储复制状态）

## 激活信息：FGameplayAbilityActivationInfo

```cpp
USTRUCT(BlueprintType)
struct FGameplayAbilityActivationInfo
{
    GENERATED_USTRUCT_BODY()

    EGameplayAbilityActivationMode::Type ActivationMode;  // Authority/Predicting/Confirmed/Rejected
    FPredictionKey PredictionKeyWhenActivated;             // 激活时的预测 Key
};
```

激活模式状态转换：

```
[客户端]                          [服务器]
Predicting  ---ServerRPC--->      Authority
    |                                |
    |   <---确认 RPC---            |
    v                                v
Confirmed                        Authority
    或
Rejected (回滚)
```

## 能力 Tag 配置

```cpp
// GameplayAbility.h 中的 Tag 配置
struct FGameplayTagContainer
{
    AbilityTags;                   // 描述此能力的 Tags
    CancelAbilitiesWithTag;        // 激活时取消带有这些 Tags 的其他能力
    BlockAbilitiesWithTag;         // 激活时阻止带有这些 Tags 的其他能力激活
    ActivationRequiredTags;        // 激活需要 Owner 拥有的 Tags
    ActivationBlockedTags;         // Owner 拥有这些 Tags 则阻止激活
    SourceRequiredTags;
    SourceBlockedTags;
    TargetRequiredTags;
    TargetBlockedTags;
};
```

## 完整生命周期时序图

```
Client                              Server
  |                                    |
  |--- TryActivateAbility() ---------> |
  |    (PredictionKey = 42)            |
  |                                    |-- CanActivateAbility()
  |-- ActivateAbility() [预测]         |
  |   |-- CommitAbility()              |-- ActivateAbility() [权威]
  |   |   |-- ApplyCost() [预测]       |   |-- CommitAbility()
  |   |   |-- ApplyCooldown() [预测]   |   |   |-- ApplyCost()
  |   |                                |   |   |-- ApplyCooldown()
  |   |-- AbilityTask [异步等待]       |   |-- AbilityTask
  |                                    |
  |<-- ClientActivateAbilitySucceed ---|
  |    (Key=42 confirmed)              |
  |                                    |
  |--- EndAbility() -----------------> |--- EndAbility()
```

## 小结

`UGameplayAbility` 的生命周期围绕三个核心阶段展开：

1. **激活检查**：通过 `CanActivateAbility` 验证 Tags、Cost、Cooldown 条件
2. **执行逻辑**：`ActivateAbility` 启动能力，`CommitAbility` 确认消耗，AbilityTask 实现异步操作
3. **结束清理**：`EndAbility` 终结能力并清理所有关联资源

三种实例化策略（NonInstanced、InstancedPerActor、InstancedPerExecution）为不同复杂度的能力提供了从极简到完全隔离的灵活选择。
