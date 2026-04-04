# 第8.8章 Nanite 虚拟几何体系统源码解析

> **源码基线**: Unreal Engine 5.3 - 5.4
> **核心源码路径**: `Engine/Source/Runtime/Renderer/Private/Nanite/`
> **构建工具路径**: `Engine/Source/Developer/NaniteBuilder/Private/`

---

## 8.8.1 Nanite 系统架构总览

### 设计目标

Nanite 是 UE5 引入的**虚拟几何体系统（Virtualized Geometry System）**，其核心设计目标如下：

1. **Film-quality Assets, Real-time Rendering** — 允许直接导入数百万至数十亿三角形的影视级资产，无需手动 LOD 制作。
2. **GPU-Driven Pipeline** — 全流程由 GPU 驱动，消除 CPU 瓶颈，实现百万级实例的渲染。
3. **Pixel-scale Detail** — 通过持续化的层级细节选择，保证屏幕上每个三角形接近像素大小。
4. **Streaming on Demand** — 基于页式虚拟内存模型，按需流送几何数据，突破显存限制。

### 高层管线总览

```
+=====================================================================+
|                     Nanite 渲染管线总览                                |
+=====================================================================+
|                                                                     |
|  [Mesh Import]                                                      |
|       |                                                             |
|       v                                                             |
|  [NaniteBuilder]  -- Cluster化 + DAG构建 + 编码压缩                   |
|       |                                                             |
|       v                                                             |
|  [Cooked Data]  -- FNaniteResources (序列化到 .uasset)               |
|       |                                                             |
|       v                                                             |
|  +--------------------- GPU Rendering Pipeline -------------------+ |
|  |                                                                | |
|  |  1. Instance Culling (Frustum + Occlusion)                     | |
|  |       |                                                        | |
|  |       v                                                        | |
|  |  2. Persistent-Thread Cluster Traversal & Culling              | |
|  |       |  (BVH/DAG traversal, LOD selection,                    | |
|  |       |   Frustum + HZB Occlusion culling)                     | |
|  |       v                                                        | |
|  |  3. Adaptive Rasterization                                     | |
|  |       |-- Small clusters  --> Software Rasterizer              | |
|  |       |-- Large clusters  --> Hardware Rasterizer              | |
|  |       v                                                        | |
|  |  4. Visibility Buffer Output                                   | |
|  |       |  (64-bit: DepthBits + ClusterID + TriangleID)          | |
|  |       v                                                        | |
|  |  5. Material Depth Pass (Classify pixels by material)          | |
|  |       |                                                        | |
|  |       v                                                        | |
|  |  6. Deferred Material Evaluation                               | |
|  |       |  (Full-screen GBuffer emission per material bin)       | |
|  |       v                                                        | |
|  |  7. Standard Deferred Shading / Lumen / etc.                   | |
|  |                                                                | |
|  +----------------------------------------------------------------+ |
|                                                                     |
|  [Streaming Subsystem]  <--- Feedback from GPU (requested pages)    |
|       |                                                             |
|       v                                                             |
|  [Virtual Shadow Maps]  <--- Nanite rasterizes shadow depth         |
|                                                                     |
+=====================================================================+
```

### 关键技术创新

| 创新点 | 说明 |
|--------|------|
| Cluster-based LOD DAG | 以 Cluster（128 个三角形组）为粒度构建 DAG，实现无缝 LOD 过渡 |
| GPU-Driven Persistent Threads | 使用持久化线程模型遍历 BVH/DAG，最大化 GPU 占用率 |
| Software Rasterizer | 对像素级小三角形使用 Compute Shader 软件光栅化，避免硬件光栅化的固定开销 |
| Visibility Buffer | 仅输出可见性信息（ClusterID + TriangleID），延迟计算材质属性 |
| Page-based Streaming | 几何数据按页管理，与虚拟纹理类似的按需流送模式 |

### 核心源码文件概览

```
Engine/Source/Runtime/Renderer/Private/Nanite/
    Nanite.h / Nanite.cpp                   -- 入口与全局定义
    NaniteRender.h / NaniteRender.cpp       -- 渲染主流程编排
    NaniteCullRaster.h / NaniteCullRaster.cpp -- 剔除与光栅化调度
    NaniteMaterials.h / NaniteMaterials.cpp -- 材质分类与延迟求值
    NaniteStreamingManager.h / .cpp         -- 流送管理器
    NaniteShared.h                          -- GPU/CPU 共享的数据结构定义
    NaniteVisualize.h / NaniteVisualize.cpp -- 调试可视化

Engine/Source/Developer/NaniteBuilder/Private/
    NaniteBuilder.h / NaniteBuilder.cpp     -- 离线构建入口
    Cluster.h / Cluster.cpp                 -- Cluster 化算法
    ClusterDAG.h / ClusterDAG.cpp           -- DAG 层级构建
    NaniteEncode.h / NaniteEncode.cpp       -- 压缩编码

Engine/Shaders/Private/Nanite/
    NaniteDataDecode.ush                    -- GPU 端数据解码
    NaniteCulling.usf                       -- 剔除 Compute Shader
    NaniteRasterizer.usf                    -- 软件光栅化 Shader
    NaniteDepthExport.usf                   -- 深度导出
    NaniteMaterialShading.usf               -- 材质求值
    NaniteWritePixel.ush                    -- 像素写入原子操作
```

---

## 8.8.2 Mesh 数据预处理

Nanite 的离线预处理管线位于 `NaniteBuilder` 模块中，在 Mesh 导入或 Cook 阶段执行。这一阶段将原始三角形网格转化为 Nanite 可高效渲染的层级化 Cluster 数据结构。

### 8.8.2.1 Cluster 化处理

#### 概念

Cluster 是 Nanite 的基本渲染单元。每个 Cluster 包含**最多 128 个三角形**和**最多 128 个顶点**。这些限制由 GPU 缓存行和 wave 大小决定，保证一个 Cluster 可以在单次 Compute Shader dispatch 中高效处理。

```
源码路径: Engine/Source/Developer/NaniteBuilder/Private/Cluster.cpp
关键函数: BuildClusters()
```

#### Cluster 化算法流程

```
原始 Mesh (数百万三角形)
        |
        v
+-------------------+
| Graph Partitioning|   使用 METIS 图分区算法
| (METIS Library)   |   将三角形邻接图划分为若干 Cluster
+-------------------+
        |
        v
+-------------------+
| Cluster 约束检查  |   确保每个 Cluster:
|                   |   - 三角形数 <= 128
|                   |   - 顶点数 <= 128
|                   |   - 空间局部性良好
+-------------------+
        |
        v
+-------------------+
| Strip-ification   |   对 Cluster 内三角形进行三角形带优化
|                   |   减少顶点索引存储量
+-------------------+
        |
        v
+-------------------+
| 量化 & 编码       |   位置量化、法线八面体编码
|                   |   UV 量化、顶点属性打包
+-------------------+
```

#### 关键数据结构

```cpp
// Engine/Source/Developer/NaniteBuilder/Private/Cluster.h

struct FCluster
{
    uint32 NumTris;                    // Cluster 中三角形数量 (最大 128)
    uint32 NumVerts;                   // Cluster 中顶点数量 (最大 128)
    TArray<uint32> Indexes;            // 三角形索引列表
    TArray<FVector3f> Positions;       // 顶点位置
    TArray<FVector3f> Normals;         // 法线
    TArray<FVector2f> UVs;             // 纹理坐标
    TArray<FLinearColor> Colors;       // 顶点颜色

    FBounds AABB;                      // 包围盒
    FBounds LODBounds;                 // LOD 选择用包围球
    float LODError;                    // 当前层级的几何误差
    float EdgeLength;                  // 最长边长（用于光栅化选择）

    int32 GroupIndex;                  // 所属 Group 索引
    int32 GroupPartIndex;              // Group 内分区索引
    int32 MipLevel;                    // DAG 层级
};
```

#### METIS 图分区

Cluster 化的核心在于使用 METIS 库对三角形邻接图进行分区：

```cpp
// Cluster.cpp 简化逻辑
void BuildClusters(const FMeshData& MeshData, TArray<FCluster>& OutClusters)
{
    // 1. 构建三角形邻接图
    FAdjacencyGraph AdjGraph;
    BuildAdjacencyGraph(MeshData, AdjGraph);

    // 2. 使用 METIS 进行图分区
    // 目标：每个分区 ~128 个三角形，最小化边切割（保持空间局部性）
    int32 NumPartitions = (MeshData.NumTriangles + ClusterSize - 1) / ClusterSize;
    TArray<int32> PartitionIDs;
    METIS_PartGraphRecursive(AdjGraph, NumPartitions, PartitionIDs);

    // 3. 按分区收集三角形，构建 Cluster
    for (int32 p = 0; p < NumPartitions; p++)
    {
        FCluster& Cluster = OutClusters.AddDefaulted_GetRef();
        GatherTrianglesForPartition(MeshData, PartitionIDs, p, Cluster);
        Cluster.ComputeBounds();
    }
}
```

### 8.8.2.2 DAG（有向无环图）层级构建

#### 概念

与传统的 Discrete LOD（LOD0, LOD1, ...）不同，Nanite 使用 **Cluster DAG** 实现连续的、按 Cluster 粒度的 LOD 选择。DAG 的构建过程是一个自底向上的简化过程：

