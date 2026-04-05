# 第13.7节 Iris Replication Graph

> **源码路径**：`Engine/Source/Runtime/Engine/Public/Net/Experimental/Iris/`、`Engine/Plugins/Runtime/ReplicationGraph/`
> **核心类**：`UReplicationGraph`、`UReplicationGraphNode`

---

## 1. Replication Graph 概述

传统复制系统在服务器每帧遍历所有 Actor 检查相关性，这在大量 Actor 场景下成为性能瓶颈。Replication Graph 通过空间分区和预计算优化复制流程。

```
传统方式 (O(N×M)):
    对每个 Connection (M):
        对每个 Actor (N):
            IsNetRelevantFor() → 检查相关性

Replication Graph (O(N+M)):
    空间分区:
        Grid Cell [0,0]: {Actor1, Actor3}
        Grid Cell [1,0]: {Actor2, Actor5}

    对每个 Connection:
        查找 Client 附近的 Grid Cell
        只检查 Cell 内的 Actor
```

---

## 2. UReplicationGraph

```cpp
UCLASS()
class UReplicationGraph : public UReplicationDriver
{
public:
    // 初始化
    virtual void InitForNetDriver(UNetDriver* InNetDriver);

    // 每帧 Tick
    virtual void ServerReplicateActors(float DeltaSeconds);

    // 添加/移除被管理的 Actor
    virtual void AddNetworkActor(AActor* Actor);
    virtual void RemoveNetworkActor(AActor* Actor);

    // 获取指定连接需要复制的 Actor 列表
    virtual void GatherActorListsForConnection(
        UNetReplicationGraphConnection* ConnectionManager,
        FGatheredReplicationActorLists& OutGatheredList);

protected:
    // 全局节点列表
    UPROPERTY()
    TArray<TObjectPtr<UReplicationGraphNode>> GlobalNodes;

    // 每个连接的节点
    TMap<UNetConnection*, UNetReplicationGraphConnection*> ConnectionManagers;
};
```

---

## 3. UReplicationGraphNode — 图节点

```cpp
UCLASS(Abstract)
class UReplicationGraphNode : public UObject
{
public:
    // 收集此节点管理的 Actor 列表
    virtual void GatherActorListsForConnection(
        const FConnectionGatherActorListParameters& Params);

    // 通知 Actor 加入/离开
    virtual void NotifyAddNetworkActor(
        const FNewReplicatedActorInfo& ActorInfo);
    virtual void NotifyRemoveNetworkActor(
        const FNewReplicatedActorInfo& ActorInfo);

    // 子节点
    UPROPERTY()
    TArray<TObjectPtr<UReplicationGraphNode>> AllChildNodes;
};
```

---

## 4. 常见节点类型

```
UReplicationGraphNode
    │
    ├── UReplicationGraphNode_GridSpatialization2D
    │       ← 2D 网格空间分区（最重要的节点）
    │       将 Actor 分配到空间网格
    │       Client 只接收附近网格的 Actor
    │
    ├── UReplicationGraphNode_ActorList
    │       ← 简单的 Actor 列表
    │       适合少量总是相关的 Actor
    │
    ├── UReplicationGraphNode_AlwaysRelevant
    │       ← 总是相关的 Actor (GameState, etc.)
    │
    ├── UReplicationGraphNode_AlwaysRelevant_ForConnection
    │       ← 对特定连接总是相关 (PlayerController, Pawn)
    │
    └── UReplicationGraphNode_DormancyNode
            ← 管理休眠 Actor
```

---

## 5. GridSpatialization2D — 空间分区

