# 第23.3节 Root Motion 集成

## 源码位置

```
Engine/Source/Runtime/Engine/Classes/GameFramework/RootMotionSource.h
Engine/Source/Runtime/Engine/Private/GameFramework/RootMotionSource.cpp
Engine/Source/Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h
Engine/Source/Runtime/Engine/Private/Components/CharacterMovementComponent.cpp
```

## 概述

Root Motion 是一种将动画中的根骨骼运动直接应用到角色位移的技术。UE5 的 `UCharacterMovementComponent` 提供了两种 Root Motion 机制：**动画驱动的 Root Motion**（从 AnimMontage 中提取位移）和**代码驱动的 Root Motion Source**（通过 `FRootMotionSource` 编程控制）。两者都与 CMC 的物理系统深度集成。

## 动画驱动的 Root Motion

### 工作原理

动画序列中的根骨骼包含位移数据（Translation 和 Rotation）。当启用 Root Motion 时，CMC 从 `UAnimInstance` 中提取这些位移，并将其作为角色移动的输入。

```
AnimSequence / AnimMontage
  └── Root Bone 变换 (每帧)
        ├── Translation Delta   -> 应用为角色位移
        └── Rotation Delta      -> 应用为角色旋转
```

### FRootMotionMovementParams

```cpp
USTRUCT()
struct FRootMotionMovementParams
{
    GENERATED_USTRUCT_BODY()

    // 是否有有效的 Root Motion 数据
    bool bHasRootMotion;

    // 累积的 Root Motion 变换
    FTransform RootMotionTransform;

    // 混合权重
    float BlendWeight;

    // 累积 Root Motion（可能从多个动画混合）
    void Accumulate(const FTransform& InTransform);

    // 清空
    void Clear();
};
```

### 处理流程

```
每帧 Tick:
  UAnimInstance::UpdateAnimation()
    └── 提取 Root Motion Transform
          |
          v
  CharacterMovementComponent::TickComponent()
    ├── ConsumeRootMotion()
    │     └── 从 AnimInstance 获取 RootMotionParams
    ├── PerformMovement()
    │     ├── 检查是否有 Root Motion
    │     ├── if (HasAnimRootMotion):
    │     │     ├── Velocity = RootMotionTransform.Translation / DeltaTime
    │     │     ├── 旋转 = RootMotionTransform.Rotation
    │     │     └── 执行 PhysXXX() 使用此 Velocity
    │     └── 正常碰撞检测和地面检测
    └── 更新 Actor 位置和旋转
```

### Root Motion 与物理的交互

```
模式一: 完全 Root Motion (RootMotionParams 控制全部移动)
  Velocity = AnimRootMotion / DeltaTime
  物理模拟仅做碰撞检测，不修改速度

模式二: 混合 Root Motion
  Velocity = Lerp(PhysicsVelocity, AnimVelocity, BlendWeight)
  允许 Root Motion 和物理加速度混合

关键配置:
  AnimInstance->RootMotionMode:
    ERootMotionMode::NoRootMotionExtraction    // 不提取
    ERootMotionMode::IgnoreRootMotion          // 提取但忽略
    ERootMotionMode::RootMotionFromEverything  // 全部应用
    ERootMotionMode::RootMotionFromMontagesOnly // 仅 Montage
```

## FRootMotionSource：代码驱动的 Root Motion

`FRootMotionSource` 允许通过代码定义 Root Motion，不依赖动画数据。适用于被击退、冲刺、抓取等需要精确控制位移的场景。

### FRootMotionSource 基类

```cpp
USTRUCT()
struct FRootMotionSource
{
    GENERATED_USTRUCT_BODY()

    // 唯一标识
    uint16 LocalID;

    // 优先级（高优先级覆盖低优先级）
    uint16 Priority;

    // 累积模式
    ERootMotionAccumulateMode AccumulateMode;

    // 持续时间
    float Duration;

    // 当前时间
    float CurrentTime;

    // 状态
    ERootMotionSourceStatus Status;

    // 设置
    ERootMotionSourceSettings Settings;

    // 是否需要网络同步
    bool bNeedsSimulatedCatchup;

    // --- 核心虚函数 ---
    virtual FRootMotionSource* Clone() const;
    virtual bool Matches(const FRootMotionSource* Other) const;
    virtual void PrepareRootMotion(float SimulationTime, float MovementTickTime,
                                    const ACharacter& Character,
                                    const UCharacterMovementComponent& MoveComponent);
    virtual bool UpdateStateFrom(const FRootMotionSource* ServerState,
                                  bool bMarkForSimulatedCatchup = false);
};
```

### 内置 RootMotionSource 类型

```
FRootMotionSource_ConstantForce          // 恒定力
  └── Force: FVector, Duration: float

FRootMotionSource_RadialForce            // 径向力
  └── Location, Radius, Strength

FRootMotionSource_MoveToForce            // 移动到目标点
  └── StartLocation, TargetLocation, Duration

FRootMotionSource_MoveToDynamicForce     // 动态目标点
  └── TargetLocation (每帧更新)

FRootMotionSource_JumpForce             // 跳跃力
  └── Rotation, Distance, Height, Duration, PathCurve

FRootMotionSource_MoveToActorForce      // 移动到目标 Actor
  └── TargetActor, Duration
```

### FRootMotionSourceGroup

CMC 持有一个 `FRootMotionSourceGroup`，管理所有活跃的 RootMotionSource：

