# 第23.4节 自定义移动模式扩展

## 源码位置

```
Engine/Source/Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h
Engine/Source/Runtime/Engine/Private/Components/CharacterMovementComponent.cpp
Engine/Source/Runtime/Engine/Classes/GameFramework/CharacterMovementReplication.h
```

## 概述

当内置的 Walking/Falling/Swimming/Flying 模式无法满足需求时，UE5 提供了 `MOVE_Custom` 模式和组件继承两种扩展策略。自定义移动模式常用于实现攀爬、滑翔、挂墙、滑铲等特殊移动行为。

## MOVE_Custom 模式

### 激活自定义模式

```cpp
// 切换到自定义模式（使用子类型区分不同自定义模式）
SetMovementMode(MOVE_Custom, static_cast<uint8>(ECustomMovementMode::Climbing));
```

### 定义自定义模式枚举

```cpp
// 在项目头文件中定义
UENUM(BlueprintType)
enum class ECustomMovementMode : uint8
{
    None     = 0,
    Climbing = 1,   // 攀爬
    Gliding  = 2,   // 滑翔
    WallRun  = 3,   // 跑墙
    Sliding  = 4,   // 滑铲
    Dashing  = 5,   // 冲刺
};
```

### 重写 PhysCustom

```cpp
// 在自定义 CMC 子类中
void UMyCharacterMovementComponent::PhysCustom(float DeltaTime, int32 Iterations)
{
    Super::PhysCustom(DeltaTime, Iterations);

    switch (static_cast<ECustomMovementMode>(CustomMovementMode))
    {
    case ECustomMovementMode::Climbing:
        PhysClimbing(DeltaTime, Iterations);
        break;
    case ECustomMovementMode::Gliding:
        PhysGliding(DeltaTime, Iterations);
        break;
    case ECustomMovementMode::WallRun:
        PhysWallRun(DeltaTime, Iterations);
        break;
    case ECustomMovementMode::Sliding:
        PhysSliding(DeltaTime, Iterations);
        break;
    default:
        break;
    }
}
```

## 自定义移动组件继承策略

### 组件类结构

```cpp
UCLASS()
class UMyCharacterMovementComponent : public UCharacterMovementComponent
{
    GENERATED_BODY()

public:
    // --- 自定义状态数据 ---

    // 攀爬面法线
    FVector ClimbSurfaceNormal;

    // 攀爬速度
    UPROPERTY(EditDefaultsOnly, Category = "Custom Movement|Climbing")
    float MaxClimbSpeed = 200.0f;

    // 滑翔参数
    UPROPERTY(EditDefaultsOnly, Category = "Custom Movement|Gliding")
    float GlideGravityScale = 0.3f;

    UPROPERTY(EditDefaultsOnly, Category = "Custom Movement|Gliding")
    float MaxGlideSpeed = 800.0f;

    // --- 重写核心函数 ---

    virtual void PhysCustom(float DeltaTime, int32 Iterations) override;
    virtual void OnMovementModeChanged(EMovementMode PreviousMovementMode,
                                        uint8 PreviousCustomMode) override;
    virtual bool IsMovingOnGround() const override;
    virtual bool CanAttemptJump() const override;
    virtual float GetMaxSpeed() const override;
    virtual float GetMaxBrakingDeceleration() const override;

protected:
    // --- 自定义物理函数 ---
    void PhysClimbing(float DeltaTime, int32 Iterations);
    void PhysGliding(float DeltaTime, int32 Iterations);
    void PhysWallRun(float DeltaTime, int32 Iterations);
    void PhysSliding(float DeltaTime, int32 Iterations);

    // --- 模式进入/退出条件 ---
    bool CanClimb() const;
    void EnterClimbing();
    void ExitClimbing();
};
```

### 在 Character 中使用自定义 CMC

```cpp
// MyCharacter.h
UCLASS()
class AMyCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    AMyCharacter(const FObjectInitializer& ObjectInitializer);

    UMyCharacterMovementComponent* GetMyMovementComponent() const;
};

// MyCharacter.cpp
AMyCharacter::AMyCharacter(const FObjectInitializer& ObjectInitializer)
    : Super(ObjectInitializer.SetDefaultSubobjectClass<UMyCharacterMovementComponent>(
          ACharacter::CharacterMovementComponentName))
{
    // 通过 ObjectInitializer 替换默认的 CMC 为自定义子类
}

UMyCharacterMovementComponent* AMyCharacter::GetMyMovementComponent() const
{
    return Cast<UMyCharacterMovementComponent>(GetCharacterMovement());
}
```

