# 第8.7章 Lumen 全局光照系统源码解析

> 本章基于 Unreal Engine 5.3-5.4 源码进行分析。Lumen 是 UE5 引入的全动态全局光照与反射系统，
> 无需预计算即可实现实时间接光照。本章将从源码层面深入剖析其架构设计、数据结构、
> 追踪策略、降噪管线以及与渲染主管线的集成方式。

---

## 8.7.1 Lumen 系统架构总览

### 设计目标

Lumen 的核心设计目标是在当代硬件（包括不支持硬件光线追踪的平台）上实现：

1. **完全动态的全局光照**——场景中任何物体、光源的移动都能在数帧内得到间接光照响应
2. **完全动态的反射**——无需预计算反射探针即可获得高质量镜面反射
3. **多级回退追踪策略**——Screen Trace → Software Ray Tracing (SDF) → Hardware Ray Tracing (HWRT)
4. **无限反弹间接光照**——通过 Radiosity 在 Surface Cache 上实现多次弹射

### 高层管线概览

```
+------------------------------------------------------------------+
|                    Lumen 全局光照管线总览                           |
+------------------------------------------------------------------+
|                                                                    |
|  [Scene Representation]                                           |
|    Mesh SDF ──┐                                                   |
|    Global SDF ─┤──> Lumen Scene ──> Surface Cache                 |
|    Mesh Cards ─┘        |              |                          |
|                         |              v                          |
|                         |     +-----------------+                 |
|                         |     | Direct Lighting |                 |
|                         |     | (Surface Cache)  |                |
|                         |     +-----------------+                 |
|                         |              |                          |
|                         v              v                          |
|              +------------------+  Radiosity                     |
|              | Tracing Methods  |  (Multi-bounce)                |
|              |                  |     |                           |
|              | Screen Trace     |     v                          |
|              | SDF Trace        |  Surface Cache                 |
|              | HWRT Trace       |  (Updated Radiance)            |
|              +------------------+     |                          |
|                    |                  |                           |
|                    v                  |                           |
|  +-----------------------------------+---+                       |
|  |        Screen Space Probes            |                       |
|  |  (Probe Placement, Radiance Inject,   |                       |
|  |   SH Encoding, Temporal Filter)       |                       |
|  +---------------------------------------+                       |
|                    |                                              |
|                    v                                              |
|  +-----------------------------------+                           |
|  |     Final Gather / Compositing    |                           |
|  |  Diffuse GI + Reflections         |                           |
|  |  ──> Deferred Shading Output      |                           |
|  +-----------------------------------+                           |
|                                                                    |
+------------------------------------------------------------------+
```

### 模块与源码目录结构

Lumen 的核心源码位于引擎渲染器模块中：

```
Engine/Source/Runtime/Renderer/Private/Lumen/
├── LumenScene.h / .cpp              // Lumen Scene 管理
├── LumenSceneData.h / .cpp          // FLumenSceneData 核心数据
├── LumenSceneRendering.cpp          // Scene 渲染入口
├── LumenMeshCards.h / .cpp          // Mesh Card 系统
├── LumenMeshSDFTracing.cpp          // Mesh SDF 追踪
├── LumenSurfaceCache.h / .cpp       // Surface Cache 管理
├── LumenSurfaceCacheFeedback.cpp    // Surface Cache 反馈系统
├── LumenScreenProbeGather.cpp       // Screen Space Probe GI
├── LumenScreenProbeTracing.cpp      // 探针追踪
├── LumenScreenProbeFiltering.cpp    // 探针滤波
├── LumenReflections.cpp             // Lumen Reflections
├── LumenReflectionTracing.cpp       // 反射追踪
├── LumenReflectionHardwareRayTracing.cpp  // HWRT 反射
├── LumenRadiosity.cpp               // Radiosity 系统
├── LumenRadiosityHardwareRayTracing.cpp   // HWRT Radiosity
├── LumenTracingUtils.h / .cpp       // 追踪工具函数
├── LumenTranslucencyVolumeLighting.cpp    // 半透明体积光
├── LumenVisualize.cpp               // 调试可视化
├── LumenHardwareRayTracingCommon.h        // HWRT 公共定义
└── LumenFrontLayerTranslucency.cpp        // 前层半透明

Engine/Source/Runtime/Renderer/Private/
├── DistanceFieldLightingShared.h    // SDF 共享定义
├── GlobalDistanceField.h / .cpp     // Global Distance Field
├── DistanceFieldObjectCulling.cpp   // SDF 对象剔除
└── MeshDistanceFieldData.h          // Mesh SDF 数据

Engine/Shaders/Private/Lumen/
├── LumenScreenProbeGather.usf       // 探针收集 Shader
├── LumenScreenProbeTracing.usf      // 探针追踪 Shader
├── LumenScreenProbeFiltering.usf    // 探针滤波 Shader
├── LumenReflections.usf             // 反射 Shader
├── LumenRadiosity.usf               // Radiosity Shader
├── LumenSurfaceCache*.usf           // Surface Cache 系列 Shader
├── LumenCardPixelShader.usf         // Card 渲染 Shader
├── LumenTracingCommon.ush           // 追踪公共头
├── LumenRadianceCacheCommon.ush     // Radiance Cache 公共头
└── LumenHardwareRayTracingCommon.ush // HWRT 公共头
```

### 核心入口函数

整个 Lumen 系统在每帧渲染中的入口点位于 `FDeferredShadingSceneRenderer::Render()` 中：

```cpp
// DeferredShadingRenderer.cpp
void FDeferredShadingSceneRenderer::Render(FRDGBuilder& GraphBuilder)
{
    // ... 前置工作 ...

    // 1. 更新 Lumen Scene
    BeginUpdateLumenScene(GraphBuilder, ...);

    // 2. 渲染直接光照到 Surface Cache
    RenderDirectLightingForLumenScene(GraphBuilder, ...);

    // 3. Lumen Radiosity (多弹射间接光)
    RenderRadiosityForLumenScene(GraphBuilder, ...);

    // 4. Screen Space Probe GI
    RenderLumenScreenProbeGather(GraphBuilder, ...);

    // 5. Lumen Reflections
    RenderLumenReflections(GraphBuilder, ...);

    // 6. 合成到最终光照缓冲区
    // ... 后续合成 ...
}
```

---

## 8.7.2 Lumen Scene

Lumen Scene 是 Lumen 系统的数据基础层，负责维护一个独立于主场景的轻量级场景表示，
用于全局光照追踪。它包含三个核心子系统：Signed Distance Field（SDF）表示、
Mesh Cards 以及 Surface Cache。

### 8.7.2.1 SDF（Signed Distance Field）表示

#### Mesh Distance Field

每个静态网格体在导入时会离线生成一个三维距离场体积纹理（Mesh Distance Field）。
该距离场存储了网格体表面到空间中每个采样点的有符号距离值。

**数据结构**：

```
// MeshDistanceFieldData.h
struct FDistanceFieldVolumeData
{
    // Mip 0 的体积数据（稀疏存储）
    TArray<uint8> StreamableMips;

    // 距离场的本地空间包围盒
    FBox LocalSpaceMeshBounds;

    // 体积纹理的分辨率
    FIntVector IndirectionDimensions;

    // 是否为双面几何体
    bool bMostlyTwoSided;
};
```

每个 Mesh SDF 使用砖块（Brick）结构进行稀疏存储，以减少内存占用：

```
+--------------------------------------+
|         Mesh SDF 稀疏存储结构          |
+--------------------------------------+
|                                      |
|  Indirection Texture (低分辨率)       |
|  ┌──┬──┬──┬──┐                       |
|  │00│01│02│03│  每个体素指向一个 Brick |
|  ├──┼──┼──┼──┤  或标记为空            |
|  │04│xx│06│07│  (xx = 无效/空)        |
|  ├──┼──┼──┼──┤                       |
|  │08│09│xx│11│                       |
|  └──┴──┴──┴──┘                       |
|       │                              |
|       v                              |
|  Brick Atlas (高分辨率 8x8x8 砖块)    |
|  ┌────────┬────────┬────────┐        |
|  │Brick 00│Brick 01│Brick 02│        |
|  │ 8x8x8  │ 8x8x8  │ 8x8x8 │        |
|  └────────┴────────┴────────┘        |
|  存储实际距离值 (SNORM 格式)           |
|                                      |
+--------------------------------------+
```

**源码路径**：
- `Engine/Source/Runtime/Engine/Private/MeshDistanceFieldData.cpp`
- `Engine/Source/Runtime/Renderer/Private/DistanceFieldLightingShared.h`

#### Global Distance Field

Global Distance Field（GDF）是将场景中所有 Mesh SDF 合并到一个全局低分辨率的距离场体积中，
覆盖摄像机周围一定范围。它用于远距离追踪以加速光线步进。

```cpp
// GlobalDistanceField.h
class FGlobalDistanceFieldInfo
{
public:
    // 4 级 Clipmap，覆盖不同距离范围
    // Clipmap 0: 最近 (高精度)
    // Clipmap 3: 最远 (低精度)
    FGlobalDistanceFieldClipmap Clipmaps[GMaxGlobalDistanceFieldClipmaps];

    // 页表纹理 (Page Table Texture)
    FRDGTextureRef PageAtlasTexture;
    FRDGTextureRef CoverAtlasTexture;
    FRDGTextureRef PageTableCombinedTexture;
    FRDGTextureRef MipTexture;
};
```

GDF 采用 Clipmap 结构，分为 4 级，每一级覆盖范围翻倍，分辨率减半：

```
+--------------------------------------------------+
|           Global Distance Field Clipmap            |
+--------------------------------------------------+
|                                                    |
|  ┌─────────────────────────────────────┐          |
|  │  Clipmap 3 (最远, ~200m)            │          |
|  │  ┌───────────────────────────┐      │          |
|  │  │  Clipmap 2 (~100m)        │      │          |
|  │  │  ┌───────────────────┐    │      │          |
|  │  │  │  Clipmap 1 (~50m) │    │      │          |
|  │  │  │  ┌───────────┐    │    │      │          |
|  │  │  │  │ Clipmap 0  │    │    │      │          |
|  │  │  │  │  (~25m)    │    │    │      │          |
|  │  │  │  │  Camera *  │    │    │      │          |
|  │  │  │  └───────────┘    │    │      │          |
|  │  │  └───────────────────┘    │      │          |
|  │  └───────────────────────────┘      │          |
|  └─────────────────────────────────────┘          |
|                                                    |
|  每级使用页表(Page Table)实现稀疏存储               |
|  Page Atlas: 实际存储距离值的砖块                    |
|  Cover Atlas: 存储覆盖信息                          |
+--------------------------------------------------+
```

