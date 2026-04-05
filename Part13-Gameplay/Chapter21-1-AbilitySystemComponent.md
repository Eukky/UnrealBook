# 第21.1节 UAbilitySystemComponent

## 源码位置

```
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemInterface.h
```

## 概述

`UAbilitySystemComponent`（简称 ASC）是 Gameplay Ability System（GAS）的核心枢纽组件。它是一个 `UActorComponent`，继承自 `UGameplayTasksComponent`，同时实现了 `IGameplayTagAssetInterface` 和 `IAbilitySystemReplicationProxyInterface` 接口。ASC 负责管理三大子系统：GameplayAbilities（能力）、GameplayEffects（效果）和 GameplayAttributes（属性），并提供完整的网络复制支持。

## 类继承层次

```
UActorComponent
  └── UGameplayTasksComponent
        └── UAbilitySystemComponent
              ├── implements IGameplayTagAssetInterface
              └── implements IAbilitySystemReplicationProxyInterface
```

## 核心类声明

```cpp
// AbilitySystemComponent.h
UCLASS(ClassGroup=AbilitySystem, hidecategories=(Object,LOD,Lighting,Transform,Sockets,TextureStreaming),
       editinlinenew, meta=(BlueprintSpawnableComponent), MinimalAPI)
class UAbilitySystemComponent : public UGameplayTasksComponent,
                                 public IGameplayTagAssetInterface,
                                 public IAbilitySystemReplicationProxyInterface
{
    GENERATED_UCLASS_BODY()
    // ...
};
```

## ASC 初始化与拥有者关系

### OwnerActor 与 AvatarActor

ASC 区分两个核心概念：

- **OwnerActor**：拥有 ASC 的 Actor，通常是 PlayerState 或 Character
- **AvatarActor**：ASC 控制的物理代表，通常是 Pawn/Character

```
+------------------+          +------------------+
|  PlayerState     |          |  Character       |
|  (OwnerActor)    |--------->|  (AvatarActor)   |
|                  |          |                  |
|  ASC (Component) |          |  物理碰撞体      |
+------------------+          +------------------+
```

```cpp
// 初始化 AbilityActorInfo，建立 Owner/Avatar 关系
void UAbilitySystemComponent::InitAbilityActorInfo(AActor* InOwnerActor, AActor* InAvatarActor)
{
    AbilityActorInfo->InitFromActor(InOwnerActor, InAvatarActor, this);
}
```

### FGameplayAbilityActorInfo

该结构体封装了 ASC 运行时所需的 Actor 信息：

```cpp
struct FGameplayAbilityActorInfo
{
    TWeakObjectPtr<AActor> OwnerActor;          // 逻辑拥有者
    TWeakObjectPtr<AActor> AvatarActor;          // 物理代表
    TWeakObjectPtr<UAbilitySystemComponent> AbilitySystemComponent;
    TWeakObjectPtr<USkeletalMeshComponent> SkeletalMeshComponent;
    TWeakObjectPtr<UAnimInstance> AnimInstance;
    TWeakObjectPtr<APlayerController> PlayerController;
};
```

## ActivatableAbilities 数组

ASC 通过 `FGameplayAbilitySpecContainer` 管理所有可激活的能力：

```cpp
// AbilitySystemComponent.h 中的核心数据成员
UPROPERTY(ReplicatedUsing=OnRep_ActivateAbilities)
FGameplayAbilitySpecContainer ActivatableAbilities;
```

### FGameplayAbilitySpec

每个赋予给 ASC 的能力对应一个 `FGameplayAbilitySpec` 实例：

```cpp
USTRUCT(BlueprintType)
struct FGameplayAbilitySpec : public FFastArraySerializerItem
{
    GENERATED_USTRUCT_BODY()

    FGameplayAbilitySpecHandle Handle;          // 唯一句柄
    TSubclassOf<UGameplayAbility> Ability;       // 能力 CDO 类
    int32 Level;                                 // 能力等级
    int32 InputID;                               // 绑定的输入 ID
    TWeakObjectPtr<UObject> SourceObject;        // 来源对象
    TArray<UGameplayAbility*> NonReplicatedInstances;  // 本地实例
    TArray<UGameplayAbility*> ReplicatedInstances;     // 复制实例
    FGameplayAbilityActivationInfo ActivationInfo;     // 激活信息
    bool bIsActive;                              // 是否处于激活状态
};
```

### 能力的赋予与移除

```cpp
// 赋予能力
FGameplayAbilitySpecHandle GiveAbility(FGameplayAbilitySpec& AbilitySpec);

// 通过 GameplayEffect 赋予能力
FGameplayAbilitySpecHandle GiveAbilityAndActivateOnce(FGameplayAbilitySpec& AbilitySpec);

// 移除能力
void ClearAbility(const FGameplayAbilitySpecHandle& Handle);
void ClearAllAbilities();
```

## GameplayEffect 复制模式

ASC 支持三种 GameplayEffect 复制策略，通过 `EGameplayEffectReplicationMode` 控制：

