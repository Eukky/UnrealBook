# 第19.1节 World Partition 替代 World Composition

## 源码路径
```
Engine/Source/Runtime/Engine/Public/WorldPartition/WorldPartition.h
Engine/Source/Runtime/Engine/Public/WorldPartition/RuntimeSpatialHash/
Engine/Source/Runtime/Engine/Private/WorldPartition/
```

## 概述

World Partition 是 UE5 引入的全新大世界管理系统，取代了 UE4 的 World Composition。它将 Level 中的 Actor 按空间网格自动划分为流送单元（Streaming Cell），无需手动拆分 Sub-Level。World Partition 与 Data Layer、HLOD、OFPA（One File Per Actor）深度集成，构成了 UE5 大世界的基础架构。

## 1. World Partition vs World Composition

```
┌──────────────────────┬──────────────────────────────────┐
│ World Composition    │ World Partition                    │
│ (UE4)               │ (UE5)                              │
├──────────────────────┼──────────────────────────────────┤
│ 手动创建 Sub-Level   │ 自动空间划分                       │
│ Level 为流送单位     │ Cell (空间网格) 为流送单位          │
│ Actor 属于固定 Level │ Actor 容器化，位置决定 Cell         │
│ 每个 Level 一个文件  │ 每个 Actor 一个文件 (OFPA)         │
│ 需要 Level Blueprint │ 使用 Data Layer 控制               │
│ 多人协作困难         │ 多人协作友好                       │
│ HLOD 需手动设置      │ HLOD 自动化生成                    │
│ 编辑器加载完整世界   │ 编辑器按需加载(Region-based)       │
└──────────────────────┴──────────────────────────────────┘
```

## 2. UWorldPartition —— 核心管理类

```cpp
// Engine/Source/Runtime/Engine/Public/WorldPartition/WorldPartition.h
UCLASS()
class UWorldPartition : public UObject
{
    // ===== 初始化状态 =====
    EWorldPartitionInitState InitState;
    // Uninitialized → Initializing → Initialized → Uninitializing

    // ===== Actor 描述容器 =====
    // 存储所有 Actor 的元数据（不需要加载 Actor 本身）
    FActorDescContainerInstanceCollection ActorDescContainerInstanceCollection;

    // ===== 运行时 Hash =====
    UPROPERTY()
    TObjectPtr<UWorldPartitionRuntimeHash> RuntimeHash;
    // 运行时空间划分（决定流送网格和 Cell 分配）

    // ===== 编辑器 Hash =====
    #if WITH_EDITOR
    UPROPERTY()
    TObjectPtr<UWorldPartitionEditorHash> EditorHash;
    // 编辑器空间划分（决定编辑器中按需加载区域）
    #endif

    // ===== 流送策略 =====
    UPROPERTY()
    TObjectPtr<UWorldPartitionStreamingPolicy> StreamingPolicy;

    // ===== Data Layer 管理器 =====
    TObjectPtr<UDataLayerManager> DataLayerManager;

    // ===== 流送源 =====
    // 确定需要加载哪些 Cell（通常基于玩家位置）
    TArray<FWorldPartitionStreamingSource> StreamingSources;
};
```

## 3. 流送网格 (Streaming Grid)

```
空间划分网格：

  GridSize 决定每个 Cell 的大小
  （通常 25600cm = 256m 或 51200cm = 512m）

  俯视图：
  ┌─────┬─────┬─────┬─────┬─────┬─────┐
  │Cell │Cell │Cell │Cell │Cell │Cell │
  │(0,0)│(1,0)│(2,0)│(3,0)│(4,0)│(5,0)│
  ├─────┼─────┼─────┼─────┼─────┼─────┤
  │Cell │Cell │Cell │Cell │Cell │Cell │
  │(0,1)│(1,1)│(2,1)│(3,1)│(4,1)│(5,1)│
  ├─────┼─────┼─────┼─────┼─────┼─────┤
  │Cell │Cell │Cell │Cell │Cell │Cell │
  │(0,2)│(1,2)│(2,2)│(3,2)│(4,2)│(5,2)│
  └─────┴─────┴─────┴─────┴─────┴─────┘

  Actor 的位置决定它属于哪个 Cell:
    CellX = Floor(ActorPosition.X / GridSize)
    CellY = Floor(ActorPosition.Y / GridSize)
```

### 多级网格

```
Runtime Spatial Hash 支持多级网格：

  Level 0 (细粒度): GridSize = 256m
  ┌──┬──┬──┬──┬──┬──┬──┬──┐
  │  │  │  │  │  │  │  │  │ 小 Actor
  └──┴──┴──┴──┴──┴──┴──┴──┘

  Level 1 (中粒度): GridSize = 512m
  ┌─────┬─────┬─────┬─────┐
  │     │     │     │     │ 中等 Actor
  └─────┴─────┴─────┴─────┘

  Level 2 (粗粒度): GridSize = 1024m
  ┌───────────┬───────────┐
  │           │           │ 大 Actor/地标
  └───────────┴───────────┘

  Actor 根据自身包围盒大小分配到合适的网格级别
```

## 4. Actor 容器化

```
Actor 容器化 (Containerization)：

  传统模式 (Level-based):
    Level_A.umap → [Actor1, Actor2, Actor3]
    Level_B.umap → [Actor4, Actor5]
    Actor 和 Level 强绑定

  World Partition 模式:
    PersistentLevel.umap → [UWorldPartition 元数据]
    ActorFolder/__ExternalActors__/
    ├─ Actor1.uasset   (独立文件)
    ├─ Actor2.uasset
    ├─ Actor3.uasset
    └─ ...

  Actor 容器化的含义：
  1. 每个 Actor 独立存储（OFPA）
  2. Actor 的 Cell 归属在运行时由位置决定
  3. 可以动态移动 Actor 到不同 Cell
  4. 编辑器不需要加载所有 Actor
```

