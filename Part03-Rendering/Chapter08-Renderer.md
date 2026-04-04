# 第8章 Renderer 模块源码解析

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/`

本章深入分析 UE5 延迟渲染管线（Deferred Shading Pipeline）的完整实现，涵盖场景渲染器架构、可见性系统、Mesh Drawing Pipeline、GBuffer、光照、阴影（含 Virtual Shadow Maps）、后处理等核心子系统。Lumen 和 Nanite 系统由于体量巨大，分别在 [Chapter08-7-Lumen.md](Chapter08-7-Lumen.md) 和 [Chapter08-8-Nanite.md](Chapter08-8-Nanite.md) 中单独详解。

---

## 8.1 FSceneRenderer / FDeferredShadingSceneRenderer 总览

### 8.1.1 类层级关系

```
FSceneRenderer (抽象基类)
├── FDeferredShadingSceneRenderer    // PC / 主机延迟渲染器
└── FMobileSceneRenderer             // 移动端渲染器（见第26章）
```

**关键源文件**：
| 文件 | 职责 |
|------|------|
| `SceneRendering.h/cpp` | `FSceneRenderer` 基类定义，视图初始化，公共渲染逻辑 |
| `DeferredShadingRenderer.h/cpp` | `FDeferredShadingSceneRenderer` 主 `Render()` 函数 |
| `SceneVisibility.h/cpp` | 可见性判定与剔除系统 |

### 8.1.2 FSceneRenderer 核心成员

```cpp
class FSceneRenderer
{
    FScene* Scene;                          // 场景对象
    FSceneViewFamily ViewFamily;            // 视图族（渲染参数共享）
    TArray<FViewInfo> Views;                // 视图数组（支持多视图/VR）
    FMeshElementCollector MeshCollector;    // Mesh 收集器
    FInstanceCullingManager InstanceCullingManager; // GPU 实例剔除
};
```

### 8.1.3 FDeferredShadingSceneRenderer::Render() 主流程

这是 UE5 延迟渲染器每帧执行的核心函数，位于 `DeferredShadingRenderer.cpp` 约第 1726 行。以下按执行顺序列出所有主要阶段：

```
FDeferredShadingSceneRenderer::Render()
│
├── Phase 1: 初始化与剔除
│   ├── InitSystemTextures()                    // 全局系统纹理
│   ├── BeginUpdateLumenSceneTasks()            // Lumen 场景异步更新
│   ├── GatherAndSortLights()                   // 灯光收集与排序（异步任务）
│   ├── Nanite Visibility Begin                 // Nanite 可见性查询
│   └── EndInitViews()                          // 实例剔除、可见性最终化
│
├── Phase 2: 深度预 Pass 与速度
│   ├── RenderPrePass()                         // 深度预 Pass（Early-Z）
│   ├── RenderVelocities()                      // 运动向量（Early 模式）
│   ├── RenderNanite()                          // Nanite 光栅化
│   └── Resolve Partial Depth                   // 部分深度解析
│
├── Phase 3: Base Pass 前置
│   ├── CreateDBufferTextures()                 // DBuffer 贴花纹理
│   ├── RenderSkyAtmosphereLookUpTables()       // 天空大气 LUT
│   ├── UpdateLumenScene()                      // Lumen 场景更新
│   ├── InitVolumetricCloudsForViews()          // 体积云初始化
│   ├── PrepareForwardLightData()               // 前向灯光数据（光照网格）
│   └── CompositionLighting.ProcessBeforeBasePass() // DBuffer 贴花
│
├── Phase 4: Base Pass
│   ├── RenderLumenSceneLighting()              // Lumen 场景光照
│   ├── RenderBasePass()                        // ★ 主 Base Pass（GBuffer 输出）
│   ├── AddSetupExposureIlluminancePass()       // 曝光照度设置
│   └── AddResolveSceneDepthPass()              // 深度解析
│
├── Phase 5: Base Pass 后置合成
│   ├── RenderOcclusion()                       // 遮挡查询
│   ├── RenderHairPrePass/BasePass()            // 毛发渲染
│   ├── CompositionLighting.ProcessAfterBasePass() // SSAO + 延迟贴花
│   └── Clear Stencil                           // 清除模板用于延迟光照
│
├── Phase 6: 异步计算 + 阴影
│   ├── GenerateMegaLightsSamples()             // MegaLights（异步计算）
│   ├── DispatchAsyncLumenIndirectLightingWork() // Lumen 间接光（异步计算）
│   ├── RenderVolumetricCloud()                 // 体积云（异步计算）
│   └── RenderShadowDepthMaps()                 // ★ 阴影深度图
│
├── Phase 7: 延迟光照
│   ├── RenderDiffuseIndirectAndAmbientOcclusion() // 漫反射间接光 + AO
│   ├── RenderLights()                          // ★ 延迟光照主 Pass
│   ├── RenderMegaLights()                      // MegaLights 光照
│   ├── RenderDiffuseIndirectAndAmbientOcclusion() // 间接光合成
│   ├── RenderDeferredReflectionsAndSkyLighting() // 反射 + 天空光
│   └── AddSubsurfacePass()                     // 次表面散射
│
├── Phase 8: 体积效果
│   ├── ComputeVolumetricFog()                  // 体积雾
│   ├── RenderHeterogeneousVolumes()            // 异质体积
│   └── ComposeVolumetricRenderTargetOverScene() // 体积云合成
│
├── Phase 9: 天空与大气
│   ├── RenderLightShaftOcclusion()             // 光束遮挡
│   ├── RenderSkyAtmosphere()                   // 天空大气
│   ├── RenderFog()                             // 指数高度雾
│   └── RenderLocalFogVolume()                  // 局部雾体积
│
├── Phase 10: 水体
│   ├── RenderSingleLayerWater()                // 单层水体
│   └── Update Depth with Water                 // 水体深度更新
│
├── Phase 11: 曝光 + 不透明 FX
│   ├── AddCalculateExposureIlluminancePass()   // 曝光计算
│   ├── RenderOpaqueFX()                        // 不透明粒子
│   └── RenderPostOpaqueExtensions()            // 扩展点
│
├── Phase 12: 半透明
│   ├── AddTSRMeasureFlickeringLuma()           // TSR 闪烁检测
│   ├── RenderFrontLayerTranslucency()          // 前层半透明
│   ├── RenderTranslucency()                    // ★ 半透明渲染
│   ├── RenderDistortion()                      // 扰动效果
│   ├── RenderVelocities()                      // 半透明速度
│   └── RenderLightShaftBloom()                 // 光束 Bloom
│
├── Phase 13: 路径追踪 + 可视化
│   ├── RenderPathTracing()                     // 路径追踪（若启用）
│   └── Various Debug Visualizations            // 调试可视化
│
└── Phase 14: 后处理
    ├── AddResolveSceneColorPass()              // 场景颜色解析
    └── Post-Processing Chain                   // 完整后处理链
        ├── Exposure / Eye Adaptation
        ├── Bloom
        ├── Depth of Field
        ├── Motion Blur
        ├── TSR / TAA                          // 时序超分/抗锯齿
        ├── Color Grading
        ├── Tone Mapping
        └── UI Composition