```
Layer 0 (Full detail):  [C0] [C1] [C2] [C3] [C4] [C5] [C6] [C7] ...
                           \   /     \   /     \   /     \   /
Layer 1 (Simplified):      [C8]     [C9]      [C10]    [C11]
                              \      /            \      /
Layer 2 (More simplified):    [C12]               [C13]
                                  \               /
Layer 3 (Root, coarsest):         [C14]
```

```
源码路径: Engine/Source/Developer/NaniteBuilder/Private/ClusterDAG.cpp
关键函数: BuildDAG()
```

#### DAG 构建算法

```
+--------------------------------------------------+
| 1. 底层 Cluster 分组 (Grouping)                    |
|    - 将空间邻近的 Cluster 分为一组                    |
|    - 每组 ~2-4 个 Cluster                          |
|    - 使用空间图分区确保局部性                         |
+--------------------------------------------------+
                    |
                    v
+--------------------------------------------------+
| 2. 组内合并 (Merging)                              |
|    - 将一组 Cluster 的三角形合并为单一网格             |
|    - 保留边界锁定约束（防止 LOD 切换时裂缝）           |
+--------------------------------------------------+
                    |
                    v
+--------------------------------------------------+
| 3. 网格简化 (Simplification)                       |
|    - 使用 QEM (Quadric Error Metric) 边折叠         |
|    - 将合并后的网格简化至约一半三角形数                 |
|    - 边界边被锁定，不参与简化                         |
+--------------------------------------------------+
                    |
                    v
+--------------------------------------------------+
| 4. 重新 Cluster 化 (Re-clustering)                 |
|    - 对简化后的网格重新进行 Cluster 划分              |
|    - 建立父子关系：新 Cluster 指向原始 Cluster 组     |
+--------------------------------------------------+
                    |
                    v
+--------------------------------------------------+
| 5. 误差计算 (Error Metric)                         |
|    - 计算每层 Cluster 的最大几何误差                  |
|    - 误差用于运行时 LOD 选择决策                      |
+--------------------------------------------------+
                    |
                    v
         递归至顶层（直到只剩单个 Cluster 组）
```

#### 边界锁定与无缝 LOD

DAG 的关键设计在于**边界锁定（Boundary Locking）**机制。当两个 Cluster Group 进行简化时：

```
  Group A 的边界               Group B 的边界
  +---------+                 +---------+
  | Cluster |=====共享边界=====| Cluster |
  | 0, 1    |  (边界锁定)      | 2, 3    |
  +---------+                 +---------+

  简化时：
  - Group 内部的边可以自由折叠
  - 两个 Group 之间的共享边界顶点被锁定
  - 这保证了：在运行时，一侧选择 Parent，另一侧选择 Children 时，
    边界处的三角形完全匹配，不会产生裂缝
```

```cpp
// ClusterDAG.cpp 中简化后误差传播的核心逻辑
void PropagateErrors(TArray<FCluster>& Clusters, const TArray<FGroup>& Groups)
{
    for (FGroup& Group : Groups)
    {
        float MaxChildError = 0.0f;
        for (int32 ChildIdx : Group.Children)
        {
            MaxChildError = FMath::Max(MaxChildError, Clusters[ChildIdx].LODError);
        }
        // 父 Cluster 的误差 = 自身简化误差 + 子 Cluster 的最大误差
        for (int32 ParentIdx : Group.Parents)
        {
            Clusters[ParentIdx].LODError += MaxChildError;
        }
    }
}
```

### 8.8.2.3 数据序列化与存储格式

经过 Cluster 化和 DAG 构建后，数据以高度压缩的格式序列化存储。

#### FPackedCluster 结构

```cpp
// Engine/Source/Runtime/Renderer/Private/Nanite/NaniteShared.h
// 这是 GPU 端直接读取的压缩 Cluster 数据结构

struct FPackedCluster
{
    // == 第 0 组 (Bounding & LOD) ==
    uint32 BOX_X_Y;              // 包围盒 X/Y 范围 (量化)
    uint32 BOX_Z_WidthHeight;    // 包围盒 Z + 宽高
    uint32 LODBounds_XY;         // LOD 包围球 中心 XY
    uint32 LODBounds_Z_Radius;   // LOD 包围球 中心Z + 半径

    // == 第 1 组 (偏移 & 计数) ==
    uint32 NumVerts_NumTris;     // 顶点数 | 三角形数 (packed)
    uint32 IndexOffset;          // 三角形索引数据偏移
    uint32 PositionOffset;       // 位置数据偏移
    uint32 AttributeOffset;      // 属性数据偏移

    // == 第 2 组 (LOD 与材质) ==
    uint32 LODError_MaxEdge;     // LOD 几何误差 + 最长边长
    uint32 Flags_GroupIndex;     // 标志位 + 所属 Group 索引
    uint32 MaterialTableRange;   // 材质表范围
    uint32 DecalTableRange;      // Decal 表范围

    // == 第 3 组 (量化参数) ==
    uint32 PosStart_X;           // 位置量化起始 X
    uint32 PosStart_Y;           // 位置量化起始 Y
    uint32 PosStart_Z;           // 位置量化起始 Z
    uint32 PosBits_NormalBits;   // 位置量化位数 + 法线量化位数
};
// 整体大小：64 字节，对齐 GPU 缓存行
```

#### 页式存储

Cluster 数据被组织为**页（Page）**，每页约 128KB，是流送的基本单位：

```
+--[ Nanite Resource ]--------------------------------------+
|                                                           |
|  Page 0:  [Cluster 0..N] [Index Data] [Vertex Data]       |
|  Page 1:  [Cluster N+1..M] [Index Data] [Vertex Data]     |
|  Page 2:  ...                                             |
|  ...                                                      |
|  Root Page: 包含 DAG 最顶层的 Cluster（始终常驻内存）        |
|                                                           |
+-----------------------------------------------------------+
```

```cpp
// NaniteResources.h
struct FPageStreamingState
{
    uint32 BulkOffset;          // 在 Bulk Data 中的偏移
    uint32 BulkSize;            // 压缩后大小
    uint32 PageUncompressedSize;// 未压缩大小
    uint32 DependenciesStart;   // 依赖页列表起始索引
    uint32 DependenciesNum;     // 依赖页数量
    uint32 MaxHierarchyDepth;   // DAG 最大深度
    uint32 Flags;               // 标志位（是否为 Root Page 等）
};
```

---

## 8.8.3 GPU 驱动的剔除

Nanite 的剔除管线完全在 GPU 端执行，核心代码位于 `NaniteCullRaster.cpp` 和 `NaniteCulling.usf`。

```
源码路径:
  CPU 端调度: Engine/Source/Runtime/Renderer/Private/Nanite/NaniteCullRaster.cpp
  GPU Shader:  Engine/Shaders/Private/Nanite/NaniteCulling.usf
关键类: Nanite::FCullingContext, Nanite::FRasterContext
关键函数: Nanite::CullRasterize(), Nanite::AddPass_InstanceCull(), Nanite::AddPass_NodeAndClusterCull()
```

### 8.8.3.1 实例剔除（Instance Culling）

实例剔除是第一个阶段，对场景中所有 Nanite 实例进行快速过滤。

```
+---------------------------------------------------------------+
|                    Instance Culling                            |
+---------------------------------------------------------------+
|                                                               |
|  输入: 所有 Nanite Primitive 实例 (可能数十万个)                 |
|                                                               |
|  Compute Shader: InstanceCull                                 |
|  - 每个线程处理一个实例                                         |
|  - 视锥剔除 (Frustum Culling)                                  |
|  - 距离剔除 (Distance Culling)                                 |
|  - HZB 遮挡剔除 (第二遍时使用上一帧 HZB)                        |
|                                                               |
|  输出: 可见实例列表 --> 写入 StructuredBuffer                    |
|        每个可见实例的 DAG Root Node 被推入遍历队列                |
|                                                               |
+---------------------------------------------------------------+
```

```cpp
// NaniteCullRaster.cpp
void AddPass_InstanceCull(
    FRDGBuilder& GraphBuilder,
    FCullingContext& CullingContext,
    const TArray<FPackedView>& Views,
    uint32 NumInstances)
{
    FInstanceCullCS::FParameters* PassParameters =
        GraphBuilder.AllocParameters<FInstanceCullCS::FParameters>();

    PassParameters->NumInstances = NumInstances;
    PassParameters->ViewBuffer = CullingContext.ViewsBuffer;
    PassParameters->InstanceData = Scene.NaniteInstanceData;
    PassParameters->OutVisibleInstances = CullingContext.VisibleInstancesUAV;
    PassParameters->OutNodesAndClusterBatches = CullingContext.QueueStateUAV;

    // HZB 只在第二遍 (Main Pass) 中使用
    if (CullingContext.bTwoPassOcclusion && !CullingContext.bIsFirstPass)
    {
        PassParameters->HZBTexture = CullingContext.HZBTexture;
        PassParameters->HZBSize = CullingContext.HZBSize;
    }

    auto ComputeShader = ShaderMap->GetShader<FInstanceCullCS>();
    FComputeShaderUtils::AddPass(
        GraphBuilder, RDG_EVENT_NAME("Nanite::InstanceCull"),
        ComputeShader, PassParameters,
        FIntVector(FMath::DivideAndRoundUp(NumInstances, 64u), 1, 1)
    );
}
```