**更新策略**：GDF 每帧增量更新，只重新合并发生变化的区域。

```cpp
// GlobalDistanceField.cpp
void UpdateGlobalDistanceFieldVolume(
    FRDGBuilder& GraphBuilder,
    ...
    FGlobalDistanceFieldInfo& GlobalDistanceFieldInfo)
{
    // 1. 确定哪些 Clipmap 需要更新
    // 2. 收集有变化的 Mesh SDF 对象
    // 3. 合并到 Page Atlas
    // 4. 生成 Mip Chain 用于加速采样
}
```

**源码路径**：
- `Engine/Source/Runtime/Renderer/Private/GlobalDistanceField.cpp`
- `Engine/Source/Runtime/Renderer/Private/GlobalDistanceField.h`

### 8.7.2.2 Mesh Cards 与 Surface Cache

#### Mesh Cards

Mesh Cards 是 Lumen 用来表示物体表面的轻量级结构。每个网格体会生成若干张"卡片"（Card），
每张卡片对应物体的一个面（类似于六个轴对齐方向的投影），用于捕获该面的表面属性和光照信息。

```cpp
// LumenMeshCards.h
struct FLumenCard
{
    // Card 在世界空间中的朝向 (6 个轴对齐方向之一)
    // +X, -X, +Y, -Y, +Z, -Z
    uint8 AxisAlignedDirectionIndex;

    // Card 在 Lumen Scene 中的索引
    int32 IndexInLumenScene;

    // Card 对应的 Surface Cache Atlas 中的位置
    FIntPoint AtlasAllocation;
    FIntPoint AtlasSize;

    // Card 的世界空间变换
    FMatrix44f WorldToLocalRotation;
    FVector3f LocalExtent;
    FVector3f Origin;

    // 是否需要更新
    bool bVisible;

    // 所属的 Mesh Cards 索引
    int32 MeshCardsIndex;
};
```

**Card 生成流程**：

```
+-----------------------------------------------+
|          Mesh Card 生成流程                      |
+-----------------------------------------------+
|                                                 |
|  1. 导入静态网格体                                |
|     ↓                                           |
|  2. 对网格体的三角形按法线方向分组                   |
|     ↓                                           |
|  3. 计算每组三角形的包围盒                          |
|     ↓                                           |
|  4. 对每个主要朝向生成一张 Card                     |
|     (最多 6 张, 对应 ±X, ±Y, ±Z)                 |
|     ↓                                           |
|  5. 细分大面积 Card (LOD 策略)                    |
|     ↓                                           |
|  6. 存储到 FLumenMeshCards 中                    |
|                                                 |
+-----------------------------------------------+
```

```cpp
// LumenMeshCards.h
struct FLumenMeshCards
{
    // 该网格体的所有 Card
    TArray<FLumenCard> Cards;

    // 本地空间包围盒
    FBox LocalBounds;

    // 是否远场对象
    bool bFarField;

    // 所需的最大 Surface Cache 分辨率
    int32 MaxSurfaceCacheResolution;
};
```

#### Surface Cache

Surface Cache 是一个 Atlas 纹理集合，存储场景中所有可见 Card 的表面属性和光照结果。
它是 Lumen 全局光照的核心数据结构——所有追踪操作最终都是从 Surface Cache 中采样辐射度。

```
+--------------------------------------------------------+
|              Surface Cache Atlas 结构                     |
+--------------------------------------------------------+
|                                                          |
|  ┌─────────────────────────────────────────────┐        |
|  │         Albedo Atlas (RGBA8)                 │        |
|  │  ┌────┬────┬──────┬───┐                     │        |
|  │  │Card│Card│Card  │...│                     │        |
|  │  │ 0  │ 1  │  2   │   │                     │        |
|  │  ├────┼────┼──────┤   │                     │        |
|  │  │Card│Card│      │   │                     │        |
|  │  │ 3  │ 4  │ ...  │   │                     │        |
|  │  └────┴────┴──────┴───┘                     │        |
|  └─────────────────────────────────────────────┘        |
|                                                          |
|  ┌─────────────────────────────────────────────┐        |
|  │         Normal Atlas (RG8, Octahedral)       │        |
|  │         (同样的 Atlas 布局)                    │        |
|  └─────────────────────────────────────────────┘        |
|                                                          |
|  ┌─────────────────────────────────────────────┐        |
|  │         Emissive Atlas (R11G11B10F)          │        |
|  └─────────────────────────────────────────────┘        |
|                                                          |
|  ┌─────────────────────────────────────────────┐        |
|  │         Depth Atlas (R16F)                   │        |
|  └─────────────────────────────────────────────┘        |
|                                                          |
|  ┌─────────────────────────────────────────────┐        |
|  │    Final Lighting Atlas (R11G11B10F)         │        |
|  │    = Direct + Indirect Lighting              │        |
|  │    (Radiosity 多弹射结果也存储在这里)           │        |
|  └─────────────────────────────────────────────┘        |
|                                                          |
+--------------------------------------------------------+
```

```cpp
// LumenSurfaceCache.h
class FLumenSurfaceCacheAllocator
{
    // Atlas 纹理分配器, 使用二维装箱算法
    // 为每个可见 Card 分配 Atlas 空间
    FTextureLayout PhysicalAtlasLayout;

    // Atlas 纹理尺寸
    FIntPoint PhysicalAtlasSize;
};

struct FLumenSurfaceCacheContext
{
    // Surface Cache Atlas 纹理
    FRDGTextureRef AlbedoAtlas;
    FRDGTextureRef NormalAtlas;
    FRDGTextureRef EmissiveAtlas;
    FRDGTextureRef DepthAtlas;

    // 最终光照 Atlas
    FRDGTextureRef FinalLightingAtlas;

    // Radiosity 相关 Atlas
    FRDGTextureRef RadiosityNumFramesAccumulatedAtlas;
    FRDGTextureRef IndirectLightingAtlas;
};
```

**Surface Cache 更新流程**：

```cpp
// LumenSurfaceCache.cpp
void FDeferredShadingSceneRenderer::UpdateLumenSurfaceCacheAtlas(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FLumenSceneData& LumenSceneData)
{
    // 1. 确定需要重新捕获的 Card (基于反馈系统)
    //    - 新进入视野的 Card
    //    - 材质发生变化的 Card
    //    - 分辨率需要调整的 Card

    // 2. 重新渲染这些 Card 的材质属性
    //    - 使用简化的 Nanite 光栅化流程渲染 Card
    //    - 输出 Albedo, Normal, Emissive, Depth

    // 3. 直接光照渲染
    //    - 对每个活跃 Card 计算直接光照
    //    - 结果存入 Direct Lighting Atlas
}
```

### 8.7.2.3 Lumen Scene 数据更新

`FLumenSceneData` 是 Lumen Scene 的核心数据管理类：

```cpp
// LumenSceneData.h
class FLumenSceneData
{
public:
    // ---------- Mesh Cards ----------
    // 所有注册的 Mesh Cards
    TSparseArray<FLumenMeshCards> MeshCards;

    // 所有注册的 Card
    TSparseArray<FLumenCard> Cards;

    // ---------- Primitive 映射 ----------
    // 引擎 PrimitiveIndex -> Lumen MeshCards Index
    TArray<int32> PrimitivesToMeshCards;

    // ---------- Surface Cache ----------
    // Atlas 分配器
    FLumenSurfaceCacheAllocator SurfaceCacheAllocator;

    // 需要重新捕获的 Card 队列
    TArray<int32> CardIndicesToUpdateSurfaceCache;

    // ---------- 距离场数据 ----------
    // 供 SDF 追踪使用的对象列表
    TArray<FLumenSdfObjectData> SceneSdfObjectData;

    // ---------- 更新逻辑 ----------
    void AddPrimitive(const FPrimitiveSceneInfo& PrimitiveSceneInfo);
    void RemovePrimitive(const FPrimitiveSceneInfo& PrimitiveSceneInfo);
    void UpdatePrimitiveTransform(const FPrimitiveSceneInfo& PrimitiveSceneInfo);

    // 每帧更新入口
    void UpdateScene(FRDGBuilder& GraphBuilder);
};
```

每帧更新的完整流程：

```
+--------------------------------------------------+
|        Lumen Scene 每帧更新流程                     |
+--------------------------------------------------+
|                                                    |
|  Frame N:                                          |
|  ┌──────────────────────────────────┐             |
|  │ 1. ProcessPendingUpdates()       │             |
|  │    - 处理新增/移除的 Primitive     │             |
|  │    - 更新变换矩阵                  │             |
|  │    - 注册/注销 Mesh Cards         │             |
|  └──────────────┬───────────────────┘             |
|                 │                                  |
|                 v                                  |
|  ┌──────────────────────────────────┐             |
|  │ 2. UpdateSurfaceCacheAllocation()│             |
|  │    - 基于反馈重新分配 Atlas 空间   │             |
|  │    - 淘汰不可见的 Card            │             |
|  │    - 为新 Card 分配空间           │             |
|  └──────────────┬───────────────────┘             |
|                 │                                  |
|                 v                                  |
|  ┌──────────────────────────────────┐             |
|  │ 3. CaptureSurfaceCache()         │             |
|  │    - 使用 Nanite 渲染 Card 材质   │             |
|  │    - 多帧摊销: 每帧只更新部分 Card │             |
|  └──────────────┬───────────────────┘             |
|                 │                                  |
|                 v                                  |
|  ┌──────────────────────────────────┐             |
|  │ 4. RenderDirectLighting()        │             |
|  │    - 对每个光源渲染直接光照到 Card  │             |
|  │    - 支持阴影 (VSM / Ray Traced)  │             |
|  └──────────────┬───────────────────┘             |
|                 │                                  |
|                 v                                  |
|  ┌──────────────────────────────────┐             |
|  │ 5. Update Global Distance Field  │             |
|  │    - 增量合并变化的 Mesh SDF       │             |
|  │    - 更新 Clipmap 页表            │             |
|  └──────────────────────────────────┘             |
|                                                    |
+--------------------------------------------------+
```

