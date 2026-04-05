# 第5.9节 Level Streaming 与 World Partition

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Engine/LevelStreaming.h`
> **辅助文件**：`LevelStreamingVolume.h`、`World.h`、`WorldPartition/WorldPartition.h`

## 5.9.1 概述

大型开放世界游戏无法将所有内容同时加载到内存中。UE5 提供了两套关卡管理方案：传统的 **Level Streaming**（子关卡流送）和 UE5 新增的 **World Partition**（世界分区）。本节重点分析 Level Streaming 的源码实现，World Partition 将在第19章详细展开。

## 5.9.2 ULevelStreaming 类

```cpp
// LevelStreaming.h
class ULevelStreaming : public UObject
{
public:
    /** 要加载的关卡包名 */
    UPROPERTY(EditAnywhere)
    TSoftObjectPtr<UWorld> WorldAsset;

    /** 关卡在世界中的偏移变换 */
    UPROPERTY(EditAnywhere)
    FTransform LevelTransform;

    /** 当前加载状态 */
    /** 内部维护 */
    TWeakObjectPtr<ULevel> LoadedLevel;

    /** 是否应该可见 */
    UPROPERTY()
    uint8 bShouldBeVisible : 1;

    /** 是否应该加载 */
    UPROPERTY()
    uint8 bShouldBeLoaded : 1;

    /** 是否正在变更可见性 */
    uint8 bIsRequestingUnloadAndRemoval : 1;

    /** 当前流送状态 */
    ELevelStreamingState CurrentState;

    // 关键方法
    virtual bool ShouldBeLoaded() const;
    virtual bool ShouldBeVisible() const;
    ULevel* GetLoadedLevel() const;
    void SetShouldBeLoaded(bool bShouldBeLoaded);
    void SetShouldBeVisible(bool bShouldBeVisible);
    void SetLevelLODIndex(int32 LODIndex);

    // 状态变更委托
    FOnLevelStreamingStateChanged OnLevelShown;
    FOnLevelStreamingStateChanged OnLevelHidden;
    FOnLevelStreamingStateChanged OnLevelLoaded;
    FOnLevelStreamingStateChanged OnLevelUnloaded;
};
```

### ULevelStreaming 子类

```
ULevelStreaming (基类)
├── ULevelStreamingDynamic         // 运行时动态创建的流送关卡
├── ULevelStreamingPersistent      // 持久关卡（PersistentLevel）
└── ULevelStreamingAlwaysLoaded    // 始终加载的关卡
```

## 5.9.3 流送状态机

```cpp
enum class ELevelStreamingState : uint8
{
    Removed,           // 已移除
    Unloaded,          // 未加载
    FailedToLoad,      // 加载失败
    Loading,           // 正在加载
    LoadedNotVisible,  // 已加载但不可见
    MakingVisible,     // 正在变为可见
    LoadedVisible,     // 已加载且可见
    MakingInvisible,   // 正在变为不可见
};
```

### 状态转换图

```
                    SetShouldBeLoaded(true)
   Unloaded ──────────────────────────────→ Loading
      ▲                                       │
      │ SetShouldBeLoaded(false)               │ 加载完成
      │                                        ▼
      │                              LoadedNotVisible
      │                                   │    ▲
      │    SetShouldBeVisible(true) │    │ SetShouldBeVisible(false)
      │                                   ▼    │
      │                              MakingVisible
      │                                        │
      │                                        │ AddToWorld完成
      │                                        ▼
      ├──────────────────────────── LoadedVisible
                                          │
               SetShouldBeLoaded(false)    │
               + Unload                    ▼
                                    MakingInvisible
                                          │
                                          │ RemoveFromWorld完成
                                          ▼
                                   LoadedNotVisible → Unloaded