### 8.8.3.2 Cluster 剔除（Persistent Threads）

这是 Nanite 剔除管线的核心。使用**持久化线程（Persistent Threads）** 模型在 GPU 上遍历整个 DAG。

#### 持久化线程模型

```
传统模型:                            持久化线程模型:
+---------+                          +------------------------------+
| Dispatch|  --> 处理 N 个节点       | Dispatch 固定数量的线程组      |
+---------+                          | (如 512 个 Workgroup)        |
     |                               |                              |
+---------+                          | 线程循环:                     |
| Dispatch|  --> 处理 M 个节点       |   while (队列非空) {          |
+---------+                          |     从队列取出节点/Cluster    |
     |                               |     处理 (剔除/遍历)          |
+---------+                          |     将子节点推入队列           |
| Dispatch|  --> ...                 |   }                          |
+---------+                          +------------------------------+

问题: 多次 Dispatch 有同步开销        优势: 单次 Dispatch, 自适应负载
```

#### DAG 遍历与 LOD 选择

```
                    +--[ Root Node ]--+
                    |  LODError = 5.0 |
                    |  屏幕误差 > 阈值  |  --> 展开子节点
                    +--------+--------+
                             |
                  +----------+----------+
                  |                     |
           +------+------+      +------+------+
           | Node A       |      | Node B       |
           | LODError=2.0 |      | LODError=1.5 |
           | 屏幕误差>阈值 |      | 屏幕误差<阈值 |
           +------+------+      +------+------+
                  |                     |
          +-------+------+        直接渲染 Node B
          |              |        的 Cluster 列表
    +-----+-----+  +----+------+
    | Cluster C0 |  | Cluster C1|
    | 屏幕误差<阈 |  | 屏幕误差<阈|
    | 值，渲染    |  | 值，渲染   |
    +------------+  +-----------+
```

LOD 选择的核心公式：

```
ScreenSpaceError = ClusterLODError * ScreenHeight / (Distance * 2.0 * tan(FOV/2))

if (ScreenSpaceError > ErrorThreshold)
    展开子节点（选择更精细的 LOD）
else
    渲染当前 Cluster（LOD 足够）
```

```hlsl
// NaniteCulling.usf 简化逻辑
void ProcessNode(uint NodeIndex)
{
    FNaniteNode Node = LoadNode(NodeIndex);

    // 视锥剔除
    if (!IntersectsFrustum(Node.BoundsCenter, Node.BoundsExtent, ViewFrustumPlanes))
        return;

    // 计算屏幕空间误差
    float Distance = length(Node.LODBoundsCenter - ViewOrigin) - Node.LODBoundsRadius;
    float ScreenError = Node.MaxParentLODError * ProjectionScale / max(Distance, 1.0);

    bool bParentLODVisible = ScreenError > LODErrorThreshold;

    if (bParentLODVisible)
    {
        // 误差仍然太大，需要更高精度 --> 遍历子节点
        for (uint i = 0; i < Node.NumChildren; i++)
        {
            if (Node.bChildIsNode[i])
                PushNode(Node.ChildStartRef + i);    // 推入节点队列
            else
                PushCluster(Node.ChildStartRef + i); // 推入 Cluster 队列
        }
    }
    // else: 父级 LOD 足够，该节点的 Cluster 将由父级渲染
}
```

#### Cluster 级精细剔除

通过 DAG 遍历选中的 Cluster 还会经过逐 Cluster 的精细剔除：

```cpp
// NaniteCulling.usf
void ProcessCluster(uint ClusterIndex)
{
    FPackedCluster Cluster = LoadCluster(ClusterIndex);

    // 1. 视锥剔除（更精确的 Cluster AABB）
    if (!IntersectsFrustum(Cluster.AABB, ViewFrustumPlanes))
        return;

    // 2. HZB 遮挡剔除
    //    将 Cluster AABB 投影到屏幕空间，查询 HZB
    float2 ScreenMin, ScreenMax;
    ProjectAABBToScreen(Cluster.AABB, ScreenMin, ScreenMax);
    float HZBDepth = SampleHZB(ScreenMin, ScreenMax);
    float ClusterNearDepth = ProjectDepth(Cluster.AABB.NearestPoint(ViewOrigin));

    if (ClusterNearDepth > HZBDepth)
        return; // 完全被遮挡

    // 3. 通过所有剔除测试 --> 加入光栅化队列
    //    同时决定使用软件还是硬件光栅化
    float ScreenSize = ComputeScreenSize(Cluster.AABB);
    if (ScreenSize < SoftwareRasterizerThreshold)
        AppendToSoftwareRasterBin(ClusterIndex);
    else
        AppendToHardwareRasterBin(ClusterIndex);
}
```

### 8.8.3.3 两遍遮挡剔除（Two-Pass Occlusion Culling）

Nanite 使用经典的**两遍遮挡剔除**策略解决时间滞后问题：

```
+================================================================+
|                Two-Pass Occlusion Culling                       |
+================================================================+
|                                                                |
|  第一遍 (Prior Frame HZB):                                      |
|  +---------------------------------------------------------+   |
|  | 使用上一帧的 HZB 进行保守遮挡剔除                           |   |
|  | - 上一帧可见的实例/Cluster：标记为"已知可见"                  |   |
|  | - 上一帧不可见的实例/Cluster：放入"待定"列表                  |   |
|  +---------------------------------------------------------+   |
|            |                                                   |
|            v                                                   |
|  光栅化"已知可见"的 Cluster --> 生成当前帧 HZB                    |
|            |                                                   |
|            v                                                   |
|  第二遍 (Current Frame HZB):                                    |
|  +---------------------------------------------------------+   |
|  | 使用刚生成的当前帧 HZB 重新测试"待定"列表                     |   |
|  | - 通过测试的：加入光栅化队列                                  |   |
|  | - 未通过的：确认被遮挡，丢弃                                  |   |
|  +---------------------------------------------------------+   |
|            |                                                   |
|            v                                                   |
|  光栅化第二遍通过的 Cluster --> 最终 Visibility Buffer           |
|                                                                |
+================================================================+
```

```cpp
// NaniteCullRaster.cpp 主流程
void CullRasterize(
    FRDGBuilder& GraphBuilder,
    FScene& Scene,
    const TArray<FPackedView>& Views,
    FCullingContext& CullingContext,
    FRasterContext& RasterContext)
{
    // === 第一遍：使用上一帧 HZB 的保守剔除 ===
    CullingContext.bIsFirstPass = true;

    AddPass_InstanceCull(GraphBuilder, CullingContext, Views);
    AddPass_NodeAndClusterCull(GraphBuilder, CullingContext, Views);
    AddPass_Rasterize(GraphBuilder, CullingContext, RasterContext);

    // 用第一遍光栅化结果构建当前帧 HZB
    AddPass_BuildHZB(GraphBuilder, CullingContext, RasterContext);

    // === 第二遍：使用当前帧 HZB 处理"待定"列表 ===
    CullingContext.bIsFirstPass = false;

    AddPass_InstanceCull(GraphBuilder, CullingContext, Views);  // 重测待定实例
    AddPass_NodeAndClusterCull(GraphBuilder, CullingContext, Views);
    AddPass_Rasterize(GraphBuilder, CullingContext, RasterContext);
}
```

---

## 8.8.4 光栅化

Nanite 的标志性设计之一是**同时使用软件和硬件两种光栅化器**，根据 Cluster 的屏幕覆盖面积自适应选择。

```
源码路径:
  调度逻辑:  Engine/Source/Runtime/Renderer/Private/Nanite/NaniteCullRaster.cpp
  软件光栅:  Engine/Shaders/Private/Nanite/NaniteRasterizer.usf
  硬件光栅:  Engine/Shaders/Private/Nanite/NaniteRasterizationHW.usf
  像素写入:  Engine/Shaders/Private/Nanite/NaniteWritePixel.ush
```

### 8.8.4.1 软件光栅化（Software Rasterizer）

#### 设计动机

当三角形尺寸接近或小于一个像素时，硬件光栅化存在严重性能问题：
- **Quad Overdraw**：GPU 以 2x2 像素的 Quad 为最小着色单位，小三角形导致 75% 以上的 Helper Lane 浪费
- **固定功能开销**：三角形设置（Triangle Setup）阶段的固定成本在小三角形场景下占比巨大
- **扫描转换效率低**：对仅覆盖 1-2 个像素的三角形，扫描转换流程过于重量级

Nanite 的软件光栅化使用 Compute Shader 实现，完全绕过硬件光栅化管线：

```
+--------------------------------------------------------------+
|              Software Rasterizer (Compute Shader)             |
+--------------------------------------------------------------+
|                                                              |
|  一个 Cluster = 一个 Workgroup (128 线程)                      |
|                                                              |
|  Phase 1: 顶点变换                                            |
|    - 每个线程变换一个顶点 (ThreadID < NumVerts)                 |
|    - 结果存入 Groupshared Memory                              |
|                                                              |
|  Phase 2: 三角形光栅化                                         |
|    - 每个线程处理一个三角形 (ThreadID < NumTris)                 |
|    - 计算三角形 AABB, 遍历覆盖的像素                            |
|    - 对每个像素: 重心坐标测试 + 深度测试                         |
|    - 使用 InterlockedMax 原子操作写入 Visibility Buffer          |
|                                                              |
+--------------------------------------------------------------+
```

