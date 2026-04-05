# 第5.5节 UActorComponent 组件系统

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Components/ActorComponent.h`
> **辅助文件**：`ActorComponent.cpp`、`SceneComponent.h`

## 5.5.1 概述

UE5 采用组件化架构 (Component-Based Architecture)，`AActor` 本身是一个轻量级容器，真正的功能由 `UActorComponent` 及其子类提供。组件负责渲染、物理、音频、输入等各方面的功能。

## 5.5.2 组件继承层级

```
UObject
  └── UActorComponent                    // 基类：逻辑组件（无Transform）
        ├── USceneComponent              // 有Transform的组件
        │     ├── UPrimitiveComponent    // 可渲染/可碰撞
        │     │     ├── UMeshComponent
        │     │     │     ├── UStaticMeshComponent
        │     │     │     └── USkeletalMeshComponent
        │     │     ├── UShapeComponent
        │     │     │     ├── UBoxComponent
        │     │     │     ├── USphereComponent
        │     │     │     └── UCapsuleComponent
        │     │     └── UDecalComponent
        │     ├── UCameraComponent
        │     ├── ULightComponent
        │     ├── UAudioComponent
        │     ├── UChildActorComponent
        │     ├── USpringArmComponent
        │     └── UArrowComponent
        ├── UMovementComponent           // 移动逻辑（无Transform但操控有Transform的组件）
        │     ├── UCharacterMovementComponent
        │     ├── UProjectileMovementComponent
        │     └── UFloatingPawnMovement
        ├── UInputComponent
        └── UWidgetComponent (需Plugin)
```

## 5.5.3 UActorComponent 核心成员

```cpp
class UActorComponent : public UObject
{
public:
    // ============ 归属 ============
    /** 拥有此组件的Actor */
    AActor* GetOwner() const { return OwnerPrivate; }

    // ============ 注册状态 ============
    /** 是否已注册到世界 */
    uint8 bRegistered : 1;

    /** 是否已调用BeginPlay */
    uint8 bHasBegunPlay : 1;

    /** 是否活跃 (Active) */
    uint8 bIsActive : 1;

    // ============ Tick ============
    FActorComponentTickFunction PrimaryComponentTick;

    uint8 bAutoActivate : 1;
    uint8 bWantsInitializeComponent : 1;

    // ============ 创建方式 ============
    /** 组件的创建方式 */
    EComponentCreationMethod CreationMethod;

    // ============ 生命周期方法 ============
    virtual void OnRegister();
    virtual void OnUnregister();
    virtual void InitializeComponent();
    virtual void UninitializeComponent();
    virtual void BeginPlay();
    virtual void EndPlay(const EEndPlayReason::Type EndPlayReason);
    virtual void TickComponent(float DeltaTime, ELevelTick TickType,
                               FActorComponentTickFunction* ThisTickFunction);

    // ============ 注册/注销 ============
    void RegisterComponent();
    void UnregisterComponent();
    void RegisterComponentWithWorld(UWorld* InWorld);

    // ============ 激活/停用 ============
    virtual void Activate(bool bReset = false);
    virtual void Deactivate();
    void SetActive(bool bNewActive, bool bReset = false);
    void SetComponentTickEnabled(bool bEnabled);
};
```

## 5.5.4 组件注册与注销

### RegisterComponent

```
UActorComponent::RegisterComponent()
│
├── 检查前置条件
│   ├── 未注册 (!bRegistered)
│   ├── 有合法的World
│   └── 有合法的Owner
│
├── OnRegister()  ← 虚函数，子类重写
│   │
│   │  USceneComponent::OnRegister():
│   │    → 更新Transform
│   │    → 通知子组件
│   │
│   │  UPrimitiveComponent::OnRegister():
│   │    → CreateRenderState_Concurrent()
│   │    → 创建物理Body
│   │    → 注册到场景 (FScene)
│   │
│   └── UAudioComponent::OnRegister():
│         → 注册到AudioDevice
│
├── bRegistered = true
│
├── 如果World已BeginPlay:
│   InitializeComponent()
│   BeginPlay()
│
└── 注册Tick函数到TickTaskManager
```

### UnregisterComponent

```
UActorComponent::UnregisterComponent()
│
├── OnUnregister()  ← 虚函数
│   │
│   │  UPrimitiveComponent::OnUnregister():
│   │    → DestroyRenderState_Concurrent()
│   │    → 销毁物理Body
│   │    → 从场景移除
│   │
│   └── UAudioComponent::OnUnregister():
│         → 停止音频播放
│
├── bRegistered = false
│
└── 从TickTaskManager移除Tick函数
```

## 5.5.5 组件 Tick

```cpp
// 组件Tick配置
AMyActor::AMyActor()
{
    MyComponent = CreateDefaultSubobject<UMyComponent>(TEXT("MyComp"));

    // 配置组件Tick
    MyComponent->PrimaryComponentTick.bCanEverTick = true;
    MyComponent->PrimaryComponentTick.TickGroup = TG_PrePhysics;

    // 组件Tick依赖于Actor Tick
    MyComponent->PrimaryComponentTick.AddPrerequisite(
        this, PrimaryActorTick);
}