```

---

## 8.2 可见性与遮挡剔除

### 8.2.1 可见性判定系统

**源文件**：`SceneVisibility.h/cpp`

可见性系统负责确定当前帧哪些 Primitive 需要渲染。主要执行以下阶段：

#### 视锥剔除（Frustum Culling）

```
┌─────────────────────────────────────────────┐
│            Camera Frustum Culling            │
│                                             │
│  对场景中所有 Primitive 执行视锥体测试：      │
│                                             │
│  for each Primitive:                        │
│    BoundingSphere vs 6 Frustum Planes       │
│    → Inside / Outside / Intersect           │
│                                             │
│  使用 SIMD 并行化批量测试                    │
│  支持 Distance Culling（距离剔除）           │
└─────────────────────────────────────────────┘
```

#### HZB 遮挡剔除（Hierarchical Z-Buffer Occlusion）

```
┌──────────────────────────────────────────────┐
│         HZB Occlusion Culling                │
│                                              │
│  1. 上一帧深度构建 HZB Mipmap 金字塔         │
│  2. 将物体包围盒投影到屏幕空间               │
│  3. 在合适的 Mip 层级采样 HZB               │
│  4. 比较物体最近深度 vs HZB 最远深度         │
│  5. 若物体完全被遮挡 → 剔除                  │
│                                              │
│  ┌───┐                                       │
│  │ Z │ ← Mip 0 (全分辨率深度)               │
│  ├───┤                                       │
│  │ Z │ ← Mip 1 (1/2 分辨率, max depth)      │
│  ├───┤                                       │
│  │ Z │ ← Mip 2 (1/4 分辨率, max depth)      │
│  └───┘                                       │
└──────────────────────────────────────────────┘
```

#### 软件遮挡剔除（Software Occlusion）

在没有 GPU 查询支持时使用 CPU 光栅化做保守遮挡测试。主要用于大型遮挡体（如建筑）。

### 8.2.2 FInstanceCullingManager

**源文件**：`InstanceCulling/InstanceCullingManager.h/cpp`

GPU 驱动的实例剔除系统，通过 Compute Shader 执行大规模实例级别的可见性测试：

- 支持视锥剔除 + HZB 遮挡剔除
- 生成 Indirect Draw Arguments
- 与 Nanite 实例剔除共享基础设施
- 多视图支持（VR 立体渲染、阴影 Pass 等）

---

## 8.3 Mesh Drawing Pipeline：FMeshPassProcessor

### 8.3.1 整体架构

**核心源文件**：
| 文件 | 职责 |
|------|------|
| `MeshPassProcessor.h/cpp/inl` | `FMeshPassProcessor` 基类与 Pass 处理逻辑 |
| `MeshDrawCommands.h/cpp` | `FMeshDrawCommand` 定义与缓存 |

UE5 的 Mesh 绘制管线围绕 **FMeshPassProcessor** 与 **FMeshDrawCommand** 构建。核心思想是将场景代理（SceneProxy）提交的 FMeshBatch 转换为可缓存的绘制命令。

```
┌─────────────────┐    ┌────────────────────┐    ┌──────────────────┐
│  FPrimitiveScene│    │  FMeshPassProcessor │    │  FMeshDrawCommand │
│  Proxy          │───▶│                    │───▶│                  │
│                 │    │  • 材质编译         │    │  • PSO 状态       │
│  提交 FMeshBatch│    │  • Shader 绑定      │    │  • Shader 绑定    │
│                 │    │  • 排序 Key 生成    │    │  • Draw 参数      │
└─────────────────┘    └────────────────────┘    └──────────────────┘
                                                         │
                                                         ▼ 缓存
                                                  ┌──────────────┐
                                                  │ 帧间复用     │
                                                  │ (若 Primitive│
                                                  │  未变化)     │
                                                  └──────────────┘
