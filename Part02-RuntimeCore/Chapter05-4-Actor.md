# 第5.4节 AActor 生命周期

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/GameFramework/Actor.h`
> **辅助文件**：`Actor.cpp`、`World.h`

## 5.4.1 概述

`AActor` 是 Unreal Engine 中可放置在世界中的基本实体。它不仅仅是"游戏对象"，更是一个组件容器和生命周期管理单元。理解 Actor 从创建到销毁的完整生命周期，是正确编写游戏逻辑的基础。

## 5.4.2 AActor 核心成员

```cpp
class AActor : public UObject
{
public:
    // ============ 组件 ============
    /** 根组件（决定Actor的Transform） */
    UPROPERTY()
    USceneComponent* RootComponent;

    /** 所有拥有的组件 */
    TSet<UActorComponent*> OwnedComponents;

    /** 实例化组件列表（序列化的组件） */
    UPROPERTY()
    TArray<UActorComponent*> InstanceComponents;

    // ============ 归属关系 ============
    /** 所有者Actor */
    UPROPERTY()
    AActor* Owner;

    /** 该Actor所在的关卡 */
    ULevel* Level;

    // ============ Tick配置 ============
    FActorTickFunction PrimaryActorTick;

    // ============ 网络 ============
    /** 网络角色 */
    ENetRole Role;
    ENetRole RemoteRole;

    // ============ 标志 ============
    uint8 bActorIsBeingDestroyed : 1;
    uint8 bHasBegunPlay : 1;
    uint8 bCanEverTick : 1;

    // ============ 关键生命周期方法 ============
    virtual void PostActorCreated();
    virtual void PostLoad();
    virtual void PreInitializeComponents();
    virtual void InitializeComponents();
    virtual void PostInitializeComponents();
    virtual void BeginPlay();
    virtual void Tick(float DeltaSeconds);
    virtual void EndPlay(const EEndPlayReason::Type EndPlayReason);
    virtual void Destroyed();
    virtual void BeginDestroy() override;
};
```

## 5.4.3 完整生命周期时序图

```
═══════════════════════════════════════════════════════════
                    Actor 生命周期
═══════════════════════════════════════════════════════════

  ┌── 构造阶段 ──────────────────────────────────────┐
  │                                                   │
  │  1. Constructor (C++构造函数)                      │
  │     • 设置默认属性值                                │
  │     • CreateDefaultSubobject() 创建组件            │
  │     • 此时 GetWorld() == nullptr (CDO构造时)       │
  │                                                   │
  └───────────────────────────────────────────────────┘
                         │
                         ▼
  ┌── SpawnActor / 关卡加载 ──────────────────────────┐
  │                                                   │
  │  2. PostSpawnInitialize()                          │
  │     • 设置 Transform (位置/旋转/缩放)              │
  │     • 设置 Owner、Instigator                       │
  │     • 注册到 Level->Actors 数组                    │
  │                                                   │
  │  3. PostActorCreated() [SpawnActor] 或             │
  │     PostLoad()         [关卡加载]                   │
  │     • SpawnActor创建：PostActorCreated             │
  │     • 从磁盘加载：PostLoad                         │
  │                                                   │
  │  4. PreInitializeComponents()                      │
  │     • 组件初始化前的自定义逻辑                      │
  │                                                   │
  │  5. InitializeComponents()                         │
  │     • 注册所有组件 (RegisterAllComponents)          │
  │     • 各组件的 OnRegister() / CreateRenderState()  │
  │                                                   │
  │  6. PostInitializeComponents()                     │
  │     • 组件已就绪，可以安全访问                      │
  │     • 设置组件间的依赖关系                          │
  │                                                   │
  └───────────────────────────────────────────────────┘
                         │
                         ▼
  ┌── 运行阶段 ──────────────────────────────────────┐
  │                                                   │
  │  7. BeginPlay()                                    │
  │     • World已完全初始化                            │
  │     • 其他Actor可能已存在                          │
  │     • 可以安全使用 GetWorld()                      │
  │     • 启动游戏逻辑                                │
  │                                                   │
  │  8. Tick(DeltaTime)  [每帧调用]                    │
  │     • 仅当 bCanEverTick == true                   │
  │     • 在指定的 TickGroup 中执行                    │
  │                                                   │
  └───────────────────────────────────────────────────┘
                         │
                         ▼
  ┌── 销毁阶段 ──────────────────────────────────────┐
  │                                                   │
  │  9.  EndPlay(Reason)                               │
  │      • 通知Actor即将离开世界                       │
  │      • Reason: Destroyed/LevelTransition/          │
  │        EndPlayInEditor/RemovedFromWorld/Quit        │
  │                                                   │
  │  10. Destroyed()                                   │
  │      • Actor已从Level中移除                        │
  │      • 组件已注销                                  │
  │                                                   │
  │  11. BeginDestroy() → FinishDestroy()              │
  │      • UObject 层面的清理                          │
  │      • GC最终回收内存                              │
  │                                                   │
  └───────────────────────────────────────────────────┘
