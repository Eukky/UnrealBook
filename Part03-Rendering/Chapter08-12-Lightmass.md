# 第8.12节 Lightmass 烘焙光照系统源码解析

> **核心源码路径：**
> - CPU Lightmass 独立程序：`Engine/Source/Programs/UnrealLightmass/`
> - Editor 集成层：`Engine/Source/Editor/UnrealEd/Private/Lightmass/`
> - Runtime 数据结构：`Engine/Source/Runtime/Engine/Public/`（LightMap.h, ShadowMap.h, StaticLighting.h）
> - GPU Lightmass 插件：`Engine/Plugins/Experimental/GPULightmass/Source/`
> - Renderer 集成：`Engine/Source/Runtime/Renderer/Private/LightMapRendering.h/cpp`

---

## 12.1 系统概述与架构总览

Lightmass 是 Unreal Engine 的离线全局光照（Global Illumination）烘焙系统，负责将间接光照预计算为 Lightmap 纹理，在运行时以极低开销提供高质量的静态光照。该系统的设计哲学是：**以离线计算时间换取运行时性能**，将复杂的光线传输方程求解为预烘焙数据，存储在 Lightmap 和 Volumetric Lightmap 中。

整个 Lightmass 系统由以下核心模块构成：

```
+=====================================================================+
|                          UE5 Editor (UnrealEd)                       |
|  +---------------------+    +--------------------+                   |
|  | FLightmassExporter  |--->| Swarm Agent/Coord  |                   |
|  | (场景数据导出)       |    | (分布式任务调度)    |                   |
|  +---------------------+    +--------+-----------+                   |
|                                      |                               |
|  +---------------------+            | Channel (TCP/命名管道)         |
|  | FLightmassImporter  |<---+       |                               |
|  | (结果数据导入)       |    |       v                               |
|  +---------------------+    | +-----+---------------------------+   |
|                              | |   UnrealLightmass.exe          |   |
|  +---------------------+    | |   (独立进程)                    |   |
|  | FLightmassProcessor |----+ |                                 |   |
|  | (流程控制/监控)      |      |  Photon Mapping                |   |
|  +---------------------+      |  Irradiance Caching             |   |
|                                |  Final Gather                   |   |
+================================|  Radiosity                      |===+
                                 |  Ray Tracing (Embree)           |
                                 |  Volumetric Lightmap            |
                                 +---------------------------------+
                                              |
                                              v
+=====================================================================+
|                     Runtime Renderer                                 |
|  +------------------+  +-------------------+  +------------------+  |
|  | FLightMap2D      |  | FShadowMap2D      |  | Volumetric LM   |  |
|  | (SH Coefficients)|  | (Shadow Factor)   |  | (3D SH Grid)    |  |
|  +--------+---------+  +---------+---------+  +--------+---------+  |
|           |                      |                      |           |
|           +----------+-----------+----------------------+           |
|                      v                                              |
|           Base Pass Shader (SH Evaluation)                          |
|           Indirect Lighting Cache (动态物体)                         |
+=====================================================================+
```

Lightmass 采用 **进程外（Out-of-Process）** 架构，即烘焙计算在独立的 `UnrealLightmass.exe` 进程中执行，与 Editor 通过 Swarm 系统进行数据交换。这种设计有几个关键优势：

1. **内存隔离**：光照计算所需的大量临时数据不会占用 Editor 内存
2. **分布式计算**：通过 Swarm Coordinator 可以将任务分发到多台机器
3. **崩溃隔离**：Lightmass 崩溃不会导致 Editor 崩溃
4. **并行流水线**：Editor 可以在 Lightmass 计算时继续其他工作

---

## 12.2 Lightmass 独立程序结构

### 12.2.1 程序入口与初始化

Lightmass 独立程序位于 `Engine/Source/Programs/UnrealLightmass/` 目录下，其入口点在 `Private/LightmassMain.cpp`。程序启动后执行以下初始化流程：

```
UnrealLightmass.exe 启动
    |
    v
LightmassMain()
    |
    +---> 初始化 Swarm 连接 (FLightmassSwarm)
    +---> 接收场景数据 (FScene::Import)
    +---> 创建 FStaticLightingSystem
    +---> 执行光照计算主循环
    +---> 导出结果数据
    +---> 断开 Swarm 连接
```

### 12.2.2 核心类 FStaticLightingSystem

`FStaticLightingSystem` 是 Lightmass 程序的核心协调类，定义在 `Private/Lighting/LightingSystem.h` 中。它管理整个光照计算的生命周期：

```cpp
// Engine/Source/Programs/UnrealLightmass/Private/Lighting/LightingSystem.h

class FStaticLightingSystem
{
    /** 场景数据 */
    FScene& Scene;

    /** 聚合网格 (所有静态几何体的合并表示) */
    FStaticLightingAggregateMesh AggregateMesh;

    /** 光源列表 */
    TArray<FLight*> Lights;

    /** Direct Photon Map */
    FPhotonOctree DirectPhotonMap;

    /** Indirect Photon Maps (每次 bounce 一个) */
    TArray<FPhotonOctree> IndirectPhotonMaps;

    /** Irradiance Cache (辐照度缓存) */
    TLightingCache<FFinalGatherSample> IrradianceCache;

    /** 光照计算主入口 */
    void CalculateStaticLighting();

    /** Photon Mapping 阶段 */
    void EmitDirectPhotons();
    void EmitIndirectPhotons();

    /** 逐 Texel 计算 */
    void CalculateTexelLighting(
        const FTexelCorner& Corner,
        FGatheredLightSample& OutLighting);
};
```

该类的 `CalculateStaticLighting()` 方法是整个烘焙流程的主驱动函数，按照严格的阶段顺序执行计算。

### 12.2.3 场景数据表示

Lightmass 内部使用自己的场景数据结构，与 Editor 的 UObject 系统完全解耦：

```cpp
// 场景中的网格体表示
class FStaticLightingMesh
{
    TArray<FStaticLightingVertex> Vertices;  // 顶点数据
    TArray<int32> Indices;                    // 索引数据
    FBox BoundingBox;                         // 包围盒
    int32 LightmapResolution;                 // Lightmap 分辨率
    FGuid Guid;                               // 唯一标识符
};

// 单个顶点的光照计算数据
struct FStaticLightingVertex
{
    FVector4f WorldPosition;    // 世界空间位置
    FVector4f WorldTangentX;    // 切线空间 X
    FVector4f WorldTangentY;    // 切线空间 Y
    FVector4f WorldTangentZ;    // 法线 (切线空间 Z)
    FVector2f TextureCoordinates[MAX_TEXCOORDS]; // UV 坐标
};
```

---

## 12.3 Editor 集成层 (FLightmassProcessor)

### 12.3.1 烘焙触发与流程控制

当用户在 Editor 中点击 "Build Lighting" 时，触发的完整流程由三个核心类协同完成：

| 类名 | 职责 | 源文件 |
|------|------|--------|
| `FLightmassExporter` | 将场景数据序列化并通过 Swarm 发送 | `Lightmass.cpp` |
| `FLightmassProcessor` | 管理整个烘焙生命周期、进度监控 | `Lightmass.cpp` |
| `FLightmassImporter` | 接收 Lightmass 计算结果并应用到场景 | `Lightmass.cpp` |

这三个类均定义在 `Engine/Source/Editor/UnrealEd/Private/Lightmass/Lightmass.h` 中。