**Surface Cache 反馈机制**：

Surface Cache 使用一个反馈缓冲区来追踪哪些 Card 当前被追踪光线命中，
从而动态调整 Card 在 Atlas 中的分辨率。

```cpp
// LumenSurfaceCacheFeedback.cpp
void ProcessLumenSurfaceCacheFeedback(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FLumenSceneData& LumenSceneData)
{
    // 1. GPU 回读: 从 Feedback Buffer 获取命中信息
    // 2. 分析每个 Card 的命中频率和请求的 Mip Level
    // 3. 提高频繁命中 Card 的分辨率
    // 4. 降低长期未命中 Card 的分辨率
    // 5. 淘汰完全不可见的 Card
}
```

**源码路径**：
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenSceneData.h`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenSceneData.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenScene.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenSurfaceCache.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenSurfaceCacheFeedback.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenMeshCards.cpp`

---

## 8.7.3 Screen Space Probe GI（屏幕空间探针全局光照）

Screen Space Probe GI 是 Lumen 漫反射全局光照的核心算法。它在屏幕空间放置探针（Probe），
每个探针向各方向追踪光线采样入射辐射度，然后通过插值将光照结果传播到每个像素。

### 8.7.3.1 探针放置策略

#### 均匀网格放置

探针在屏幕空间以均匀网格方式放置，默认间隔为 16 像素（可通过 CVar 调整）：

```cpp
// LumenScreenProbeGather.cpp
const int32 ScreenProbeDownsampleFactor = CVarLumenScreenProbeGatherDownsampleFactor.GetValueOnRenderThread();
// 默认值 = 16, 即每 16x16 像素块放一个探针
```

```
+--------------------------------------------------+
|        Screen Space Probe 放置示意图               |
+--------------------------------------------------+
|                                                    |
|  屏幕空间 (1920x1080 示例):                         |
|  每 16x16 像素一个探针 → 120x68 = 8160 个探针       |
|                                                    |
|  ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐               |
|  │ P│ P│ P│ P│ P│ P│ P│ P│ P│ P│  ...           |
|  ├──┼──┼──┼──┼──┼──┼──┼──┼──┼──┤               |
|  │ P│ P│ P│ P│ P│ P│ P│ P│ P│ P│  ...           |
|  ├──┼──┼──┼──┼──┼──┼──┼──┼──┼──┤               |
|  │ P│ P│ P│ P│ P│ P│ P│ P│ P│ P│  ...           |
|  └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘               |
|                                                    |
|  P = Screen Probe                                  |
|  每个 P 对应一个 16x16 像素的区域                     |
|  探针位置取该区域内深度最具代表性的像素               |
|                                                    |
+--------------------------------------------------+
```

#### 自适应探针放置

对于深度不连续区域（例如物体边缘），额外放置自适应探针以减少光照泄漏：

```cpp
// LumenScreenProbeGather.cpp
void PlaceAdaptiveProbes(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FScreenProbeParameters& ScreenProbeParameters)
{
    // 1. 分析每个 Tile 中的深度变化
    // 2. 在深度不连续处额外放置探针
    // 3. 自适应探针存储在独立的缓冲区中
    // 4. 最终追踪时同时处理均匀和自适应探针
}
```

```
+--------------------------------------------------+
|        自适应探针放置示意                            |
+--------------------------------------------------+
|                                                    |
|  ┌────────────────────────────┐                   |
|  │     ·     ·     ·     ·   │ · = 均匀探针       |
|  │                            │ * = 自适应探针     |
|  │     ·     ·  *  ·     ·   │                    |
|  │              ╱             │                    |
|  │     ·     · ╱*  ·     ·   │  ╱ = 物体边缘      |
|  │            ╱               │  (深度不连续)       |
|  │     ·    *╱  ·     ·     ·│                    |
|  │          ╱                 │                    |
|  │     ·   ╱·     ·     ·   │                    |
|  └────────────────────────────┘                   |
|                                                    |
+--------------------------------------------------+
```

### 8.7.3.2 Radiance 注入与球谐编码

#### 探针追踪

每个探针使用八面体映射（Octahedral Mapping）存储各方向的辐射度。
追踪使用分层回退策略：

```
+--------------------------------------------------+
|          探针追踪回退策略                            |
+--------------------------------------------------+
|                                                    |
|  对于探针的每条射线:                                 |
|                                                    |
|  Step 1: Screen Space Trace (屏幕空间追踪)         |
|    - 在 HZB (Hierarchical Z Buffer) 上进行         |
|    - 成本最低，但只能追踪屏幕内可见表面               |
|    - 命中 → 采样 Scene Color                       |
|    ↓ (未命中)                                      |
|                                                    |
|  Step 2: Software Ray Tracing (SDF 追踪)           |
|    - 在 Mesh SDF / Global SDF 上进行球步进          |
|    - 命中 → 采样 Surface Cache                     |
|    ↓ (未命中)                                      |
|                                                    |
|  Step 3: Hardware Ray Tracing (可选, HWRT)         |
|    - 使用 DXR / Vulkan RT 硬件加速                 |
|    - 命中 → 采样 Surface Cache 或直接着色           |
|    ↓ (未命中)                                      |
|                                                    |
|  Step 4: 采样远场 (Distant Scene / Sky Light)      |
|    - 使用天空光或远场 Cubemap                       |
|                                                    |
+--------------------------------------------------+
```

```cpp
// LumenScreenProbeTracing.cpp
void TraceLumenScreenProbes(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FScreenProbeParameters& ScreenProbeParameters,
    FLumenSceneData& LumenSceneData)
{
    // Phase 1: Screen Trace
    {
        FScreenProbeTraceScreenTexturesCS::FParameters* PassParameters = ...;
        // 使用 HZB 进行屏幕空间光线步进
        // 输出: TraceRadiance, TraceHit 纹理
    }

    // Phase 2: SDF Trace (对 Screen Trace 未命中的射线)
    if (Lumen::UseSoftwareRayTracing())
    {
        // Mesh SDF 追踪 (近距离, 高精度)
        TraceMeshSDFs(GraphBuilder, ...);

        // Global SDF 追踪 (远距离, 低精度)
        TraceGlobalSDF(GraphBuilder, ...);

        // 命中后从 Surface Cache 采样辐射度
        SampleSurfaceCache(GraphBuilder, ...);
    }

    // Phase 3: HWRT (如果启用且 Phase 2 仍有未命中)
    if (Lumen::UseHardwareRayTracing())
    {
        TraceHardwareRays(GraphBuilder, ...);
    }
}
```

#### SDF 球步进（Sphere Tracing）

SDF 追踪的核心算法是球步进（Sphere Marching）：

```
+--------------------------------------------------+
|           SDF Sphere Tracing 原理                  |
+--------------------------------------------------+
|                                                    |
|  从探针位置 P 沿方向 d 发射射线:                     |
|                                                    |
|  P ───●────────●──────●───●──●─●→ Hit!           |
|       s0       s1     s2  s3 s4                   |
|                                                    |
|  在每个步进点 si:                                   |
|    1. 采样 SDF 值 dist = SDF(si)                  |
|    2. 如果 dist < threshold → 命中表面             |
|    3. 否则沿射线方向前进 dist 距离                   |
|       (SDF 值保证这段距离内不会穿过表面)             |
|                                                    |
|  近距离: 使用 Mesh SDF (精度高, 范围小)             |
|  远距离: 使用 Global SDF (精度低, 范围大)           |
|                                                    |
|  ┌─────────────────────────────────────┐          |
|  │  /// 伪代码 ///                      │          |
|  │  float t = 0;                       │          |
|  │  for (int i = 0; i < MaxSteps; i++) │          |
|  │  {                                  │          |
|  │    float3 pos = origin + dir * t;   │          |
|  │    float dist = SampleSDF(pos);     │          |
|  │    if (dist < HitThreshold)         │          |
|  │      return HIT;                    │          |
|  │    t += dist;                       │          |
|  │    if (t > MaxDistance)             │          |
|  │      return MISS;                   │          |
|  │  }                                  │          |
|  └─────────────────────────────────────┘          |
+--------------------------------------------------+
```

#### 球谐编码（Spherical Harmonics）

追踪得到的辐射度存储为球谐系数（SH）。Lumen 使用 2 阶（L1）球谐，共 4 个系数（3 个通道共 12 个浮点值），
用于紧凑地表示低频方向性光照分布：

```cpp
// Shader 侧 (LumenScreenProbeGather.usf)
// 每个探针存储 3 阶球谐 (实际使用 2 阶 / L1)
// L0: 1 个系数 (均匀分量)
// L1: 3 个系数 (方向分量)
// 共 4 个系数 x 3 通道(RGB) = 12 floats

struct FScreenProbeSHCoefficients
{
    float4 R;  // R 通道的 L0, L1x, L1y, L1z
    float4 G;  // G 通道的 L0, L1x, L1y, L1z
    float4 B;  // B 通道的 L0, L1x, L1y, L1z
};
```

```
+--------------------------------------------------+
|          探针 Radiance → SH 编码流程                |
+--------------------------------------------------+
|                                                    |
|  1. 八面体映射存储各方向辐射度                        |
|     ┌──────────┐                                   |
|     │  ╱╲  ╱╲  │  Octahedral Map                  |
|     │ ╱  ╲╱  ╲ │  分辨率: 8x8 或 16x16            |
|     │╱   ╱╲   ╲│  每个 texel 对应一个追踪方向        |
|     │╲  ╱  ╲  ╱│                                   |
|     │ ╲╱    ╲╱ │                                   |
|     └──────────┘                                   |
|          │                                         |
|          v                                         |
|  2. 对各方向辐射度进行球谐投影                        |
|     SH_coeff += radiance(dir) * SH_basis(dir)     |
|          │                                         |
|          v                                         |
|  3. 输出 L1 球谐系数 (4 floats x RGB)              |
|     用于后续插值和光照重建                            |
|                                                    |
+--------------------------------------------------+
```