```

## 5.4.4 SpawnActor 源码流程

```cpp
AActor* UWorld::SpawnActor(UClass* Class, FTransform const* Transform,
                           const FActorSpawnParameters& Params)
{
    // 1. 验证
    if (!Class || Class->HasAnyClassFlags(CLASS_Abstract)) return nullptr;
    if (!CanSpawnClass(Class)) return nullptr;

    // 2. 碰撞检查（如果配置了）
    if (Transform && Params.SpawnCollisionHandling != AlwaysSpawn)
    {
        if (!CheckForCollision(*Transform, Class))
            return nullptr;
    }

    // 3. 创建 Actor 对象
    ULevel* LevelToSpawn = Params.OverrideLevel ? Params.OverrideLevel : CurrentLevel;
    AActor* Actor = NewObject<AActor>(LevelToSpawn, Class, Params.Name);

    // 4. 初始化
    Actor->PostSpawnInitialize(*Transform, Params.Owner,
                                Params.Instigator, Params);

    // 5. 如果World已经开始Play，立即调用BeginPlay
    if (HasBegunPlay() && !Params.bDeferConstruction)
    {
        Actor->DispatchBeginPlay();
    }

    return Actor;
}
```

## 5.4.5 Tick 分组

Actor 和 Component 的 Tick 按照 TickGroup 分组执行：

```cpp
enum ETickingGroup
{
    TG_PrePhysics,       // 物理模拟前（输入处理、移动计算）
    TG_StartPhysics,     // 物理开始
    TG_DuringPhysics,    // 物理模拟中（可并行执行）
    TG_EndPhysics,       // 物理结束
    TG_PostPhysics,      // 物理模拟后（动画、后处理物理结果）
    TG_PostUpdateWork,   // 最终更新（相机、UI、粒子）
    TG_LastDemotable,    // 可降级的最后阶段
    TG_NewlySpawned,     // 新生成Actor的首次Tick
};
```

### Tick 配置

```cpp
// 在构造函数中配置
AMyActor::AMyActor()
{
    PrimaryActorTick.bCanEverTick = true;
    PrimaryActorTick.TickGroup = TG_PrePhysics;
    PrimaryActorTick.bStartWithTickEnabled = true;

    // Tick依赖（确保在某Actor之后Tick）
    PrimaryActorTick.AddPrerequisite(OtherActor, OtherActor->PrimaryActorTick);
}

// 运行时控制Tick
SetActorTickEnabled(true);
SetActorTickInterval(0.5f);  // 每0.5秒Tick一次
```

## 5.4.6 BeginPlay 的调用时机

```
场景1: 关卡加载时
  UWorld::InitializeActorsForPlay()
    → 遍历所有Level中的Actor
      → Actor->DispatchBeginPlay()
        → Actor->BeginPlay()
          → 所有组件的 BeginPlay()