### 12.3.2 FLightmassExporter：场景导出

`FLightmassExporter` 负责将 Editor 中的场景数据转换为 Lightmass 可理解的格式。导出过程包括：

```
FLightmassExporter::Export()
    |
    +---> ExportSceneSettings()     // 全局光照设置
    |     - LightmassSettings (质量等级、Bounce 次数等)
    |     - 环境光颜色与强度
    |
    +---> ExportLights()            // 光源数据
    |     - 类型 (Directional/Point/Spot/Rect)
    |     - 变换、颜色、强度、衰减参数
    |     - IES Profile 数据
    |
    +---> ExportStaticMeshes()      // 静态网格体
    |     - 顶点/索引数据
    |     - Lightmap UV (通常为 UV Channel 1)
    |     - Lightmap 分辨率
    |
    +---> ExportMaterials()         // 材质数据
    |     - 通过 FLightmassRender 离线渲染材质属性
    |     - 导出 Diffuse/Emissive/Transmission 贴图
    |
    +---> ExportImportanceVolumes() // 重要性体积
    |     - Lightmass Importance Volume 范围
    |     - Character Indirect Detail Volume
    |
    +---> ExportLandscapes()        // 地形数据
    +---> ExportBSPs()              // BSP 几何体
```

**材质导出** 是一个特别值得注意的环节。由于 Lightmass 无法直接执行 UE 的材质 Shader Graph，`FLightmassRender`（定义在 `LightmassRender.h/cpp`）会在 Editor 端预渲染材质属性到纹理，将复杂的节点图"烘焙"为简单的 2D 贴图后再传给 Lightmass。

### 12.3.3 Swarm 数据通道

Editor 与 Lightmass 之间的通信基于 Swarm 系统，使用 **命名管道**（本地）或 **TCP 连接**（分布式）进行数据传输。数据格式采用自定义的二进制序列化：

```cpp
// 通过 Swarm Channel 传输的数据类型
enum ESwarmChannelType
{
    CYCHANNEL_SceneData,        // 场景几何/光源数据
    CYCHANNEL_MaterialData,     // 材质贴图数据
    CYCHANNEL_LightmapData,     // 烘焙结果 Lightmap
    CYCHANNEL_ShadowmapData,    // 烘焙结果 Shadowmap
    CYCHANNEL_VolumeLightmap,   // Volumetric Lightmap 数据
    CYCHANNEL_DebugData,        // 调试可视化数据
};
```

### 12.3.4 FLightmassProcessor：流程控制

`FLightmassProcessor` 是烘焙流程的"指挥官"，其核心方法如下：

```cpp
class FLightmassProcessor
{
    /** 启动 Lightmass 进程 */
    bool OpenJob();

    /** 驱动 Swarm 任务分发 */
    bool Run();

    /** 轮询进度并更新 UI */
    bool Update();

    /** 收集结果 */
    bool CompleteRun();

    /** 将结果应用到场景 */
    bool ImportResults();

    /** Swarm 连接管理 */
    FSwarmInterface SwarmInterface;

    /** 导出/导入器 */
    FLightmassExporter Exporter;
    FLightmassImporter Importer;
};
```

`Update()` 方法在 Editor 的 Tick 循环中被调用，负责：
1. 检查 Swarm 任务状态
2. 接收已完成的 Lightmap 数据块
3. 更新进度条（显示 "Building Lighting: XX%"）
4. 检测 Lightmass 进程是否崩溃

---

## 12.4 Photon Mapping 算法

Photon Mapping（光子映射）是 Lightmass 计算间接光照的核心算法之一，其实现位于 `Private/Lighting/PhotonMapping.cpp`（约 2500 行）。

### 12.4.1 算法原理

Photon Mapping 是一种两阶段的全局光照算法：

**阶段一：Photon Emission（光子发射）**
- 从光源发射大量光子（Photon），每个光子携带光能信息
- 光子与场景表面交互时，根据材质属性决定反射/吸收
- 将交互点的光子存储在空间数据结构中

**阶段二：Density Estimation（密度估计）**
- 在渲染时，对每个着色点查询附近的光子
- 通过核密度估计（Kernel Density Estimation）计算该点的辐照度

### 12.4.2 Direct Photon 发射

```cpp
// PhotonMapping.cpp

void FStaticLightingSystem::EmitDirectPhotons()
{
    // 对每个光源发射 Direct Photons
    for (FLight* Light : Lights)
    {
        const int32 NumPhotonsToEmit = CalculatePhotonCount(Light);

        ParallelFor(NumPhotonsToEmit, [&](int32 PhotonIndex)
        {
            FPhoton Photon;

            // 根据光源类型生成光子方向
            // Directional Light: 均匀平行方向
            // Point Light: 球面均匀采样
            // Spot Light: 锥形区域内采样
            FVector Direction = Light->SampleDirection(RandomStream);
            FVector Origin = Light->SampleOrigin(RandomStream);

            // 光线追踪找到首次交点
            FLightRay Ray(Origin, Origin + Direction * MaxDistance);
            FLightRayIntersection Intersection;

            if (AggregateMesh.IntersectLightRay(Ray, Intersection))
            {
                Photon.Position = Intersection.IntersectionVertex.WorldPosition;
                Photon.Direction = Direction;
                Photon.Power = Light->GetPhotonPower() / NumPhotonsToEmit;
                Photon.SurfaceNormal = Intersection.IntersectionVertex.WorldTangentZ;

                // 存入 Direct Photon Map
                DirectPhotonMap.AddElement(Photon);
            }
        });
    }

    // 构建 Photon Map 的空间加速结构 (Octree)
    DirectPhotonMap.Build();
}
```

Direct Photon Map 主要用于两个目的：
1. 作为 Final Gather 中 Direct Lighting 采样的参考
2. 为 Indirect Photon 发射提供首次弹射的起始点

### 12.4.3 Indirect Photon 发射（多次弹射）

```cpp
void FStaticLightingSystem::EmitIndirectPhotons()
{
    const int32 NumBounces = Scene.Settings.NumIndirectLightingBounces;

    // 从 Direct Photon 位置开始继续弹射
    for (int32 BounceIndex = 0; BounceIndex < NumBounces; BounceIndex++)
    {
        FPhotonOctree& CurrentBounceMap = IndirectPhotonMaps[BounceIndex];

        // 源光子来自上一次弹射（或 Direct Photon Map）
        const auto& SourcePhotons = (BounceIndex == 0)
            ? DirectPhotonMap.GetAllElements()
            : IndirectPhotonMaps[BounceIndex - 1].GetAllElements();

        for (const FPhoton& SourcePhoton : SourcePhotons)
        {
            // Russian Roulette 终止概率
            // 根据表面 Albedo 决定光子是否继续传播
            const float SurfaceAlbedo = GetSurfaceAlbedo(SourcePhoton);
            const float ContinueProbability = FMath::Min(SurfaceAlbedo, 0.95f);

            if (RandomStream.GetFraction() > ContinueProbability)
                continue;  // 光子被吸收

            // 根据 BRDF 采样新方向 (Cosine-weighted hemisphere)
            FVector NewDirection = CosineSampleHemisphere(
                RandomStream, SourcePhoton.SurfaceNormal);

            // 光线追踪找到下一个交点
            FLightRay Ray(SourcePhoton.Position,
                         SourcePhoton.Position + NewDirection * MaxDistance);
            FLightRayIntersection Intersection;

            if (AggregateMesh.IntersectLightRay(Ray, Intersection))
            {
                FPhoton NewPhoton;
                NewPhoton.Position = Intersection.IntersectionVertex.WorldPosition;
                NewPhoton.Direction = NewDirection;
                // 能量守恒：除以继续概率以保持无偏
                NewPhoton.Power = SourcePhoton.Power * SurfaceAlbedo
                                / ContinueProbability;

                CurrentBounceMap.AddElement(NewPhoton);
            }
        }

        CurrentBounceMap.Build();
    }
}
```