```

## 5.9.4 加载流程

```
UWorld::UpdateLevelStreaming()  ← 每帧调用
│
├── 遍历 StreamingLevels 数组
│   for (ULevelStreaming* StreamingLevel : StreamingLevels)
│   {
│       StreamingLevel->UpdateStreamingState();
│   }
│
├── ULevelStreaming::UpdateStreamingState()
│   │
│   ├── 判断 ShouldBeLoaded()
│   │   ├── true 且当前 Unloaded → 请求加载
│   │   │   RequestLevel(World, ...)
│   │   │     └── LoadPackageAsync(PackageName, Callback)
│   │   │
│   │   └── false 且当前 Loaded → 请求卸载
│   │       SetShouldBeLoaded(false)
│   │
│   └── 判断 ShouldBeVisible()
│       ├── true 且已加载 → AddToWorld
│       │   ULevel::AddToWorld(World)
│       │     ├── 注册所有Actor的组件
│       │     ├── 初始化Actor (InitializeNetworkActors)
│       │     ├── 调用 BeginPlay (如果World已开始)
│       │     └── 通知导航系统更新
│       │
│       └── false 且当前可见 → RemoveFromWorld
│           ULevel::RemoveFromWorld()
│             ├── 所有Actor调用 EndPlay
│             ├── 注销所有组件
│             └── 从场景中移除
```

## 5.9.5 ALevelStreamingVolume

```cpp
class ALevelStreamingVolume : public AVolume
{
public:
    /** 关联的流送关卡列表 */
    UPROPERTY(EditAnywhere)
    TArray<FName> StreamingLevelNames;

    /** 流送用途 */
    UPROPERTY(EditAnywhere)
    EStreamingVolumeUsage StreamingUsage;

    /** 是否仅在编辑器中使用 */
    UPROPERTY(EditAnywhere)
    uint8 bEditorPreVisOnly : 1;

    /** 是否禁用 */
    UPROPERTY(EditAnywhere)
    uint8 bDisabled : 1;
};
```

### 基于Volume的自动流送

```
                    玩家在Volume内 → 加载关联关卡
                    玩家离开Volume → 卸载关联关卡

┌──────────────────────────────────────────┐
│           World (PersistentLevel)          │
│                                          │
│   ┌─────────────┐   ┌─────────────┐     │
│   │ Volume_A    │   │ Volume_B    │     │
│   │ → Forest    │   │ → Town      │     │
│   │   Level     │   │   Level     │     │
│   └─────────────┘   └─────────────┘     │
│           ★ Player                       │
│                                          │
│   玩家进入 Volume_A → Forest 加载         │
│   玩家离开 Volume_A → Forest 卸载(延迟)   │
│   玩家进入 Volume_B → Town 加载           │
└──────────────────────────────────────────┘
```

## 5.9.6 蓝图/代码控制流送

```cpp
// 蓝图节点 / C++ 调用

// 方式1: 通过名称加载
UGameplayStatics::LoadStreamLevel(
    this,
    FName("SubLevel_Forest"),
    /*bMakeVisibleAfterLoad=*/ true,
    /*bShouldBlockOnLoad=*/ false,
    FLatentActionInfo()
);

// 方式2: 通过名称卸载
UGameplayStatics::UnloadStreamLevel(
    this,
    FName("SubLevel_Forest"),
    FLatentActionInfo(),
    /*bShouldBlockOnUnload=*/ false
);

// 方式3: 直接操控 ULevelStreaming 对象
ULevelStreaming* StreamingLevel = UGameplayStatics::GetStreamingLevel(
    this, FName("SubLevel_Forest"));
if (StreamingLevel)
{
    StreamingLevel->SetShouldBeLoaded(true);
    StreamingLevel->SetShouldBeVisible(true);
}

// 方式4: 运行时动态加载关卡实例
ULevelStreamingDynamic* DynLevel = ULevelStreamingDynamic::LoadLevelInstance(
    this,
    TEXT("/Game/Levels/DungeonTemplate"),
    FVector(1000, 2000, 0),
    FRotator::ZeroRotator,
    /*bOutSuccess=*/ bSuccess
);
```

## 5.9.7 异步加载与同步加载

```
异步加载 (默认，推荐):
┌────────────────────────────────────────────────────┐
│ Frame 1:  请求加载 (LoadPackageAsync)                │
│ Frame 2:  后台IO + 后台反序列化...                    │
│ Frame 3:  后台继续加载...                            │
│ Frame 4:  加载完成回调 → AddToWorld                   │
│           游戏线程无明显卡顿                          │
└────────────────────────────────────────────────────┘