场景2: 运行时SpawnActor
  SpawnActor()
    → PostSpawnInitialize()
      → RegisterAllComponents()
    → DispatchBeginPlay()  (如果World已BeginPlay)
      → Actor->BeginPlay()

场景3: 流送关卡加载完成
  OnLevelAddedToWorld()
    → 遍历新Level中的Actor
      → Actor->DispatchBeginPlay()
```

## 5.4.7 Destroy 流程

```cpp
bool UWorld::DestroyActor(AActor* ThisActor, bool bNetForce, bool bShouldModifyLevel)
{
    // 1. 检查是否可以销毁
    if (ThisActor->IsActorBeingDestroyed()) return false;
    ThisActor->bActorIsBeingDestroyed = true;

    // 2. 通知即将销毁
    ThisActor->EndPlay(EEndPlayReason::Destroyed);

    // 3. 分离所有子Actor
    TArray<AActor*> AttachedActors;
    ThisActor->GetAttachedActors(AttachedActors);
    for (AActor* Attached : AttachedActors)
        Attached->DetachFromActor(FDetachmentTransformRules::KeepWorldTransform);

    // 4. 注销所有组件
    ThisActor->UnregisterAllComponents();

    // 5. 从Level的Actor列表中移除
    ThisActor->GetLevel()->Actors.Remove(ThisActor);

    // 6. 调用 Destroyed 回调
    ThisActor->Destroyed();

    // 7. 标记等待GC回收
    ThisActor->MarkAsGarbage();

    return true;
}
```

## 5.4.8 Actor 标志与常用属性

```cpp
// 重要的Actor标志和属性
class AActor
{
    /** 是否可被销毁 */
    bool bCanBeDamaged;

    /** 初始生命周期（0=无限） */
    float InitialLifeSpan;

    /** Actor隐藏状态 */
    bool bHidden;

    /** 是否参与复制 */
    bool bReplicates;

    /** 是否已调用BeginPlay */
    bool bHasBegunPlay;

    /** 网络相关 */
    bool bAlwaysRelevant;
    bool bNetLoadOnClient;
    AActor* Owner;

    // 有限生命周期
    void SetLifeSpan(float InLifespan);
    float GetLifeSpan() const;
};
```

## 5.4.9 延迟构造 (Deferred Construction)

```cpp
// 有时需要在SpawnActor后手动完成构造
FActorSpawnParameters Params;
Params.bDeferConstruction = true;

AMyActor* Actor = World->SpawnActor<AMyActor>(Class, Transform, Params);

// 此时Actor已创建但BeginPlay尚未调用
// 可以先设置属性
Actor->CustomProperty = SomeValue;

// 手动完成构造
Actor->FinishSpawning(FinalTransform);
// 现在BeginPlay会被调用
```

## 5.4.10 Actor 与网络生命周期

```
服务器:                              客户端:
SpawnActor()                        (网络复制)
  │                                   │
  ├── Constructor                     ├── Constructor
  ├── PostSpawnInitialize             ├── PostNetInit()
  ├── PostActorCreated                ├── PostInitializeComponents
  ├── PostInitializeComponents        ├── BeginPlay
  ├── BeginPlay                       │
  │                                   │
  ├── Tick (每帧)                     ├── Tick (每帧)
  │   +属性复制                       │   接收复制属性
  │                                   │
  ├── EndPlay(Destroyed)              ├── EndPlay(Destroyed)
  └── Destroy                         └── Destroy
```

## 5.4.11 小结

`AActor` 的生命周期遵循严格的阶段顺序：构造 → 初始化组件 → BeginPlay → Tick → EndPlay → Destroy。理解各阶段的职责和可用资源（如 `GetWorld()` 何时有效）是避免初始化时序Bug的关键。Tick Group 机制允许精确控制更新顺序，延迟构造模式支持创建后再配置的工作流。
