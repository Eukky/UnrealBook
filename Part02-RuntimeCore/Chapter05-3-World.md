# 第5.3节 UWorld：关卡管理与 World 类型

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Engine/World.h`
> **辅助文件**：`Level.h`、`WorldSettings.h`、`LevelStreaming.h`

## 5.3.1 概述

`UWorld` 是 Unreal Engine 中"世界"的抽象，代表一个独立的游戏空间。它包含所有的关卡 (Level)、Actor、物理场景 (PhysicsScene) 和导航数据。引擎中可以同时存在多个 `UWorld` 实例（如编辑器世界和PIE世界）。

## 5.3.2 World 类型

```cpp
// World.h
namespace EWorldType
{
    enum Type
    {
        None,          // 未初始化
        Game,          // 独立游戏运行时
        Editor,        // 编辑器主世界（非PIE）
        PIE,           // Play In Editor 世界
        EditorPreview, // 编辑器预览世界（缩略图、材质预览等）
        GamePreview,   // 游戏预览世界
        GameRPC,       // RPC用世界
        Inactive,      // 已卸载但保留的世界
    };
}
```

### 各类型World的使用场景

```
┌───────────────────────────────────────────────────┐
│  Game        │ 打包游戏、独立运行                     │
│              │ 唯一的游戏世界                         │
├──────────────┼───────────────────────────────────────┤
│  Editor      │ 编辑器中的关卡编辑视口                   │
│              │ 只能编辑，不能运行游戏逻辑               │
├──────────────┼───────────────────────────────────────┤
│  PIE         │ 编辑器内播放                           │
│              │ 可多实例（多人测试）                     │
│              │ 从Editor世界复制而来                     │
├──────────────┼───────────────────────────────────────┤
│  EditorPreview│ 资产缩略图、材质球预览                  │
│              │ 小型独立世界                           │
└───────────────────────────────────────────────────┘
```

## 5.3.3 UWorld 核心成员

```cpp
class UWorld : public UObject, public FNetworkNotify
{
public:
    // ============ 关卡管理 ============
    /** 持久关卡（始终加载的主关卡） */
    UPROPERTY()
    ULevel* PersistentLevel;

    /** 流送关卡列表 */
    UPROPERTY()
    TArray<ULevelStreaming*> StreamingLevels;

    /** 当前已加载的所有关卡 */
    UPROPERTY(Transient)
    TArray<ULevel*> Levels;

    /** 当前正在使用的关卡（SpawnActor默认放入此Level） */
    UPROPERTY(Transient)
    ULevel* CurrentLevel;

    // ============ 游戏框架 ============
    /** 游戏模式（仅服务器端） */
    UPROPERTY()
    AGameModeBase* AuthorityGameMode;

    /** 游戏状态 */
    UPROPERTY()
    AGameStateBase* GameState;

    /** 世界设置 */
    UPROPERTY()
    AWorldSettings* WorldSettings;

    // ============ 物理 ============
    /** 物理场景 */
    FPhysScene* PhysicsScene;

    // ============ 导航 ============
    /** 导航系统 */
    UPROPERTY()
    UNavigationSystemBase* NavigationSystem;

    // ============ 时间 ============
    /** 当前世界时间 */
    double TimeSeconds;

    /** 未暂停的世界时间 */
    double UnpausedTimeSeconds;

    /** 当前帧的 DeltaTime */
    float DeltaTimeSeconds;

    // ============ 网络 ============
    /** 网络驱动 */
    UPROPERTY()
    UNetDriver* NetDriver;

    // ============ 子系统 ============
    FSubsystemCollection<UWorldSubsystem> SubsystemCollection;

    // ============ World类型 ============
    EWorldType::Type WorldType;

    // 关键方法
    void Tick(ELevelTick TickType, float DeltaSeconds);
    AActor* SpawnActor(UClass* Class, const FTransform* Transform, ...);
    bool DestroyActor(AActor* Actor, bool bNetForce = false, bool bShouldModifyLevel = true);
    void InitWorld(const InitializationValues& IVS = InitializationValues());
    void CleanupWorld(bool bSessionEnded = true, bool bCleanupResources = true);
};
```

## 5.3.4 ULevel 与关卡组织

```cpp
// Level.h
class ULevel : public UObject
{
public:
    /** 该关卡中所有的Actor列表 */
    UPROPERTY()
    TArray<AActor*> Actors;

    /** 关卡所属的World */
    UPROPERTY()
    UWorld* OwningWorld;

    /** 关卡的Model（BSP几何体） */
    UPROPERTY()
    UModel* Model;

    /** 关卡边界 */
    FBox LevelBoundsActorBounds;

    /** 该关卡对应的World Settings */
    UPROPERTY()
    AWorldSettings* WorldSettings;
};
```

### PersistentLevel vs StreamingLevels

```
UWorld
  │
  ├── PersistentLevel (始终加载)
  │     ├── AWorldSettings
  │     ├── AGameMode
  │     ├── APlayerStart
  │     ├── ALandscapeProxy
  │     └── ... (持久Actor)
  │
  ├── StreamingLevels[0] ──→ ULevel "SubLevel_Forest"
  │     加载状态: Loaded + Visible
  │     ├── AStaticMeshActor * N
  │     └── ATriggerVolume
  │
  ├── StreamingLevels[1] ──→ ULevel "SubLevel_Town"
  │     加载状态: Loaded + Visible
  │     ├── ANPCActor * N
  │     └── APointLight * N
  │
  └── StreamingLevels[2] ──→ ULevel "SubLevel_Dungeon"
        加载状态: Unloaded (距离太远)
        (内存中不存在)