```

### 8.3.2 EMeshPass 枚举

```cpp
enum class EMeshPass : uint8
{
    DepthPass,                    // 深度预 Pass
    BasePass,                     // Base Pass（GBuffer）
    SkyPass,                      // 天空 Pass
    SingleLayerWaterPass,         // 单层水体
    SingleLayerWaterDepthPrepass, // 水体深度预 Pass
    CSMShadowDepth,              // 级联阴影深度
    VSMShadowDepth,              // 虚拟阴影图深度
    Distortion,                  // 扰动
    Velocity,                    // 速度
    TranslucencyStandard,        // 标准半透明
    TranslucencyAfterDOF,        // DOF 后半透明
    TranslucencyAfterMotionBlur, // 运动模糊后半透明
    LumenCardCapture,            // Lumen Card 采集
    NaniteMeshPass,              // Nanite
    CustomDepth,                 // 自定义深度
    MeshDecal_DBuffer,           // DBuffer 网格贴花
    // ... 更多 Pass
};
```

### 8.3.3 FMeshDrawCommand 结构

```cpp
struct FMeshDrawCommand
{
    // Pipeline State
    FGraphicsMinimalPipelineStateInitializer CachedPipelineId;

    // Shader Bindings
    FMeshDrawShaderBindings ShaderBindings;

    // Vertex/Index Buffer
    FVertexInputStream VertexStreams[MaxVertexStreams];
    FRHIBuffer* IndexBuffer;

    // Draw Parameters
    uint32 FirstIndex;
    uint32 NumPrimitives;
    uint32 NumInstances;
    // ...
};
```

**FMeshDrawCommand 缓存机制**：
- 当 Primitive 的几何数据、材质和变换均未发生变化时，FMeshDrawCommand 可跨帧复用
- 缓存存储在 `FScene::CachedMeshDrawCommandStateBuckets` 中
- 大幅减少每帧 CPU 开销（避免重复的材质编译与 Shader 绑定）

### 8.3.4 各 Pass 的 MeshPassProcessor

| Pass | Processor 类 | 职责 |
|------|-------------|------|
| Depth | `FDepthPassMeshProcessor` | 深度预 Pass |
| Base | `FBasePassMeshProcessor` | GBuffer 输出 |
| Shadow | `FShadowDepthPassMeshProcessor` | 阴影深度 |
| Velocity | `FVelocityMeshProcessor` | 运动向量 |
| Translucency | `FTranslucencyPassMeshProcessor` | 半透明 |
| Custom Depth | `FCustomDepthPassMeshProcessor` | 自定义深度 |

---

## 8.4 Base Pass 与 GBuffer 布局

### 8.4.1 Base Pass 概述

**源文件**：`BasePassRendering.h/cpp/inl`

Base Pass 是延迟渲染管线的核心，负责将所有不透明物体的材质属性写入 GBuffer。UE5 使用 **模板化 Shader 类** 实现不同光照贴图策略下的 Base Pass：

```cpp
template<typename LightMapPolicyType>
class TBasePassVS : public FMeshMaterialShader { ... };

template<typename LightMapPolicyType>
class TBasePassPS : public FMeshMaterialShader { ... };
```

### 8.4.2 GBuffer 布局

**源文件**：`Engine/Source/Runtime/RenderCore/Public/GBufferInfo.h`

UE5 的 GBuffer 布局通过 `EGBufferSlot` 枚举定义，支持多种压缩格式。典型的 GBuffer 配置如下：

```
┌───────────────────────────────────────────────────────────────┐
│                     GBuffer 布局（PC 延迟渲染）                │
├──────────┬────────────┬──────────────────────────────────────┤
│  Target  │   格式     │  内容                                 │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferA │ R10G10B10A2│ WorldNormal.xyz (八面体编码)          │
│          │            │ PerObjectGBufferData (2 bits)         │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferB │ R8G8B8A8   │ Metallic | Specular | Roughness      │
│          │            │ ShadingModelId (4b) | SelectiveOutput │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferC │ R8G8B8A8   │ BaseColor.rgb | GenericAO             │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferD │ R8G8B8A8   │ CustomData (材质特定，如次表面颜色、  │
│          │            │ 清漆、各向异性等)                     │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferE │ R8G8B8A8   │ PrecomputedShadowFactor              │
│          │            │ (预计算阴影)                          │
├──────────┼────────────┼──────────────────────────────────────┤
│ Velocity │ R16G16F    │ 运动向量 (屏幕空间)                   │
├──────────┼────────────┼──────────────────────────────────────┤
│ SceneColor│ R11G11B10F│ 自发光 / 直接输出颜色                 │
├──────────┼────────────┼──────────────────────────────────────┤
│ SceneDepth│ D32F/D24S8│ 深度 + 模板                           │
└──────────┴────────────┴──────────────────────────────────────┘
```

### 8.4.3 GBuffer 压缩与编码

- **法线编码**：使用八面体编码（Octahedral Encoding）将单位法线压缩到 2 个通道
- **BaseColor 压缩**：支持 RGB565、RGB444 等压缩模式
- **GBuffer 量化**：支持 6-bit、4-bit、2-bit 量化精度级别
- **Shading Model ID**：使用 4 位编码，支持最多 16 种着色模型

### 8.4.4 Substrate（UE5.x 新材质系统）

UE5 新版本引入 Substrate 材质系统，替代传统 GBuffer 方案：
- `Substrate::AddSubstrateDBufferBasePass()` — DBuffer 集成
- `Substrate::AddSubstrateMaterialClassificationPass()` — 材质分类
- 支持多层材质、更灵活的着色模型

---

## 8.5 光照系统：直接光

### 8.5.1 灯光收集与排序

**源文件**：`LightRendering.h/cpp`

```cpp
struct FSortedLightSetSceneInfo
{
    // 按类型排序的灯光列表
    TArray<FSortedLightSceneInfo> SortedLights;

