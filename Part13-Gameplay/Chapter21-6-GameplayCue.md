# 第21.6节 Gameplay Cue

## 源码位置

```
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayCueInterface.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayCueManager.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayCueNotify_Static.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayCueNotify_Burst.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayCueNotify_Looping.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayCueSet.h
```

## 概述

GameplayCue 是 GAS 中用于将 Gameplay 逻辑与视觉/音频表现解耦的系统。当 GameplayEffect 被应用或能力被激活时，系统通过 Gameplay Tag 自动触发对应的 Cue，播放粒子特效、声音、相机震动等表现效果。Cue 系统的核心设计原则是"表现不影响逻辑"，所有 Cue 效果应该是纯装饰性的。

## GameplayCue 触发机制

### 四种触发事件

```cpp
UENUM(BlueprintType)
enum class EGameplayCueEvent : uint8
{
    OnActive,       // Cue 被激活时（对应 Duration/Infinite GE 被应用）
    WhileActive,    // Cue 处于活跃状态时（加入时、从 Savegame 恢复时）
    Executed,       // Cue 被执行时（对应 Instant GE 或一次性事件）
    Removed         // Cue 被移除时（对应 Duration/Infinite GE 过期或被移除）
};
```

### 事件触发时序

```
[Instant GE 应用]
  └── Executed ─────── 一次性表现（爆炸、命中闪光）

[Duration/Infinite GE 应用]
  ├── OnActive ─────── 开始表现（Buff 光环开始）
  ├── WhileActive ──── 持续表现（循环粒子、持续音效）
  └── Removed ──────── 结束表现（Buff 光环消失）
```

```
时间轴:
──────|═══════════════════════|──────────>
      ^                       ^
   OnActive               Removed
   WhileActive
      |                       |
      <---- Duration GE ----->

──────X───────────────────────────────-->
      ^
   Executed (Instant GE)
```

## Cue 路径约定

GameplayCue 通过 Tag 名称自动匹配 Cue 资产。Tag 必须以 `GameplayCue.` 前缀开头：

```
Tag:      GameplayCue.Ability.Fireball.Impact
           │              │
           │              └── 后缀决定具体 Cue
           └── 固定前缀

资产路径: /Game/Effects/GC_Fireball_Impact  (蓝图或 C++ 类)
```

### 匹配规则

GameplayCue Manager 会按照标签层级从最具体到最宽泛的顺序查找：

```
Tag: GameplayCue.Ability.Fireball.Impact

查找顺序:
  1. GameplayCue.Ability.Fireball.Impact  (精确匹配)
  2. GameplayCue.Ability.Fireball         (父标签)
  3. GameplayCue.Ability                  (祖先标签)
  4. GameplayCue                          (根标签)
```

## Cue 通知类型

### AGameplayCueNotify_Actor（持续型 Cue）

用于需要持续存在的表现效果（如 Buff 光环、DOT 效果）：

```cpp
// 已废弃，推荐使用下面的 Looping 和 Burst 类型
UCLASS(Blueprintable, meta=(ShowWorldContextPin))
class AGameplayCueNotify_Actor : public AActor
{
    GENERATED_UCLASS_BODY()

    // Cue 标签（自动匹配）
    UPROPERTY(EditDefaultsOnly, Category=GameplayCue)
    FGameplayTag GameplayCueTag;

    // 是否自动附加到目标 Actor
    UPROPERTY(EditDefaultsOnly, Category=GameplayCue)
    bool bAutoAttachToOwner;

    // 事件回调
    virtual bool OnActive_Implementation(AActor* Target,
        const FGameplayCueParameters& Parameters);
    virtual bool WhileActive_Implementation(AActor* Target,
        const FGameplayCueParameters& Parameters);
    virtual bool OnRemove_Implementation(AActor* Target,
        const FGameplayCueParameters& Parameters);
    virtual bool OnExecute_Implementation(AActor* Target,
        const FGameplayCueParameters& Parameters);
};
```

### UGameplayCueNotify_Static（静态 Cue）

不生成 Actor，适用于一次性效果，更轻量：

```cpp
UCLASS(Blueprintable)
class UGameplayCueNotify_Static : public UObject
{
    GENERATED_UCLASS_BODY()

    UPROPERTY(EditDefaultsOnly, Category=GameplayCue)
    FGameplayTag GameplayCueTag;

    virtual bool OnExecute_Implementation(AActor* Target,
        const FGameplayCueParameters& Parameters) const;
    virtual bool OnActive_Implementation(AActor* Target,
        const FGameplayCueParameters& Parameters) const;
    virtual bool WhileActive_Implementation(AActor* Target,
        const FGameplayCueParameters& Parameters) const;
    virtual bool OnRemove_Implementation(AActor* Target,
        const FGameplayCueParameters& Parameters) const;
};
```

### UGameplayCueNotify_Burst（UE5 推荐 - 一次性 Cue）

UE5 引入的轻量级 Cue 类型，专门用于 Executed 事件：

```cpp
UCLASS(Blueprintable)
class UGameplayCueNotify_Burst : public UGameplayCueNotify_Static
{
    GENERATED_BODY()

    // 只处理 Executed 事件
    // 用于爆炸、命中特效等一次性表现
    // 比 Actor 版本更轻量，不需要 Spawn/Destroy
};
```