#### 关键 Shader 逻辑

```hlsl
// NaniteRasterizer.usf (简化)

groupshared float4 SharedPositions[128];  // Clip-space 位置
groupshared uint SharedIndices[128 * 3];  // 三角形索引

[numthreads(128, 1, 1)]
void MicropolyRasterize(
    uint GroupIndex : SV_GroupIndex,
    uint GroupID : SV_GroupID)
{
    // 获取当前 Cluster 信息
    uint ClusterIndex = GetClusterIndex(GroupID);
    FPackedCluster Cluster = LoadPackedCluster(ClusterIndex);

    // === Phase 1: 顶点变换 ===
    if (GroupIndex < Cluster.NumVerts)
    {
        float3 LocalPos = DecodePosition(Cluster, GroupIndex);
        float4 WorldPos = mul(float4(LocalPos, 1.0), InstanceTransform);
        float4 ClipPos = mul(WorldPos, ViewProjectionMatrix);
        SharedPositions[GroupIndex] = ClipPos;
    }

    GroupMemoryBarrierWithGroupSync();

    // === Phase 2: 三角形光栅化 ===
    if (GroupIndex < Cluster.NumTris)
    {
        uint3 Indices = DecodeTriangleIndices(Cluster, GroupIndex);

        float4 V0 = SharedPositions[Indices.x];
        float4 V1 = SharedPositions[Indices.y];
        float4 V2 = SharedPositions[Indices.z];

        // 透视除法 --> NDC --> 屏幕坐标
        float2 P0 = ClipToScreen(V0);
        float2 P1 = ClipToScreen(V1);
        float2 P2 = ClipToScreen(V2);

        // 背面剔除
        float SignedArea = cross2D(P1 - P0, P2 - P0);
        if (SignedArea >= 0.0) return;  // 背面或退化三角形

        // 计算三角形屏幕空间 AABB
        int2 MinPixel = (int2)floor(min3(P0, P1, P2));
        int2 MaxPixel = (int2)ceil(max3(P0, P1, P2));
        MinPixel = clamp(MinPixel, ViewportMin, ViewportMax);
        MaxPixel = clamp(MaxPixel, ViewportMin, ViewportMax);

        // 遍历每个覆盖的像素
        for (int y = MinPixel.y; y <= MaxPixel.y; y++)
        {
            for (int x = MinPixel.x; x <= MaxPixel.x; x++)
            {
                float2 PixelCenter = float2(x, y) + 0.5;

                // 边函数测试（重心坐标）
                float3 Bary = ComputeBarycentric(PixelCenter, P0, P1, P2);
                if (all(Bary >= 0.0))
                {
                    // 插值深度
                    float Depth = Bary.x * V0.z/V0.w
                                + Bary.y * V1.z/V1.w
                                + Bary.z * V2.z/V2.w;

                    // 编码 Visibility Buffer 值
                    // 高位: 深度 (用于原子 Max 的深度测试)
                    // 低位: VisibleClusterIndex | TriangleID
                    uint Encoded = EncodeVisBuffer(Depth, ClusterIndex, GroupIndex);

                    // 原子 Max 实现深度测试 + 写入
                    // 深度在高位，所以 Max 自动选择最近的像素
                    uint PixelIndex = y * ViewportWidth + x;
                    InterlockedMax(VisibilityBuffer[PixelIndex], Encoded);
                }
            }
        }
    }
}
```

#### 原子深度测试的巧妙设计

```
Visibility Buffer 64-bit 编码:
+------------------------------------------------------------------+
| Bit 63..33 (31 bits) | Bit 32..7 (26 bits)  | Bit 6..0 (7 bits) |
|      Depth           |    VisClusterIndex   |   TriangleID       |
+------------------------------------------------------------------+

- 深度放在最高位
- 使用 InterlockedMax (对于反向 Z) 或 InterlockedMin
- 一次原子操作同时完成深度测试和数据写入
- 无需显式锁或 Compare-And-Swap 循环
```

### 8.8.4.2 硬件光栅化（Hardware Rasterizer）

对于覆盖较多像素的 Cluster，使用传统的硬件光栅化管线更高效：

```
+--------------------------------------------------------------+
|              Hardware Rasterizer (VS/PS Pipeline)             |
+--------------------------------------------------------------+
|                                                              |
|  Vertex Shader:                                              |
|    - 从压缩数据解码顶点位置                                     |
|    - 标准 MVP 变换                                             |
|    - 输出 ClusterID + TriangleID 到插值器                      |
|                                                              |
|  Pixel Shader:                                               |
|    - 将 (Depth, ClusterID, TriangleID) 写入 Visibility Buffer |
|    - 使用 64-bit UAV 写入 (与软件光栅化格式一致)                  |
|    - 注意: 不能使用标准深度测试 (因为要写 UAV)                    |
|    - 使用 Conservative Depth 优化提前 Z 测试                    |
|                                                              |
+--------------------------------------------------------------+
```

```hlsl
// NaniteRasterizationHW.usf (简化)

// Vertex Shader
void HWRasterizeVS(
    uint VertexID : SV_VertexID,
    uint InstanceID : SV_InstanceID,    // 编码了 ClusterIndex
    out float4 OutPosition : SV_Position,
    out nointerpolation uint OutClusterTriID : CLUSTER_TRI_ID)
{
    uint ClusterIndex = GetClusterIndexFromInstance(InstanceID);
    FPackedCluster Cluster = LoadPackedCluster(ClusterIndex);

    uint TriIndex = VertexID / 3;
    uint CornerIndex = VertexID % 3;

    uint3 Indices = DecodeTriangleIndices(Cluster, TriIndex);
    float3 LocalPos = DecodePosition(Cluster, Indices[CornerIndex]);
    float4 WorldPos = mul(float4(LocalPos, 1.0), InstanceTransform);
    OutPosition = mul(WorldPos, ViewProjectionMatrix);

    OutClusterTriID = (ClusterIndex << 7) | TriIndex;
}

// Pixel Shader
void HWRasterizePS(
    float4 SvPosition : SV_Position,
    nointerpolation uint ClusterTriID : CLUSTER_TRI_ID)
{
    uint2 PixelPos = (uint2)SvPosition.xy;
    float Depth = SvPosition.z;

    uint Encoded = EncodeVisBuffer(Depth, ClusterTriID);

    uint PixelIndex = PixelPos.y * ViewportWidth + PixelPos.x;
    InterlockedMax(VisibilityBuffer[PixelIndex], Encoded);
}
```

### 8.8.4.3 自适应选择策略

Cluster 在剔除阶段就被分类到两个光栅化 Bin 中：

```
Cluster 分类策略:
+--------------------------------------------------+
|  计算 Cluster AABB 的屏幕投影面积                    |
|                                                  |
|  if (ScreenArea < SoftwareThreshold)              |
|      --> Software Rasterization Bin               |
|      (通常阈值: 覆盖面积 < 32x32 像素)              |
|                                                  |
|  else                                            |
|      --> Hardware Rasterization Bin               |
|      (大面积 Cluster, 硬件管线更高效)                |
+--------------------------------------------------+
```

选择阈值受 CVar `r.Nanite.MaxPixelsPerEdge` 影响。经验上，软件光栅化在三角形平均覆盖不到约 8-16 像素时性能更优。

```cpp
// 关键 CVar
static TAutoConsoleVariable<float> CVarNaniteMaxPixelsPerEdge(
    TEXT("r.Nanite.MaxPixelsPerEdge"),
    1.0f,
    TEXT("LOD 目标: 三角形边的最大像素长度"),
    ECVF_RenderThreadSafe);
```

---

## 8.8.5 Visibility Buffer 与延迟材质

### 8.8.5.1 Visibility Buffer 数据布局

Visibility Buffer 是 Nanite 渲染的核心中间产物。光栅化阶段仅输出像素的**可见性标识**，而非传统 G-Buffer 中的完整材质属性。

```
+==================================================================+
|                   Visibility Buffer Layout                        |
+==================================================================+
|                                                                  |
|  主缓冲区: RG32_UINT (64-bit per pixel)                           |
|                                                                  |
|  +------+---------------------------+---------------------------+ |
|  | Bits | 名称                       | 说明                       | |
|  +------+---------------------------+---------------------------+ |
|  | 63-33| Depth (31 bits)            | 量化深度值                  | |
|  | 32-7 | VisibleClusterIndex(26bits)| 可见 Cluster 在 Buffer 索引 | |
|  | 6-0  | TriangleID (7 bits)        | Cluster 内三角形索引(0-127) | |
|  +------+---------------------------+---------------------------+ |
|                                                                  |
|  辅助缓冲区:                                                      |
|  - Depth Buffer (R32_FLOAT): 从 Vis Buffer 导出的标准深度          |
|  - DbgBuffer (可选): 调试信息                                     |
|                                                                  |
+==================================================================+
```

从 Visibility Buffer 可以完整重建像素信息：

```
VisibleClusterIndex --> 查表获取:
    - Cluster 数据偏移 --> 重建三角形顶点
    - Instance 索引 --> 获取变换矩阵
    - Material 索引 --> 确定材质

TriangleID --> 获取:
    - 三角形三个顶点的索引
    - 通过 SV_Position 计算重心坐标
    - 插值得到所有顶点属性 (UV, Normal, Tangent, Color...)
```