### 8.7.3.3 时域滤波与降噪

由于每个探针每帧追踪的射线数量有限（通常 64-256 条），结果包含明显噪点。
Lumen 使用多阶段滤波来消除噪声：

```
+--------------------------------------------------+
|          Screen Probe 降噪管线                      |
+--------------------------------------------------+
|                                                    |
|  Stage 1: 空间滤波 (Spatial Filter)                |
|  ┌──────────────────────────────────┐             |
|  │  在探针的八面体映射上进行空间滤波    │             |
|  │  使用相邻方向的辐射度平滑当前方向    │             |
|  │  保留方向性信息, 减少高频噪声       │             |
|  └──────────────┬───────────────────┘             |
|                 │                                  |
|                 v                                  |
|  Stage 2: 时域滤波 (Temporal Filter)               |
|  ┌──────────────────────────────────┐             |
|  │  将当前帧结果与历史帧结果混合       │             |
|  │  使用 Reprojection 追踪历史对应   │             |
|  │  动态调整混合权重:                  │             |
|  │  - 静态场景: 高历史权重 (~0.95)    │             |
|  │  - 动态场景: 低历史权重 (~0.5)     │             |
|  │  - 遮挡变化: 降低历史权重           │             |
|  └──────────────┬───────────────────┘             |
|                 │                                  |
|                 v                                  |
|  Stage 3: SH 转换与空间插值                         |
|  ┌──────────────────────────────────┐             |
|  │  将滤波后的辐射度编码为 SH         │             |
|  │  在像素级别对相邻探针进行插值       │             |
|  │  考虑深度和法线的相似性权重         │             |
|  └──────────────────────────────────┘             |
|                                                    |
+--------------------------------------------------+
```

```cpp
// LumenScreenProbeFiltering.cpp
void FilterLumenScreenProbes(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FScreenProbeParameters& ScreenProbeParameters)
{
    // 1. Spatial Filter Pass
    //    对每个探针的 octahedral map 进行空间模糊
    {
        FScreenProbeFilterCS::FParameters* PassParameters = ...;
        PassParameters->SpatialFilterMaxRadianceHitAngle = ...;
        // Dispatch: ProbeCountX * ProbeCountY
    }

    // 2. Temporal Accumulation Pass
    //    与历史帧探针数据混合
    {
        FScreenProbeTemporalAccumulationCS::FParameters* PassParameters = ...;
        PassParameters->HistoryScreenProbeRadiance = ...;
        PassParameters->TemporalAlpha = ...;
        // 使用运动向量进行重投影
    }

    // 3. Convert to SH
    //    将 octahedral 辐射度转换为 SH 系数
    {
        FScreenProbeConvertToSHCS::FParameters* PassParameters = ...;
        // 输出: ScreenProbeSHBuffer
    }
}
```

### 8.7.3.4 最终光照合成

最终需要将探针的光照结果插值到每个像素上：

```cpp
// LumenScreenProbeGather.cpp
void InterpolateAndIntegrate(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FScreenProbeParameters& ScreenProbeParameters,
    FRDGTextureRef DiffuseIndirectOutput)
{
    // 对每个全分辨率像素:
    // 1. 找到最近的 4 个 (2x2) 探针
    // 2. 计算双线性插值权重
    // 3. 根据深度差和法线差调整权重 (避免光照泄漏)
    // 4. 对 SH 系数进行加权混合
    // 5. 用混合后的 SH 与像素法线点积, 得到入射辐射度
    // 6. 乘以 Albedo 得到最终漫反射间接光照
}
```

```
+--------------------------------------------------+
|        探针到像素的插值示意                          |
+--------------------------------------------------+
|                                                    |
|  ┌────────────────────────┐                       |
|  │ P00          P10       │  P = 探针位置          |
|  │   ·            ·       │  x = 当前像素          |
|  │                        │                       |
|  │         x              │  插值权重:             |
|  │                        │  w00 = (1-u)(1-v)     |
|  │   ·            ·       │  w10 = u(1-v)         |
|  │ P01          P11       │  w01 = (1-u)v         |
|  └────────────────────────┘  w11 = uv             |
|                                                    |
|  额外权重调整:                                      |
|  - depth_weight = exp(-|Z_probe - Z_pixel| / σ)   |
|  - normal_weight = max(0, dot(N_probe, N_pixel))  |
|  - 最终权重 = bilinear_w * depth_w * normal_w     |
|                                                    |
+--------------------------------------------------+
```

**源码路径**：
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenScreenProbeGather.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenScreenProbeTracing.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenScreenProbeFiltering.cpp`
- `Engine/Shaders/Private/Lumen/LumenScreenProbeGather.usf`
- `Engine/Shaders/Private/Lumen/LumenScreenProbeTracing.usf`
- `Engine/Shaders/Private/Lumen/LumenScreenProbeFiltering.usf`

---

## 8.7.4 Lumen Reflections（反射系统）

Lumen Reflections 提供全动态镜面反射，替代传统的预计算反射探针和 SSR。
与漫反射 GI 类似，反射也使用分层追踪策略，但对精度要求更高。

### 8.7.4.1 反射追踪策略

反射追踪在屏幕空间逐像素进行。对于每个需要反射的像素，
根据表面粗糙度和反射方向生成一条或多条反射光线：

```cpp
// LumenReflections.cpp
void RenderLumenReflections(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FSceneTextures& SceneTextures,
    FLumenSceneData& LumenSceneData,
    FRDGTextureRef& ReflectionsOutput)
{
    // 1. 生成反射光线
    //    - 对低粗糙度表面: 单一镜面反射方向
    //    - 对高粗糙度表面: 基于 GGX BRDF 重要性采样多条光线

    // 2. 分层追踪
    TraceReflections(GraphBuilder, View, ...);

    // 3. 时域滤波与降噪
    FilterReflections(GraphBuilder, View, ...);

    // 4. 输出反射纹理
    ComposeReflections(GraphBuilder, View, ...);
}
```

### 8.7.4.2 Screen Trace -> SDF Trace -> HWRT 回退

反射追踪使用与漫反射相同的三级回退策略，但参数不同：

```
+----------------------------------------------------------+
|           Lumen Reflections 追踪管线                       |
+----------------------------------------------------------+
|                                                            |
|  对每个反射像素:                                            |
|                                                            |
|  ┌──────────────────────────────────────────────┐         |
|  │ 1. Screen Space Trace                         │         |
|  │    - 在 HZB 上进行屏幕空间光线步进              │         |
|  │    - 对于光滑表面效果最好                       │         |
|  │    - 步进步数: 由 r.Lumen.Reflections          │         |
|  │      .ScreenTraces.MaxIterations 控制           │         |
|  │    命中 → 采样 Scene Color (带去噪)             │         |
|  └────────────────┬─────────────────────────────┘         |
|                   │ Miss                                   |
|                   v                                        |
|  ┌──────────────────────────────────────────────┐         |
|  │ 2. Surface Cache Trace (SDF)                  │         |
|  │    - 使用 Mesh SDF 追踪近距离反射              │         |
|  │    - 命中后从 Surface Cache 采样辐射度         │         |
|  │    - 对于 Rough 表面使用 Cone Trace 近似       │         |
|  │      (锥形追踪, 随距离增大采样范围)             │         |
|  │    - 远距离回退到 Global SDF                   │         |
|  └────────────────┬─────────────────────────────┘         |
|                   │ Miss                                   |
|                   v                                        |
|  ┌──────────────────────────────────────────────┐         |
|  │ 3. Hardware Ray Tracing (可选)                │         |
|  │    - 使用 DXR 1.1 Inline Ray Tracing         │         |
|  │    - 最高精度, 但性能开销大                    │         |
|  │    - 命中后可选择:                             │         |
|  │      a) 采样 Surface Cache (快速)             │         |
|  │      b) 完整材质求值 (质量最高)                │         |
|  └────────────────┬─────────────────────────────┘         |
|                   │ Miss                                   |
|                   v                                        |
|  ┌──────────────────────────────────────────────┐         |
|  │ 4. 远场 / 天空光                              │         |
|  │    - 采样 Sky Light Cubemap                   │         |
|  │    - 或远场 Surface Cache                     │         |
|  └──────────────────────────────────────────────┘         |
|                                                            |
+----------------------------------------------------------+
```

**反射光线生成**：

```cpp
// LumenReflectionTracing.cpp
void GenerateReflectionRays(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FReflectionTraceParameters& TraceParameters)
{
    // 根据粗糙度决定采样策略:
    // Roughness < RoughnessFadeLength:
    //   → 完美镜面反射 (单条光线)
    // Roughness >= RoughnessFadeLength:
    //   → GGX 重要性采样 (多条光线, 但通过时域累积摊销)
    //
    // 光线方向 = reflect(ViewDir, Normal) + GGX_perturbation
    // GGX_perturbation 强度随粗糙度增加
}
```

#### SDF Cone Tracing

对于粗糙表面的反射，Lumen 使用锥形追踪（Cone Tracing）来近似光泽反射的面积效果：

```
+--------------------------------------------------+
|           SDF Cone Tracing 示意                    |
+--------------------------------------------------+
|                                                    |
|  反射光线从表面点出发:                               |
|                                                    |
|  光滑表面 (低 Roughness):                           |
|       ──────────────────────→ 细锥/射线            |
|                                                    |
|  粗糙表面 (高 Roughness):                           |
|          ╱‾‾‾‾‾‾‾‾‾‾‾‾‾‾╲                        |
|       ──╱────────────────────╲→ 宽锥              |
|         ╲────────────────────╱                     |
|          ╲______________╱                          |
|                                                    |
|  锥形追踪在 SDF 上的实现:                            |
|  - 随步进距离 t 增大, 采样范围增大                    |
|  - cone_radius = t * tan(cone_angle)              |
|  - 在 Global SDF 的 Mip 层级上采样                  |
|  - Mip Level = log2(cone_radius / voxel_size)     |
|                                                    |
+--------------------------------------------------+
```

### 8.7.4.3 反射降噪与时域积累

由于反射每帧只追踪少量光线（甚至每像素一条），需要强力的降噪：

```cpp
// LumenReflections.cpp -> FilterReflections
void FilterLumenReflections(
    FRDGBuilder& GraphBuilder,
    const FViewInfo& View,
    FReflectionTraceParameters& TraceParameters,
    FRDGTextureRef& FilteredReflections)
{
    // 1. Spatial Filter (空间滤波)
    //    - 使用双边滤波器
    //    - 权重依据: 深度差, 法线差, 粗糙度差
    //    - 滤波半径随粗糙度增大

    // 2. Temporal Accumulation (时域积累)
    //    - 使用运动向量重投影历史帧反射
    //    - 使用 Neighborhood Clamping 防止鬼影
    //    - 累积帧数跟踪: 新出现区域权重低

    // 3. Bilateral Cleanup (双边清理)
    //    - 最终的轻度双边滤波消除残留噪点
}
```

```
+--------------------------------------------------+
|        反射降噪管线                                  |
+--------------------------------------------------+
|                                                    |
|  Raw Trace Result (嘈杂)                           |
|  ┌────────────┐                                   |
|  │ ░▒░█▒░▓▒█░ │                                   |
|  │ ▒░▓░▒█░░▒▓ │                                   |
|  └──────┬─────┘                                   |
|         v                                          |
|  Spatial Filter (空间模糊)                          |
|  ┌────────────┐                                   |
|  │ ▒▒▓▓▒▒▓▓▒▒ │                                   |
|  │ ▒▓▓▒▒▓▓▒▒▓ │                                   |
|  └──────┬─────┘                                   |
|         v                                          |
|  Temporal Accumulation (时域混合)                   |
|  ┌────────────┐    ┌────────────┐                 |
|  │ Current    │ +  │ History    │  α = 0.05~0.2   |
|  │ (空间滤波) │    │ (上一帧)   │                   |
|  └──────┬─────┘    └────────────┘                 |
|         v                                          |
|  Final Reflection (干净)                           |
|  ┌────────────┐                                   |
|  │ ▓▓▓▓▓▓▓▓▓▓ │                                   |
|  │ ▓▓▓▓▓▓▓▓▓▓ │                                   |
|  └────────────┘                                   |
|                                                    |
+--------------------------------------------------+
```

**源码路径**：
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenReflections.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenReflectionTracing.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenReflectionHardwareRayTracing.cpp`
- `Engine/Shaders/Private/Lumen/LumenReflections.usf`
- `Engine/Shaders/Private/Lumen/LumenReflectionTracing.usf`