**Russian Roulette** 是蒙特卡洛方法中的标准技术：随机终止能量较低的光子传播路径，同时通过除以继续概率来补偿被终止路径的贡献，从而在减少计算量的同时保持结果无偏。

### 12.4.4 Photon Map 数据结构

Lightmass 使用 Octree（八叉树）作为 Photon Map 的空间加速结构：

```cpp
// 单个光子的数据
struct FPhoton
{
    FVector4f Position;       // 世界空间位置 (12 bytes + padding)
    FVector4f Direction;      // 入射方向 (12 bytes + padding)
    FLinearColor Power;       // 光子能量 (RGB + Alpha)
    FVector4f SurfaceNormal;  // 交点表面法线
    int32 LightId;            // 来源光源 ID
};

// Photon Map 八叉树
class FPhotonOctree : public TOctree<FPhoton, FPhotonOctreeSemantics>
{
    /** 在指定位置的球形区域内查找光子 */
    void FindNearbyPhotons(
        const FVector& Position,
        float SearchRadius,
        TArray<FPhoton>& OutPhotons) const;

    /** K 近邻查询 */
    void FindNearestKPhotons(
        const FVector& Position,
        int32 K,
        float MaxRadius,
        TArray<FPhoton>& OutPhotons,
        float& OutSearchRadius) const;
};
```

在密度估计时，通常使用 K-Nearest Neighbor（K 近邻）查询来自适应地确定搜索半径，避免在光子稀疏区域使用过小的搜索半径导致噪声，或在光子密集区域使用过大的搜索半径导致模糊。

---

## 12.5 Ray Tracing 实现 (Intel Embree)

### 12.5.1 Embree 集成

Lightmass 使用 Intel Embree 库作为 CPU 光线追踪的核心加速器，相关代码位于 `Private/Lighting/Embree.h/cpp` 和 `Private/Lighting/Collision.h/cpp`。

```cpp
// Embree.h - Embree 光线追踪封装

class FEmbreeAggregateMesh
{
    /** Embree 设备与场景 */
    RTCDevice EmbreeDevice;
    RTCScene EmbreeScene;

    /** 构建 BVH 加速结构 */
    void BuildAccelerationStructure(const TArray<FStaticLightingMesh*>& Meshes);

    /** 单根光线求交 */
    bool IntersectLightRay(
        const FLightRay& LightRay,
        FLightRayIntersection& OutIntersection) const;

    /** 遮挡测试 (仅需 bool 结果) */
    bool IsOccluded(
        const FVector& Start,
        const FVector& End) const;

    /** 批量光线求交 (SIMD 优化) */
    void IntersectLightRays(
        const TArray<FLightRay>& Rays,
        TArray<FLightRayIntersection>& OutIntersections) const;
};
```

Embree 的 BVH（Bounding Volume Hierarchy）构建算法使用 SAH（Surface Area Heuristic）策略，能够高效处理数百万三角形的场景。UE5 支持 Embree v2/v3/v4 多个版本，通过编译宏切换。

### 12.5.2 回退 CPU k-DOP 实现

当 Embree 不可用时（某些平台或编译配置），Lightmass 回退到内置的 k-DOP（k-Discrete Oriented Polytope）树实现：

```cpp
// Collision.h - 内置碰撞检测

class FStaticLightingAggregateMesh
{
    /** k-DOP 树加速结构 */
    TkDOPTree<float, 18> kDOPTree;  // 18-DOP

    /** 构建 k-DOP 树 */
    void PrepareForRaytracing();

    /** 光线求交接口（与 Embree 相同的抽象接口） */
    bool IntersectLightRay(
        const FLightRay& LightRay,
        FLightRayIntersection& Intersection) const;
};
```

在实际生产中，Embree 的性能通常比内置 k-DOP 快 5-10 倍，因此强烈建议在支持的平台上使用 Embree。

---

## 12.6 Irradiance Caching（辐照度缓存）

### 12.6.1 算法原理

Irradiance Caching 是一种加速全局光照计算的技术。核心思想是：**间接光照在空间中通常是平滑变化的**，因此不需要对每个 Lightmap Texel 都执行完整的 Final Gather 采样。只需在稀疏的采样点计算完整的辐照度，其余点通过插值获得。

### 12.6.2 TLightingCache 实现

```cpp
// LightingCache.h

template<typename SampleType>
class TLightingCache
{
    /** 基于 Octree 的空间索引 */
    TOctree<FIrradianceCacheRecord, FCacheOctreeSemantics> CacheOctree;

    /** 添加新的缓存记录 */
    void AddRecord(const FIrradianceCacheRecord& Record);

    /** 在指定位置插值辐照度 */
    bool InterpolateIrradiance(
        const FVector& Position,
        const FVector& Normal,
        SampleType& OutIrradiance,
        float& OutWeight) const;

    /** 判断是否需要新的采样记录 */
    bool NeedsNewRecord(
        const FVector& Position,
        const FVector& Normal,
        float DesiredAccuracy) const;
};

// 单条缓存记录
struct FIrradianceCacheRecord
{
    FVector Position;           // 采样位置
    FVector Normal;             // 表面法线
    SampleType Irradiance;      // 计算得到的辐照度 (SH 编码)
    float HarmonicMeanDistance;  // 调和平均距离 (用于确定有效范围)

    // 旋转梯度和平移梯度 (用于高质量插值)
    FVector RotationalGradient[3];
    FVector TranslationalGradient[3];
};
```

### 12.6.3 缓存有效性判断

Irradiance Cache 的关键在于判断何时可以复用已有缓存记录，何时需要新的 Final Gather 采样。判断依据包括：

1. **距离衰减**：记录的有效范围由 `HarmonicMeanDistance` 决定。这是所有 Final Gather 射线命中距离的调和平均值，反映了该点周围几何体的"可见距离"。距离越近的几何体会让辐照度变化更快，因此需要更密集的采样。

2. **法线一致性**：只有法线方向接近的缓存记录才能用于插值。两个面朝不同方向的表面，即使空间位置很近，其接收到的间接光照也可能截然不同。

3. **梯度修正**：利用旋转梯度和平移梯度对插值结果进行一阶修正，提高插值精度。

```
插值权重计算：
  w_i = 1 / max(
      ||P - P_i|| / R_i,                    // 距离因子
      sqrt(1 - dot(N, N_i)),                // 法线因子
      epsilon                                // 防止除零
  )

  其中：
  P, P_i = 当前点和缓存记录位置
  N, N_i = 当前点和缓存记录法线
  R_i    = 缓存记录的有效半径 (基于 HarmonicMeanDistance)
```

---

## 12.7 Final Gather 采样

### 12.7.1 概述

Final Gather 是 Lightmass 中最耗时的步骤，也是产生最终光照质量的关键环节。对于每个需要计算的 Lightmap Texel，Final Gather 在该点的半球方向上发射大量射线，收集来自各个方向的间接光照贡献。

