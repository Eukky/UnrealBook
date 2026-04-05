# 第23.1节 移动模式：Walking、Flying、Swimming、Falling

## 源码位置

```
Engine/Source/Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h
Engine/Source/Runtime/Engine/Private/Components/CharacterMovementComponent.cpp
Engine/Source/Runtime/Engine/Classes/Engine/EngineTypes.h (EMovementMode)
```

## 概述

`UCharacterMovementComponent`（CMC）是 UE5 中 `ACharacter` 的默认移动组件，实现了完整的角色物理移动模拟。它支持多种移动模式（Walking、Falling、Swimming、Flying、Custom），每种模式有独立的物理计算函数。CMC 还内置了网络预测和平滑机制，是 UE5 中最复杂的单个组件之一。

## EMovementMode 枚举

```cpp
// EngineTypes.h
UENUM(BlueprintType)
enum EMovementMode : int
{
    MOVE_None       = 0,   // 不移动
    MOVE_Walking    = 1,   // 地面行走
    MOVE_NavWalking = 2,   // 导航网格行走
    MOVE_Falling    = 3,   // 下落/跳跃中
    MOVE_Swimming   = 4,   // 水中游泳
    MOVE_Flying     = 5,   // 飞行
    MOVE_Custom     = 6,   // 自定义模式
    MOVE_MAX        = 7,
};
```

## CMC 核心数据成员

```cpp
UCLASS(MinimalAPI)
class UCharacterMovementComponent : public UPawnMovementComponent,
                                     public IRVOAvoidanceInterface,
                                     public INetworkPredictionInterface
{
    // 当前移动模式
    UPROPERTY(BlueprintReadOnly)
    TEnumAsByte<EMovementMode> MovementMode;

    // 自定义模式子类型
    UPROPERTY(BlueprintReadOnly)
    uint8 CustomMovementMode;

    // 默认地面移动模式
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TEnumAsByte<EMovementMode> DefaultLandMovementMode;

    // 默认水中移动模式
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TEnumAsByte<EMovementMode> DefaultWaterMovementMode;

    // 所属 Character
    UPROPERTY(Transient)
    TObjectPtr<ACharacter> CharacterOwner;

    // 速度
    FVector Velocity;

    // 加速度
    FVector Acceleration;

    // 关键参数
    float MaxWalkSpeed;          // 最大行走速度
    float MaxFlySpeed;           // 最大飞行速度
    float MaxSwimSpeed;          // 最大游泳速度
    float MaxAcceleration;       // 最大加速度
    float GravityScale;          // 重力缩放
    float JumpZVelocity;         // 跳跃初速度
    float AirControl;            // 空中控制系数
    float GroundFriction;        // 地面摩擦力
    float BrakingDecelerationWalking;  // 行走减速度
    float BrakingDecelerationFalling;  // 下落减速度
    float BrakingDecelerationFlying;   // 飞行减速度
    float BrakingDecelerationSwimming; // 游泳减速度
};
```

## PerformMovement：统一入口

```cpp
void UCharacterMovementComponent::PerformMovement(float DeltaTime)
{
    // 1. 更新加速度
    // 2. 应用 Root Motion
    // 3. 根据当前 MovementMode 分发到对应物理函数
    StartNewPhysics(DeltaTime, Iterations);
    // 4. 更新碰撞体位置
    // 5. 触发事件（OnMovementModeChanged 等）
}
```

### StartNewPhysics 分发逻辑

```cpp
void UCharacterMovementComponent::StartNewPhysics(float DeltaTime, int32 Iterations)
{
    switch (MovementMode)
    {
    case MOVE_Walking:
    case MOVE_NavWalking:
        PhysWalking(DeltaTime, Iterations);
        break;
    case MOVE_Falling:
        PhysFalling(DeltaTime, Iterations);
        break;
    case MOVE_Flying:
        PhysFlying(DeltaTime, Iterations);
        break;
    case MOVE_Swimming:
        PhysSwimming(DeltaTime, Iterations);
        break;
    case MOVE_Custom:
        PhysCustom(DeltaTime, Iterations);
        break;
    case MOVE_None:
    default:
        break;
    }
}
```

## PhysWalking：地面行走

```cpp
virtual void PhysWalking(float deltaTime, int32 Iterations);
```

