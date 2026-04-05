# 第5.6节 USceneComponent 与空间变换层级

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Components/SceneComponent.h`
> **辅助文件**：`SceneComponent.cpp`、`Math/TransformNonVectorized.h`

## 5.6.1 概述

`USceneComponent` 是所有具有空间变换 (Transform) 的组件的基类。它引入了位置、旋转和缩放信息，支持组件间的父子层级 (Attachment Hierarchy)，构成了 Actor 的空间结构骨架。

## 5.6.2 USceneComponent 核心成员

```cpp
class USceneComponent : public UActorComponent
{
public:
    // ============ 空间变换 ============
    /** 相对变换（相对于AttachParent） */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FVector RelativeLocation;

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FRotator RelativeRotation;

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FVector RelativeScale3D;

    /** 组件到世界空间的变换 */
    FTransform ComponentToWorld;

    // ============ 层级关系 ============
    /** 父组件 */
    UPROPERTY()
    USceneComponent* AttachParent;

    /** 在父组件上的挂接点名称 */
    FName AttachSocketName;

    /** 子组件列表 */
    UPROPERTY()
    TArray<USceneComponent*> AttachChildren;

    // ============ 可见性 ============
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    uint8 bVisible : 1;

    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    uint8 bHiddenInGame : 1;

    // ============ 移动性 ============
    /** Static / Stationary / Movable */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    EComponentMobility::Type Mobility;

    // 关键方法
    FTransform GetComponentTransform() const { return ComponentToWorld; }
    FVector GetComponentLocation() const;
    FRotator GetComponentRotation() const;
    FVector GetComponentScale() const;

    void SetWorldLocation(const FVector& NewLocation);
    void SetWorldRotation(const FRotator& NewRotation);
    void SetRelativeLocation(const FVector& NewLocation);
    void SetRelativeRotation(const FRotator& NewRotation);

    void AttachToComponent(USceneComponent* Parent,
                           const FAttachmentTransformRules& Rules,
                           FName SocketName = NAME_None);
    void DetachFromComponent(const FDetachmentTransformRules& Rules);

    virtual void UpdateComponentToWorld(
        EUpdateTransformFlags UpdateTransformFlags = EUpdateTransformFlags::None,
        ETeleportType Teleport = ETeleportType::None);
};
```

## 5.6.3 FTransform

```cpp
// Math/TransformNonVectorized.h
struct FTransform
{
    /** 旋转（四元数） */
    FQuat Rotation;

    /** 位移 */
    FVector Translation;

    /** 缩放 */
    FVector Scale3D;

    // 常用方法
    FVector TransformPosition(const FVector& V) const;
    FVector InverseTransformPosition(const FVector& V) const;
    FVector TransformVector(const FVector& V) const;
    FTransform GetRelativeTransform(const FTransform& Other) const;
    FTransform operator*(const FTransform& Other) const;
    FTransform Inverse() const;
    FMatrix ToMatrixWithScale() const;
};
```

## 5.6.4 组件层级结构

```
AActor
  │
  └── RootComponent (USceneComponent)
        │  RelativeLocation = (100, 0, 0)    [相对于Actor原点]
        │  ComponentToWorld = 世界变换
        │
        ├── MeshComponent (UStaticMeshComponent)
        │     AttachParent = RootComponent
        │     RelativeLocation = (0, 0, 50)  [相对于Root]
        │     ComponentToWorld = Root的世界变换 * 相对变换
        │
        ├── CameraComponent (UCameraComponent)
        │     AttachParent = RootComponent
        │     RelativeLocation = (0, 0, 80)
        │     │
        │     └── SpringArmComponent
        │           AttachParent = CameraComponent
        │           RelativeLocation = (-300, 0, 0)
        │
        └── AudioComponent (UAudioComponent)
              AttachParent = RootComponent
              RelativeLocation = (0, 0, 0)
```

## 5.6.5 AttachToComponent 详解

```cpp
void USceneComponent::AttachToComponent(
    USceneComponent* InParent,
    const FAttachmentTransformRules& AttachmentRules,
    FName InSocketName)
{
    // 1. 验证
    if (!InParent || InParent == this) return;
    // 防止循环挂接
    if (InParent->IsAttachedTo(this)) return;

    // 2. 如果已挂接到其他父组件，先脱离
    if (AttachParent && AttachParent != InParent)
    {
        DetachFromComponent(FDetachmentTransformRules::KeepWorldTransform);
    }

    // 3. 设置新的父组件
    AttachParent = InParent;
    AttachSocketName = InSocketName;
    InParent->AttachChildren.AddUnique(this);

    // 4. 根据规则更新变换
    switch (AttachmentRules.LocationRule)
    {
    case EAttachmentRule::KeepRelative:
        // 保持相对变换不变
        break;
    case EAttachmentRule::KeepWorld:
        // 重新计算相对变换，使世界位置不变
        RelativeLocation = GetComponentTransform().GetRelativeTransform(
            InParent->GetSocketTransform(InSocketName)).GetTranslation();
        break;
    case EAttachmentRule::SnapToTarget:
        // 吸附到父组件/Socket位置
        RelativeLocation = FVector::ZeroVector;
        break;
    }

    // 5. 更新世界变换
    UpdateComponentToWorld();
}
```

### FAttachmentTransformRules

```cpp
struct FAttachmentTransformRules
{
    EAttachmentRule LocationRule;     // 位置规则
    EAttachmentRule RotationRule;     // 旋转规则
    EAttachmentRule ScaleRule;        // 缩放规则
    bool bWeldSimulatedBodies;       // 是否焊接物理体