```cpp
USTRUCT()
struct FRootMotionSourceGroup
{
    // 所有活跃的 RootMotionSource
    TArray<TSharedPtr<FRootMotionSource>> RootMotionSources;

    // 是否有活跃的 Root Motion
    bool HasActiveRootMotionSources() const;

    // 应用 Root Motion Source
    void ApplyRootMotionSource(TSharedPtr<FRootMotionSource> Source);

    // 移除
    void RemoveRootMotionSource(uint16 ID);

    // 准备当前帧的 Root Motion
    void PrepareRootMotion(float DeltaTime, const ACharacter& Character,
                            const UCharacterMovementComponent& MoveComponent);

    // 获取累积后的 Root Motion 变换
    FTransform GetAccumulatedRootMotion() const;
};
```

```
FRootMotionSourceGroup
  ├── Source[0]: ConstantForce (Priority=10)
  │     └── PrepareRootMotion() -> Transform A
  ├── Source[1]: MoveToForce (Priority=20)
  │     └── PrepareRootMotion() -> Transform B
  └── AccumulateMode:
        ├── Override: 使用最高优先级的变换
        ├── Additive: 叠加所有变换
        └── Set: 直接设置（不累积）
```

## Root Motion 在 CMC 中的处理

```cpp
void UCharacterMovementComponent::PerformMovement(float DeltaTime)
{
    // 1. 处理代码驱动的 Root Motion Sources
    CurrentRootMotion.PrepareRootMotion(DeltaTime, *CharacterOwner, *this);

    // 2. 处理动画驱动的 Root Motion
    FRootMotionMovementParams AnimRootMotion;
    if (CharacterOwner->HasAnimRootMotion())
    {
        AnimRootMotion = CharacterOwner->ConsumeRootMotion();
    }

    // 3. 合并 Root Motion
    if (CurrentRootMotion.HasActiveRootMotionSources() || AnimRootMotion.bHasRootMotion)
    {
        // 将 Root Motion 转换为速度
        FTransform RootMotionTransform = CurrentRootMotion.GetAccumulatedRootMotion();
        if (AnimRootMotion.bHasRootMotion)
        {
            RootMotionTransform = AnimRootMotion.RootMotionTransform * RootMotionTransform;
        }

        Velocity = RootMotionTransform.GetTranslation() / DeltaTime;
    }

    // 4. 使用包含 Root Motion 的 Velocity 执行物理模拟
    StartNewPhysics(DeltaTime, Iterations);
}
```

## Root Motion 网络同步

### 动画 Root Motion 的同步

动画 Root Motion 通过 Montage 复制机制同步：

```
服务器:
  PlayAnimMontage() -> 复制 Montage 状态
  PerformMovement() -> 使用 Root Motion

客户端:
  OnRep_Montage() -> 播放同一 Montage
  PerformMovement() -> 从本地 AnimInstance 提取 Root Motion
  (Root Motion 值来自动画，客户端播放相同动画即可得到相同值)
```

### 代码 Root Motion Source 的同步

```cpp
// CMC 中的复制
UPROPERTY(Replicated)
FRootMotionSourceGroup CurrentRootMotion;

// 服务器端
UPROPERTY()
FRootMotionSourceGroup ServerCorrectionRootMotion;
```

```
服务器校正流程:
  1. 客户端预测 Root Motion Source 效果
  2. 服务器独立计算
  3. 校正时，服务器发送 ServerCorrectionRootMotion
  4. 客户端从校正的 Root Motion 状态 Replay
```

## 通过 AbilityTask 使用 Root Motion

GAS 提供了 AbilityTask 来方便地在能力中使用 Root Motion：

```cpp
// 常用 Root Motion AbilityTask
UAbilityTask_ApplyRootMotionConstantForce     // 恒定力推动
UAbilityTask_ApplyRootMotionMoveToForce       // 移动到目标点
UAbilityTask_ApplyRootMotionMoveToActorForce  // 移动到目标 Actor
UAbilityTask_ApplyRootMotionJumpForce         // 跳跃力
UAbilityTask_ApplyRootMotionRadialForce       // 径向力

// 使用示例（在 GameplayAbility 中）
void UMyDashAbility::ActivateAbility(...)
{
    UAbilityTask_ApplyRootMotionConstantForce* DashTask =
        UAbilityTask_ApplyRootMotionConstantForce::ApplyRootMotionConstantForce(
            this,
            TEXT("DashForce"),
            GetAvatarActorFromActorInfo()->GetActorForwardVector(),
            2000.0f,     // Strength
            0.3f,        // Duration
            false,       // bIsAdditive
            nullptr,     // StrengthOverTime Curve
            ERootMotionFinishVelocityMode::ClampVelocity,
            FVector::ZeroVector,
            500.0f       // ClampVelocity
        );
    DashTask->OnFinish.AddDynamic(this, &UMyDashAbility::OnDashFinished);
    DashTask->ReadyForActivation();
}
```

## Root Motion 调试

```cpp
// 控制台命令
p.RootMotionSourceDebug 1    // 显示 Root Motion Source 调试信息
ShowDebug CharacterMovement  // 显示 CMC 调试 HUD
```

## 小结

Root Motion 系统提供了两种互补的位移驱动方式：

1. **动画驱动 Root Motion**：从 AnimMontage 中提取根骨骼位移，适合攻击动作等动画精确控制的场景
2. **FRootMotionSource**：代码定义的位移力，适合击退、冲刺、磁吸等需要精确编程控制的场景
3. **与物理集成**：Root Motion 最终转换为 Velocity，经过 CMC 的碰撞检测和物理系统处理
4. **网络同步**：动画 Root Motion 通过 Montage 复制间接同步，代码 Root Motion Source 直接复制
5. **GAS 集成**：通过 AbilityTask 系列类在能力系统中便捷使用