### 8.8.5.2 材质深度 Pass（Material Depth Pass）

在延迟材质求值之前，需要将像素按材质分类。Nanite 使用一个特殊的材质深度 Pass：

```
源码路径: Engine/Source/Runtime/Renderer/Private/Nanite/NaniteMaterials.cpp
关键函数: Nanite::DrawMaterialDepthPass()
```

```
+--------------------------------------------------------------+
|                Material Depth Pass                            |
+--------------------------------------------------------------+
|                                                              |
|  对于每种材质 (MaterialSlot):                                  |
|    全屏绘制，Pixel Shader 中:                                  |
|    1. 读取 Visibility Buffer                                  |
|    2. 获取该像素的 MaterialIndex                               |
|    3. 如果 MaterialIndex != 当前材质 --> discard                |
|    4. 如果匹配 --> 输出 SV_Depth                              |
|                                                              |
|  结果: Stencil Buffer 标记了每种材质覆盖的像素区域               |
|                                                              |
+--------------------------------------------------------------+
```

实际上 UE5 使用了更高效的方案——**Material Classification**：

```
+--------------------------------------------------------------+
|           Optimized Material Classification                   |
+--------------------------------------------------------------+
|                                                              |
|  Compute Shader: ClassifyMaterials                           |
|    - 遍历 Visibility Buffer 的每个像素                         |
|    - 根据 ClusterIndex 查找材质 ID                            |
|    - 将像素坐标写入对应材质的列表 (Material Bin)                |
|                                                              |
|  输出: 每种材质一个 Indirect Dispatch 参数                     |
|       + 对应的像素坐标列表                                     |
|                                                              |
|  这样在材质求值阶段，每种材质只需处理确实属于它的像素             |
|                                                              |
+--------------------------------------------------------------+
```

```cpp
// NaniteMaterials.cpp 简化逻辑
void ClassifyMaterials(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FRDGTextureRef VisBuffer,
    FNaniteMaterialCommands& OutMaterialCommands)
{
    // 1. Classify: 遍历 VisBuffer, 构建材质 Bin
    {
        auto* PassParams = GraphBuilder.AllocParameters<FClassifyMaterialsCS::FParameters>();
        PassParams->VisBuffer64 = VisBuffer;
        PassParams->OutMaterialRange = OutMaterialCommands.MaterialRangeUAV;
        PassParams->OutMaterialPixels = OutMaterialCommands.MaterialPixelUAV;
        PassParams->OutMaterialIndirectArgs = OutMaterialCommands.IndirectArgsUAV;

        auto CS = ShaderMap->GetShader<FClassifyMaterialsCS>();
        FComputeShaderUtils::AddPass(GraphBuilder,
            RDG_EVENT_NAME("Nanite::ClassifyMaterials"),
            CS, PassParams,
            FIntVector(
                FMath::DivideAndRoundUp(View.ViewRect.Width(), 8),
                FMath::DivideAndRoundUp(View.ViewRect.Height(), 8),
                1));
    }
}
```

### 8.8.5.3 延迟材质求值（Deferred Material Evaluation）

这是 Nanite 管线的最终阶段，将 Visibility Buffer 中的标识转化为完整的 G-Buffer 数据。

```
+==================================================================+
|           Deferred Material Evaluation Pipeline                   |
+==================================================================+
|                                                                  |
|  for each Material Bin:                                          |
|  +------------------------------------------------------------+ |
|  |  Fullscreen Pass (或 Indirect Dispatch)                      | |
|  |                                                            | |
|  |  1. 从 Material Bin 读取像素坐标列表                         | |
|  |  2. 对每个像素:                                              | |
|  |     a. 从 VisBuffer 读取 (ClusterIndex, TriangleID)         | |
|  |     b. 加载 Cluster 数据, 解码三角形三个顶点                  | |
|  |     c. 利用 SV_Position 反算重心坐标                         | |
|  |     d. 插值 UV, Normal, Tangent, Color 等                   | |
|  |     e. 执行材质 Shader (Texture Sampling, 计算等)             | |
|  |     f. 输出到 GBuffer:                                      | |
|  |        - BaseColor                                          | |
|  |        - Metallic / Roughness / Specular                    | |
|  |        - World Normal                                       | |
|  |        - Emissive                                           | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  输出: 标准 GBuffer --> 后续正常走 Deferred Shading 流程           |
|                                                                  |
+==================================================================+
```

#### 重心坐标反算

这是 Visibility Buffer 方案的关键技术——从屏幕坐标反算重心坐标：

```hlsl
// NaniteMaterialShading.usf (简化)

FNaniteAttributeData GetNaniteAttributes(uint2 PixelPos, uint VisBufferValue)
{
    // 解码 Visibility Buffer
    uint VisClusterIndex = (VisBufferValue >> 7) & 0x3FFFFFF;
    uint TriIndex = VisBufferValue & 0x7F;

    // 加载 Cluster 和实例数据
    FVisibleCluster VisCluster = LoadVisibleCluster(VisClusterIndex);
    FInstanceData Instance = LoadInstanceData(VisCluster.InstanceIndex);
    FPackedCluster Cluster = LoadPackedCluster(VisCluster.ClusterIndex);

    // 解码三角形三个顶点
    uint3 Indices = DecodeTriangleIndices(Cluster, TriIndex);
    float3 P0_Local = DecodePosition(Cluster, Indices.x);
    float3 P1_Local = DecodePosition(Cluster, Indices.y);
    float3 P2_Local = DecodePosition(Cluster, Indices.z);

    // 变换到 Clip Space
    float4 P0_Clip = mul(mul(float4(P0_Local, 1), Instance.LocalToWorld), ViewProjection);
    float4 P1_Clip = mul(mul(float4(P1_Local, 1), Instance.LocalToWorld), ViewProjection);
    float4 P2_Clip = mul(mul(float4(P2_Local, 1), Instance.LocalToWorld), ViewProjection);

    // 从 Clip Space 位置和屏幕像素坐标反算重心坐标
    float2 PixelClip = (float2(PixelPos) + 0.5) * View.ViewSizeAndInvSize.zw * 2.0 - 1.0;
    PixelClip.y = -PixelClip.y;

    // 透视校正的重心坐标
    float3 Bary = CalcPerspectiveBarycentric(PixelClip, P0_Clip, P1_Clip, P2_Clip);

    // 插值顶点属性
    FNaniteAttributeData Result;
    Result.UV = Bary.x * UV0 + Bary.y * UV1 + Bary.z * UV2;
    Result.Normal = normalize(Bary.x * N0 + Bary.y * N1 + Bary.z * N2);
    Result.Tangent = normalize(Bary.x * T0 + Bary.y * T1 + Bary.z * T2);
    // ... 其他属性

    return Result;
}
```

---

## 8.8.6 虚拟几何体流送（Streaming）

Nanite 的流送系统采用与 Virtual Texture 类似的**基于页的虚拟内存**模型，确保 GPU 只需要加载当前可见的几何数据页。

```
源码路径:
  Engine/Source/Runtime/Renderer/Private/Nanite/NaniteStreamingManager.h
  Engine/Source/Runtime/Renderer/Private/Nanite/NaniteStreamingManager.cpp
  Engine/Source/Runtime/Engine/Private/Streaming/NaniteCoarseMeshStreaming.cpp
关键类: Nanite::FStreamingManager, Nanite::FStreamingRequest
```

### 8.8.6.1 页式虚拟内存模型

```
+==================================================================+
|              Nanite Streaming Architecture                        |
+==================================================================+
|                                                                  |
|  磁盘/包体:                                                      |
|  +--------------------------+                                    |
|  | Bulk Data                |                                    |
|  | [Page0][Page1]...[PageN] |   每页 ~128KB, LZ4 压缩            |
|  +--------------------------+                                    |
|           |                                                      |
|           | I/O 请求 (异步)                                       |
|           v                                                      |
|  CPU 内存 (Staging):                                              |
|  +--------------------------+                                    |
|  | 解压缩 + 重映射           |                                    |
|  +--------------------------+                                    |
|           |                                                      |
|           | Upload (GPU Copy)                                    |
|           v                                                      |
|  GPU 内存 (虚拟页表):                                              |
|  +------+------+------+------+------+------+                     |
|  | Slot | Slot | Slot | Slot | Slot | Slot |  固定大小的页槽池     |
|  |  0   |  1   |  2   |  3   |  4   |  5   |  (如 2048 个槽位)    |
|  +------+------+------+------+------+------+                     |
|  | Pg5  | Pg12 | Empty| Pg3  | Pg87 | Pg1  |  动态映射             |
|  +------+------+------+------+------+------+                     |
|                                                                  |
|  页表 (Page Table):                                               |
|  [Resource][PageIndex] --> GPU Slot Index (或 0xFFFF = 未加载)     |
|                                                                  |
+==================================================================+
```

#### 流送管理器核心结构