    // 预定义规则
    static FAttachmentTransformRules KeepRelativeTransform;  // 保持相对
    static FAttachmentTransformRules KeepWorldTransform;     // 保持世界
    static FAttachmentTransformRules SnapToTargetNotIncludingScale;
    static FAttachmentTransformRules SnapToTargetIncludingScale;
};
```

## 5.6.6 变换更新传播

当一个组件的变换发生变化时，需要更新其所有子组件：

```
SetWorldLocation(NewPos) 被调用
│
├── 1. 计算新的相对变换
│     RelativeLocation = 世界位置→相对于Parent的位置
│
├── 2. UpdateComponentToWorld()
│     ├── 从Parent获取Socket变换
│     ├── ComponentToWorld = ParentTransform * RelativeTransform
│     └── OnUpdateTransform() 通知
│
├── 3. PropagateTransformUpdate()
│     │
│     ├── 遍历 AttachChildren
│     │   for (USceneComponent* Child : AttachChildren)
│     │   {
│     │       Child->UpdateComponentToWorld();  // 递归更新
│     │   }
│     │
│     └── 通知物理/渲染系统
│           SendRenderTransform_Concurrent();
│           UpdatePhysicsVolume();
│
└── 4. MarkRenderTransformDirty()
      通知渲染线程变换已改变
```

### 变换更新示意

```
Root 移动到新位置
  │
  │  ComponentToWorld 更新
  │
  ├── Child_A 自动更新
  │     ComponentToWorld = Root.World * A.Relative
  │     │
  │     └── Child_A1 自动更新
  │           ComponentToWorld = A.World * A1.Relative
  │
  └── Child_B 自动更新
        ComponentToWorld = Root.World * B.Relative
```

## 5.6.7 相对变换与世界变换的转换

```cpp
// 世界空间 → 相对空间
FVector WorldPos(1000, 500, 200);
FVector RelativePos = GetComponentTransform().InverseTransformPosition(WorldPos);

// 相对空间 → 世界空间
FVector LocalOffset(10, 0, 0);
FVector WorldOffset = GetComponentTransform().TransformPosition(LocalOffset);

// 方向转换
FVector WorldDir = GetComponentTransform().TransformVector(FVector::ForwardVector);

// 获取前方向/右方向/上方向
FVector Forward = GetForwardVector();   // X轴
FVector Right   = GetRightVector();     // Y轴
FVector Up      = GetUpVector();        // Z轴
```

## 5.6.8 Mobility（移动性）

```cpp
enum class EComponentMobility : uint8
{
    /** 完全静态，不可移动
        光照贴图/阴影贴图烘焙，导航网格预计算 */
    Static,

    /** 固定位置，可改变某些属性（如光照颜色）
        混合烘焙+动态阴影 */
    Stationary,

    /** 完全可移动
        全动态光照/阴影，每帧可更新变换 */
    Movable,
};
```

### 移动性对性能的影响

```
Static:
  ✅ 光照贴图烘焙（最佳质量）
  ✅ 导航网格预计算
  ✅ 静态遮挡裁剪
  ❌ 运行时不可移动

Stationary:
  ✅ 混合光照（静态直接光 + 动态阴影）
  ✅ 预计算某些数据
  ⚠️ 有限的属性可动态修改

Movable:
  ❌ 无烘焙优化
  ✅ 完全动态，任意移动
  ⚠️ 性能开销最大
```

## 5.6.9 Socket（挂接点）

```cpp
// Socket 用于将组件挂接到骨骼网格体的特定骨骼上
MeshComp->AttachToComponent(
    SkeletalMeshComp,
    FAttachmentTransformRules::SnapToTargetNotIncludingScale,
    TEXT("hand_r_socket")  // Socket名称
);

// 获取Socket的世界变换
FTransform SocketTransform = SkeletalMeshComp->GetSocketTransform(
    TEXT("hand_r_socket"), ERelativeTransformSpace::RTS_World);

// 获取Socket位置
FVector SocketPos = SkeletalMeshComp->GetSocketLocation(TEXT("muzzle"));
FRotator SocketRot = SkeletalMeshComp->GetSocketRotation(TEXT("muzzle"));
```

## 5.6.10 常用变换操作代码示例

```cpp
// 平滑移动
void AMyActor::Tick(float DeltaTime)
{
    FVector Current = GetActorLocation();
    FVector Target = TargetLocation;
    FVector NewLocation = FMath::VInterpTo(Current, Target, DeltaTime, InterpSpeed);
    SetActorLocation(NewLocation);
}

// 面向目标旋转
FRotator LookAtRot = UKismetMathLibrary::FindLookAtRotation(
    GetActorLocation(), TargetActor->GetActorLocation());
SetActorRotation(FMath::RInterpTo(GetActorRotation(), LookAtRot, DeltaTime, 5.0f));

// AddLocalOffset (相对于自身坐标系移动)
RootComponent->AddLocalOffset(FVector(100 * DeltaTime, 0, 0));

// AddWorldOffset (在世界坐标系中移动)
RootComponent->AddWorldOffset(FVector(0, 0, 100 * DeltaTime));
```

## 5.6.11 小结

`USceneComponent` 引入了空间变换和父子层级关系。`ComponentToWorld` 存储世界变换，`RelativeLocation/Rotation/Scale3D` 存储相对变换。`AttachToComponent` 建立层级关系，变换更新自动向子组件传播。Mobility 影响渲染和光照优化策略，Socket 支持将组件挂接到骨骼网格的特定点。