同步加载 (bShouldBlockOnLoad = true):
┌────────────────────────────────────────────────────┐
│ Frame 1:  请求加载 → 阻塞 → IO → 反序列化 →          │
│           AddToWorld → 返回                          │
│           游戏线程卡顿！                             │
└────────────────────────────────────────────────────┘
```

## 5.9.8 World Partition 概述

UE5 引入的 World Partition 是下一代大世界管理方案，基于网格 (Grid) 自动分区：

```
传统 Level Streaming:                World Partition:
┌───────────────────┐              ┌───────────────────┐
│ 手动划分子关卡      │              │ 自动网格分区        │
│ ┌─────┐ ┌─────┐  │              │ ┌──┬──┬──┬──┐    │
│ │ L1  │ │ L2  │  │              │ │  │  │  │  │    │
│ └─────┘ └─────┘  │              │ ├──┼──┼──┼──┤    │
│ ┌─────┐ ┌─────┐  │              │ │  │  │★ │  │    │
│ │ L3  │ │ L4  │  │              │ ├──┼──┼──┼──┤    │
│ └─────┘ └─────┘  │              │ │  │  │  │  │    │
│ 需要手动管理       │              │ └──┴──┴──┴──┘    │
│ 边界可能不均匀     │              │ 基于距离自动流送    │
└───────────────────┘              │ Actor自动分配到网格 │
                                   └───────────────────┘
```

### World Partition 核心概念

```cpp
// WorldPartition.h (概览)
class UWorldPartition : public UObject
{
    /** 流送网格 */
    UPROPERTY()
    UWorldPartitionRuntimeHash* RuntimeHash;

    /** 数据层 (Data Layers) */
    UPROPERTY()
    UDataLayerManager* DataLayerManager;

    /** HLOD系统 */
    // 远处使用低细节替代
};

// 关键特性:
// • 每个Actor有自己的外部文件 (One File Per Actor)
// • 基于距离的自动流送
// • Data Layers 控制内容分组
// • HLOD (Hierarchical LOD) 远景替代
// • 支持多人编辑（不再锁定整个关卡）
```

## 5.9.9 Level Streaming 性能优化

```
┌─────────────────────────────────────────────────────┐
│ 优化策略:                                            │
│                                                     │
│ 1. 预加载:                                          │
│    在玩家到达前提前加载关卡                            │
│    SetShouldBeLoaded(true) 但 SetShouldBeVisible(false) │
│                                                     │
│ 2. 异步加载:                                        │
│    永远不用同步加载，避免卡顿                          │
│                                                     │
│ 3. 合理的关卡大小:                                   │
│    每个子关卡 50-200MB（加载后内存）                   │
│    太小: 管理开销大   太大: 加载慢                     │
│                                                     │
│ 4. 使用LOD关卡:                                     │
│    远处用低精度版本，近处切换高精度                     │
│    SetLevelLODIndex(0=高精度, 1=低精度)               │
│                                                     │
│ 5. 关卡边界处理:                                     │
│    重叠Volume确保无缝过渡                             │
│    使用过渡区域避免Pop-in                             │
└─────────────────────────────────────────────────────┘
```

## 5.9.10 小结

Level Streaming 通过 `ULevelStreaming` 对象管理子关卡的异步加载/卸载，`ALevelStreamingVolume` 实现基于空间的自动触发，状态机管理从 Unloaded 到 LoadedVisible 的完整流转。`ULevelStreamingDynamic` 支持运行时动态加载关卡实例。World Partition 是 UE5 的新一代方案，基于网格自动分区和流送，更适合大型开放世界（详见第19章）。