## 示例：攀爬模式实现

### 物理模拟

```cpp
void UMyCharacterMovementComponent::PhysClimbing(float DeltaTime, int32 Iterations)
{
    if (DeltaTime < MIN_TICK_TIME)
    {
        return;
    }

    // 1. 检查是否仍然可以攀爬
    if (!CanClimb())
    {
        ExitClimbing();
        StartNewPhysics(DeltaTime, Iterations);
        return;
    }

    // 2. 计算沿攀爬面的移动
    RestorePreAdditiveRootMotionVelocity();
    if (!HasAnimRootMotion() && !CurrentRootMotion.HasOverrideVelocity())
    {
        CalcVelocity(DeltaTime, 0.f, false, GetMaxBrakingDeceleration());
    }
    ApplyRootMotionToVelocity(DeltaTime);

    // 3. 将速度投影到攀爬面上
    FVector ClimbDirection = FVector::VectorPlaneProject(Velocity, ClimbSurfaceNormal);
    Velocity = ClimbDirection.GetClampedToMaxSize(MaxClimbSpeed);

    // 4. 执行移动
    Iterations++;
    FHitResult Hit;
    SafeMoveUpdatedComponent(Velocity * DeltaTime, UpdatedComponent->GetComponentQuat(),
                              true, Hit);

    // 5. 碰撞处理
    if (Hit.bBlockingHit)
    {
        HandleImpact(Hit, DeltaTime, Velocity * DeltaTime);
        SlideAlongSurface(Velocity * DeltaTime, 1.f - Hit.Time, Hit.Normal, Hit, true);
    }
}
```

### 进入/退出条件

```cpp
bool UMyCharacterMovementComponent::CanClimb() const
{
    // 检测前方是否有可攀爬表面
    FHitResult WallHit;
    FVector Start = UpdatedComponent->GetComponentLocation();
    FVector End = Start + UpdatedComponent->GetForwardVector() * 100.0f;

    if (GetWorld()->LineTraceSingleByChannel(WallHit, Start, End, ECC_WorldStatic))
    {
        // 检查表面角度是否接近垂直
        float Angle = FMath::RadiansToDegrees(
            FMath::Acos(FVector::DotProduct(WallHit.Normal, FVector::UpVector)));
        return Angle > 70.0f && Angle < 110.0f;
    }
    return false;
}

void UMyCharacterMovementComponent::EnterClimbing()
{
    SetMovementMode(MOVE_Custom, static_cast<uint8>(ECustomMovementMode::Climbing));
    // 禁用重力
    // 吸附到墙面
}

void UMyCharacterMovementComponent::ExitClimbing()
{
    SetMovementMode(MOVE_Falling);
    // 恢复重力
}
```

### 重写关键虚函数

```cpp
float UMyCharacterMovementComponent::GetMaxSpeed() const
{
    switch (MovementMode)
    {
    case MOVE_Custom:
        switch (static_cast<ECustomMovementMode>(CustomMovementMode))
        {
        case ECustomMovementMode::Climbing:
            return MaxClimbSpeed;
        case ECustomMovementMode::Gliding:
            return MaxGlideSpeed;
        default:
            break;
        }
        break;
    default:
        break;
    }
    return Super::GetMaxSpeed();
}

bool UMyCharacterMovementComponent::IsMovingOnGround() const
{
    // 攀爬时视为"在表面上"以获得某些地面行为
    if (MovementMode == MOVE_Custom &&
        CustomMovementMode == static_cast<uint8>(ECustomMovementMode::Climbing))
    {
        return true;
    }
    return Super::IsMovingOnGround();
}
```

## 网络同步扩展

### 扩展 FSavedMove_Character

自定义移动需要扩展 SavedMove 以保存额外状态：