```cpp
// NaniteStreamingManager.h
class FStreamingManager
{
public:
    void BeginAsyncUpdate(FRDGBuilder& GraphBuilder);
    void EndAsyncUpdate(FRDGBuilder& GraphBuilder);

    // GPU 反馈回读处理
    void ProcessFeedback(const FStreamingFeedback& Feedback);

private:
    // 页槽池管理
    FPagePool PagePool;                       // GPU 端页内存池
    TArray<FPageSlot> PageSlots;              // 页槽分配状态

    // 页表
    TMap<FPageKey, uint32> PageTable;          // (Resource, PageIndex) --> Slot

    // I/O 请求队列
    TArray<FPendingRequest> PendingRequests;   // 待处理的加载请求
    TArray<FPendingRequest> PendingEvictions;  // 待处理的驱逐请求

    // 优先级管理
    FRequestPriorityQueue RequestQueue;        // 按优先级排序的请求队列

    // 预算
    uint32 MaxResidentPages;                   // 最大常驻页数
    uint32 MaxPendingPages;                    // 每帧最大加载页数

    // 统计
    FStreamingStats Stats;
};
```

### 8.8.6.2 请求与驱逐策略

#### GPU 反馈机制

```
+--------------------------------------------------------------+
|                GPU Feedback Loop                              |
+--------------------------------------------------------------+
|                                                              |
|  GPU 端 (在 Cluster Culling 阶段):                            |
|  +--------------------------------------------------------+  |
|  | 遍历 DAG 时, 如果某个 Cluster 的页未加载:                 |  |
|  |   - 渲染父级 Cluster (已加载的 fallback)                 |  |
|  |   - 将该页的 (ResourceID, PageIndex) 写入反馈 Buffer     |  |
|  +--------------------------------------------------------+  |
|                    |                                         |
|                    v (回读到 CPU, 延迟 1-2 帧)                |
|                                                              |
|  CPU 端 (StreamingManager::ProcessFeedback):                  |
|  +--------------------------------------------------------+  |
|  | 1. 收集所有 GPU 请求的页                                  |  |
|  | 2. 按优先级排序:                                          |  |
|  |    - 屏幕贡献度 (Screen-space contribution)              |  |
|  |    - 距离 (Distance to camera)                           |  |
|  |    - 帧数 (已等待多久)                                    |  |
|  | 3. 选择 Top-N 页发起 I/O 请求                             |  |
|  | 4. 如果页槽已满, 驱逐最低优先级的页                        |  |
|  +--------------------------------------------------------+  |
|                    |                                         |
|                    v                                         |
|  异步 I/O 完成后: Upload 到 GPU 页槽, 更新页表               |
|                                                              |
+--------------------------------------------------------------+
```

#### 优先级计算

```cpp
// NaniteStreamingManager.cpp
float ComputePagePriority(
    const FPageKey& PageKey,
    const FStreamingFeedbackEntry& Feedback)
{
    float Priority = 0.0f;

    // 屏幕空间贡献 (基于 DAG 层级和 LOD 误差)
    float ScreenContribution = Feedback.ScreenSpaceError;
    Priority += ScreenContribution * 1000.0f;

    // DAG 层级权重 (越靠近 Root 优先级越高)
    float DepthWeight = 1.0f / (1.0f + Feedback.DAGDepth);
    Priority += DepthWeight * 500.0f;

    // 等待时间权重 (防止饥饿)
    float WaitFrames = (float)(CurrentFrame - Feedback.FirstRequestFrame);
    Priority += WaitFrames * 10.0f;

    return Priority;
}
```

#### 驱逐策略

```
驱逐策略 (LRU + Priority):
+--------------------------------------------------+
| 1. 当页槽利用率 > HighWaterMark (如 95%):          |
|    - 启动驱逐流程                                  |
|                                                  |
| 2. 候选驱逐页:                                    |
|    - 最近 N 帧未被 GPU 访问的页                     |
|    - DAG 层级最深的页 (最精细的细节) 优先驱逐        |
|    - Root Page 永远不驱逐                          |
|                                                  |
| 3. 驱逐顺序:                                      |
|    按 (最后访问帧, 优先级) 升序排列                  |
|    逐个驱逐直到利用率 < LowWaterMark (如 85%)       |
+--------------------------------------------------+
```

### 8.8.6.3 流送反馈回读

GPU 到 CPU 的反馈回读使用 `Readback Buffer`，通常有 2-3 帧的延迟：

```cpp
// NaniteCullRaster.cpp 中的反馈写入
void AddPass_FeedbackWrite(
    FRDGBuilder& GraphBuilder,
    FCullingContext& CullingContext)
{
    // 在 Cluster Culling 结束后，写入反馈 Buffer
    auto* PassParams = GraphBuilder.AllocParameters<FFeedbackWriteCS::FParameters>();
    PassParams->RequestBuffer = CullingContext.StreamingRequestBuffer;
    PassParams->NumRequests = CullingContext.NumStreamingRequests;
    PassParams->OutFeedbackBuffer = CullingContext.FeedbackBufferUAV;

    // Feedback Buffer 大小有限 (如 64K 条目)，超出时丢弃低优先级请求
    auto CS = ShaderMap->GetShader<FFeedbackWriteCS>();
    FComputeShaderUtils::AddPass(GraphBuilder,
        RDG_EVENT_NAME("Nanite::FeedbackWrite"), CS, PassParams,
        FIntVector(FMath::DivideAndRoundUp(CullingContext.NumStreamingRequests, 64u), 1, 1));
}
```

```
Readback 时间线:
Frame N:    GPU 写入反馈 Buffer
Frame N+1:  Readback fence 完成
Frame N+2:  CPU 处理反馈, 发起 I/O 请求
Frame N+3:  I/O 完成, Upload 到 GPU
Frame N+4:  GPU 使用新页渲染更精细的 Cluster

总延迟: ~4 帧 (但由于 fallback 机制, 用户感知不到)
```

---

## 8.8.7 与 Virtual Shadow Maps 的协同

Virtual Shadow Maps (VSM) 是 UE5 中与 Nanite 深度集成的阴影系统。Nanite 直接光栅化阴影深度图，无需传统的 Shadow Depth Pass。

```
源码路径:
  Engine/Source/Runtime/Renderer/Private/VirtualShadowMaps/
      VirtualShadowMapArray.h / .cpp
      VirtualShadowMapClipmap.h / .cpp
      VirtualShadowMapProjection.h / .cpp
  Engine/Source/Runtime/Renderer/Private/Nanite/NaniteCullRaster.cpp
      (Nanite 光栅化 VSM 的调度逻辑)
```

### 8.8.7.1 Nanite 光栅化 Shadow Maps

```
+==================================================================+
|          Nanite + Virtual Shadow Maps 协同流程                     |
+==================================================================+
|                                                                  |
|  1. VSM 页面分配:                                                 |
|     - Virtual Shadow Map 被划分为 16K x 16K 的虚拟页面             |
|     - 只有相机可见区域对应的页面被物理分配                           |
|     - 使用上一帧数据标记需要更新的页面                              |
|                                                                  |
|  2. Nanite Shadow 光栅化:                                         |
|     +------------------------------------------------------+     |
|     | 复用 Nanite 的 CullRasterize 管线:                      |     |
|     |   - 以 Shadow Map 的视角进行实例剔除                    |     |
|     |   - DAG 遍历和 Cluster 剔除                            |     |
|     |   - 软件/硬件光栅化输出深度到 VSM 页面                  |     |
|     |                                                      |     |
|     | 关键差异:                                              |     |
|     |   - 无需 Visibility Buffer, 只输出深度                  |     |
|     |   - 无材质求值 (Shadow 不需要材质属性)                   |     |
|     |   - 一次处理多个 Shadow Map Views (批量化)              |     |
|     +------------------------------------------------------+     |
|                                                                  |
|  3. 缓存与增量更新:                                               |
|     - 静态物体的 Shadow 只渲染一次, 缓存在物理页面中               |
|     - 只有发生变化的页面 (移动物体, 光源变化) 才重新渲染            |
|     - 大幅减少每帧 Shadow 渲染工作量                              |
|                                                                  |
+==================================================================+
```

#### 调用入口

```cpp
// NaniteCullRaster.cpp
void CullRasterize(
    FRDGBuilder& GraphBuilder,
    FScene& Scene,
    const TArray<FPackedView>& Views,
    FCullingContext& CullingContext,
    FRasterContext& RasterContext,
    bool bShadowPass)    // <-- Shadow Pass 标志
{
    // Shadow Pass 使用简化的管线
    if (bShadowPass)
    {
        CullingContext.RenderFlags |= NANITE_RENDER_FLAG_IS_SHADOW_PASS;
        // 不生成 Visibility Buffer, 只输出深度
        // 不需要材质分类
    }

    // 剔除和光栅化流程相同，但输出目标不同
    AddPass_InstanceCull(GraphBuilder, CullingContext, Views);
    AddPass_NodeAndClusterCull(GraphBuilder, CullingContext, Views);
    AddPass_Rasterize(GraphBuilder, CullingContext, RasterContext);
}
```

### 8.8.7.2 缓存与增量更新