代码位于 `Private/Lighting/FinalGather.cpp`。

### 12.7.2 Monte Carlo 半球采样

```cpp
// FinalGather.cpp

FGatheredLightSample FStaticLightingSystem::FinalGather(
    const FStaticLightingVertex& Vertex,
    const FFullStaticLightingVertex& FullVertex,
    int32 NumSamplesPerTexel)
{
    FGatheredLightSample AccumulatedLighting;

    const int32 NumThetaSamples = FMath::CeilToInt(FMath::Sqrt((float)NumSamplesPerTexel));
    const int32 NumPhiSamples = NumThetaSamples;

    for (int32 ThetaIndex = 0; ThetaIndex < NumThetaSamples; ThetaIndex++)
    {
        for (int32 PhiIndex = 0; PhiIndex < NumPhiSamples; PhiIndex++)
        {
            // Stratified Sampling: 分层采样减少方差
            float U1 = (ThetaIndex + RandomStream.GetFraction()) / NumThetaSamples;
            float U2 = (PhiIndex + RandomStream.GetFraction()) / NumPhiSamples;

            // Cosine-weighted hemisphere sampling
            // 重要性采样：按照 Lambert BRDF 的 cos(theta) 分布采样
            FVector WorldDirection = CosineSampleHemisphere(U1, U2);
            WorldDirection = TangentToWorld(WorldDirection, Vertex.WorldTangentZ);

            // 发射射线
            FLightRay GatherRay(
                Vertex.WorldPosition + Vertex.WorldTangentZ * SurfaceBias,
                Vertex.WorldPosition + WorldDirection * MaxRayDistance);

            FLightRayIntersection Intersection;

            if (AggregateMesh.IntersectLightRay(GatherRay, Intersection))
            {
                // 命中表面：查询该点的光照
                // 从 Photon Map 进行密度估计
                FLinearColor PhotonIrradiance = EstimateIrradiance(
                    Intersection.IntersectionVertex.WorldPosition,
                    Intersection.IntersectionVertex.WorldTangentZ);

                // 乘以命中表面的 Diffuse Albedo
                FLinearColor IncomingRadiance = PhotonIrradiance
                    * GetSurfaceDiffuse(Intersection);

                // 累积 (Cosine-weighted 采样已隐含 cos(theta)/pdf 项)
                AccumulatedLighting.AddWeighted(
                    IncomingRadiance, WorldDirection, 1.0f / NumSamplesPerTexel);
            }
            else
            {
                // 未命中：采样天空光/环境光
                FLinearColor SkyLighting = Scene.GetSkyLighting(WorldDirection);
                AccumulatedLighting.AddWeighted(
                    SkyLighting, WorldDirection, 1.0f / NumSamplesPerTexel);
            }
        }
    }

    return AccumulatedLighting;
}
```

### 12.7.3 Cosine-Weighted Hemisphere Sampling

```cpp
// MonteCarlo.h

/**
 * Cosine-weighted 半球采样
 * 概率密度函数: pdf(theta, phi) = cos(theta) / PI
 * 这是 Lambert 漫反射 BRDF 的最优重要性采样
 */
inline FVector CosineSampleHemisphere(float U1, float U2)
{
    // Malley's Method: 在圆盘上均匀采样后投影到半球
    float Phi = 2.0f * PI * U2;
    float CosTheta = FMath::Sqrt(U1);      // sqrt 将均匀分布变换为 cosine 分布
    float SinTheta = FMath::Sqrt(1.0f - U1);

    return FVector(
        SinTheta * FMath::Cos(Phi),
        SinTheta * FMath::Sin(Phi),
        CosTheta);
}
```

使用 Cosine-Weighted 采样而非均匀半球采样的好处是：大幅降低积分的方差。因为 Lambert BRDF 中包含 cos(theta) 项，重要性采样使得采样分布与被积函数形状匹配，减少了"浪费"在贡献较小方向上的采样数量。

### 12.7.4 Stratified Sampling

Final Gather 使用 **Stratified Sampling**（分层采样）而非纯随机采样。将半球的 (theta, phi) 空间划分为 N x N 个网格，在每个网格内随机取一个样本。这种策略保证了采样点的均匀分布，避免了纯随机采样可能出现的聚集现象，从而显著降低噪声。

---

## 12.8 Radiosity 间接光照

除了 Photon Mapping + Final Gather 的经典管线外，Lightmass 还包含 Radiosity 求解器，实现在 `Private/Lighting/Radiosity.cpp` 中。

Radiosity 方法基于有限元思想，将场景表面离散化为若干 patch（面片），然后迭代求解各面片之间的能量传递：

```
E_i^(n+1) = E_i^emission + Albedo_i * Sum_j(F_ij * E_j^(n))

其中：
  E_i      = 面片 i 的辐射度
  F_ij     = 面片 i 到 j 的形式因子 (Form Factor)
  Albedo_i = 面片 i 的漫反射率
  n        = 迭代次数
```

Radiosity 方法的优势在于能够高效处理漫反射主导的场景（如室内建筑），并且每次迭代都对应一次 Bounce。Lightmass 中的 Radiosity 实现主要用于补充 Photon Mapping 在低频间接光照方面的精度。

---

## 12.9 Lightmap 数据结构

### 12.9.1 FGatheredLightSample：采集阶段数据

```cpp
// GatheredLightingSample.h

/** 单个 Texel 的光照采集结果 */
struct FGatheredLightSample
{
    /** Spherical Harmonics 系数
     *  SH Band 0 (1个系数) + Band 1 (3个系数) = 4个系数
     *  每个系数包含 RGB 三个分量
     */
    float Coefficients[4][3];  // [SH_Index][RGB]

    /** Sky Occlusion (天空遮蔽) */
    float SkyOcclusion[3];

    /** Ambient Occlusion Material Mask */
    float AOMaterialMask;

    /** 添加加权光照贡献 */
    void AddWeighted(const FLinearColor& IncomingRadiance,
                     const FVector& Direction,
                     float Weight);
};
```

### 12.9.2 Spherical Harmonics (SH) 编码

Lightmass 使用 **2 阶球谐函数（Second Order Spherical Harmonics）** 编码每个 Texel 的间接光照。球谐函数可以高效地表示球面上的低频信号：

```
SH Band 0: Y_0^0 = 1/(2*sqrt(PI))                        -- 常数项 (环境光)
SH Band 1: Y_1^{-1} = sqrt(3/(4*PI)) * y                  -- Y 方向
           Y_1^0  = sqrt(3/(4*PI)) * z                     -- Z 方向
           Y_1^1  = sqrt(3/(4*PI)) * x                     -- X 方向
```

4 个 SH 系数 x 3 个颜色通道 = 12 个 float 值（48 bytes/texel）。这是在存储成本和方向精度之间的权衡：

| SH 阶数 | 系数数量 | 存储 (RGB) | 方向精度 |
|---------|---------|-----------|---------|
| 0 阶 | 1 | 3 floats | 无方向信息 (纯环境光) |
| 1 阶 | 4 | 12 floats | 可表示基本方向变化 |
| 2 阶 | 9 | 27 floats | 可表示较精细方向变化 |

Lightmass 使用 Band 0 + Band 1（共 4 个系数），在 Shader 中通过与法线方向的 SH 基函数做点积来还原该方向上的辐照度。

### 12.9.3 FLightMapData2D：全精度 Lightmap