PhysWalking 是最复杂的移动模式，处理地面上的角色移动：

```
PhysWalking(DeltaTime)
  ├── CalcVelocity()                    // 根据加速度计算速度
  │     ├── 应用摩擦力 (GroundFriction)
  │     ├── 应用最大速度限制 (MaxWalkSpeed)
  │     └── 应用减速 (BrakingDecelerationWalking)
  ├── MoveAlongFloor()                  // 沿地面移动
  │     ├── ComputeGroundMovementDelta() // 计算沿地面的移动向量
  │     ├── SafeMoveUpdatedComponent()   // 执行碰撞检测移动
  │     └── HandleImpact()              // 处理碰撞
  ├── FindFloor()                       // 检测脚下地面
  │     ├── ComputeFloorDist()          // 计算到地面距离
  │     └── CharacterStepUp()           // 尝试走上台阶
  ├── AdjustFloorHeight()               // 调整角色高度贴合地面
  └── 检查是否需要切换模式:
        ├── 离开地面 -> SetMovementMode(MOVE_Falling)
        └── 进入水中 -> SetMovementMode(MOVE_Swimming)
```

### 关键参数对行走的影响

```
MaxWalkSpeed = 600             // 最大行走速度 (cm/s)
MaxAcceleration = 2048         // 加速度
GroundFriction = 8.0           // 地面摩擦（值越大越快停下）
BrakingDecelerationWalking = 2048  // 无输入时的减速度
MaxStepHeight = 45             // 最大可走上的台阶高度 (cm)
WalkableFloorAngle = 44.76    // 可行走的最大坡度角
```

## PhysFalling：下落/跳跃

```cpp
virtual void PhysFalling(float deltaTime, int32 Iterations);
```

PhysFalling 处理角色不在地面上时的自由落体和空中移动：

```
PhysFalling(DeltaTime)
  ├── 应用重力: Velocity.Z += GetGravityZ() * DeltaTime
  ├── CalcVelocity() (水平方向)
  │     ├── 应用空中控制 (AirControl)
  │     └── 应用空中摩擦
  ├── SafeMoveUpdatedComponent()
  ├── 碰撞处理:
  │     ├── 撞到地面 -> ProcessLanded()
  │     │     └── SetMovementMode(MOVE_Walking)
  │     ├── 撞到墙壁 -> HandleImpact()
  │     │     └── 可能滑墙 (SlideAlongSurface)
  │     └── 撞到天花板 -> Velocity.Z = 0
  ├── 子步进 (Sub-stepping):
  │     └── 将 DeltaTime 分成多个小步以提高精度
  └── 到达跳跃顶点 -> NotifyJumpApex()
```

### 跳跃机制

```
跳跃流程:
  Character::Jump()
  └── CMC::DoJump()
        ├── Velocity.Z = JumpZVelocity    // 设置垂直速度
        └── SetMovementMode(MOVE_Falling)  // 切换到下落模式

跳跃参数:
  JumpZVelocity = 420          // 跳跃初速度
  GravityScale = 1.0           // 重力缩放
  AirControl = 0.05            // 空中控制系数 (0=无控制, 1=完全控制)
  AirControlBoostMultiplier    // 移动方向与速度方向一致时的增强
  AirControlBoostVelocityThreshold
  FallingLateralFriction       // 空中横向摩擦
```

## PhysFlying：飞行

```cpp
virtual void PhysFlying(float deltaTime, int32 Iterations);
```

PhysFlying 相对简单，角色不受重力影响，可以在三维空间自由移动：

```
PhysFlying(DeltaTime)
  ├── CalcVelocity()
  │     ├── 应用最大速度限制 (MaxFlySpeed)
  │     └── 应用减速 (BrakingDecelerationFlying)
  ├── SafeMoveUpdatedComponent()
  └── HandleImpact() (如果碰撞)
```

## PhysSwimming：游泳

```cpp
virtual void PhysSwimming(float deltaTime, int32 Iterations);
```

PhysSwimming 模拟水中移动，受浮力和水阻影响：