```
+--------------------------------------------------------------+
|           VSM Cache Invalidation Strategy                     |
+--------------------------------------------------------------+
|                                                              |
|  每帧检查:                                                    |
|  +--------------------------------------------------------+  |
|  | 1. 静态页面 (Static Pages):                              |  |
|  |    - 首次渲染后缓存                                      |  |
|  |    - 只有当以下情况发生时才失效:                           |  |
|  |      * 静态物体被移动/删除/修改                           |  |
|  |      * 光源移动导致该页面的投影范围变化                    |  |
|  |      * 页面被驱逐 (显存不足)                              |  |
|  |                                                        |  |
|  | 2. 动态页面 (Dynamic Pages):                              |  |
|  |    - 包含动态物体的页面每帧重新渲染                        |  |
|  |    - 使用 "Dynamic + Static 合并" 策略:                   |  |
|  |      * 复制缓存的静态深度到动态页面                        |  |
|  |      * 只渲染动态物体, 与静态深度合并                      |  |
|  +--------------------------------------------------------+  |
|                                                              |
|  典型场景中, 每帧只需更新 5-15% 的 Shadow 页面                 |
|                                                              |
+--------------------------------------------------------------+
```

```cpp
// VirtualShadowMapArray.cpp 简化逻辑
void FVirtualShadowMapArray::UpdatePhysicalPages(
    FRDGBuilder& GraphBuilder,
    FScene& Scene)
{
    // 1. 标记失效页面
    for (auto& Page : PhysicalPages)
    {
        if (Page.bIsStatic && !Page.bHasMovedObjects && !Page.bLightMoved)
        {
            Page.bNeedsUpdate = false;  // 缓存有效, 跳过
        }
        else
        {
            Page.bNeedsUpdate = true;   // 需要重新渲染
            InvalidatedPageCount++;
        }
    }

    // 2. 收集需要更新的 Shadow Views
    TArray<FPackedView> ShadowViews;
    for (auto& Page : PhysicalPages)
    {
        if (Page.bNeedsUpdate)
        {
            ShadowViews.Add(CreatePackedViewForPage(Page));
        }
    }

    // 3. 调用 Nanite 光栅化 (批量处理所有 Shadow Views)
    if (ShadowViews.Num() > 0)
    {
        Nanite::FCullingContext CullingContext;
        Nanite::FRasterContext RasterContext;
        // bShadowPass = true
        Nanite::CullRasterize(GraphBuilder, Scene, ShadowViews,
            CullingContext, RasterContext, /*bShadowPass=*/true);
    }
}
```

---

## 8.8.8 关键源码文件与核心类索引

### 源码文件索引

| 文件路径 | 说明 |
|---------|------|
| **Runtime Renderer (Nanite 子目录)** | |
| `Nanite/Nanite.h` | 全局声明、枚举、前向声明 |
| `Nanite/Nanite.cpp` | 全局初始化、CVar 注册 |
| `Nanite/NaniteShared.h` | GPU/CPU 共享数据结构 (`FPackedCluster`, `FPackedView` 等) |
| `Nanite/NaniteRender.h/cpp` | 渲染主入口 (`Nanite::FRenderer`, `Nanite::Render()`) |
| `Nanite/NaniteCullRaster.h/cpp` | 剔除与光栅化调度 (`CullRasterize`, `AddPass_*`) |
| `Nanite/NaniteMaterials.h/cpp` | 材质分类与延迟求值 (`ClassifyMaterials`, `EmitGBuffer`) |
| `Nanite/NaniteStreamingManager.h/cpp` | 流送管理器 (`FStreamingManager`) |
| `Nanite/NaniteDrawList.h/cpp` | 绘制列表管理 (`FNaniteDrawListContext`) |
| `Nanite/NaniteResources.h/cpp` | 资源数据结构 (`FNaniteResources`, `FPageStreamingState`) |
| `Nanite/NaniteVisualize.h/cpp` | 调试可视化 (Cluster 颜色、LOD 级别、过度绘制等) |
| `Nanite/NaniteEditor.h/cpp` | 编辑器集成 (统计信息 UI) |
| | |
| **Shaders** | |
| `Nanite/NaniteDataDecode.ush` | GPU 端 Cluster 数据解码 |
| `Nanite/NaniteCulling.usf` | 实例剔除 + DAG 遍历 + Cluster 剔除 |
| `Nanite/NaniteRasterizer.usf` | 软件光栅化 Compute Shader |
| `Nanite/NaniteRasterizationHW.usf` | 硬件光栅化 VS/PS |
| `Nanite/NaniteWritePixel.ush` | 原子像素写入工具函数 |
| `Nanite/NaniteDepthExport.usf` | 从 Vis Buffer 导出深度 |
| `Nanite/NaniteMaterialShading.usf` | 延迟材质求值 |
| `Nanite/NaniteAttributeDecode.ush` | 顶点属性解码与插值 |
| `Nanite/NaniteHZBCull.ush` | HZB 遮挡剔除工具函数 |
| | |
| **Builder (离线构建)** | |
| `NaniteBuilder/Private/NaniteBuilder.h/cpp` | 构建入口 |
| `NaniteBuilder/Private/Cluster.h/cpp` | Cluster 化算法 |
| `NaniteBuilder/Private/ClusterDAG.h/cpp` | DAG 层级构建 |
| `NaniteBuilder/Private/NaniteEncode.h/cpp` | 压缩编码 |
| `NaniteBuilder/Private/MeshSimplify.h/cpp` | QEM 网格简化 |
| `NaniteBuilder/Private/GraphPartitioner.h/cpp` | METIS 图分区封装 |

### 核心类索引

| 类名 | 文件 | 说明 |
|------|------|------|
| `Nanite::FRenderer` | `NaniteRender.h` | 渲染器主类，编排整个 Nanite 渲染流程 |
| `Nanite::FCullingContext` | `NaniteCullRaster.h` | 剔除上下文，持有所有剔除相关的 GPU Buffer |
| `Nanite::FRasterContext` | `NaniteCullRaster.h` | 光栅化上下文，持有 Visibility Buffer 和深度 Buffer |
| `Nanite::FPackedView` | `NaniteShared.h` | 打包的视图数据，上传到 GPU 的视图参数 |
| `Nanite::FPackedCluster` | `NaniteShared.h` | 打包的 Cluster 数据（64 字节，GPU 直读） |
| `Nanite::FStreamingManager` | `NaniteStreamingManager.h` | 流送管理器，管理页的加载/驱逐 |
| `FNaniteDrawListContext` | `NaniteDrawList.h` | 绘制列表上下文，管理 Nanite 绘制命令 |
| `FNaniteResources` | `NaniteResources.h` | Nanite 资源，包含页数据和层级信息 |
| `FNaniteMaterialCommands` | `NaniteMaterials.h` | 材质命令，管理材质 Bin 和 Indirect 参数 |
| `FNaniteVertexFactory` | `NaniteVertexFactory.h` | Nanite 专用顶点工厂 |
| `FPageStreamingState` | `NaniteResources.h` | 页流送状态信息 |
| `FCluster` | `Cluster.h` (Builder) | 构建时的 Cluster 数据结构 |
| `FClusterGroup` | `ClusterDAG.h` (Builder) | 构建时的 Cluster Group，用于 DAG 构建 |

### 关键函数索引

| 函数 | 文件 | 说明 |
|------|------|------|
| `Nanite::Render()` | `NaniteRender.cpp` | Nanite 渲染总入口 |
| `Nanite::CullRasterize()` | `NaniteCullRaster.cpp` | 剔除与光栅化主函数 |
| `Nanite::AddPass_InstanceCull()` | `NaniteCullRaster.cpp` | 添加实例剔除 Pass |
| `Nanite::AddPass_NodeAndClusterCull()` | `NaniteCullRaster.cpp` | 添加 DAG 遍历与 Cluster 剔除 Pass |
| `Nanite::AddPass_Rasterize()` | `NaniteCullRaster.cpp` | 添加光栅化 Pass |
| `Nanite::AddPass_BuildHZB()` | `NaniteCullRaster.cpp` | 构建 HZB |
| `Nanite::ClassifyMaterials()` | `NaniteMaterials.cpp` | 材质分类 |
| `Nanite::EmitGBufferPass()` | `NaniteMaterials.cpp` | 延迟材质求值，输出 GBuffer |
| `Nanite::DrawMaterialDepthPass()` | `NaniteMaterials.cpp` | 材质深度 Pass |
| `BuildClusters()` | `Cluster.cpp` | 离线 Cluster 化 |
| `BuildDAG()` | `ClusterDAG.cpp` | 离线 DAG 层级构建 |
| `EncodeClusters()` | `NaniteEncode.cpp` | 离线压缩编码 |

---

## 8.8.9 重要控制台变量（CVars）

以下是 Nanite 系统中最重要的控制台变量，可用于调试、性能调优和功能开关：

### 基础开关

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Nanite` | 1 | Nanite 总开关。0 = 禁用，回退到传统网格渲染 |
| `r.Nanite.AllowMaskedMaterials` | 1 | 是否允许 Masked 材质使用 Nanite |
| `r.Nanite.AllowWPOMaterials` | 0 | 是否允许 World Position Offset 材质 |
| `r.Nanite.AllowSplineMeshes` | 1 | 是否允许 Spline Mesh 使用 Nanite |

### LOD 与剔除

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Nanite.MaxPixelsPerEdge` | 1.0 | 三角形边的目标像素长度。越小 = 越精细 LOD |
| `r.Nanite.MaxCandidateClusters` | 16384 | 每帧最大候选 Cluster 数量 |
| `r.Nanite.MaxVisibleClusters` | 4194304 | 最大可见 Cluster 数量 (4M) |
| `r.Nanite.MaxNodes` | 2097152 | BVH 最大节点数 (2M) |
| `r.Nanite.PrimaryRaster.OcclusionCulling` | 1 | 主光栅化遮挡剔除开关 |
| `r.Nanite.ShadowRaster.OcclusionCulling` | 1 | Shadow 光栅化遮挡剔除开关 |