```cpp
// LightmapData.h

struct FLightSampleData
{
    float Coefficients[4][3];   // SH 系数 [Basis][RGB]
    float SkyOcclusion[3];      // 天空遮蔽 RGB
    float AOMaterialMask;       // AO Mask
};

class FLightMapData2D
{
    /** 全精度光照数据 */
    TArray<FLightSampleData> Data;

    /** Lightmap 尺寸 */
    int32 SizeX, SizeY;

    /** UV 映射变换 */
    FVector2D CoordinateScale;
    FVector2D CoordinateBias;
};
```

### 12.9.4 量化与压缩

为了减少运行时的内存和带宽占用，Lightmap 数据经过量化和压缩：

```cpp
// 量化后的光照数据 (每个系数从 float 压缩到 uint8)
struct FQuantizedLightSampleData
{
    uint8 Coefficients[4][3];   // 量化到 [0, 255]
    uint8 SkyOcclusion[3];
    uint8 AOMaterialMask;
    uint8 Coverage;             // 该 Texel 的有效覆盖率
};
```

量化过程：

```
1. 计算每个 SH 系数在整个 Lightmap 上的最小值和最大值
   ScaleMin[i][c] = min over all texels of Coefficients[i][c]
   ScaleMax[i][c] = max over all texels of Coefficients[i][c]

2. 线性映射到 [0, 255]
   Quantized[i][c] = round(255 * (Original[i][c] - ScaleMin[i][c])
                     / (ScaleMax[i][c] - ScaleMin[i][c]))

3. 在 Shader 中反量化:
   Restored[i][c] = Quantized[i][c] / 255.0
                   * (ScaleMax[i][c] - ScaleMin[i][c]) + ScaleMin[i][c]
```

量化后的数据还会经过 zlib 压缩（用于磁盘存储和网络传输）。运行时 GPU 纹理使用 BC（Block Compression）格式进一步压缩。

### 12.9.5 Lightmap Atlas 打包

多个 Mesh 的 Lightmap 会被打包到同一张 Atlas 纹理中，以减少 Draw Call 和纹理切换：

```
+----------------------------------+
|  Mesh A Lightmap  |  Mesh B LM   |
|   (64x64)         |  (32x128)    |
|                   |              |
+-------------------+--------------+
|  Mesh C LM  | Mesh D | Mesh E   |
|  (128x32)   | (32x32)| (64x64)  |
|             |        |           |
+----------------------------------+
       Lightmap Atlas (1024x1024)
```

每个 Mesh 记录其在 Atlas 中的 UV Scale/Bias 偏移，在 Shader 中用于定位正确的 Lightmap 区域。

---

## 12.10 Volumetric Lightmap（体积光照贴图）

### 12.10.1 概述

Volumetric Lightmap 为动态物体提供间接光照信息。与传统的 Indirect Lighting Cache（ILC）不同，Volumetric Lightmap 预计算了整个空间的 3D 光照体积，存储在自适应八叉树结构中。

实现代码位于 `Private/Lighting/AdaptiveVolumetricLightmap.cpp`。

### 12.10.2 自适应体素网格

```
Volumetric Lightmap 的空间分辨率不是均匀的，而是自适应的：
- 在几何体表面附近：使用高分辨率体素 (如 25cm 间距)
- 在空旷区域：使用低分辨率体素 (如 200cm 间距)
- 在 Importance Volume 外部：不生成体素

                    Low-res voxels
           +---+---+---+---+---+---+---+
           |   |   |   |   |   |   |   |
           +---+---+---+---+---+---+---+
           |   |   |+-+-+-+|   |   |   |
           +---+---+|.|.|.|+---+---+---+  <-- High-res near surfaces
           |   |   |+-+-+-+|   |   |   |
           +---+---+|.|.|.|+---+---+---+
           |   |   |+-+-+-+|   |   |   |
           +---+---+---+---+---+---+---+
           |   |   |   |   |   |   |   |
           +---+---+---+---+---+---+---+
```

### 12.10.3 数据存储

每个体素存储 3 阶 SH 系数（9 个系数 x RGB = 27 floats），运行时通过三线性插值在体素之间平滑过渡。这比 2D Lightmap 的 2 阶 SH 多一阶，因为体积数据需要表示来自所有方向的光照（不仅仅是单个表面法线的半球）。

---

## 12.11 Runtime Renderer 集成

### 12.11.1 FLightMap2D 运行时表示

```cpp
// Engine/Source/Runtime/Engine/Public/LightMap.h

class FLightMap2D : public FLightMap
{
    /** Lightmap 纹理引用 */
    ULightMapTexture2D* Textures[2];  // [0]=HQ, [1]=LQ (移动端)

    /** Sky Occlusion 纹理 */
    ULightMapTexture2D* SkyOcclusionTexture;

    /** AO Material Mask 纹理 */
    ULightMapTexture2D* AOMaterialMaskTexture;

    /** UV 变换参数 (用于 Atlas 定位) */
    FVector2D CoordinateScale;
    FVector2D CoordinateBias;

    /** 量化参数 (用于 Shader 反量化) */
    FVector4f ScaleVectors[NUM_STORED_LIGHTMAP_COEF];
    FVector4f AddVectors[NUM_STORED_LIGHTMAP_COEF];
};

// Lightmap 与 Shader 的交互接口
struct FLightMapInteraction
{
    enum EType { LMI_None, LMI_Vertex, LMI_Texture };

    EType Type;
    UTexture2D* Textures[2];
    FVector2D CoordinateScale;
    FVector2D CoordinateBias;
    FVector4f ScaleVectors[NUM_STORED_LIGHTMAP_COEF];
    FVector4f AddVectors[NUM_STORED_LIGHTMAP_COEF];
};
```

### 12.11.2 Shader Uniform Parameters

```cpp
// LightmapUniformShaderParameters.h

BEGIN_GLOBAL_SHADER_PARAMETER_STRUCT(FLightmapResourceCluster, ENGINE_API)
    SHADER_PARAMETER_TEXTURE(Texture2D, LightMapTexture)
    SHADER_PARAMETER_TEXTURE(Texture2D, SkyOcclusionTexture)
    SHADER_PARAMETER_TEXTURE(Texture2D, AOMaterialMaskTexture)
    SHADER_PARAMETER_TEXTURE(Texture2D, StaticShadowTexture)
    SHADER_PARAMETER_SAMPLER(SamplerState, LightMapSampler)
    SHADER_PARAMETER_SAMPLER(SamplerState, SkyOcclusionSampler)
    SHADER_PARAMETER_SAMPLER(SamplerState, AOMaterialMaskSampler)
    SHADER_PARAMETER_SAMPLER(SamplerState, StaticShadowTextureSampler)
END_GLOBAL_SHADER_PARAMETER_STRUCT()
```

### 12.11.3 Base Pass 中的 Lightmap 采样

在 Base Pass Shader 中，Lightmap 的 SH 系数被采样并与像素法线进行评估：