```
世界空间网格:
┌──────┬──────┬──────┬──────┐
│(0,0) │(1,0) │(2,0) │(3,0) │
│ A1   │ A4   │      │ A7   │
│ A2   │      │      │      │
├──────┼──────┼──────┼──────┤
│(0,1) │(1,1) │(2,1) │(3,1) │
│      │ ★C1  │ A5   │      │  ★ = Client 1 位置
│ A3   │      │ A6   │ A8   │
├──────┼──────┼──────┼──────┤
│(0,2) │(1,2) │(2,2) │(3,2) │
│      │      │      │      │
└──────┴──────┴──────┴──────┘

Client 1 在 (1,1):
    可见范围: 周围 3×3 Grid Cells
    需要复制: {A1, A2, A3, A4, A5, A6}
    跳过: {A7, A8} (太远)
```

```cpp
UCLASS()
class UReplicationGraphNode_GridSpatialization2D
    : public UReplicationGraphNode
{
public:
    // 网格参数
    float CellSize;                    // 每个格子大小 (UU)
    FVector2D SpatialBias;             // 空间偏移
    float ConnectionMaxViewDistance;    // 最大可见距离

    // Actor → Grid Cell 映射
    TMap<FActorRepListRefView, FIntPoint> ActorToCell;

    // Grid Cell → Actor List 映射
    TMap<FIntPoint, FActorRepListRefView> Grid;

    virtual void GatherActorListsForConnection(...) override
    {
        // 1. 获取 Client 的 Grid 坐标
        // 2. 收集周围 Cell 中的 Actor
        // 3. 返回 Actor 列表
    }
};
```

---

## 6. 大规模 Actor 管理

```
传统复制 vs Replication Graph 性能对比:

Actor 数量    | 传统方式           | Replication Graph
1000          | ~2ms / Connection | ~0.2ms / Connection
5000          | ~10ms / Connection| ~0.3ms / Connection
10000         | ~20ms / Connection| ~0.5ms / Connection

100 个 Connection:
    传统: 20ms × 100 = 2000ms (不可用)
    RepGraph: 0.5ms × 100 = 50ms (可用)
```

---

## 7. 自定义 Replication Graph

```cpp
UCLASS()
class UMyReplicationGraph : public UReplicationGraph
{
    virtual void InitForNetDriver(UNetDriver* InNetDriver) override
    {
        Super::InitForNetDriver(InNetDriver);

        // 创建空间分区节点
        auto* GridNode = CreateNewNode<
            UReplicationGraphNode_GridSpatialization2D>();
        GridNode->CellSize = 10000.f;  // 100m 网格
        AddGlobalGraphNode(GridNode);

        // 创建总是相关节点
        auto* AlwaysNode = CreateNewNode<
            UReplicationGraphNode_AlwaysRelevant>();
        AddGlobalGraphNode(AlwaysNode);
    }

    virtual void RouteAddNetworkActorToNodes(
        const FNewReplicatedActorInfo& ActorInfo,
        FGlobalActorReplicationInfo& GlobalInfo) override
    {
        if (ActorInfo.Actor->IsA<AGameStateBase>())
        {
            // GameState 总是相关
            AlwaysRelevantNode->NotifyAddNetworkActor(ActorInfo);
        }
        else
        {
            // 其他 Actor 使用空间分区
            GridNode->NotifyAddNetworkActor(ActorInfo);
        }
    }
};
```

---

## 8. Iris — 新一代复制系统

UE5 引入了 Iris 作为下一代网络复制系统的基础：

```
Iris 改进:
    ├── 基于 Property 的增量序列化 (取代整 Actor 比较)
    ├── 更高效的带宽利用
    ├── 与 Replication Graph 集成
    └── 支持更大规模的 Actor 管理
```

---

## 9. 小结

Replication Graph 通过空间分区和节点化的 Actor 管理，将传统复制系统的 O(N x M) 复杂度降低到接近 O(N+M)，使大规模多人游戏成为可能。`UReplicationGraphNode_GridSpatialization2D` 是最核心的节点类型，将世界划分为网格，每个客户端只接收附近网格中的 Actor 更新。Iris 系统进一步提升了复制效率和可扩展性。