---

## 8.7.5 Radiosity（辐射度）

Radiosity 是 Lumen 实现多弹射间接光照的关键子系统。它在 Surface Cache 的 Card 上进行，
通过将直接光照结果从一个表面传播到另一个表面，实现无限次弹射的间接光照。

### 8.7.5.1 辐射度传播

Radiosity 的核心思想是：从每个 Surface Cache 像素向半球方向追踪光线，
采样其他表面的辐射度，然后将结果写回 Surface Cache。

```
+----------------------------------------------------------+
|              Radiosity 传播流程                             |
+----------------------------------------------------------+
|                                                            |
|  初始状态: Surface Cache 只有直接光照                        |
|                                                            |
|  ┌────────────────────────┐                               |
|  │  Surface A             │                               |
|  │  [Direct Light: 高]     │──── 射线追踪 ────→           |
|  │  [Indirect: 0]          │                    │          |
|  └────────────────────────┘                    │          |
|                                                 v          |
|  ┌────────────────────────┐    ┌──────────────────┐      |
|  │  Surface B             │    │  Surface C        │      |
|  │  [Direct Light: 0]     │    │  [Direct: 0]      │      |
|  │  [Indirect: 接收A的光] │←───│  [Indirect: 接收] │      |
|  └────────────────────────┘    └──────────────────┘      |
|                                                            |
|  迭代过程 (每帧多次 Pass):                                  |
|                                                            |
|  Pass 0: Direct Lighting → Surface Cache                  |
|  Pass 1: 第一次弹射 (从直接光照面到阴影面)                   |
|  Pass 2: 第二次弹射 (光照继续传播)                           |
|  ...                                                       |
|  Pass N: 收敛 (辐射度变化小于阈值)                           |
|                                                            |
+----------------------------------------------------------+
```

```cpp
// LumenRadiosity.cpp
void RenderRadiosityForLumenScene(
    FRDGBuilder& GraphBuilder,
    const FScene* Scene,
    const FViewInfo& View,
    FLumenSceneData& LumenSceneData,
    FLumenSurfaceCacheContext& SurfaceCacheContext)
{
    const int32 NumRadiosityPasses = CVarLumenRadiosityNumPasses.GetValueOnRenderThread();
    // 默认 = 1, 可以增加以获得更多弹射次数

    for (int32 PassIndex = 0; PassIndex < NumRadiosityPasses; PassIndex++)
    {
        // 1. 对 Surface Cache 中的每个活跃 Card 像素:
        //    发射 N 条射线到半球方向

        // 2. 使用 SDF 追踪 (或 HWRT) 找到命中点

        // 3. 从命中点的 Surface Cache 采样辐射度

        // 4. 累积入射辐射度, 写入 Indirect Lighting Atlas
        //    IndirectLighting[card_pixel] +=
        //        hit_radiance * cos(theta) / pdf * albedo

        // 5. 更新 Final Lighting Atlas
        //    FinalLighting = DirectLighting + IndirectLighting
    }
}
```

#### Radiosity 射线生成

```cpp
// LumenRadiosity.cpp
void GenerateRadiosityRays(
    FRDGBuilder& GraphBuilder,
    const FLumenCardTracingInputs& TracingInputs,
    int32 PassIndex)
{
    // 使用分层的 Cosine 重要性采样
    // 射线方向在半球上按 Cosine 分布生成
    // 每个 Card 像素每帧追踪 NumRaysPerPixel 条射线
    // 使用蓝噪声 + Sobol 序列实现低差异采样
    // 跨帧轮换射线方向以增加覆盖率

    FRadiosityGenerateRaysCS::FParameters* PassParameters = ...;
    PassParameters->NumRaysPerPixel = CVarLumenRadiosityNumRaysPerPixel.GetValueOnRenderThread();
    // 默认 4-8 条射线/像素
}
```

### 8.7.5.2 与 Surface Cache 的交互

Radiosity 与 Surface Cache 有深度的双向交互：

```
+----------------------------------------------------------+
|          Radiosity ↔ Surface Cache 交互                    |
+----------------------------------------------------------+
|                                                            |
|  ┌─────────────────────────────────────────┐              |
|  │          Surface Cache Atlas             │              |
|  │                                          │              |
|  │  ┌─────────┐  ┌───────────┐             │              |
|  │  │ Albedo  │  │  Normal   │  (只读输入)  │              |
|  │  └────┬────┘  └─────┬─────┘             │              |
|  │       │             │                    │              |
|  │       v             v                    │              |
|  │  ┌──────────────────────┐               │              |
|  │  │  Direct Lighting     │  (只读输入)    │              |
|  │  │  Atlas               │               │              |
|  │  └──────────┬───────────┘               │              |
|  │             │                            │              |
|  │             v                            │              |
|  │  ┌──────────────────────┐               │              |
|  │  │  Radiosity 追踪      │               │              |
|  │  │  - 从每个 Card 像素   │               │              |
|  │  │    发射射线           │               │              |
|  │  │  - 命中其他 Card 后   │               │              |
|  │  │    采样 Final Light  │               │              |
|  │  └──────────┬───────────┘               │              |
|  │             │                            │              |
|  │             v                            │              |
|  │  ┌──────────────────────┐               │              |
|  │  │  Indirect Lighting   │  (写入)        │              |
|  │  │  Atlas               │               │              |
|  │  └──────────┬───────────┘               │              |
|  │             │                            │              |
|  │             v                            │              |
|  │  ┌──────────────────────┐               │              |
|  │  │  Final Lighting      │  (合成输出)    │              |
|  │  │  = Direct + Indirect │               │              |
|  │  └──────────────────────┘               │              |
|  │                                          │              |
|  └─────────────────────────────────────────┘              |
|                                                            |
|  注意: Radiosity 追踪命中时采样的是目标 Card 的             |
|  Final Lighting, 这包含了之前 Pass 的间接光照,             |
|  因此多次 Pass 可以实现多次弹射                              |
|                                                            |
+----------------------------------------------------------+
```

#### 时域累积

Radiosity 结果也使用时域累积来平滑噪声：

```cpp
// LumenRadiosity.cpp
void AccumulateRadiosityResult(
    FRDGBuilder& GraphBuilder,
    FRadiosityPassParameters& PassParameters)
{
    // 使用帧计数器跟踪每个 Card 像素的累积帧数
    // 新帧权重 = 1.0 / (NumFramesAccumulated + 1)
    // 历史权重 = NumFramesAccumulated / (NumFramesAccumulated + 1)
    //
    // 当 Card 内容变化时 (光源移动, 物体移动)
    // 重置 NumFramesAccumulated 以快速响应
}
```