    // 灯光类型范围索引
    int32 SimpleLightsEnd;        // 简单光（粒子等）结束位置
    int32 ClusteredSupportedEnd;  // 支持聚类的灯光结束
    int32 MegaLightsEnd;          // MegaLights 结束
    int32 UnbatchedLightStart;    // 非批量灯光开始
};
```

### 8.5.2 延迟光照 Pass

```
RenderLights()
│
├── 1. Simple Lights                    // 简单光（无阴影粒子光源）
│      └── 批量处理，低开销
│
├── 2. Directional Light                // 平行光（全屏 Pass）
│      ├── 全屏三角形绘制
│      ├── 读取 GBuffer 数据
│      ├── CSM / VSM 阴影采样
│      ├── 大气透射 (Atmospheric Transmittance)
│      └── 输出到 SceneColor（加法混合）
│
├── 3. Tiled/Clustered Local Lights     // 分块/聚类局部光
│      ├── 光照网格构建（PrepareForwardLightData）
│      ├── Frustum 分块剔除
│      └── 批量处理多个灯光
│
└── 4. Unbatched Local Lights           // 非批量局部光
       ├── 点光源 → 球体 Stencil Pass
       ├── 聚光灯 → 锥体 Stencil Pass
       ├── 逐光照读取 GBuffer
       └── 阴影采样 + 光照计算
```

### 8.5.3 灯光场景代理

```cpp
class FLightSceneProxy
{
    FLightSceneInfo* LightSceneInfo;    // 场景光照信息
    FLinearColor Color;                  // 光照颜色
    float Intensity;                     // 强度
    float AttenuationRadius;             // 衰减半径
    bool bCastShadows;                   // 是否投射阴影
    uint8 LightType;                     // 光源类型
    // ...
};
```

### 8.5.4 MegaLights（UE5.4+）

MegaLights 是 UE5 新增的大面积光源优化系统：
- 使用重要性采样（Importance Sampling）选择光照贡献最大的灯光
- 异步计算生成采样模式
- 与 Lumen 集成实现高质量多光源间接光照

---

## 8.6 阴影系统

### 8.6.1 阴影类型总览

| 阴影类型 | 适用光源 | 技术特点 |
|----------|---------|---------|
| Cascaded Shadow Maps (CSM) | 平行光 | 多级联分辨率，近处高精度 |
| Virtual Shadow Maps (VSM) | 所有类型 | 虚拟化页面，按需渲染 |
| Per-Object Shadow | 移动物体 | 单独阴影图 |
| Distance Field Shadow | 平行光 | 基于 SDF 的软阴影 |
| Ray Traced Shadow | 所有类型 | 硬件光追（可选） |
| Contact Shadow | 所有类型 | 屏幕空间接触阴影 |

### 8.6.2 级联阴影图（CSM）

```
┌──────────────────────────────────────────────────┐
│              Cascaded Shadow Maps                │
│                                                  │
│   Camera ──▶ ┌─────┬─────┬─────┬──────┐        │
│              │ C0  │ C1  │ C2  │  C3  │        │
│              │近距 │中距  │远距 │最远距│        │
│              │高分 │中分  │低分 │最低分│        │
│              └─────┴─────┴─────┴──────┘        │
│                                                  │
│   每个级联独立的 Shadow Depth Pass               │
│   分辨率：通常 2048×2048 per cascade             │
│   PCF / PCSS 软阴影滤波                          │
└──────────────────────────────────────────────────┘
```

---

## 8.7 全局光照：Lumen

> 详见 [Chapter08-7-Lumen.md](Chapter08-7-Lumen.md)

---

## 8.8 Nanite 虚拟几何体

> 详见 [Chapter08-8-Nanite.md](Chapter08-8-Nanite.md)

---

## 8.9 Virtual Shadow Maps（UE5）

### 8.9.1 VSM 系统架构总览

Virtual Shadow Maps（虚拟阴影图）是 UE5 引入的全新阴影系统，取代传统级联阴影图。其核心理念是**虚拟化**——使用一张巨大的虚拟阴影纹理，仅按需为可见区域分配物理内存页。

**源文件目录**：`Engine/Source/Runtime/Renderer/Private/VirtualShadowMaps/`

| 文件 | 行数 | 职责 |
|------|------|------|
| `VirtualShadowMapArray.h/cpp` | ~6,300 | 核心 VSM 阵列管理 |
| `VirtualShadowMapCacheManager.h/cpp` | ~3,000 | 帧间缓存管理 |
| `VirtualShadowMapClipmap.h/cpp` | ~820 | 平行光 Clipmap |
| `VirtualShadowMapProjection.h/cpp` | ~960 | 阴影投影采样 |
| `VirtualShadowMapShaders.h` | ~80 | Shader 基类 |

**Shader 文件目录**：`Engine/Shaders/Private/VirtualShadowMaps/`（约 37 个 .usf/.ush 文件）

```
┌─────────────────────────────────────────────────────────────────┐
│                   VSM 架构总览                                    │
│                                                                   │
│   虚拟纹理空间                    物理页面池                      │
│   ┌──────────────┐              ┌──────────┐                     │
│   │ 16K×16K pages│    页表      │ 物理页面  │                    │
│   │ per shadow   │───────────▶│ 128×128   │                    │
│   │ map          │  (Virtual   │ texels    │                    │
│   │              │   → Physical)│ per page  │                    │
│   │  仅标记可见  │              │           │                    │
│   │  区域的页面  │              │ 按需分配  │                    │
│   └──────────────┘              │ LRU 驱逐  │                    │
│                                  └──────────┘                     │
│                                                                   │
│   支持:                                                           │
│   • 平行光 → Clipmap（多级联旋转平移）                            │
│   • 点光源/聚光灯 → 立方体面/锥体投影                            │
│   • 静态/动态几何体分离缓存                                       │
│   • 与 Nanite 深度集成（共享光栅化管线）                          │
└─────────────────────────────────────────────────────────────────┘
```

### 8.9.2 核心数据结构

#### FVirtualShadowMapArray

这是 VSM 系统的核心管理类，负责每帧的 VSM 资源管理：

```cpp
class FVirtualShadowMapArray
{
    // GPU 资源
    FRDGTextureRef PhysicalPagePoolRDG;     // 物理阴影深度存储（Texture2DArray）
    FRDGTextureRef PageTableRDG;            // 虚拟→物理页面映射表
    FRDGTextureRef PageFlagsRDG;            // 页面状态标志
    FRDGTextureRef PageReceiverMasksRDG;    // 8×8 接收者可见性掩码
    FRDGTextureRef HZBPhysicalArrayRDG;     // 分层 Z-Buffer
    FRDGBufferRef ProjectionDataRDG;        // 投影矩阵参数
    FRDGBufferRef CachedPageInfosRDG;       // 缓存页面元数据