```cpp
UENUM()
enum class EGameplayEffectReplicationMode : uint8
{
    Minimal,  // 仅复制最小信息（不适用于拥有者 ASC）
    Mixed,    // 对模拟代理复制最小信息，对拥有者/自治代理复制完整信息
    Full,     // 向所有客户端复制完整信息
};
```

```
+-----------+---------------------------+----------------------------+
| 模式      | 模拟代理 (Simulated)      | 自治代理 (Autonomous)      |
+-----------+---------------------------+----------------------------+
| Minimal   | 最小 GE 信息              | 最小 GE 信息               |
| Mixed     | 最小 GE 信息              | 完整 GE 信息               |
| Full      | 完整 GE 信息              | 完整 GE 信息               |
+-----------+---------------------------+----------------------------+
```

## 与 Actor 的绑定

### 方式一：直接添加到 Character

```cpp
// 在 Character 构造函数中
AMyCharacter::AMyCharacter()
{
    AbilitySystemComponent = CreateDefaultSubobject<UAbilitySystemComponent>(
        TEXT("AbilitySystemComponent"));
}

void AMyCharacter::PossessedBy(AController* NewController)
{
    Super::PossessedBy(NewController);
    AbilitySystemComponent->InitAbilityActorInfo(this, this);
}
```

### 方式二：放在 PlayerState 上

```cpp
// PlayerState 拥有 ASC，Character 作为 Avatar
void AMyCharacter::PossessedBy(AController* NewController)
{
    Super::PossessedBy(NewController);
    if (AMyPlayerState* PS = GetPlayerState<AMyPlayerState>())
    {
        PS->GetAbilitySystemComponent()->InitAbilityActorInfo(PS, this);
    }
}
```

### IAbilitySystemInterface

为了让系统能定位到任意 Actor 上的 ASC，需要实现此接口：

```cpp
class IAbilitySystemInterface
{
    GENERATED_BODY()
public:
    virtual UAbilitySystemComponent* GetAbilitySystemComponent() const = 0;
};
```

## 核心委托

ASC 提供了一系列事件委托以监听系统状态变化：

```cpp
// Effect 被应用时
FOnGameplayEffectAppliedDelegate OnGameplayEffectAppliedDelegateToSelf;
FOnGameplayEffectAppliedDelegate OnGameplayEffectAppliedDelegateToTarget;

// 能力激活失败时
FAbilityFailedDelegate AbilityFailedCallbacks;

// 能力结束时
FAbilityEnded AbilityEndedCallbacks;

// 能力 Spec 变化时
FAbilitySpecDirtied AbilitySpecDirtiedCallbacks;

// 免疫阻止 GE 时
FImmunityBlockGE OnImmunityBlockGameplayEffectDelegate;
```

## ActiveGameplayEffectsContainer

ASC 内部持有 `FActiveGameplayEffectsContainer`，管理所有当前生效的 GameplayEffect：

```
UAbilitySystemComponent
  ├── ActivatableAbilities (FGameplayAbilitySpecContainer)
  │     └── Items[] (FGameplayAbilitySpec)
  ├── ActiveGameplayEffects (FActiveGameplayEffectsContainer)
  │     └── GameplayEffects_Internal[] (FActiveGameplayEffect)
  ├── SpawnedAttributes[] (UAttributeSet*)
  ├── ActiveGameplayCues (FActiveGameplayCueContainer)
  └── ReplicatedPredictionKeyMap
```

## AttributeSet 管理

ASC 提供模板化的属性查询方法：

```cpp
template <class T>
const T* GetSet() const
{
    return (T*)GetAttributeSubobject(T::StaticClass());
}

template <class T>
const T* GetSetChecked() const
{
    return (T*)GetAttributeSubobjectChecked(T::StaticClass());
}
```

## 关键流程：TryActivateAbility

```
TryActivateAbility()
  ├── InternalTryActivateAbility()
  │     ├── CanActivateAbility()            // 检查 Cost、Cooldown、Tags
  │     ├── 生成 FPredictionKey（客户端）
  │     ├── CallServerTryActivateAbility()   // 客户端 -> 服务器 RPC
  │     └── InternalServerTryActivateAbility() // 服务器端验证
  │           ├── 验证通过 -> ActivateAbility()
  │           └── 验证失败 -> ClientActivateAbilityFailed()
  └── ActivateAbility()                     // 实际执行能力逻辑
```

## 小结

`UAbilitySystemComponent` 是 GAS 的中央调度器，承担以下核心职责：

1. **能力管理**：通过 `ActivatableAbilities` 持有和管理所有 `FGameplayAbilitySpec`
2. **效果管理**：通过 `ActiveGameplayEffects` 容器管理所有活跃的 GameplayEffect
3. **属性管理**：持有 `UAttributeSet` 子对象，提供属性初始化和查询接口
4. **网络同步**：支持三种复制模式（Minimal/Mixed/Full），处理客户端预测和服务器校正
5. **事件驱动**：通过丰富的委托系统通知外部系统各种状态变化