### 光栅化

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Nanite.ComputeRasterization` | 1 | 软件光栅化开关。0 = 全部使用硬件光栅化 |
| `r.Nanite.PrimaryRaster.PixelProgrammable` | 1 | 主 Pass 是否启用可编程像素 |
| `r.Nanite.RasterSetupCache` | 1 | 是否缓存光栅化设置以减少 CPU 开销 |

### 流送

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Nanite.Streaming.MaxPageInstallsPerFrame` | 128 | 每帧最大页安装数量 |
| `r.Nanite.Streaming.MaxPendingPages` | 256 | 最大待处理页数 |
| `r.Nanite.Streaming.NumInitialRootPages` | 2048 | 初始 Root 页数量 |
| `r.Nanite.Streaming.PoolSize` | 512 | 流送池大小 (MB) |
| `r.Nanite.Streaming.AsyncCompute` | 1 | 是否使用异步计算进行流送操作 |

### 调试与可视化

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Nanite.Visualize.Mode` | 0 | 可视化模式：0=关, 1=Cluster, 2=TriangleID, 3=LOD Level 等 |
| `r.Nanite.Visualize.OverdrawScale` | 1.0 | 过度绘制可视化的缩放因子 |
| `r.Nanite.ShowStats` | 0 | 显示 Nanite 统计信息 |
| `r.Nanite.Debug.DrawEvents` | 0 | 是否为 GPU 事件添加调试标记 |

### Shadow 相关

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Nanite.Shadow.MaxPixelsPerEdge` | 4.0 | Shadow 光栅化的三角形精度目标 (比主 Pass 低) |
| `r.Nanite.Shadow.AllowInvalidation` | 1 | 是否允许 VSM 页面失效与缓存 |

### 使用示例

```
; 控制台命令示例

; 提高 LOD 精度（更多三角形，更高质量）
r.Nanite.MaxPixelsPerEdge 0.5

; 禁用软件光栅化（仅调试用）
r.Nanite.ComputeRasterization 0

; 开启 Cluster 可视化
r.Nanite.Visualize.Mode 1

; 显示 Nanite 统计 HUD
r.Nanite.ShowStats 1

; 增大流送池（适用于高显存 GPU）
r.Nanite.Streaming.PoolSize 1024

; 减少每帧最大页安装数（降低加载卡顿）
r.Nanite.Streaming.MaxPageInstallsPerFrame 64
```

---

## 8.8.10 总结与性能优化建议

### 管线全景回顾

```
+====================================================================+
|                  Nanite 完整管线回顾                                  |
+====================================================================+
|                                                                    |
|  [离线阶段]                                                         |
|  Mesh Import --> METIS Cluster化 --> DAG 构建 --> 压缩编码 --> Cook  |
|                                                                    |
|  [运行时 - CPU]                                                     |
|  场景遍历 --> 收集 Nanite Primitive --> 上传实例数据                   |
|  流送管理器 --> 处理 GPU 反馈 --> 异步 I/O --> 页上传                  |
|                                                                    |
|  [运行时 - GPU]                                                     |
|  +--------------------------------------------------------------+  |
|  |  1. Instance Cull (Frustum + HZB)                             |  |
|  |  2. DAG Traversal + Cluster Cull (Persistent Threads)         |  |
|  |  3. Software/Hardware Rasterize --> Visibility Buffer          |  |
|  |  4. Build HZB (for next pass / next frame)                    |  |
|  |  5. Material Classify                                         |  |
|  |  6. Deferred Material Eval --> GBuffer                        |  |
|  |  7. (可选) VSM Shadow Rasterize                                |  |
|  +--------------------------------------------------------------+  |
|                                                                    |
|  [后续标准管线]                                                      |
|  GBuffer --> Deferred Lighting --> Lumen GI --> Post Processing     |
|                                                                    |
+====================================================================+
```

### 性能优化建议

#### 1. 资产制作层面

| 建议 | 说明 |
|------|------|
| **合理的源网格密度** | Nanite 不是"无限多边形"的借口。过高的三角形数量会增加 Cook 时间、流送压力和显存占用 |
| **避免极端拓扑** | 非流形几何、大量退化三角形会降低 Cluster 化和简化质量 |
| **合并小物体** | 大量小型 Nanite Mesh（如单独的螺丝钉）会导致过多的实例剔除开销 |
| **合理的材质数量** | 每个 Nanite Mesh 的材质 Slot 数影响材质分类和求值效率，建议控制在 4-8 个以内 |
| **UV 布局** | 良好的 UV 布局有助于 Cluster 内的纹理缓存命中率 |

#### 2. 场景设置层面

| 建议 | 说明 |
|------|------|
| **使用 Nanite 统计** | 通过 `r.Nanite.ShowStats 1` 监控 Cluster 数、三角形数和 GPU 时间 |
| **合理设置流送池** | `r.Nanite.Streaming.PoolSize` 应根据可用显存设置 |
| **调整 LOD 精度** | `r.Nanite.MaxPixelsPerEdge` 值越大，GPU 负载越低（但质量也越低） |
| **Shadow 精度分离** | Shadow 可以使用更大的 `r.Nanite.Shadow.MaxPixelsPerEdge` 减少阴影渲染开销 |
| **利用 VSM 缓存** | 保持静态物体不移动，充分利用 VSM 的缓存机制 |

#### 3. 性能瓶颈定位

```
性能瓶颈定位流程:
+--------------------------------------------------+
|                                                  |
|  1. r.Nanite.ShowStats 1                         |
|     观察: Visible Clusters, Triangles, GPU Time  |
|                                                  |
|  2. 如果 Instance Cull 耗时高:                    |
|     --> 场景实例数过多                             |
|     --> 考虑合并实例或使用 ISM/HISM                |
|                                                  |
|  3. 如果 Cluster Cull 耗时高:                     |
|     --> 可见 Cluster 数量过大                      |
|     --> 增大 MaxPixelsPerEdge                     |
|     --> 检查是否有大量 Cluster 未被有效剔除         |
|                                                  |
|  4. 如果 Rasterize 耗时高:                        |
|     --> 检查软件/硬件光栅化比例                    |
|     --> r.Nanite.Visualize.Mode 7 (Overdraw)     |
|     --> 可能有大量重叠的微小三角形                  |
|                                                  |
|  5. 如果 Material Eval 耗时高:                    |
|     --> 材质复杂度过高                             |
|     --> 材质数量过多导致大量 Pass                   |
|     --> 考虑简化材质或合并材质 Slot                 |
|                                                  |
|  6. 如果 Streaming 出现卡顿:                      |
|     --> 增大 PoolSize                             |
|     --> 减少 MaxPageInstallsPerFrame              |
|     --> 检查 I/O 带宽是否瓶颈                      |
|                                                  |
+--------------------------------------------------+
```

#### 4. 平台注意事项

| 平台 | 注意事项 |
|------|---------|
| **PC (高端)** | 完整支持所有 Nanite 特性，软件光栅化性能最优 |
| **PC (中端)** | 可能需要降低 `MaxPixelsPerEdge`，减少流送池大小 |
| **主机 (PS5/Xbox Series X)** | 原生支持，但显存固定，需注意流送池预算 |
| **主机 (Xbox Series S)** | 需更积极的 LOD 和流送预算控制 |
| **移动端** | UE5.3+ 开始部分支持，功能受限 |

### Nanite 当前限制（截至 UE 5.4）

| 限制 | 说明 |
|------|------|
| **不支持骨骼动画** | Skeletal Mesh 无法使用 Nanite（需要每帧重建 Cluster） |
| **WPO 支持有限** | World Position Offset 需要特殊处理，可能影响剔除准确性 |
| **半透明不支持** | Nanite 使用不透明的 Visibility Buffer，无法处理半透明 |
| **复杂 Masked 材质** | 带有复杂 Mask 的材质在软件光栅化时有额外开销 |
| **Tessellation 不支持** | 与 Nanite 的 Cluster 化管线冲突 |
| **线框模式受限** | 硬件线框模式无法直接应用于 Nanite 的软件光栅化 |

---

### 参考文献

1. Brian Karis, "Nanite - A Deep Dive", SIGGRAPH 2021 Advances in Real-Time Rendering.
2. Epic Games, "Nanite in Unreal Engine 5 - Technical Documentation", docs.unrealengine.com.
3. Graham Wihlidal, "Optimizing the Graphics Pipeline with Compute", GDC 2016 (Persistent Thread 背景).
4. Christoph Peters, "Moment-Based Order-Independent Transparency" (Visibility Buffer 相关背景).
5. Unreal Engine 5 Source Code, `Engine/Source/Runtime/Renderer/Private/Nanite/`.

---

> **提示**：本章分析基于 UE 5.3 - 5.4 源码。由于 Nanite 仍在快速迭代中，后续版本可能会有结构变化。建议读者结合实际源码版本阅读。关键源码入口为 `NaniteRender.cpp` 中的 `Nanite::Render()` 函数，从此处可以追溯完整的渲染管线。