    // 分配管理
    int32 NumFullShadowMaps;                // 完整 VSM 数量
    int32 NumSinglePageShadowMaps;          // 单页 VSM 数量
    int32 NumShadowMapSlots;                // 总 VSM 槽位
};
```

#### FVirtualShadowMapProjectionShaderData

每个灯光的投影变换数据，传递到 GPU Shader：

```cpp
struct FVirtualShadowMapProjectionShaderData
{
    FMatrix44f TranslatedWorldToShadowUVMatrix;  // 世界→阴影UV
    FMatrix44f ShadowViewToClipMatrix;           // 阴影视图→裁剪
    FVector3f LightDirection;                     // 光照方向
    uint32 LightType;                             // 光源类型
    float LightRadius;                            // 光源半径
    float LightSourceRadius;                      // 光源面积半径（软阴影）

    // Clipmap 专用
    FVector3f ClipmapWorldOriginOffset;           // Clipmap 原点偏移
    uint32 ClipmapLevel;                          // Clipmap 级别
};
```

### 8.9.3 页面管理系统

#### 虚拟地址空间

```
页面大小:         128×128 texels
虚拟空间:         128×128 pages (Level 0)
总虚拟分辨率:     16,384×16,384 texels
Mip 层级:         最多 8 级 (VSM_MAX_MIP_LEVELS)
单页 VSM 上限:    8,192 个 (VSM_MAX_SINGLE_PAGE_SHADOW_MAPS)
```

#### 页面标志位（Page Flags）

定义于 `VirtualShadowMapPageAccessCommon.ush`：

```
VSM_FLAG_ALLOCATED        (1<<0)  // 已分配物理内存
VSM_FLAG_DYNAMIC_UNCACHED (1<<1)  // 动态内容需重新渲染
VSM_FLAG_STATIC_UNCACHED  (1<<2)  // 静态内容需重新渲染
VSM_FLAG_DETAIL_GEOMETRY  (1<<3)  // 非粗糙页面
VSM_FLAG_PRIMARY_REQUEST  (1<<4)  // 主要可见性请求
VSM_FLAG_SECONDARY_REQUEST(1<<5)  // 次要预滤波请求

// 扩展标志
VSM_EXTENDED_FLAG_DYNAMIC_INITIALIZED   // 动态页面已初始化
VSM_EXTENDED_FLAG_STATIC_INITIALIZED    // 静态页面已初始化
VSM_EXTENDED_FLAG_INVALIDATE_DYNAMIC    // 需重新渲染动态内容
VSM_EXTENDED_FLAG_INVALIDATE_STATIC     // 需重新渲染静态内容
VSM_EXTENDED_FLAG_UNREFERENCED          // 本帧未被引用
```

#### 页面分配流程

```
┌────────────────────┐
│ 1. 页面标记        │  从屏幕像素/Froxel 反投影到阴影空间
│    BeginMarkPages  │  确定需要哪些虚拟页面
└────────┬───────────┘
         ▼
┌────────────────────┐
│ 2. 缓存失效        │  检查 Primitive 变化（移动/添加/删除）
│    ProcessInvalid  │  标记受影响页面需重新渲染
└────────┬───────────┘
         ▼
┌────────────────────┐
│ 3. 物理页面分配    │  为标记的虚拟页面分配物理内存
│    BuildPageAlloc  │  使用 LRU 策略驱逐未使用页面
└────────┬───────────┘
         ▼
┌────────────────────┐
│ 4. 更新页表        │  建立虚拟→物理映射关系
│    UpdatePageAddrs │  写入 PageTable 纹理
└────────────────────┘
```

### 8.9.4 Clipmap（平行光阴影）

**源文件**：`VirtualShadowMapClipmap.h/cpp`

平行光使用 Clipmap 方案，围绕相机位置组织多级联的阴影区域：

```cpp
class FVirtualShadowMapClipmap
{
    struct FLevelData
    {
        FMatrix ViewToClip;                // 级联视图→裁剪矩阵
        FVector WorldCenter;               // 级联世界中心
        FInt64Point CornerOffset;          // 页面空间角落偏移
        FVector2f DynamicDepthCullRange;   // Z 范围剔除
    };