```hlsl
// LightMapRendering.h/cpp 中定义的 Shader 函数

/** 从 Lightmap 纹理采样并解码 SH 光照 */
float3 GetLightMapColorHQ(
    float2 LightmapUV0,    // UV = TexCoord * CoordinateScale + CoordinateBias
    float3 WorldNormal)
{
    // 采样 Lightmap 纹理 (2 张纹理各存储部分系数)
    float4 Lightmap0 = Texture2DSample(LightMapTexture0, LightMapSampler, LightmapUV0);
    float4 Lightmap1 = Texture2DSample(LightMapTexture1, LightMapSampler, LightmapUV0);

    // 反量化: Restored = Quantized * Scale + Add
    float3 SHCoeff0 = Lightmap0.rgb * ScaleVectors[0].rgb + AddVectors[0].rgb;
    float3 SHCoeff1 = Lightmap0.a   * ScaleVectors[1].rgb + AddVectors[1].rgb;
    float3 SHCoeff2 = Lightmap1.rgb * ScaleVectors[2].rgb + AddVectors[2].rgb;
    float3 SHCoeff3 = Lightmap1.a   * ScaleVectors[3].rgb + AddVectors[3].rgb;

    // SH 评估: 与法线方向的 SH 基函数做点积
    // SH_0 = 1/sqrt(4*PI)  (常数)
    // SH_1 = sqrt(3/(4*PI)) * N.y
    // SH_2 = sqrt(3/(4*PI)) * N.z
    // SH_3 = sqrt(3/(4*PI)) * N.x
    float3 Irradiance = SHCoeff0 * SH_Basis0
                       + SHCoeff1 * SH_Basis1(WorldNormal)
                       + SHCoeff2 * SH_Basis2(WorldNormal)
                       + SHCoeff3 * SH_Basis3(WorldNormal);

    // 确保非负
    Irradiance = max(0, Irradiance);

    return Irradiance;
}
```

这一计算过程极其轻量：每个像素仅需 2 次纹理采样和少量 ALU 操作即可获得方向性间接光照，这正是预烘焙的巨大优势。

### 12.11.4 FShadowMap2D

Shadow Map 的运行时结构与 Lightmap 类似：

```cpp
// ShadowMap.h

class FShadowMap2D : public FShadowMap
{
    /** 静态阴影纹理 */
    UShadowMapTexture2D* Texture;

    /** UV 变换 */
    FVector2D CoordinateScale;
    FVector2D CoordinateBias;

    /** 每个通道对应一个 Stationary Light 的阴影 */
    // R: Light 0, G: Light 1, B: Light 2, A: Light 3
    // 因此最多支持 4 个 Stationary Light 覆盖同一区域
    TArray<FGuid> LightGuids;
};
```

Stationary Light 的阴影信息存储在 Shadow Map 的各通道中（RGBA 最多 4 个灯光），在 Shader 中直接采样获得阴影因子。

---

## 12.12 GPU Lightmass 插件

### 12.12.1 概述

UE5 提供了实验性的 GPU Lightmass 插件（`Engine/Plugins/Experimental/GPULightmass/`），利用 GPU 硬件光线追踪（DXR/Vulkan RT）替代 CPU Embree 进行光照计算。

GPU Lightmass 的核心优势：
- 利用 GPU 的大规模并行性，烘焙速度比 CPU Lightmass 快 5-20 倍
- 渐进式预览（Progressive Preview）：可以实时查看烘焙进度
- 使用与 Runtime Renderer 相同的 RHI 和 Shader 基础设施

### 12.12.2 核心类结构

```cpp
// GPULightmass.h

class FGPULightmass : public IStaticLightingSystem
{
    /** 场景数据 */
    FScene* Scene;

    /** GPU 光线追踪管线 */
    FLightmapRayTracing RayTracing;

    /** GPU Irradiance Cache */
    FGPUIrradianceCache IrradianceCache;

    /** Lightmap 渲染管线（Tile-based） */
    FLightmapRenderer LightmapRenderer;

    /** 接口实现 */
    virtual void StartBuild() override;
    virtual bool IsRunning() override;
    virtual void Tick(float DeltaTime) override;

    /** 渐进式预览 */
    int32 CurrentSampleIndex;
    int32 TotalSamplesPerTexel;
};
```

### 12.12.3 Tile-Based 渲染管线

GPU Lightmass 使用 Tile-Based 方式处理 Lightmap：

```
1. 将所有待烘焙的 Lightmap 划分为固定大小的 Tile (如 64x64 texels)
2. GPU 每帧处理一批 Tile
3. 对每个 Tile 中的每个 Texel:
   a. 展开到世界空间位置/法线
   b. 发射 N 条 GPU Ray Tracing 射线
   c. 收集间接光照 (多次 Bounce)
   d. 累积到 SH 系数
4. 完成所有 Sample 后量化/压缩输出
```

```cpp
// LightmapRenderer.h

class FLightmapRenderer
{
    /** 待处理的 Tile 队列 */
    TQueue<FLightmapTileRequest> PendingTileRequests;

    /** 每帧处理的 Tile 批次 */
    int32 TilesPerFrame;

    /** 当前已完成的采样轮次 */
    int32 CurrentPassIndex;

    /** GPU 渲染一个 Tile 批次 */
    void RenderTileBatch(FRHICommandListImmediate& RHICmdList);
};
```

### 12.12.4 GPU 光线追踪

```cpp
// LightmapRayTracing.h/cpp

class FLightmapRayTracing
{
    /** RHI Ray Tracing 加速结构 */
    FRayTracingScene RayTracingScene;  // TLAS (Top-Level Acceleration Structure)

    /** Ray Generation Shader */
    FRayGenerationShaderRHIRef RayGenShader;

    /** Closest Hit / Any Hit / Miss Shaders */
    FRayTracingShaderTable ShaderTable;

    /** 构建 TLAS/BLAS */
    void BuildAccelerationStructures();

    /** 执行 GPU 光线追踪 */
    void DispatchRays(
        FRHICommandList& RHICmdList,
        const FLightmapTileRequest& TileRequest,
        int32 SampleIndex);
};
```

### 12.12.5 GPU vs CPU Lightmass 对比

| 特性 | CPU Lightmass | GPU Lightmass |
|------|--------------|--------------|
| 光线追踪 | Intel Embree (CPU) | DXR / Vulkan RT (GPU) |
| 分布式计算 | Swarm 多机分布式 | 仅单机 GPU |
| 渐进式预览 | 不支持 | 支持实时预览 |
| 间接光照算法 | Photon Mapping + Final Gather | Path Tracing |
| 材质支持 | 预渲染简化材质 | 完整 GPU 材质求值 |
| Irradiance Cache | CPU Octree | GPU 并行化 |
| 稳定性 | 生产级 (Production) | 实验性 (Experimental) |
| 适用硬件 | 任意 CPU | 需要 RTX GPU |

---

## 12.13 Importance Volumes 与配置

### 12.13.1 Lightmass Importance Volume

```cpp
// Engine/Source/Runtime/Engine/Classes/Lightmass/LightmassImportanceVolume.h

UCLASS()
class ALightmassImportanceVolume : public AVolume
{
    GENERATED_BODY()
    // 无额外属性 - 仅通过空间范围定义重要区域
};
```

`ALightmassImportanceVolume` 定义了 Lightmass 需要重点计算的空间区域。其影响包括：

1. **Photon 密度**：Importance Volume 内部的 Photon 发射密度远高于外部
2. **Volumetric Lightmap**：仅在 Importance Volume 内部生成体积光照数据
3. **Irradiance Cache**：Volume 内部使用更高精度的缓存参数

**最佳实践**：始终在可玩区域放置 Importance Volume，否则 Photon 会均匀分布在整个场景中，导致可玩区域光照质量不足。

### 12.13.2 Character Indirect Detail Volume