**源码路径**：
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenRadiosity.cpp`
- `Engine/Source/Runtime/Renderer/Private/Lumen/LumenRadiosityHardwareRayTracing.cpp`
- `Engine/Shaders/Private/Lumen/LumenRadiosity.usf`

---

## 8.7.6 与渲染管线的集成

### 8.7.6.1 在 FDeferredShadingSceneRenderer::Render 中的调用点

Lumen 的各个子系统紧密集成在延迟渲染管线中。以下是完整的调用序列：

```cpp
// DeferredShadingRenderer.cpp
void FDeferredShadingSceneRenderer::Render(FRDGBuilder& GraphBuilder)
{
    // ============ Phase 1: 几何 ============
    // GBuffer 渲染 (Nanite + 传统网格)
    RenderBasePass(GraphBuilder, ...);           // 基础 Pass
    RenderNaniteMeshPass(GraphBuilder, ...);     // Nanite 渲染

    // ============ Phase 2: Lumen Scene 更新 ============
    // 在直接光照之前更新 Lumen Scene
    BeginUpdateLumenScene(GraphBuilder, LumenFrameTemporaries);
    // 内部调用:
    //   - UpdateLumenScenePrimitives()    // 更新 Primitive 列表
    //   - UpdateDistanceFieldScene()     // 更新 SDF
    //   - UpdateLumenMeshCards()         // 更新 Mesh Cards
    //   - CaptureLumenSurfaceCache()     // 捕获 Surface Cache

    // ============ Phase 3: 阴影 ============
    RenderShadowDepthMaps(GraphBuilder, ...);    // 阴影深度
    RenderVirtualShadowMaps(GraphBuilder, ...);  // VSM 虚拟阴影

    // ============ Phase 4: 直接光照 ============
    RenderLights(GraphBuilder, ...);             // 直接光照

    // ============ Phase 5: Lumen 直接光照到 Surface Cache ============
    RenderDirectLightingForLumenScene(GraphBuilder, LumenFrameTemporaries);
    // 将直接光照结果渲染到 Surface Cache Atlas
    // 支持: 方向光, 点光源, 聚光灯, 矩形光
    // 使用 VSM 或光追阴影

    // ============ Phase 6: Lumen Radiosity ============
    RenderRadiosityForLumenScene(GraphBuilder, LumenFrameTemporaries);
    // 多弹射间接光照传播
    // 更新 Surface Cache 的 Indirect Lighting Atlas

    // ============ Phase 7: Lumen GI ============
    FRDGTextureRef DiffuseIndirectTexture = nullptr;
    FRDGTextureRef RoughSpecularIndirectTexture = nullptr;

    RenderLumenScreenProbeGather(
        GraphBuilder, View,
        LumenFrameTemporaries,
        DiffuseIndirectTexture,
        RoughSpecularIndirectTexture);
    // 屏幕空间探针 GI
    // 输出: 漫反射间接光照纹理, 粗糙镜面间接光照纹理

    // ============ Phase 8: Lumen Reflections ============
    FRDGTextureRef ReflectionsTexture = nullptr;
    RenderLumenReflections(
        GraphBuilder, View,
        LumenFrameTemporaries,
        SceneTextures,
        ReflectionsTexture);
    // 输出: 反射纹理

    // ============ Phase 9: 合成 ============
    // 将 Lumen GI 和反射合成到场景颜色
    ComposeDiffuseIndirectAndAO(
        GraphBuilder,
        DiffuseIndirectTexture, ...);

    ComposeReflections(
        GraphBuilder,
        ReflectionsTexture, ...);

    // ============ Phase 10: 后处理 ============
    // Temporal AA, Tone Mapping, etc.
}
```

```
+------------------------------------------------------------------+
|        Lumen 在延迟渲染管线中的位置                                  |
+------------------------------------------------------------------+
|                                                                    |
|  Time →                                                           |
|                                                                    |
|  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌──────┐           |
|  │GBuffer │→│ Shadow │→│ Direct │→│ Lumen  │→│ Post │           |
|  │ Pass   │ │  Maps  │ │ Light  │ │ Passes │ │ Proc │           |
|  └────────┘ └────────┘ └────────┘ └────┬───┘ └──────┘           |
|                                         │                         |
|                            ┌────────────┴────────────┐           |
|                            │    Lumen Passes 详情     │           |
|                            │                          │           |
|                            │  1. Update Lumen Scene   │           |
|                            │  2. Surface Cache Capture│           |
|                            │  3. Direct Light → SC    │           |
|                            │  4. Radiosity            │           |
|                            │  5. Screen Probe GI      │           |
|                            │  6. Reflections          │           |
|                            │  7. Compose              │           |
|                            └──────────────────────────┘           |
|                                                                    |
+------------------------------------------------------------------+
```

### 8.7.6.2 RDG Pass 注册

Lumen 完全使用 RDG（Render Dependency Graph）来管理 Pass 和资源依赖。
典型的 Pass 注册模式：

```cpp
// 示例: 注册一个 Screen Probe 追踪 Compute Pass
FRDGBuilder& GraphBuilder = ...;

// 1. 创建 Pass 参数
FScreenProbeTraceMeshSDFsCS::FParameters* PassParameters =
    GraphBuilder.AllocParameters<FScreenProbeTraceMeshSDFsCS::FParameters>();

// 2. 填充参数
PassParameters->View = View.ViewUniformBuffer;
PassParameters->SceneTextures = SceneTextures.UniformBuffer;
PassParameters->LumenCardScene = LumenCardSceneUniformBuffer;
PassParameters->TracingInputs = TracingInputs;
PassParameters->RWTraceRadiance = GraphBuilder.CreateUAV(TraceRadianceTexture);
PassParameters->RWTraceHit = GraphBuilder.CreateUAV(TraceHitTexture);

// 3. 获取 Shader
TShaderMapRef<FScreenProbeTraceMeshSDFsCS> ComputeShader(View.ShaderMap);

// 4. 注册 Compute Pass
FComputeShaderUtils::AddPass(
    GraphBuilder,
    RDG_EVENT_NAME("Lumen::ScreenProbeTraceMeshSDFs"),
    ComputeShader,
    PassParameters,
    FIntVector(GroupCountX, GroupCountY, 1));
```

RDG 会自动处理：
- 资源生命周期管理
- 读写依赖关系
- Pass 排序与并行化
- 资源状态转换

### 8.7.6.3 与 Nanite、VSM 的协同

#### Nanite 协同

Lumen 在两个关键环节与 Nanite 协同：

1. **Surface Cache 捕获**：使用 Nanite 的软件光栅化流程来渲染 Card 的材质属性

```cpp
// LumenSurfaceCache.cpp
void CaptureLumenSurfaceCacheWithNanite(
    FRDGBuilder& GraphBuilder,
    const FScene& Scene,
    FLumenSceneData& LumenSceneData)
{
    // 使用 Nanite 的 Programmable Rasterization
    // 以 Card 的视角渲染网格体
    // 输出 GBuffer 属性 (Albedo, Normal, Emissive, Depth)
    // 到 Surface Cache Atlas 对应区域

    Nanite::FRasterResults RasterResults;
    Nanite::DrawLumenMeshCards(
        GraphBuilder,
        Scene,
        View,
        CardRenderTargets,
        RasterResults);
}
```

2. **可见性数据共享**：Lumen 利用 Nanite 的可见性缓冲区来优化追踪

#### VSM（Virtual Shadow Maps）协同

Lumen 在渲染 Surface Cache 的直接光照时使用 VSM 作为阴影源：

```cpp
// LumenSceneDirectLighting.cpp
void RenderDirectLightingForLumenScene(
    FRDGBuilder& GraphBuilder,
    const FLumenSceneFrameTemporaries& FrameTemporaries)
{
    for (auto& Light : Scene->Lights)
    {
        // 对每个影响 Lumen Scene 的光源:

        // 使用 Virtual Shadow Map 评估阴影
        // VSM 提供高分辨率阴影, 无需额外渲染
        FVirtualShadowMapArray& VirtualShadowMaps = ...;

        // 在 Card 空间计算直接光照 + VSM 阴影
        RenderDirectLightForCard(
            GraphBuilder,
            Light,
            VirtualShadowMaps,
            SurfaceCacheAtlas);
    }
}
```

```
+----------------------------------------------------------+
|          Lumen ↔ Nanite ↔ VSM 协同关系                    |
+----------------------------------------------------------+
|                                                            |
|  ┌────────────┐                                           |
|  │   Nanite   │                                           |
|  │ (几何表示)  │                                           |
|  └─────┬──────┘                                           |
|        │                                                   |
|        ├─── 光栅化 Card ──→ Surface Cache (材质属性)       |
|        │                         │                         |
|        ├─── 可见性数据 ──→ Lumen 追踪优化                  |
|        │                         │                         |
|        v                         v                         |
|  ┌────────────┐    ┌───────────────────┐                  |
|  │    VSM     │    │   Lumen Scene     │                  |
|  │ (虚拟阴影) │───→│   Direct Lighting │                  |
|  │            │阴影│   on Cards        │                  |
|  └────────────┘    └─────────┬─────────┘                  |
|                              │                             |
|                              v                             |
|                    ┌───────────────────┐                  |
|                    │   Radiosity       │                  |
|                    │   (多次弹射)       │                  |
|                    └─────────┬─────────┘                  |
|                              │                             |
|                              v                             |
|                    ┌───────────────────┐                  |
|                    │  Screen Probe GI  │                  |
|                    │  + Reflections    │                  |
|                    └───────────────────┘                  |
|                                                            |
+----------------------------------------------------------+
```

---

## 8.7.7 关键源码文件与核心类索引

### 核心数据类

| 类名 | 文件路径 | 说明 |
|------|---------|------|
| `FLumenSceneData` | `Lumen/LumenSceneData.h` | Lumen 场景核心数据管理 |
| `FLumenCard` | `Lumen/LumenMeshCards.h` | 单张 Card 的数据 |
| `FLumenMeshCards` | `Lumen/LumenMeshCards.h` | 一个网格体的所有 Card |
| `FLumenSurfaceCacheAllocator` | `Lumen/LumenSurfaceCache.h` | Surface Cache Atlas 分配器 |
| `FLumenSurfaceCacheContext` | `Lumen/LumenSurfaceCache.h` | Surface Cache 上下文数据 |
| `FDistanceFieldVolumeData` | `MeshDistanceFieldData.h` | Mesh SDF 数据 |
| `FGlobalDistanceFieldInfo` | `GlobalDistanceField.h` | 全局距离场信息 |
| `FLumenCardTracingInputs` | `Lumen/LumenTracingUtils.h` | 追踪输入参数 |
| `FScreenProbeParameters` | `Lumen/LumenScreenProbeGather.cpp` | 屏幕探针参数 |
| `FLumenSceneFrameTemporaries` | `Lumen/LumenScene.h` | 每帧临时数据 |

### 核心函数

| 函数名 | 文件路径 | 说明 |
|--------|---------|------|
| `BeginUpdateLumenScene()` | `Lumen/LumenScene.cpp` | 每帧更新 Lumen Scene |
| `UpdateLumenSurfaceCacheAtlas()` | `Lumen/LumenSurfaceCache.cpp` | 更新 Surface Cache |
| `RenderDirectLightingForLumenScene()` | `Lumen/LumenSceneDirectLighting.cpp` | Surface Cache 直接光照 |
| `RenderRadiosityForLumenScene()` | `Lumen/LumenRadiosity.cpp` | Radiosity 传播 |
| `RenderLumenScreenProbeGather()` | `Lumen/LumenScreenProbeGather.cpp` | Screen Probe GI |
| `TraceLumenScreenProbes()` | `Lumen/LumenScreenProbeTracing.cpp` | 探针追踪 |
| `FilterLumenScreenProbes()` | `Lumen/LumenScreenProbeFiltering.cpp` | 探针滤波 |
| `RenderLumenReflections()` | `Lumen/LumenReflections.cpp` | Lumen 反射入口 |
| `TraceReflections()` | `Lumen/LumenReflectionTracing.cpp` | 反射追踪 |
| `UpdateGlobalDistanceFieldVolume()` | `GlobalDistanceField.cpp` | 更新 GDF |
| `ProcessLumenSurfaceCacheFeedback()` | `Lumen/LumenSurfaceCacheFeedback.cpp` | 反馈处理 |
| `ComposeDiffuseIndirectAndAO()` | `IndirectLightRendering.cpp` | GI 合成 |

### Shader 文件索引

| Shader 文件 | 说明 |
|-------------|------|
| `LumenScreenProbeGather.usf` | 屏幕探针收集主 Shader |
| `LumenScreenProbeTracing.usf` | 探针追踪（Screen/SDF/HWRT） |
| `LumenScreenProbeFiltering.usf` | 探针空间与时域滤波 |
| `LumenReflections.usf` | 反射主 Shader |
| `LumenReflectionTracing.usf` | 反射追踪 |
| `LumenRadiosity.usf` | Radiosity 追踪与累积 |
| `LumenCardPixelShader.usf` | Card 材质渲染 |
| `LumenSurfaceCacheUpdate.usf` | Surface Cache 更新 |
| `LumenTracingCommon.ush` | 追踪公共函数（SDF 步进等） |
| `LumenRadianceCacheCommon.ush` | Radiance Cache 公共定义 |
| `LumenHardwareRayTracingCommon.ush` | HWRT 公共定义 |
| `LumenHardwareRayTracingPipeline.usf` | HWRT Pipeline Shader |

### 所有源码文件路径汇总（相对于 Engine/Source/Runtime/Renderer/Private/）

```
// ===== Lumen 核心 =====
Lumen/LumenScene.h
Lumen/LumenScene.cpp
Lumen/LumenSceneData.h
Lumen/LumenSceneData.cpp
Lumen/LumenSceneRendering.h
Lumen/LumenSceneRendering.cpp
Lumen/LumenSceneLighting.h
Lumen/LumenSceneDirectLighting.cpp