    TArray<FLevelData> LevelData;          // 各级联数据
    int32 FirstLevel;                      // 起始级联（最精细）
    FMatrix WorldToLightViewRotationMatrix; // 世界→光照旋转
};
```

```
┌──────────────────────────────────────────────────┐
│              VSM Clipmap 层级结构                  │
│                                                    │
│   Level 6 (最精细):  覆盖约 64m，分辨率最高       │
│   Level 7:           覆盖约 128m                   │
│   Level 8:           覆盖约 256m                   │
│   ...                                              │
│   Level 15-18:       粗糙页面（Coarse Pages）      │
│   ...                                              │
│   Level 22 (最粗糙): 覆盖数公里范围                │
│                                                    │
│       ┌──────────────────────┐                    │
│       │    Level N+2         │                    │
│       │   ┌──────────────┐   │                    │
│       │   │   Level N+1  │   │                    │
│       │   │  ┌────────┐  │   │                    │
│       │   │  │Level N │  │   │                    │
│       │   │  │(Camera)│  │   │                    │
│       │   │  └────────┘  │   │                    │
│       │   └──────────────┘   │                    │
│       └──────────────────────┘                    │
│                                                    │
│   关键特性:                                        │
│   • 级联随相机平移而滚动（不重新渲染整张图）       │
│   • 静态几何体缓存不受相机移动影响                 │
│   • 使用 64-bit 精度避免浮点抖动                   │
└──────────────────────────────────────────────────┘
```

**CVar 配置**：
- `r.Shadow.Virtual.Clipmap.FirstLevel` (默认 6) — 最精细级别
- `r.Shadow.Virtual.Clipmap.LastLevel` (默认 22) — 最粗糙级别
- `r.Shadow.Virtual.Clipmap.FirstCoarseLevel` (默认 15) — 粗糙级别起始
- `r.Shadow.Virtual.Clipmap.ZRangeScale` (默认 1000.0) — 深度范围缩放

### 8.9.5 缓存系统

**源文件**：`VirtualShadowMapCacheManager.h/cpp`

VSM 的帧间缓存是其性能优势的关键所在。

#### FVirtualShadowMapArrayCacheManager

```cpp
class FVirtualShadowMapArrayCacheManager
{
    // 物理页面持久存储
    TRefCountPtr<IPooledRenderTarget> PhysicalPagePool;
    TRefCountPtr<IPooledRenderTarget> HZBPhysicalPagePoolArray;

    // 按灯光索引的缓存条目
    TMap<FVirtualShadowMapCacheKey, TSharedPtr<FVirtualShadowMapPerLightCacheEntry>> CacheEntries;

    // 前帧数据
    FVirtualShadowMapArrayFrameData PrevBuffers;

    // Primitive 追踪
    TBitArray<> CachePrimitiveAsDynamic;         // 标记动态 Primitive
    TArray<uint32> LastPrimitiveInvalidatedFrame; // 上次失效帧号
};
```

#### 静态 vs 动态缓存

```
┌──────────────────────────────────────────────────────────┐
│                    VSM 缓存策略                            │
│                                                            │
│   静态缓存 (Static Cache):                                │
│   • 适用于不移动的几何体                                   │
│   • 渲染一次后无限复用                                     │
│   • 仅在 Primitive 失效时重新渲染                          │
│   • 转换阈值: r.Shadow.Virtual.Cache.FramesStaticThreshold │
│     (默认 100 帧无失效 → 视为静态)                         │
│                                                            │
│   动态缓存 (Dynamic Cache):                               │
│   • 适用于移动/动画物体                                   │
│   • 每帧重新渲染受影响页面                                │
│   • 与静态缓存合并后输出最终阴影                          │
│                                                            │
│   Static + Dynamic = Final Shadow                         │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐            │
│   │ 静态页面 │ + │ 动态页面 │ = │ 最终阴影 │            │
│   │(缓存复用)│   │(每帧渲染)│   │          │            │
│   └──────────┘   └──────────┘   └──────────┘            │
└──────────────────────────────────────────────────────────┘
```

#### 缓存失效触发条件

| 触发条件 | 说明 |
|----------|------|
| Primitive 变换改变 | 物体移动/旋转/缩放 |
| Primitive 添加/删除 | 场景物体增减 |
| 可变形网格 | `bHasDeformableMesh` 标记的物体 |
| WPO 动画 | 基于距离阈值的 World Position Offset |
| 灯光移动 | Clipmap 级联平移/重定位 |
| 接收者可见性 | 像素/Froxel 标记可见页面变化 |

#### GPU 侧失效处理

通过 `VirtualShadowMapCacheGPUInvalidation.usf` 在 GPU 上执行：
- 处理 Primitive 实例更新
- 可选 HZB 遮挡测试（`r.Shadow.Virtual.Cache.InvalidateUseHZB`）
- 跳过被完全遮挡的 Primitive 的失效处理

### 8.9.6 渲染流程

#### Nanite 几何体渲染

```cpp
void FVirtualShadowMapArray::RenderVirtualShadowMapsNanite(...)
{
    // 1. 为每个 VSM Mip 创建 Nanite PackedView
    CreateMipViews();

    // 2. 执行 Nanite 剔除 + 光栅化
    //    Nanite 直接输出深度到 PhysicalPagePool
    Nanite::CullRasterize(CullingContext, RasterContext, ...);

    // 3. 收集性能反馈（HW/SW cluster 数量）
    //    用于动态分辨率调节
}
```

#### 非 Nanite 几何体渲染

```cpp
void FVirtualShadowMapArray::RenderVirtualShadowMapsNonNanite(...)
{
    // 1. 构建每页绘制命令
    //    Shader: VirtualShadowMapBuildPerPageDrawCommands.usf

    // 2. 渲染到未缓存页面
    //    使用 Shadow Depth Pass 的 Mesh 命令

    // 3. 可选 HZB 遮挡剔除
}
```

### 8.9.7 阴影投影（Projection）

**源文件**：`VirtualShadowMapProjection.h/cpp`
**Shader**：`VirtualShadowMapProjection.usf`

在主渲染管线的光照阶段，VSM 通过以下步骤采样阴影：

```
┌─────────────────────────────────────────────────────────┐
│                VSM 阴影投影流程                           │
│                                                           │
│  1. 像素世界位置 → 阴影 UV 空间变换                      │
│  2. 查询 PageTable → 获取物理页面地址                    │
│  3. SMRT 多射线采样（软阴影）                            │
│  4. 输出阴影因子到 SceneColor                            │
└─────────────────────────────────────────────────────────┘
```

#### SMRT（Screen-space Multi-Ray Tracing）

SMRT 是 VSM 实现软阴影的核心算法：

```
对每个屏幕像素:
  沿光照方向发射 N 条射线（默认 7 条）
  每条射线在阴影空间中步进 M 个采样点（默认 8 个）
  统计遮挡比例 → 得到半影过渡

  自适应射线数（r.Shadow.Virtual.SMRT.AdaptiveRayCount）:
  若检测到完全遮挡或完全可见 → 提前退出