```cpp
// Engine/Source/Runtime/Engine/Classes/Lightmass/
//     LightmassCharacterIndirectDetailVolume.h

UCLASS()
class ALightmassCharacterIndirectDetailVolume : public AVolume
{
    GENERATED_BODY()
};
```

该 Volume 定义了角色活动区域，Lightmass 会在此区域内生成更高密度的 Volumetric Lightmap 采样点，以确保动态角色获得精确的间接光照。

### 12.13.3 Lightmass Portal

```cpp
UCLASS()
class ALightmassPortal : public AActor
{
    GENERATED_BODY()

    UPROPERTY()
    ULightmassPortalComponent* PortalComponent;
};
```

Lightmass Portal 用于标记室内场景中窗户/开口的位置，引导 Photon 和 Final Gather 射线从这些开口进入室内，提高室内间接光照的采样效率。

---

## 12.14 BaseLightmass.ini 配置参数

Lightmass 的计算参数由 `BaseLightmass.ini` 配置文件控制。以下是关键参数及其含义：

### 12.14.1 StaticLightingLevelScale 与质量等级

```ini
[DevOptions.StaticLighting]
; 场景尺度比例（影响各种距离阈值）
StaticLightingLevelScale=1.0

; Lightmap 纹理的最大尺寸
MaxLightmapSize=2048

; 是否使用 Embree 光线追踪
bUseEmbree=True
```

### 12.14.2 Photon Mapping 参数

```ini
[DevOptions.PhotonMapping]
; 每个光源发射的 Direct Photon 数量
NumDirectPhotonsToEmit=1000000

; 每个光源发射的 Indirect Photon 数量
NumIndirectPhotonsToEmit=5000000

; 间接光照 Bounce 次数（更多 Bounce = 更真实但更慢）
NumIndirectLightingBounces=3

; Photon 密度估计的搜索半径
DirectPhotonSearchDistance=200.0
IndirectPhotonSearchDistance=400.0

; K 近邻查询的 K 值
NumPhotonsToGather=100
```

### 12.14.3 Irradiance Cache 参数

```ini
[DevOptions.IrradianceCaching]
; 是否启用 Irradiance Caching
bUseIrradianceCaching=True

; 缓存记录的有效半径系数
RecordRadiusScale=1.0

; 最大缓存记录数
MaxRecords=500000

; 插值质量：更高值 = 更平滑但可能模糊
InterpolationMaxAngle=10.0

; Irradiance Gradient 是否启用
bUseIrradianceGradients=True
```

### 12.14.4 Final Gather 参数

```ini
[DevOptions.FinalGather]
; 每个 Texel 的 Final Gather 采样数量
; Production 质量通常使用 1024-4096
; Preview 质量使用 16-64
NumHemisphereSamples=1024

; Final Gather 射线的最大长度
MaxRayDistance=100000.0

; 是否使用 Stratified Sampling
bUseStratifiedSampling=True
```

### 12.14.5 Quality Presets（质量预设）

```ini
; Preview 质量 - 快速预览
[DevOptions.PreviewQuality]
NumDirectPhotonsToEmit=100000
NumIndirectPhotonsToEmit=500000
NumHemisphereSamples=16
NumIndirectLightingBounces=1

; Medium 质量
[DevOptions.MediumQuality]
NumDirectPhotonsToEmit=500000
NumIndirectPhotonsToEmit=2000000
NumHemisphereSamples=256
NumIndirectLightingBounces=2

; High 质量
[DevOptions.HighQuality]
NumDirectPhotonsToEmit=1000000
NumIndirectPhotonsToEmit=5000000
NumHemisphereSamples=1024
NumIndirectLightingBounces=3

; Production 质量 - 最终发布
[DevOptions.ProductionQuality]
NumDirectPhotonsToEmit=5000000
NumIndirectPhotonsToEmit=20000000
NumHemisphereSamples=4096
NumIndirectLightingBounces=100   ; 实际由 Russian Roulette 终止
```

---

## 12.15 完整烘焙流水线总结

将前述所有环节串联，完整的 Lightmass 烘焙流水线如下：

```
Phase 1: Scene Export (Editor 端)
├── FLightmassExporter 序列化场景数据
│   ├── 几何体 (StaticMesh, BSP, Landscape)
│   ├── 光源 (Directional, Point, Spot, Rect, Sky)
│   ├── 材质属性 (FLightmassRender 预渲染)
│   └── Importance Volumes
└── 通过 Swarm Channel 发送至 Lightmass 进程

Phase 2: Scene Import (Lightmass 端)
├── 反序列化场景数据
├── 构建 Aggregate Mesh (合并所有几何体)
└── 构建 Embree BVH 加速结构

Phase 3: Photon Mapping
├── 3a. Emit Direct Photons
│   ├── 从每个光源按重要性采样方向
│   ├── 光线追踪找到首次交点
│   └── 存储到 Direct Photon Map (Octree)
│
├── 3b. Build Direct Photon Map 空间索引
│
├── 3c. Emit Indirect Photons (多次 Bounce)
│   ├── 从 Direct Photon 位置开始弹射
│   ├── 根据 BRDF 采样新方向
│   ├── Russian Roulette 终止低能量路径
│   └── 存储到 Indirect Photon Maps (每 Bounce 一个 Octree)
│
└── 3d. Build Indirect Photon Maps

Phase 4: Irradiance Caching 初始化
├── 创建空的 TLightingCache Octree
└── 设置缓存参数 (半径、精度阈值等)

Phase 5: Per-Texel 光照计算
├── 遍历每个 Lightmap Texel
├── 5a. Direct Lighting
│   ├── 对每个光源计算直接光照
│   └── Shadow Ray 遮挡测试
│
├── 5b. Indirect Lighting (Final Gather)
│   ├── 检查 Irradiance Cache 是否有可用记录
│   ├── 如有 → 插值 (含梯度修正)
│   ├── 如无 → 执行完整 Final Gather
│   │   ├── Stratified Cosine-Weighted 半球采样
│   │   ├── 每条射线命中后查询 Photon Map 密度估计
│   │   ├── 累积 SH 编码的间接辐照度
│   │   └── 新建 Irradiance Cache 记录
│   └── 合并直接 + 间接光照
│
└── 5c. 存储 FGatheredLightSample

Phase 6: Volumetric Lightmap 计算
├── 在 Importance Volume 内构建自适应八叉树
├── 对每个体素执行 Final Gather (3阶 SH)
└── 构建 3D 纹理数据

Phase 7: 后处理与输出
├── 7a. 量化: float → uint8 (per-Lightmap Scale/Bias)
├── 7b. 压缩: zlib 压缩
├── 7c. 通过 Swarm Channel 发送结果
└── 7d. 调试数据输出 (可选)

Phase 8: Result Import (Editor 端)
├── FLightmassImporter 接收数据
├── 创建 FLightMap2D / FShadowMap2D 对象
├── Atlas 打包 (多 Mesh 合并到一张纹理)
├── 上传 GPU 纹理
├── 更新 Primitive Components 的 Lightmap 引用
└── 烘焙完成，更新 LightingBuildInfo
```

---

## 12.16 关键源文件索引