// 实现TickComponent
void UMyComponent::TickComponent(float DeltaTime, ELevelTick TickType,
                                  FActorComponentTickFunction* ThisTickFunction)
{
    Super::TickComponent(DeltaTime, TickType, ThisTickFunction);
    // 每帧逻辑
}
```

### Tick 依赖关系

```
ActorTick (TG_PrePhysics)
  │
  ├── ComponentTick_A (TG_PrePhysics, 依赖于ActorTick)
  │     └── ComponentTick_B (TG_PrePhysics, 依赖于A)
  │
  └── ComponentTick_C (TG_PostPhysics, 无依赖)

执行顺序:
  1. ActorTick
  2. ComponentTick_A
  3. ComponentTick_B
  ... (物理模拟) ...
  4. ComponentTick_C
```

## 5.5.6 组件的创建方式

```cpp
enum class EComponentCreationMethod : uint8
{
    /** C++构造函数中 CreateDefaultSubobject 创建 */
    Native,

    /** 蓝图构造脚本中创建 */
    SimpleConstructionScript,

    /** 用户蓝图中的构造脚本 */
    UserConstructionScript,

    /** 运行时动态创建（NewObject + RegisterComponent） */
    Instance,
};
```

### 运行时动态创建组件

```cpp
// 运行时添加组件（非构造函数中）
void AMyActor::AddDynamicComponent()
{
    UStaticMeshComponent* NewComp = NewObject<UStaticMeshComponent>(this);
    NewComp->SetStaticMesh(SomeMesh);
    NewComp->SetupAttachment(RootComponent);

    // 必须手动注册！
    NewComp->RegisterComponent();

    // CreationMethod 自动设为 Instance
}

// 运行时移除组件
void AMyActor::RemoveDynamicComponent(UActorComponent* Comp)
{
    if (Comp)
    {
        Comp->DestroyComponent();
        // DestroyComponent 内部会:
        // 1. UnregisterComponent()
        // 2. 从Owner的OwnedComponents中移除
        // 3. MarkAsGarbage()
    }
}
```

## 5.5.7 组件生命周期时序

```
═══ 构造函数中创建 (Native) ═══

Actor::Constructor()
  └── CreateDefaultSubobject<UMyComp>()
        └── UMyComp::Constructor()

Actor::PostSpawnInitialize()
  └── RegisterAllComponents()
        └── UMyComp::RegisterComponent()
              ├── OnRegister()
              └── CreateRenderState() (如果是Primitive)

Actor::PostInitializeComponents()
  └── UMyComp::InitializeComponent() (如果 bWantsInitializeComponent)

Actor::BeginPlay()
  └── UMyComp::BeginPlay()

── 运行期 ──
Actor::Tick()
UMyComp::TickComponent()

── 销毁 ──
Actor::EndPlay()
  └── UMyComp::EndPlay()

Actor::UnregisterAllComponents()
  └── UMyComp::UnregisterComponent()
        ├── OnUnregister()
        └── DestroyRenderState()

GC回收
  └── UMyComp::BeginDestroy()
```

## 5.5.8 Actor 的 RegisterAllComponents

```cpp
void AActor::RegisterAllComponents()
{
    // 遍历所有 OwnedComponents
    for (UActorComponent* Comp : OwnedComponents)
    {
        if (Comp && !Comp->IsRegistered())
        {
            Comp->RegisterComponent();
        }
    }
}

// 在以下时机自动调用:
// 1. SpawnActor → PostSpawnInitialize
// 2. 关卡加载 → Level::InitializeNetworkActors
// 3. 手动调用 ReregisterAllComponents
```

## 5.5.9 组件查询

```cpp
// 获取特定类型的组件
UStaticMeshComponent* Mesh = FindComponentByClass<UStaticMeshComponent>();

// 获取所有指定类型的组件
TArray<UStaticMeshComponent*> Meshes;
GetComponents<UStaticMeshComponent>(Meshes);

// 按标签查找
TArray<UActorComponent*> TaggedComps;
GetComponents(TaggedComps);
for (UActorComponent* Comp : TaggedComps)
{
    if (Comp->ComponentHasTag(TEXT("Interactable")))
    {
        // 处理
    }
}
```

## 5.5.10 小结

`UActorComponent` 是 UE5 组件架构的基类，通过注册/注销机制与世界交互。组件的 Tick 通过 `FActorComponentTickFunction` 管理，支持分组和依赖关系。Native组件在构造函数中通过 `CreateDefaultSubobject` 创建，运行时组件通过 `NewObject` + `RegisterComponent` 动态添加。组件的生命周期与 Actor 紧密耦合但独立管理。
