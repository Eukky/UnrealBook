# 第21.7节 预测与网络同步

## 源码位置

```
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayPrediction.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/GameplayPrediction.cpp
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayAbilitySpec.h
```

## 概述

GAS 内置了一套完整的客户端预测（Client-Side Prediction）框架，允许客户端在等待服务器确认之前先行执行能力效果。这极大改善了高延迟环境下的游戏体验。预测系统的核心是 `FPredictionKey`，它将客户端的预测行为与服务器的确认/拒绝关联起来。

## 预测的高层目标

源码注释中明确了预测系统的设计哲学：

> "At the GameplayAbility level (implementing an ability) prediction is transparent. An ability says 'Do X->Y->Z', and we will automatically predict the parts of that that we can."

目标是让能力逻辑不需要区分"这是在权威端还是预测端执行"，预测对能力实现者透明。

## 当前可预测的内容

```
+-------------------------------+--------+
| 内容                          | 可预测 |
+-------------------------------+--------+
| Ability 激活                  | 是     |
| Triggered Events              | 是     |
| GameplayEffect 应用           | 是     |
|   - Attribute 修改            | 是(*)  |
|   - GameplayTag 修改          | 是     |
| GameplayCue                   | 是     |
| Montage 播放                  | 是     |
| Movement                      | 是(**)  |
+-------------------------------+--------+
| GameplayEffect 移除           | 否     |
| 周期性效果 (DOT Tick)          | 否     |
| Execution Calculation          | 否(*)  |
+-------------------------------+--------+

(*) 仅 Modifier 可预测，Execution 不预测
(**) 由 CharacterMovementComponent 独立处理
```

## FPredictionKey：预测键

```cpp
USTRUCT()
struct FPredictionKey
{
    GENERATED_USTRUCT_BODY()

    // 唯一标识此预测操作的 ID（客户端生成）
    int16 Current;

    // 基础 Key（用于依赖链）
    int16 Base;

    // 是否由服务器确认
    bool bIsServerInitiated;

    // 该 Key 当前是否有效（处于预测窗口内）
    bool IsValidKey() const;

    // 生成新的预测 Key
    static FPredictionKey CreateNewPredictionKey(UAbilitySystemComponent* OwningComponent);

    // 注册拒绝/追上回调
    void NewRejectedDelegate(FPredictionKeyEvent Delegate);
    void NewCaughtUpDelegate(FPredictionKeyEvent Delegate);
    void NewRejectOrCaughtUpDelegate(FPredictionKeyEvent Delegate);
};
```

### 关键特性：单向复制

> "FPredictionKey always replicate client -> server, but when replicating server -> clients they *only* replicate to the client that sent the prediction key."

PredictionKey 仅在发起预测的客户端和服务器之间双向传递。其他客户端收到的 PredictionKey 总是无效的（0）。

## 能力激活预测

### 完整时序

```
Client (Autonomous Proxy)              Server (Authority)
  |                                        |
  |  TryActivateAbility()                  |
  |    |                                   |
  |    +-- 生成 PredictionKey = 42         |
  |    +-- ServerTryActivateAbility(42) -->|
  |    |                                   |
  |    +-- [预测窗口开始]                  |-- InternalServerTryActivateAbility()
  |    |   ActivateAbility()               |     |
  |    |     |                             |     +-- CanActivateAbility()
  |    |     +-- CommitAbility() [预测]    |     |
  |    |     |   +-- ApplyCost [预测]      |     +-- [通过] ActivateAbility()
  |    |     |   +-- ApplyCooldown [预测]  |     |   +-- CommitAbility()
  |    |     +-- GameplayCue [预测]        |     |   +-- ApplyCost
  |    |                                   |     |   +-- ApplyCooldown
  |    +-- [预测窗口结束]                  |     +-- GameplayCue
  |                                        |
  |<-- ClientActivateAbilitySucceed(42) ---|
  |                                        |
  |  [等待属性复制追上 Key 42]              |
  |  [收到 ReplicatedPredictionKey >= 42]  |
  |    -> 预测端效果被替换为权威端数据      |
```

### 拒绝场景

```
Client                                  Server
  |                                        |
  |  TryActivateAbility()                  |
  |    +-- PredictionKey = 42              |
  |    +-- ActivateAbility() [预测]        |
  |    |   +-- 扣除 Mana [预测]            |-- CanActivateAbility()
  |    |   +-- 播放特效 [预测]             |   -> 失败! (Mana 不足/被打断)
  |                                        |
  |<-- ClientActivateAbilityFailed(42) ----|
  |                                        |
  |  [回滚 Key 42 关联的所有效果]           |
  |    +-- 恢复 Mana                       |
  |    +-- 停止特效                        |
  |    +-- 取消能力                        |
```

## GameplayEffect 预测

GE 预测遵循以下规则：

1. **仅在有效 PredictionKey 时预测**：如果没有有效的 PredictionKey，客户端跳过 GE 应用
2. **属性修改被预测**：Modifier 类型的修改会被预测（但 Execution Calculation 不会）
3. **预测的 GE 有特殊标记**：通过 PredictionKey 标记，以便后续匹配服务器端数据