| 文件路径 | 职责描述 | 大致行数 |
|---------|---------|---------|
| `Programs/UnrealLightmass/Private/Lighting/LightingSystem.h` | 核心光照系统类声明 | ~500 |
| `Programs/UnrealLightmass/Private/Lighting/LightingSystem.cpp` | 光照计算主流程实现 | ~3000 |
| `Programs/UnrealLightmass/Private/Lighting/PhotonMapping.cpp` | Photon Mapping 完整实现 | ~2500 |
| `Programs/UnrealLightmass/Private/Lighting/LightingCache.h/cpp` | Irradiance Caching 实现 | ~1500 |
| `Programs/UnrealLightmass/Private/Lighting/FinalGather.cpp` | Final Gather 采样实现 | ~1000 |
| `Programs/UnrealLightmass/Private/Lighting/Radiosity.cpp` | Radiosity 间接光照 | ~800 |
| `Programs/UnrealLightmass/Private/Lighting/MonteCarlo.h` | Monte Carlo 采样工具函数 | ~200 |
| `Programs/UnrealLightmass/Private/Lighting/Collision.h/cpp` | 碰撞检测/k-DOP 树 | ~600 |
| `Programs/UnrealLightmass/Private/Lighting/Embree.h/cpp` | Intel Embree 封装 | ~800 |
| `Programs/UnrealLightmass/Private/Lighting/GatheredLightingSample.h` | SH 编码光照样本 | ~200 |
| `Programs/UnrealLightmass/Private/Lighting/LightmapData.h/cpp` | Lightmap 数据结构 | ~500 |
| `Programs/UnrealLightmass/Private/Lighting/AdaptiveVolumetricLightmap.cpp` | 自适应体积光照 | ~1200 |
| `Programs/UnrealLightmass/Private/ImportExport/` | 场景数据导入导出 | ~2000 |
| `Editor/UnrealEd/Private/Lightmass/Lightmass.h/cpp` | Editor 集成 (Exporter/Processor/Importer) | ~5000 |
| `Editor/UnrealEd/Private/Lightmass/LightmassRender.h/cpp` | 材质离线渲染 | ~1500 |
| `Runtime/Engine/Public/LightMap.h` | FLightMap2D 运行时数据 | ~400 |
| `Runtime/Engine/Public/ShadowMap.h` | FShadowMap2D 运行时数据 | ~300 |
| `Runtime/Engine/Public/StaticLighting.h` | 静态光照顶点/网格定义 | ~500 |
| `Runtime/Engine/Public/LightmapUniformShaderParameters.h` | GPU Shader 参数定义 | ~100 |
| `Runtime/Renderer/Private/LightMapRendering.h/cpp` | Base Pass Lightmap 采样 | ~800 |
| `Plugins/Experimental/GPULightmass/Source/GPULightmass.h/cpp` | GPU Lightmass 主系统 | ~2000 |
| `Plugins/Experimental/GPULightmass/Source/LightmapRenderer.h` | GPU Tile 渲染管线 | ~500 |
| `Plugins/Experimental/GPULightmass/Source/LightmapRayTracing.h/cpp` | GPU 光线追踪 | ~800 |
| `Plugins/Experimental/GPULightmass/Source/IrradianceCaching.h/cpp` | GPU 辐照度缓存 | ~600 |

---

## 12.17 设计哲学与工程权衡

### 12.17.1 为什么选择进程外架构

Lightmass 作为独立进程运行的设计决策体现了几个重要的工程考量：

1. **内存管理**：Photon Map 可能消耗数 GB 内存。独立进程在计算完成后释放全部内存，不会造成 Editor 内存碎片化。

2. **容错性**：光照计算涉及大量浮点运算和光线追踪，崩溃概率高于普通 Editor 操作。进程隔离确保 Lightmass 崩溃不会丢失用户在 Editor 中的工作。

3. **可扩展性**：通过 Swarm 系统，可以将烘焙任务分发到多台工作站。在大型项目中，一次 Production Quality 烘焙可能需要数小时，分布式计算可以大幅缩短时间。

### 12.17.2 SH 阶数选择的权衡

2 阶 SH（4 个系数）是在以下因素之间的权衡：
- **存储成本**：每 Texel 48 bytes（4 系数 x 3 RGB x 4 bytes），量化后仅 13 bytes
- **方向精度**：能表示基本的方向变化（如上方天光 vs 地面反射光），但无法表示锐利的方向变化
- **Shader 计算**：仅需 4 次乘加操作即可评估，对 GPU 性能影响极小

更高阶的 SH（如 3 阶 9 个系数）能提供更好的方向精度，但存储成本增加约 2.25 倍。Volumetric Lightmap 使用 3 阶 SH 是因为其需要表示全球方向（而非仅半球），且体积数据的密度通常远低于表面 Lightmap。

### 12.17.3 Photon Mapping vs Path Tracing

CPU Lightmass 选择 Photon Mapping + Final Gather 而非 Pure Path Tracing，原因在于：
- Photon Mapping 可以高效处理 Caustics（焦散）和复杂光路
- Irradiance Caching 可以显著减少 Final Gather 的计算量
- 在 CPU 上，Photon Mapping 的缓存利用率和并行效率较好

而 GPU Lightmass 则采用 Path Tracing 方案，因为 GPU 的大规模并行能力使得暴力 Path Tracing 变得可行，且实现更简洁、更容易利用硬件 RT 加速。

---

## 12.18 调试与诊断

### 12.18.1 Lightmap Density 视图

Editor 提供了 `Lightmap Density` 视图模式，将每个 Mesh 的 Lightmap Texel 密度可视化：
- **绿色**：密度适中
- **红色**：密度过高（浪费资源）
- **蓝色**：密度过低（可能出现光照走样）

### 12.18.2 调试输出

在 `BaseLightmass.ini` 中可以启用调试输出：

```ini
[DevOptions.StaticLighting]
; 输出 Photon Map 可视化数据
bVisualizePhotonMapping=True

; 输出 Irradiance Cache 可视化数据
bVisualizeIrradianceCache=True

; 详细日志等级 (0=最少, 5=最多)
StaticLightingVerbosity=3
```

这些调试数据通过 Swarm 的 `CYCHANNEL_DebugData` 通道传回 Editor，可以在专用的调试视图中查看。

### 12.18.3 常见问题诊断

| 问题 | 可能原因 | 解决方案 |
|------|---------|---------|
| 光照漏光（Light Leak） | Lightmap 分辨率过低 / 几何体缝隙 | 提高 Lightmap 分辨率 / 检查几何体密封性 |
| 接缝（Seam） | UV 展开不连续 / Atlas 边界 | 改善 UV Layout / 增加 Lightmap Padding |
| 噪声（Noise） | Final Gather 采样数不足 | 提高质量等级 / 增加 NumHemisphereSamples |
| 暗角（Dark Corners） | Photon 密度不足 / Importance Volume 缺失 | 添加 Importance Volume / 增加 Photon 数量 |
| 烘焙时间过长 | 场景过大 / 质量设置过高 | 优化 Lightmap 分辨率 / 使用分布式烘焙 / 使用 GPU Lightmass |

---

本节详细分析了 UE5 Lightmass 烘焙光照系统的完整源码架构，从 Editor 端的场景导出、Swarm 分布式通信，到 Lightmass 独立程序中的 Photon Mapping、Irradiance Caching、Final Gather 等核心算法，再到运行时的 Lightmap 数据结构和 Base Pass Shader 集成。Lightmass 体现了将计算密集型全局光照算法工程化落地的完整方案，其进程外架构、多级缓存策略、SH 编码压缩等设计在离线渲染系统中具有广泛的参考价值。