```

### 8.9.8 动态分辨率管理

VSM 支持根据 GPU 负载动态调节阴影分辨率：

```
r.Shadow.Virtual.DynamicRes.MaxPagePoolLoadFactor (默认 0.85)
  → 当物理页面池使用率超过阈值时降低分辨率

r.Shadow.Virtual.DynamicRes.TimeBudgetMs
  → 基于渲染时间预算调节

r.Shadow.Virtual.DynamicRes.MaxResolutionLodBias (默认 2.0)
  → 最大降分辨率偏移量
```

### 8.9.9 资源开销

```
典型物理页面池配置:
  默认: 2,048 页 ≈ 32 MB 阴影深度数据
  含静态缓存: ≈ 64 MB（双阵列）
  含动态 HZB: 额外 8-16 MB

页表元数据开销:
  PageTable 纹理:      ~512 KB
  PageFlags 纹理:      ~512 KB
  PageReceiverMasks:   ~512 KB（若启用）
  ProjectionData:      动态，取决于灯光数量
  总元数据:            ~2-4 MB（典型场景）
```

### 8.9.10 关键 CVar

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Shadow.Virtual.Enable` | 1 | 主开关 |
| `r.Shadow.Virtual.MaxPhysicalPages` | 2048 | 物理页面池容量 |
| `r.Shadow.Virtual.Cache` | 1 | 缓存开关 |
| `r.Shadow.Virtual.Cache.AllocateViaLRU` | 1 | LRU 分配策略 |
| `r.Shadow.Virtual.SMRT.RayCountDirectional` | 7 | 平行光 SMRT 射线数 |
| `r.Shadow.Virtual.SMRT.RayCountLocal` | 7 | 局部光 SMRT 射线数 |
| `r.Shadow.Virtual.SMRT.SamplesPerRayDirectional` | 8 | 平行光每射线采样数 |
| `r.Shadow.Virtual.NormalBias` | 0.5 | 法线偏移 |
| `r.Shadow.Virtual.ScreenRayLength` | 0.015 | 接收者偏移距离 |
| `r.Shadow.Virtual.UseHZB` | 1 | HZB 遮挡剔除 |
| `r.Shadow.Virtual.MarkPixelPages` | 1 | 像素级页面标记 |
| `r.Shadow.Virtual.MarkPagesUsingFroxels` | 1 | Froxel 页面标记 |

---

## 8.10 后处理管线

### 8.10.1 后处理链概述

**源文件**：`PostProcess/` 目录

UE5 的后处理管线在所有场景渲染完成后执行，以固定顺序应用一系列全屏图像效果：

```
SceneColor (HDR)
     │
     ▼
┌─────────────────┐
│ Eye Adaptation  │  自动曝光 / 手动曝光
└────────┬────────┘
         ▼
┌─────────────────┐
│     Bloom       │  多层降采样 → 模糊 → 叠加
└────────┬────────┘
         ▼
┌─────────────────┐
│  Depth of Field │  BokehDOF / DiaphragmDOF（光圈模拟）
└────────┬────────┘
         ▼
┌─────────────────┐
│  Motion Blur    │  基于速度向量的运动模糊
└────────┬────────┘
         ▼
┌─────────────────┐
│   TSR / TAA     │  时序超分辨率 / 时序抗锯齿
└────────┬────────┘
         ▼
┌─────────────────┐
│ Lens Distortion │  镜头畸变
└────────┬────────┘
         ▼
┌─────────────────┐
│  Color Grading  │  LUT 颜色校正
└────────┬────────┘
         ▼
┌─────────────────┐
│  Tone Mapping   │  HDR → SDR（ACES / Filmic）
└────────┬────────┘
         ▼
┌─────────────────┐
│  FXAA (可选)    │  快速近似抗锯齿（若未用 TAA/TSR）
└────────┬────────┘
         ▼
┌─────────────────┐
│ UI Composition  │  最终 UI 合成输出
└─────────────────┘
```

### 8.10.2 TSR（Temporal Super Resolution）

**源文件**：`PostProcess/TemporalSuperResolution.cpp`

TSR 是 UE5 的核心时域超分辨率系统，替代传统 TAA：

- **输入**：低分辨率渲染结果 + 运动向量 + 深度
- **核心算法**：
  - 子像素抖动采样（Halton 序列）
  - 运动向量重投影历史帧
  - 邻域裁剪（Neighborhood Clamping）抗鬼影
  - 闪烁检测与抑制（`AddTSRMeasureFlickeringLuma`）
  - 薄几何体覆盖率检测
- **输出**：原始分辨率或更高分辨率的抗锯齿图像
- **性能**：支持 Screen Percentage（如 50% → 100% 超分）

### 8.10.3 Bloom

多层级降采样→高斯模糊→逐级叠加：

```
SceneColor
  → Downsample 1/2
    → Downsample 1/4
      → Downsample 1/8
        → Downsample 1/16
          → Downsample 1/32 (最模糊)
        ← Upsample + Blend
      ← Upsample + Blend
    ← Upsample + Blend
  ← Upsample + Blend
← Final Blend → SceneColor
```

### 8.10.4 Tone Mapping