```cpp
// 客户端预测应用 GE 时
if (PredictionKey.IsValidKey())
{
    // 将 GE 应用到预测容器
    // 标记此 GE 关联到 PredictionKey
    ActiveGameplayEffects.ApplyGameplayEffect(Spec, PredictionKey);
}
// else: 跳过，等待服务器复制
```

### Redo 问题（避免重复执行）

当服务器确认预测时，客户端需要避免"重复执行"效果：

```
问题场景:
1. 客户端预测: Mana 100 -> 80 (消耗 20)
2. 服务器确认: Mana 100 -> 80 (消耗 20)
3. 服务器复制: Mana = 80
4. 如果客户端再次应用: Mana 80 -> 60 (错误!)

解决方案:
- PredictionKey 追上后，客户端用服务器数据替换预测数据
- 同一 PredictionKey 的效果只执行一次
```

## 预测窗口（Prediction Window）

预测窗口是客户端可以安全执行预测操作的时间范围：

```cpp
struct FScopedPredictionWindow
{
    FScopedPredictionWindow(UAbilitySystemComponent* InASC,
                            FPredictionKey InPredictionKey,
                            bool InSetReplicatedPredictionKey = true);
    ~FScopedPredictionWindow();

    // 构造时打开预测窗口
    // 析构时关闭预测窗口并在服务器端确认 Key
};
```

预测窗口的有效范围：

```
ActivateAbility()
  {                           <-- 预测窗口开始
    CommitAbility();           // 可以预测
    ApplyGE();                 // 可以预测
    PlayMontage();             // 可以预测
  }                           <-- 预测窗口结束
  // 注意: 预测窗口在 ActivateAbility 返回时结束
  // 之后的异步操作（Timer、AbilityTask）不在预测窗口内
```

## 依赖预测（Dependent Prediction）

复杂的预测链可能需要依赖关系：

```cpp
// Base Key: 能力激活的 PredictionKey
// Dependent Key: 在能力执行过程中生成的新 Key

FPredictionKey BaseKey;     // Key = 42 (能力激活)
FPredictionKey DepKey;      // Key = 43, Base = 42 (能力中的某个操作)
```

```
BaseKey (42) -- 能力激活
  └── DepKey (43, Base=42) -- 能力中 Spawn 的投射物
        └── DepKey (44, Base=42) -- 投射物命中效果
```

当 BaseKey 被拒绝时，所有依赖它的 Key 也会被自动拒绝。

## 服务器确认机制

### ReplicatedPredictionKeyMap

```cpp
// AbilitySystemComponent.h
UPROPERTY(ReplicatedUsing=OnRep_ReplicatedPredictionKeyMap)
FReplicatedPredictionKeyMap ReplicatedPredictionKeyMap;
```

服务器通过复制 `ReplicatedPredictionKeyMap` 通知客户端哪些 PredictionKey 已被确认。

### 追上（Caught Up）逻辑

```
客户端发出: Key 40, 41, 42, 43
服务器复制回: ReplicatedKey = 42

含义: Key 40, 41, 42 都已被服务器处理
      Key 43 仍在等待中

客户端执行:
  - Key 40 的 CaughtUpDelegate  -> 清理预测数据
  - Key 41 的 CaughtUpDelegate  -> 清理预测数据
  - Key 42 的 CaughtUpDelegate  -> 清理预测数据
  - Key 43 继续保持预测状态
```

## EGameplayAbilityActivationMode

追踪能力在预测流程中的状态：

```cpp
UENUM(BlueprintType)
namespace EGameplayAbilityActivationMode
{
    enum Type : int
    {
        Authority,     // 服务器权威激活
        NonAuthority,  // 非权威，未预测（基本无效状态）
        Predicting,    // 客户端正在预测
        Confirmed,     // 服务器已确认预测
        Rejected,      // 服务器拒绝了预测
    };
}
```

状态转换：

```
客户端:
  NonAuthority -> Predicting -> Confirmed (成功)
                             -> Rejected  (失败, 回滚)

服务器:
  Authority (始终)
```

## 回滚机制

当预测被拒绝时，通过注册的 Delegate 回滚副作用：

```cpp
// 注册回滚回调
PredictionKey.NewRejectedDelegate(
    FPredictionKeyEvent::CreateUObject(this, &UMyObject::OnRejected));

// 或者使用 RejectOrCaughtUp（无论成功/失败都清理）
PredictionKey.NewRejectOrCaughtUpDelegate(
    FPredictionKeyEvent::CreateUObject(this, &UMyObject::OnRejectOrCaughtUp));
```

回滚内容包括：
- 移除预测的 `FActiveGameplayEffect`
- 恢复属性的预测修改
- 移除预测的 GameplayTag
- 取消预测的 GameplayCue
- 终止预测激活的 Ability

## 小结

GAS 的预测系统提供了以下核心能力：

1. **PredictionKey 机制**：通过唯一 ID 关联客户端预测行为与服务器响应
2. **预测窗口**：限定可安全预测的范围（`ActivateAbility` 的同步调用栈内）
3. **自动回滚**：预测被拒绝时通过 Delegate 链自动撤销所有副作用
4. **Redo 防护**：通过 Key 追上机制避免重复执行已预测的效果
5. **依赖链**：支持级联预测，Base Key 失败时自动拒绝所有依赖 Key
6. **对能力透明**：能力逻辑不需要区分是在权威端还是预测端执行