## 5. 流送状态管理

```cpp
// Cell 的流送状态
enum class EWorldPartitionRuntimeCellState : uint8
{
    Unloaded,     // 未加载
    Loading,      // 加载中
    Loaded,       // 已加载但不可见
    Activated     // 已激活（可见）
};
```

### 流送决策流程

```
流送决策流程：

  1. 收集流送源 (Streaming Sources)
     通常是玩家 Controller 的位置
     也可以是自定义源（如任务触发器）

  2. 计算加载范围
     LoadingRange = GridLoadingRange (可配置)
     ┌────────────────────────────────┐
     │         Loading Range          │
     │    ┌────────────────────┐      │
     │    │  Activation Range  │      │
     │    │    ┌──────────┐    │      │
     │    │    │  Player  │    │      │
     │    │    └──────────┘    │      │
     │    └────────────────────┘      │
     └────────────────────────────────┘

  3. 确定每个 Cell 的目标状态
     距离 < ActivationRange → Activated
     距离 < LoadingRange    → Loaded (预加载)
     距离 > LoadingRange    → Unloaded

  4. 执行状态转换
     Unloaded → Loading → Loaded → Activated
     Activated → Loaded → Unloaded
```

## 6. 与 Level Streaming 的区别

```
Level Streaming (传统):
  ├─ 粒度: 整个 Sub-Level
  ├─ 控制: 手动蓝图/Volume 触发
  ├─ 数据: Level 预定义的 Actor 集合
  └─ 灵活性: 低（Level 边界固定）

World Partition Streaming:
  ├─ 粒度: 空间 Cell (自动划分)
  ├─ 控制: 自动基于距离 + Data Layer
  ├─ 数据: Actor 按位置动态分配到 Cell
  └─ 灵活性: 高（网格可配置）

共存:
  World Partition 内部仍然使用 Level Streaming 机制
  每个 Cell 对应一个运行时 Streaming Level
  但这对用户是透明的
```

## 7. 编辑器集成

```
编辑器中的 World Partition:

  Region-Based Loading:
    编辑器不加载整个世界
    根据编辑器视口位置按需加载

    ┌──────────────────────────────┐
    │ 灰色区域: 未加载 (元数据可见) │
    │    ┌──────────────┐          │
    │    │ 绿色: 已加载  │          │
    │    │ (可编辑)      │          │
    │    │   ● 视口位置   │          │
    │    └──────────────┘          │
    │                              │
    └──────────────────────────────┘

  编辑器中可以：
  1. 手动选择加载区域
  2. 使用 Minimap 导航
  3. 通过 World Partition Editor 查看全局视图
  4. 筛选特定 Data Layer
```

## 8. 服务器流送

```cpp
// 服务器端流送模式
enum class EWorldPartitionServerStreamingMode : uint8
{
    ProjectDefault,  // 使用项目默认设置
    Disabled,        // 服务器不流送（全部加载）
    Enabled,         // 服务器也流送
    EnabledInPIE     // 仅 PIE 中启用
};

// 服务器流送的意义：
// 大世界服务器不能加载全部内容
// 需要根据连接的客户端位置流送
// 减少服务器内存占用
```

## 9. 配置与调优

```
关键配置参数：

  流送网格设置:
    GridSize: 256m / 512m / 1024m
    LoadingRange: 通常 GridSize 的 3-5 倍
    BlockOnSlowStreaming: 是否在慢流送时阻塞

  性能设置:
    MaxCellsToLoad: 每帧最大加载 Cell 数
    StreamingPerformance:
      Critical / Slow / Normal / Fast

  调试命令:
    wp.Runtime.ToggleDrawRuntimeHash2D  显示运行时网格
    wp.Runtime.ToggleDrawRuntimeHash3D  3D 显示
    wp.Runtime.DebugStreamingPerformance 流送性能调试

  内存管理:
    GC 在 Cell 卸载时触发
    World Partition 的 GC 策略需要配合调优
```

## 10. 初始化流程

```
World Partition 初始化：

  UWorld::InitWorld()
       │
       v
  UWorldPartition::Initialize()
       │
       ├─ 加载 Actor 元数据 (ActorDesc)
       │   从磁盘读取所有 Actor 的描述
       │   但不加载 Actor 对象本身
       │
       ├─ 初始化 RuntimeHash
       │   根据 Actor 位置构建空间网格
       │   创建 Streaming Cell
       │
       ├─ 初始化 DataLayerManager
       │   注册所有 Data Layer
       │
       └─ 初始化 StreamingPolicy
           开始根据流送源更新 Cell 状态
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `UWorldPartition` | 核心管理类，持有所有子系统 |
| `UWorldPartitionRuntimeHash` | 运行时空间 Hash（流送网格） |
| `UWorldPartitionEditorHash` | 编辑器空间 Hash |
| `UWorldPartitionStreamingPolicy` | 流送策略 |
| `UWorldPartitionRuntimeCell` | 运行时 Cell（流送单位） |
| `FWorldPartitionStreamingSource` | 流送源（玩家位置等） |
| `FWorldPartitionActorDesc` | Actor 元数据描述（不加载 Actor 本身） |
| `ISourceControlHelper` | 源码控制集成接口 |