### UGameplayCueNotify_Looping（UE5 推荐 - 持续型 Cue）

UE5 引入的持续型 Cue，替代 `AGameplayCueNotify_Actor`：

```cpp
UCLASS(Blueprintable)
class UGameplayCueNotify_Looping : public UGameplayCueNotify_Static
{
    GENERATED_BODY()

    // 处理 OnActive / WhileActive / OnRemove 事件
    // 用于 Buff 光环、持续伤害视觉效果等
    // 内部管理 Niagara/Sound 组件的生命周期
};
```

### 类型选择指南

```
+-------------------------------+------------------+-------------------+
| 场景                          | 推荐类型         | 原因              |
+-------------------------------+------------------+-------------------+
| 爆炸、命中、伤害数字          | Burst            | 一次性，最轻量    |
| Buff 光环、持续特效           | Looping          | 管理持续组件      |
| 需要独立 Actor 的复杂表现     | Actor (Legacy)   | 完全 Actor 控制   |
| 不需要 Spawn 的简单逻辑       | Static           | 无实例化开销      |
+-------------------------------+------------------+-------------------+
```

## FGameplayCueParameters

传递给 Cue 的上下文参数：

```cpp
USTRUCT(BlueprintType)
struct FGameplayCueParameters
{
    GENERATED_USTRUCT_BODY()

    float NormalizedMagnitude;       // 效果强度（归一化）
    float RawMagnitude;              // 效果强度（原始值）
    FGameplayEffectContextHandle EffectContext;  // 效果上下文
    FGameplayTag MatchedTagName;     // 匹配到的 Tag

    // 从 EffectContext 可获取:
    // - 施法者 Actor
    // - 命中结果 (FHitResult)
    // - 来源位置
    // - 施法者 ASC
};
```

## GameplayCue Manager

`UGameplayCueManager` 是 Cue 系统的中央管理器：

```
UGameplayCueManager
  ├── RuntimeGameplayCueObjectLibrary    // 运行时 Cue 资产库
  │     └── CueSet (FGameplayCueSet)
  │           └── GameplayCueData[]
  │                 ├── GameplayCueTag      // 匹配标签
  │                 ├── GameplayCueNotifyObj // Cue 类引用
  │                 └── LoadedNotifyObj      // 已加载的实例
  ├── HandleGameplayCue()                // 分发 Cue 事件
  ├── RouteGameplayCue()                 // 路由到具体 Cue 对象
  └── LoadObjectLibrary()               // 加载 Cue 资产库
```

### Cue 触发流程

```
GameplayEffect 被应用
  |
  v
ASC::InvokeGameplayCueEvent()
  |
  v
UGameplayCueManager::HandleGameplayCue()
  |
  v
FGameplayCueSet::HandleGameplayCue()
  ├── 查找匹配 Tag 的 Cue 资产
  ├── 加载（如尚未加载）
  └── 调用对应事件函数
       ├── OnExecute()    [Instant GE]
       ├── OnActive()     [Duration GE 开始]
       ├── WhileActive()  [Duration GE 持续]
       └── OnRemove()     [Duration GE 结束]
```

## 手动触发 GameplayCue

除了通过 GE 自动触发外，也可以在能力代码中手动触发：

```cpp
// 在 GameplayAbility 中
void UMyAbility::ActivateAbility(...)
{
    // 执行型 Cue（一次性）
    FGameplayCueParameters CueParams;
    CueParams.NormalizedMagnitude = 1.0f;
    K2_ExecuteGameplayCue(
        FGameplayTag::RequestGameplayTag("GameplayCue.Ability.Fireball.Cast"),
        CueParams);

    // 激活型 Cue（持续）- 需要配对 Remove
    K2_AddGameplayCue(
        FGameplayTag::RequestGameplayTag("GameplayCue.Ability.Fireball.Loop"),
        CueParams);
}

void UMyAbility::EndAbility(...)
{
    // 移除持续型 Cue
    K2_RemoveGameplayCue(
        FGameplayTag::RequestGameplayTag("GameplayCue.Ability.Fireball.Loop"));
    Super::EndAbility(...);
}
```

## Cue 的网络行为

GameplayCue 默认通过 ASC 的复制机制同步，确保所有客户端都能看到表现效果：

```
服务器                           客户端
  |                                |
  | GE Applied                     |
  | -> Cue Triggered              |
  |                                |
  |--- 复制 ActiveGameplayCues -->|
  |                                |-- 本地触发 Cue
  |                                |   (播放特效/声音)
```

在预测场景中，客户端会预测性地执行 Cue。如果预测被拒绝，Cue 会被自动回滚。

## 小结

GameplayCue 系统实现了"逻辑与表现分离"的架构原则：

1. **四种事件类型**（OnActive/WhileActive/Executed/Removed）覆盖了瞬时和持续两类表现需求
2. **Tag 自动匹配**：通过 `GameplayCue.XXX` 命名约定自动关联 Cue 资产
3. **多种 Cue 类型**：从轻量级的 Burst/Static 到完整的 Actor 版本，按需选择
4. **UE5 推荐**：优先使用 `UGameplayCueNotify_Burst`（一次性）和 `UGameplayCueNotify_Looping`（持续）
5. **网络透明**：Cue 随 GE 自动复制，预测场景支持回滚