```

## 5.3.5 FWorldContext 与 World 的关系

```cpp
// UEngine 通过 FWorldContext 管理 UWorld

// 获取 World 的几种方式:
UWorld* World = GEngine->GetWorldFromContextObject(ContextObject, EGetWorldErrorMode::Assert);
UWorld* World = GWorld;  // 全局指针（编辑器模式下可能有多个）
UWorld* World = GetWorld();  // UObject 虚函数

// Actor 获取 World
UWorld* World = this->GetWorld();

// 从 WorldContext 获取
FWorldContext& Context = GEngine->GetWorldContextFromWorld(World);
```

## 5.3.6 World 初始化流程

```
UWorld::InitWorld(IVS)
│
├── 创建物理场景
│     PhysicsScene = new FPhysScene();
│
├── 初始化导航系统
│     NavigationSystem = FNavigationSystem::CreateNavigationSystem(this);
│
├── 初始化 AI 系统
│     AISystem = UAISystemBase::CreateAISystem(this);
│
├── 初始化 Subsystem
│     SubsystemCollection.Initialize(this);
│
├── 初始化 PersistentLevel
│     if (!PersistentLevel)
│         PersistentLevel = NewObject<ULevel>(this, TEXT("PersistentLevel"));
│
└── 广播 OnWorldInitialized
```

## 5.3.7 UWorld::Tick() 详解

```cpp
void UWorld::Tick(ELevelTick TickType, float DeltaSeconds)
{
    // 应用时间膨胀
    DeltaSeconds *= GetWorldSettings()->TimeDilation;
    TimeSeconds += DeltaSeconds;

    // ---- Tick Group: TG_PrePhysics ----
    FTickTaskManagerInterface::Get().StartFrame(this, DeltaSeconds, TickType);
    RunTickGroup(TG_PrePhysics);

    // ---- 物理模拟 ----
    // 启动物理 (可异步)
    PhysicsScene->StartFrame();
    // 等待物理完成
    PhysicsScene->EndFrame();

    // ---- Tick Group: TG_DuringPhysics ----
    RunTickGroup(TG_DuringPhysics);

    // ---- Tick Group: TG_PostPhysics ----
    RunTickGroup(TG_PostPhysics);

    // ---- Tick Group: TG_PostUpdateWork ----
    RunTickGroup(TG_PostUpdateWork);

    // ---- 处理延迟操作 ----
    // Latent Actions (Delay, MoveToLocation 等)
    GetLatentActionManager().ProcessLatentActions(this, DeltaSeconds);

    // 定时器
    GetTimerManager().Tick(DeltaSeconds);

    // ---- 网络Tick ----
    BroadcastTickFlush(DeltaSeconds);
}
```

## 5.3.8 AWorldSettings

```cpp
class AWorldSettings : public AInfo
{
public:
    /** 全局时间膨胀（慢动作/快进） */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float TimeDilation;

    /** 全局重力 */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float GlobalGravityZ;

    /** 默认 GameMode 类 */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TSubclassOf<AGameModeBase> DefaultGameMode;

    /** 使用的物理碰撞 Handler */
    UPROPERTY(EditAnywhere)
    TSubclassOf<APhysicsVolume> DefaultPhysicsVolumeClass;

    /** 是否启用World Composition（大世界） */
    UPROPERTY(EditAnywhere)
    bool bEnableWorldComposition;

    /** Kill Z（低于此高度自动销毁Actor） */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float KillZ;
};
```

## 5.3.9 SpawnActor 与 World 的交互

```cpp
// World.h
template<class T>
T* SpawnActor(UClass* Class,
              const FVector& Location,
              const FRotator& Rotation,
              const FActorSpawnParameters& Params = FActorSpawnParameters())
{
    return CastChecked<T>(SpawnActor(Class,
        new FTransform(Rotation, Location), Params));
}

// FActorSpawnParameters
struct FActorSpawnParameters
{
    FName Name;                          // 指定名称
    AActor* Template;                    // 模板对象
    AActor* Owner;                       // 所有者
    APawn* Instigator;                   // 始作俑者
    ULevel* OverrideLevel;               // 指定放入的Level
    ESpawnActorCollisionHandlingMethod CollisionHandling;
    ESpawnActorScaleMethod TransformScaleMethod;
    bool bNoFail;                        // 是否必须成功
    bool bDeferConstruction;             // 是否延迟构造
};
```

## 5.3.10 多World并存

```
编辑器中同时存在的World:

GEngine->WorldList:
  ┌─────────────────────────────────────────────┐
  │ [0] EditorWorld  (EWorldType::Editor)        │
  │      用于关卡编辑，始终存在                      │
  │      Actor不执行Tick                          │
  ├─────────────────────────────────────────────┤
  │ [1] PIEWorld_0   (EWorldType::PIE)           │
  │      PIE Server 实例                          │
  │      运行完整游戏逻辑                          │
  ├─────────────────────────────────────────────┤
  │ [2] PIEWorld_1   (EWorldType::PIE)           │
  │      PIE Client 实例 1                        │
  │      用于多人测试                              │
  ├─────────────────────────────────────────────┤
  │ [3] PreviewWorld (EWorldType::EditorPreview) │
  │      材质/Mesh预览                            │
  │      独立的小型World                           │
  └─────────────────────────────────────────────┘
```

## 5.3.11 小结

`UWorld` 是游戏空间的顶层容器，管理着关卡 (ULevel)、Actor、物理场景和导航系统。`PersistentLevel` 始终存在，`StreamingLevels` 按需加载/卸载。World 类型 (Game/Editor/PIE) 决定了运行行为。`UWorld::Tick()` 按 Tick Group 顺序驱动所有游戏逻辑和物理模拟。