```
PhysSwimming(DeltaTime)
  ├── CalcVelocity()
  │     ├── 应用水阻力 (Buoyancy, Fluid Friction)
  │     ├── 应用最大速度限制 (MaxSwimSpeed)
  │     └── 应用减速 (BrakingDecelerationSwimming)
  ├── Swim() / SafeMoveUpdatedComponent()
  ├── 检查是否离开水域:
  │     └── 在水面之上 -> SetMovementMode(MOVE_Falling)
  └── 检查是否到达水面:
        └── StartSwimming() / StopSwimming()

关键参数:
  MaxSwimSpeed = 300           // 最大游泳速度
  Buoyancy = 1.0               // 浮力系数
  BrakingDecelerationSwimming = 0  // 游泳减速
```

## 模式切换

### SetMovementMode

```cpp
void UCharacterMovementComponent::SetMovementMode(
    EMovementMode NewMovementMode,
    uint8 NewCustomMode = 0)
{
    if (NewMovementMode != MovementMode || NewCustomMode != CustomMovementMode)
    {
        EMovementMode PrevMode = MovementMode;
        MovementMode = NewMovementMode;
        CustomMovementMode = NewCustomMode;

        OnMovementModeChanged(PrevMode, PrevCustomMode);
        CharacterOwner->OnMovementModeChanged(PrevMode, PrevCustomMode);
    }
}
```

### 模式切换触发条件

```
+------------+-------------+----------------------------------------------+
| 从         | 到          | 触发条件                                     |
+------------+-------------+----------------------------------------------+
| Walking    | Falling     | 离开地面边缘 / 跳跃                         |
| Falling    | Walking     | 着陆 (ProcessLanded)                         |
| Walking    | Swimming    | 进入水域 (PhysicsVolume)                     |
| Swimming   | Falling     | 离开水面                                     |
| Swimming   | Walking     | 接触到水中的地面且水浅                       |
| Walking    | Flying      | 代码显式切换 SetMovementMode(MOVE_Flying)    |
| Flying     | Falling     | 代码切换或调用 StopFlying()                  |
| Any        | Custom      | 代码显式切换                                 |
| Any        | None        | 禁用移动                                     |
+------------+-------------+----------------------------------------------+
```

### 模式切换状态图

```
                    +----------+
          Jump/Fall |          | Land
     +------------>| Falling  |<-----------+
     |              |          |            |
     |              +-----+----+            |
     |                    |                 |
     |              Land  |  Enter Water    |
     |                    v                 |
+----+----+        +-----------+      +-----------+
| Walking |<------>| Swimming  |      |  Flying   |
+---------+  Enter +-----------+      +-----------+
     ^       Water        ^                 ^
     |                    |                 |
     +--------------------+-----------------+
              Code-driven transitions
```

## 地面检测：FFindFloorResult

```cpp
USTRUCT(BlueprintType)
struct FFindFloorResult
{
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    uint32 bBlockingHit : 1;         // 是否命中地面

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    uint32 bWalkableFloor : 1;       // 是否可行走

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    uint32 bLineTrace : 1;           // 是否通过 LineTrace 检测到

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float FloorDist;                 // 到地面距离

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float LineDist;                  // 线检测距离

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FHitResult HitResult;            // 完整命中结果
};
```

## 台阶处理（Step Up）

```
角色遇到台阶时:
            ___
    ------->|  |      碰撞
            |  |
    ________|  |______

StepUp 流程:
    1. 向上移动 MaxStepHeight
    2. 向前移动
    3. 向下检测地面
    4. 如果找到可行走地面 -> 成功上台阶
    5. 如果未找到 -> 恢复原位，视为撞墙

       ↑ Step Up
       |  ───→ Forward
    ___|___   |
    |      |  ↓ Step Down
    |      |______
    |      |      |  <- 新位置
    |______|______|
```

## 小结

`UCharacterMovementComponent` 的移动模式系统提供了完整的角色物理模拟：

1. **五种内置模式**：Walking（地面行走）、Falling（下落/跳跃）、Flying（飞行）、Swimming（游泳）、Custom（自定义）
2. **统一分发架构**：`PerformMovement` -> `StartNewPhysics` -> `PhysXXX` 的清晰调用链
3. **丰富的物理参数**：每种模式都有独立的速度上限、摩擦系数、减速参数
4. **自动模式切换**：基于物理检测（离地、入水等）自动在模式间转换
5. **地面检测系统**：`FindFloor` + `FFindFloorResult` + StepUp 实现精确的地面交互