// ===== Mesh Cards & Surface Cache =====
Lumen/LumenMeshCards.h
Lumen/LumenMeshCards.cpp
Lumen/LumenSurfaceCache.h
Lumen/LumenSurfaceCache.cpp
Lumen/LumenSurfaceCacheFeedback.h
Lumen/LumenSurfaceCacheFeedback.cpp

// ===== Screen Probe GI =====
Lumen/LumenScreenProbeGather.h
Lumen/LumenScreenProbeGather.cpp
Lumen/LumenScreenProbeTracing.cpp
Lumen/LumenScreenProbeFiltering.cpp
Lumen/LumenScreenProbeHardwareRayTracing.cpp

// ===== Reflections =====
Lumen/LumenReflections.h
Lumen/LumenReflections.cpp
Lumen/LumenReflectionTracing.cpp
Lumen/LumenReflectionHardwareRayTracing.cpp

// ===== Radiosity =====
Lumen/LumenRadiosity.h
Lumen/LumenRadiosity.cpp
Lumen/LumenRadiosityHardwareRayTracing.cpp

// ===== 追踪工具 =====
Lumen/LumenTracingUtils.h
Lumen/LumenTracingUtils.cpp
Lumen/LumenMeshSDFTracing.cpp
Lumen/LumenHardwareRayTracingCommon.h

// ===== 其他 =====
Lumen/LumenTranslucencyVolumeLighting.cpp
Lumen/LumenFrontLayerTranslucency.cpp
Lumen/LumenVisualize.cpp
Lumen/LumenRadianceCache.h
Lumen/LumenRadianceCache.cpp

// ===== 距离场相关 =====
DistanceFieldLightingShared.h
DistanceFieldObjectCulling.cpp
GlobalDistanceField.h
GlobalDistanceField.cpp
```

---

## 8.7.8 重要控制台变量（CVars）

以下是 Lumen 系统中最常用和最重要的控制台变量，分类列出：

### 全局开关

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.DynamicGlobalIlluminationMethod` | `1` | GI 方法：0=None, 1=Lumen, 2=SSGI, 3=Plugin |
| `r.ReflectionMethod` | `1` | 反射方法：0=None, 1=Lumen, 2=SSR, 3=Plugin |
| `r.Lumen.DiffuseIndirect.Allow` | `1` | 是否允许 Lumen 漫反射间接光 |
| `r.Lumen.Reflections.Allow` | `1` | 是否允许 Lumen 反射 |
| `r.Lumen.HardwareRayTracing` | `0` | 是否启用硬件光追 |
| `r.Lumen.HardwareRayTracing.LightingMode` | `0` | HWRT 光照模式：0=Surface Cache, 1=Hit Lighting |

### Scene 与 Surface Cache

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.LumenScene.SurfaceCache.CardMaxResolution` | `512` | Card 最大分辨率 |
| `r.LumenScene.SurfaceCache.AtlasSize` | `4096` | Atlas 纹理尺寸 |
| `r.LumenScene.SurfaceCache.CardCapturesPerFrame` | `300` | 每帧最大 Card 捕获数 |
| `r.LumenScene.SurfaceCache.FeedbackResLevelBias` | `0` | 反馈分辨率偏移 |
| `r.LumenScene.DirectLighting.MaxLightsPerTile` | `8` | 每个 Tile 最大光源数 |
| `r.LumenScene.Radiosity.Enable` | `1` | 是否启用 Radiosity |
| `r.LumenScene.Radiosity.NumPasses` | `1` | Radiosity 传播次数 |

### Screen Probe GI

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Lumen.ScreenProbeGather.DownsampleFactor` | `16` | 探针降采样因子 |
| `r.Lumen.ScreenProbeGather.TracingOctahedronResolution` | `8` | 八面体追踪分辨率 |
| `r.Lumen.ScreenProbeGather.ScreenTraces.MaxIterations` | `50` | 屏幕追踪最大步数 |
| `r.Lumen.ScreenProbeGather.RadianceCache.NumMipmaps` | `4` | Radiance Cache Mip 数 |
| `r.Lumen.ScreenProbeGather.TemporalFilterProbes` | `1` | 是否启用时域滤波 |
| `r.Lumen.ScreenProbeGather.SpatialFilterProbes` | `1` | 是否启用空间滤波 |
| `r.Lumen.ScreenProbeGather.FullResolutionJitterWidth` | `1` | 全分辨率抖动宽度 |
| `r.Lumen.ScreenProbeGather.AdaptiveProbeMinDownsampleFactor` | `4` | 自适应探针最小降采样 |

### Reflections

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Lumen.Reflections.DownsampleFactor` | `1` | 反射降采样因子 |
| `r.Lumen.Reflections.MaxRoughnessToTrace` | `0.4` | 最大追踪粗糙度 |
| `r.Lumen.Reflections.ScreenTraces.MaxIterations` | `50` | 屏幕追踪最大步数 |
| `r.Lumen.Reflections.TemporalFilter` | `1` | 时域滤波开关 |
| `r.Lumen.Reflections.SpatialResolve` | `1` | 空间解析开关 |
| `r.Lumen.Reflections.MaxRoughnessToTraceForFoliage` | `0.3` | 植被最大追踪粗糙度 |

### 追踪质量

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Lumen.TraceMeshSDFs` | `1` | 是否追踪 Mesh SDF |
| `r.Lumen.TraceMeshSDFs.TraceDistance` | `200` | Mesh SDF 最大追踪距离 |
| `r.Lumen.TraceGlobalSDF` | `1` | 是否追踪 Global SDF |
| `r.Lumen.GlobalSDF.Resolution` | `252` | Global SDF 分辨率 |
| `r.Lumen.ScreenProbeGather.MaxTraceDistance` | `0` | 最大追踪距离（0=自动） |

### 距离场

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.DistanceFields.DefaultVoxelDensity` | `0.1` | 默认 SDF 体素密度 |
| `r.DistanceFields.MaxPerMeshResolution` | `128` | 每个 Mesh SDF 最大分辨率 |
| `r.GenerateMeshDistanceFields` | `1` | 是否生成 Mesh SDF |
| `r.GlobalDistanceField.Resolution` | `252` | GDF 分辨率 |

### 性能调试

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Lumen.Visualize.Mode` | `0` | 可视化模式 |
| `r.Lumen.ScreenProbeGather.Stats` | `0` | 显示探针统计信息 |
| `r.LumenScene.SurfaceCache.Visualize` | `0` | 可视化 Surface Cache |

### 使用示例

在编辑器控制台或配置文件中调整质量与性能：

```ini
; === 高质量配置 (4K, 高端 GPU) ===
r.Lumen.HardwareRayTracing=1
r.Lumen.HardwareRayTracing.LightingMode=1
r.Lumen.ScreenProbeGather.DownsampleFactor=16
r.Lumen.ScreenProbeGather.TracingOctahedronResolution=16
r.Lumen.Reflections.MaxRoughnessToTrace=0.6
r.LumenScene.Radiosity.NumPasses=2

; === 性能优先配置 (1080p, 中端 GPU) ===
r.Lumen.HardwareRayTracing=0
r.Lumen.ScreenProbeGather.DownsampleFactor=32
r.Lumen.ScreenProbeGather.TracingOctahedronResolution=4
r.Lumen.Reflections.MaxRoughnessToTrace=0.2
r.LumenScene.SurfaceCache.AtlasSize=2048
r.LumenScene.SurfaceCache.CardCapturesPerFrame=100
r.LumenScene.Radiosity.Enable=0
```

---

## 8.7.9 总结与性能优化建议

### 完整数据流总结