UE5 支持多种色调映射曲线：
- **ACES**（Academy Color Encoding System）— 默认
- **Filmic** — 类似胶片的 S 曲线
- **Legacy** — UE4 风格

---

## 8.11 大气与天空

### 8.11.1 Sky Atmosphere

**源文件**：`SkyAtmosphereRendering.h/cpp`

基于物理的大气散射模型，使用预计算 LUT：

```
┌──────────────────────────────────────────────┐
│           Sky Atmosphere LUTs                │
│                                              │
│  1. Transmittance LUT                        │
│     大气透射率查找表                          │
│     维度: (Height, CosViewAngle)             │
│                                              │
│  2. Multi-Scattering LUT                     │
│     多重散射查找表                            │
│     维度: (Height, CosViewAngle)             │
│                                              │
│  3. Sky-View LUT                             │
│     天空视图查找表                            │
│     维度: (Azimuth, Elevation)               │
│                                              │
│  4. Aerial Perspective LUT                   │
│     大气透视查找表（3D）                      │
│     维度: (X, Y, Depth)                      │
└──────────────────────────────────────────────┘
```

### 8.11.2 体积云（Volumetric Cloud）

**源文件**：`VolumetricCloudRendering.h/cpp`

- 基于 Ray Marching 的体积云渲染
- 使用噪声纹理定义云形
- 支持异步计算（`r.VolumetricCloud.AsyncCompute`）
- 支持降分辨率渲染后重建

### 8.11.3 指数高度雾（Exponential Height Fog）

```
FogDensity = FogDensity0 * exp(-FogHeightFalloff * (Height - FogHeight))
```

- 支持两层雾密度
- 支持方向性散射（Directional Inscattering）
- 与体积雾（Volumetric Fog）协同

### 8.11.4 体积雾（Volumetric Fog）

**源文件**：`VolumetricFog.h/cpp`

使用 Froxel 网格的 3D 体积雾：

```
1. 注入阶段: 将灯光散射/吸收注入 3D Froxel 网格
2. 传播阶段: 沿视线方向累积散射
3. 合成阶段: 在最终渲染时从 Froxel 采样雾效果
```

---

## 8.12 关键源码文件索引

### C++ 文件

| 文件路径 | 职责 |
|----------|------|
| `Renderer/Private/DeferredShadingRenderer.h/cpp` | 延迟渲染器主类与 Render() |
| `Renderer/Private/SceneRendering.h/cpp` | 场景渲染器基类 |
| `Renderer/Private/SceneVisibility.h/cpp` | 可见性与剔除 |
| `Renderer/Private/BasePassRendering.h/cpp` | Base Pass 渲染 |
| `Renderer/Private/LightRendering.h/cpp` | 延迟光照 |
| `Renderer/Private/ShadowRendering.h/cpp` | 阴影总管理 |
| `Renderer/Private/ShadowDepthRendering.h/cpp` | 阴影深度渲染 |
| `Renderer/Private/ShadowSetup.cpp` | 阴影设置 |
| `Renderer/Private/VirtualShadowMaps/*.h/cpp` | VSM 系统 |
| `Renderer/Public/MeshPassProcessor.h/cpp` | Mesh Drawing Pipeline |
| `Renderer/Private/MeshDrawCommands.h/cpp` | 绘制命令管理 |
| `Renderer/Private/PostProcess/*.h/cpp` | 后处理效果 |
| `Renderer/Private/SkyAtmosphereRendering.h/cpp` | 天空大气 |
| `Renderer/Private/VolumetricCloudRendering.h/cpp` | 体积云 |
| `Renderer/Private/VolumetricFog.h/cpp` | 体积雾 |
| `RenderCore/Public/GBufferInfo.h` | GBuffer 布局定义 |

### Shader 文件

| 文件路径 | 职责 |
|----------|------|
| `Shaders/Private/DeferredLightingCommon.ush` | 延迟光照公共函数 |
| `Shaders/Private/BasePassCommon.ush` | Base Pass 公共函数 |
| `Shaders/Private/ShadowProjectionCommon.ush` | 阴影投影公共函数 |
| `Shaders/Private/VirtualShadowMaps/*.usf/ush` | VSM Shader（37 个文件） |
| `Shaders/Private/PostProcessCommon.ush` | 后处理公共函数 |
| `Shaders/Private/SkyAtmosphereCommon.ush` | 天空大气 Shader |
| `Shaders/Private/VolumetricCloudCommon.ush` | 体积云 Shader |
| `Shaders/Private/VolumetricFogCommon.ush` | 体积雾 Shader |

---

## 8.13 总结

UE5 的 PC 延迟渲染管线是一个高度模块化、可扩展的系统：

```
┌────────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ 可见性/剔除 │→│ GBuffer  │→│ 光照/阴影 │→│ 后处理   │
│            │  │ (Base    │  │ (Deferred│  │ (TSR,    │
│ Frustum    │  │  Pass)   │  │  Lights, │  │  Bloom,  │
│ HZB       │  │          │  │  VSM,    │  │  Tone    │
│ Instance   │  │ Nanite   │  │  Lumen)  │  │  Map)    │
│ Culling    │  │ Raster   │  │          │  │          │
└────────────┘  └──────────┘  └──────────┘  └──────────┘
```

**核心创新点**：
1. **Virtual Shadow Maps** — 虚拟化页面按需渲染 + 帧间缓存，大幅降低阴影开销
2. **Nanite 集成** — GPU 驱动的几何体管理，与 VSM 共享光栅化管线
3. **Lumen 集成** — 实时全局光照与反射
4. **TSR** — 时域超分辨率取代传统抗锯齿
5. **MegaLights** — 大规模多光源优化
6. **异步计算** — Lumen 间接光、体积云等利用异步计算队列并行