```cpp
class FSavedMove_MyCharacter : public FSavedMove_Character
{
public:
    typedef FSavedMove_Character Super;

    // 自定义保存数据
    FVector SavedClimbSurfaceNormal;
    bool bSavedWantsToClimb;

    virtual void Clear() override
    {
        Super::Clear();
        SavedClimbSurfaceNormal = FVector::ZeroVector;
        bSavedWantsToClimb = false;
    }

    virtual void SetMoveFor(ACharacter* C, float InDeltaTime,
                             FVector const& NewAccel,
                             FNetworkPredictionData_Client_Character& ClientData) override
    {
        Super::SetMoveFor(C, InDeltaTime, NewAccel, ClientData);
        if (auto* CMC = Cast<UMyCharacterMovementComponent>(C->GetCharacterMovement()))
        {
            SavedClimbSurfaceNormal = CMC->ClimbSurfaceNormal;
            bSavedWantsToClimb = CMC->bWantsToClimb;
        }
    }

    virtual bool CanCombineWith(const FSavedMovePtr& NewMove, ACharacter* Character,
                                 float MaxDelta) const override
    {
        const FSavedMove_MyCharacter* MyNewMove =
            static_cast<const FSavedMove_MyCharacter*>(NewMove.Get());
        if (bSavedWantsToClimb != MyNewMove->bSavedWantsToClimb)
            return false;
        return Super::CanCombineWith(NewMove, Character, MaxDelta);
    }

    virtual uint8 GetCompressedFlags() const override
    {
        uint8 Flags = Super::GetCompressedFlags();
        if (bSavedWantsToClimb)
            Flags |= FLAG_Custom_0;
        return Flags;
    }
};
```

### 扩展 NetworkPredictionData

```cpp
class FNetworkPredictionData_Client_MyCharacter
    : public FNetworkPredictionData_Client_Character
{
public:
    FNetworkPredictionData_Client_MyCharacter(
        const UCharacterMovementComponent& ClientMovement)
        : FNetworkPredictionData_Client_Character(ClientMovement)
    {}

    virtual FSavedMovePtr AllocateNewMove() override
    {
        return FSavedMovePtr(new FSavedMove_MyCharacter());
    }
};

// 在 CMC 子类中
FNetworkPredictionData_Client* UMyCharacterMovementComponent::GetPredictionData_Client() const
{
    if (!ClientPredictionData)
    {
        auto* MutableThis = const_cast<UMyCharacterMovementComponent*>(this);
        MutableThis->ClientPredictionData =
            new FNetworkPredictionData_Client_MyCharacter(*this);
    }
    return ClientPredictionData;
}
```

## 架构总览

```
AMyCharacter
  └── UMyCharacterMovementComponent (替换默认 CMC)
        ├── PhysCustom() [分发入口]
        │     ├── PhysClimbing()
        │     ├── PhysGliding()
        │     ├── PhysWallRun()
        │     └── PhysSliding()
        ├── GetMaxSpeed() [重写]
        ├── IsMovingOnGround() [重写]
        ├── GetPredictionData_Client() [重写]
        │     └── FSavedMove_MyCharacter [自定义 SavedMove]
        └── UpdateFromCompressedFlags() [处理网络标志]
```

## 自定义模式设计最佳实践

```
1. 使用枚举定义 CustomMovementMode 子类型
2. 在 PhysCustom 中用 switch 分发到具体实现
3. 重写 GetMaxSpeed/GetMaxBrakingDeceleration 返回模式对应的值
4. 重写 OnMovementModeChanged 处理进入/退出逻辑
5. 扩展 FSavedMove_Character 保存自定义状态
6. 扩展 FNetworkPredictionData_Client 返回自定义 SavedMove
7. 通过 ObjectInitializer 在 Character 中替换默认 CMC
```

## 小结

UE5 提供了两种自定义移动扩展策略：

1. **MOVE_Custom + PhysCustom**：通过 `CustomMovementMode` 子类型和 `PhysCustom` 重写实现新移动行为
2. **CMC 继承**：创建 `UCharacterMovementComponent` 子类，完全控制物理模拟、参数配置和网络同步
3. **网络扩展**：通过自定义 `FSavedMove_Character` 和 `FNetworkPredictionData_Client` 确保自定义移动正确同步
4. **ObjectInitializer 替换**：在 Character 构造函数中用 `SetDefaultSubobjectClass` 替换默认 CMC