```
+======================================================================+
|                Lumen 完整数据流 (单帧)                                  |
+======================================================================+
|                                                                        |
|  ┌──────────────────────────────────────────────────────────────┐     |
|  │  1. SCENE REPRESENTATION UPDATE                              │     |
|  │                                                              │     |
|  │  Mesh SDF ──→ Object List ──→ Global Distance Field          │     |
|  │                     │              (Clipmap 更新)              │     |
|  │                     v                                        │     |
|  │  Primitives ──→ Mesh Cards ──→ Surface Cache Atlas           │     |
|  │                                   │                          │     |
|  │                                   ├── Albedo Atlas           │     |
|  │                                   ├── Normal Atlas           │     |
|  │                                   ├── Emissive Atlas         │     |
|  │                                   └── Depth Atlas            │     |
|  └──────────────────────────┬───────────────────────────────────┘     |
|                             │                                         |
|                             v                                         |
|  ┌──────────────────────────────────────────────────────────────┐     |
|  │  2. DIRECT LIGHTING ON SURFACE CACHE                         │     |
|  │                                                              │     |
|  │  For each Light:                                             │     |
|  │    Light ──→ Card Tiles ──→ Shadow (VSM) ──→ Direct Atlas   │     |
|  │                                                              │     |
|  └──────────────────────────┬───────────────────────────────────┘     |
|                             │                                         |
|                             v                                         |
|  ┌──────────────────────────────────────────────────────────────┐     |
|  │  3. RADIOSITY (MULTI-BOUNCE)                                 │     |
|  │                                                              │     |
|  │  For each Pass (1..N):                                       │     |
|  │    Card Pixel ──→ Ray Cast (SDF) ──→ Hit Card ──→           │     |
|  │    Sample Final Lighting ──→ Accumulate Indirect             │     |
|  │                                                              │     |
|  │  Final Lighting Atlas = Direct + Indirect                    │     |
|  │                                                              │     |
|  └──────────────────────────┬───────────────────────────────────┘     |
|                             │                                         |
|                             v                                         |
|  ┌──────────────────────────────────────────────────────────────┐     |
|  │  4. SCREEN SPACE PROBE GI                                    │     |
|  │                                                              │     |
|  │  Place Probes (16px grid + adaptive) ──→                     │     |
|  │  Trace (Screen → Mesh SDF → Global SDF → HWRT → Sky) ──→    │     |
|  │  Sample Surface Cache at Hit ──→                             │     |
|  │  Spatial Filter ──→ Temporal Filter ──→                      │     |
|  │  Convert to SH ──→ Interpolate to Pixels ──→                │     |
|  │  Diffuse Indirect Texture                                    │     |
|  │                                                              │     |
|  └──────────────────────────┬───────────────────────────────────┘     |
|                             │                                         |
|                             v                                         |
|  ┌──────────────────────────────────────────────────────────────┐     |
|  │  5. LUMEN REFLECTIONS                                        │     |
|  │                                                              │     |
|  │  Generate Reflection Rays (GGX importance sampling) ──→      │     |
|  │  Trace (Screen → SDF → HWRT → Sky) ──→                      │     |
|  │  Sample Surface Cache at Hit ──→                             │     |
|  │  Spatial Denoise ──→ Temporal Denoise ──→                    │     |
|  │  Reflection Texture                                          │     |
|  │                                                              │     |
|  └──────────────────────────┬───────────────────────────────────┘     |
|                             │                                         |
|                             v                                         |
|  ┌──────────────────────────────────────────────────────────────┐     |
|  │  6. COMPOSITION                                              │     |
|  │                                                              │     |
|  │  Scene Color += Diffuse Indirect * Albedo                    │     |
|  │  Scene Color += Reflection * Specular                        │     |
|  │                                                              │     |
|  └──────────────────────────────────────────────────────────────┘     |
|                                                                        |
+======================================================================+
```

### 性能优化建议

#### 1. 场景优化

- **控制 SDF 对象数量**：每个注册到 Lumen Scene 的 Mesh 都会占用 SDF 内存。
  对于远处或不重要的物体，可以通过 `Affect Distance Field Lighting` 标志关闭。

- **Card 分辨率控制**：大面积的扁平物体（如地面）会请求高分辨率 Card。
  可以通过 `r.LumenScene.SurfaceCache.CardMaxResolution` 限制最大分辨率。

- **避免过多小型动态物体**：每个动态物体的移动都会触发 Surface Cache 重新捕获。
  考虑将小型动态物体排除出 Lumen Scene。

#### 2. 追踪质量 vs 性能

```
+--------------------------------------------------+
|         追踪质量-性能权衡                            |
+--------------------------------------------------+
|                                                    |
|  Quality                                           |
|    ^                                               |
|    │                                               |
|    │         * HWRT Hit Lighting                   |
|    │                                               |
|    │      * HWRT Surface Cache                     |
|    │                                               |
|    │   * Software (Mesh SDF + Global SDF)          |
|    │                                               |
|    │ * Screen Trace Only                           |
|    │                                               |
|    └──────────────────────────→ Performance        |
|                                                    |
|  推荐策略:                                          |
|  - 主机/中端 GPU: Software Tracing (默认)          |
|  - 高端 GPU + RTX: HWRT Surface Cache             |
|  - 极致画质: HWRT Hit Lighting (电影级)            |
|                                                    |
+--------------------------------------------------+
```

- **降低探针密度**：`r.Lumen.ScreenProbeGather.DownsampleFactor` 从 16 增加到 32
  可以减少约 75% 的追踪负载，但会降低 GI 的空间精度。

- **减少追踪距离**：对于室内场景，可以降低 `r.Lumen.TraceMeshSDFs.TraceDistance`。

- **关闭 Radiosity**：在性能敏感的场景中，可以通过 `r.LumenScene.Radiosity.Enable=0`
  关闭多弹射间接光照。这会降低阴影区域的色彩溢出效果但大幅提升性能。

#### 3. 内存优化

| 资源 | 典型内存占用 | 优化手段 |
|------|------------|---------|
| Surface Cache Atlas (4096x4096) | ~256 MB | 降低 AtlasSize |
| Global Distance Field | ~100-200 MB | 降低 Resolution |
| Mesh SDF (所有 Mesh 总计) | ~50-500 MB | 减少注册 Mesh 数量 |
| Screen Probe Textures | ~20-40 MB | 降低追踪分辨率 |
| Reflection Textures | ~20-40 MB | 降低 DownsampleFactor |

#### 4. GPU 时间分布

以 1080p、Software Tracing 为例的典型 GPU 时间分布：

```
+--------------------------------------------------+
|         Lumen GPU 时间分布 (1080p, 典型场景)        |
+--------------------------------------------------+
|                                                    |
|  Surface Cache Update     ████          ~1.0 ms   |
|  Direct Lighting (SC)     ██████        ~1.5 ms   |
|  Radiosity                ████          ~1.0 ms   |
|  Screen Probe Tracing     ████████████  ~3.0 ms   |
|  Screen Probe Filtering   ████          ~1.0 ms   |
|  Probe Interpolation      ██            ~0.5 ms   |
|  Reflection Tracing       ██████████    ~2.5 ms   |
|  Reflection Filtering     ████          ~1.0 ms   |
|  Composition              █             ~0.2 ms   |
|  ─────────────────────────────────────────────    |
|  Total Lumen              ████████████████████████ |
|                                       ~11.7 ms    |
|                                                    |
|  注: 以上数据为参考值, 实际取决于场景复杂度、        |
|  分辨率、硬件平台等因素                              |
|                                                    |
+--------------------------------------------------+
```

#### 5. 常见性能问题排查

1. **Surface Cache 不断重新捕获**：
   - 检查 `r.LumenScene.SurfaceCache.Visualize=1` 查看哪些 Card 在持续更新
   - 材质使用了 World Position Offset 可能导致持续无效化
   - 解决方案：对不需要 WPO 影响 Lumen 的材质标记 `Evaluate WPO = false`

2. **GI 响应延迟过大**：
   - 增加 `r.LumenScene.SurfaceCache.CardCapturesPerFrame`
   - 减少场景中注册的 Card 数量
   - 检查是否有过大的动态物体导致大量 Card 需要更新

3. **光照泄漏**：
   - 通常由 SDF 精度不足导致
   - 在有问题的 Mesh 上增加 `Distance Field Resolution Scale`
   - 确保墙壁等遮挡物有足够的厚度（建议 > 10cm）

4. **反射缺失或闪烁**：
   - 检查 `r.Lumen.Reflections.MaxRoughnessToTrace`
   - 时域滤波在快速移动时可能产生鬼影
   - 可以调整 `r.Lumen.Reflections.TemporalFilter` 相关参数

### Lumen 架构设计的核心思想总结

1. **Surface Cache 是中心枢纽**：所有追踪最终都指向 Surface Cache 获取辐射度。
   这使得追踪操作只需要找到"命中了哪个 Card 的哪个像素"，而不需要在追踪时进行完整的材质求值。
   这是 Lumen 能在不支持 HWRT 的硬件上实现全局光照的关键设计。

2. **分层追踪策略降低了对硬件的依赖**：Screen Trace 最便宜但覆盖最少，
   SDF Trace 覆盖完整场景但精度有限，HWRT 精度最高但需要专用硬件。
   这种分层设计使 Lumen 能在各种硬件上提供合理的质量。

3. **时域摊销与复用是性能关键**：探针追踪、Radiosity、反射都使用时域累积来
   将每帧的计算量分摊到多帧。这意味着稳态下 Lumen 非常高效，
   但场景突变时需要数帧才能收敛。

4. **与 Nanite 和 VSM 的深度协同**：Lumen 不是孤立的系统，
   它充分利用了 Nanite 的高效光栅化来填充 Surface Cache，
   利用 VSM 的虚拟阴影来计算 Card 上的直接光照阴影。
   三者组合构成了 UE5 渲染架构的核心三角。

---

> **参考资料**：
> - Unreal Engine 5 源码 (Epic Games Launcher 获取)
> - "Lumen Global Illumination and Reflections in Unreal Engine 5" - Daniel Wright, SIGGRAPH 2022
> - "Radiance Caching for Real-Time Global Illumination" - Daniel Wright, GDC 2023
> - Unreal Engine 官方文档: Lumen Technical Details
> - "Lumen: Real-time Global Illumination in Unreal Engine 5" - Epic Games Technical Blog
