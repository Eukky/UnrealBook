# 第8章 Renderer 模块源码解析

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/`

本章深入分析 UE5 延迟渲染管线（Deferred Shading Pipeline）的完整实现，涵盖场景渲染器架构、可见性系统、Mesh Drawing Pipeline、GPUScene、GBuffer、光照、阴影（含 Virtual Shadow Maps）、后处理等核心子系统。Lumen、Nanite、GPUScene 和 Ray Tracing 基础设施由于体量较大或横跨多个子系统，分别在独立章节中单独详解。

---

## 章节目录

| 节 | 标题 | 文件 |
|----|------|------|
| 8.1 | FSceneRenderer / FDeferredShadingSceneRenderer 总览 | [Chapter08-1-SceneRenderer.md](Chapter08-1-SceneRenderer.md) |
| 8.2 | 可见性、遮挡与实例剔除 | [Chapter08-2-Visibility.md](Chapter08-2-Visibility.md) |
| 8.3 | Mesh Drawing Pipeline：FMeshPassProcessor | [Chapter08-3-MeshDrawPipeline.md](Chapter08-3-MeshDrawPipeline.md) |
| 8.4 | Base Pass 与 GBuffer 布局 | [Chapter08-4-BasePass-GBuffer.md](Chapter08-4-BasePass-GBuffer.md) |
| 8.5 | 光照系统：直接光 | [Chapter08-5-Lighting.md](Chapter08-5-Lighting.md) |
| 8.6 | 阴影系统 | [Chapter08-6-Shadows.md](Chapter08-6-Shadows.md) |
| 8.7 | 全局光照：Lumen | [Chapter08-7-Lumen.md](Chapter08-7-Lumen.md) |
| 8.8 | Nanite 虚拟几何体 | [Chapter08-8-Nanite.md](Chapter08-8-Nanite.md) |
| 8.9 | Virtual Shadow Maps（UE5） | [Chapter08-9-VirtualShadowMaps.md](Chapter08-9-VirtualShadowMaps.md) |
| 8.10 | 后处理管线 | [Chapter08-10-PostProcess.md](Chapter08-10-PostProcess.md) |
| 8.11 | 大气与天空 | [Chapter08-11-Atmosphere.md](Chapter08-11-Atmosphere.md) |
| 8.12 | Lightmass 烘焙光照系统 | [Chapter08-12-Lightmass.md](Chapter08-12-Lightmass.md) |
| 8.13 | Volumetric Lightmap 体积光照贴图 | [Chapter08-13-VolumetricLightmap.md](Chapter08-13-VolumetricLightmap.md) |
| 8.14 | Ray Tracing（硬件光追）渲染流程 | [Chapter08-14-RayTracing.md](Chapter08-14-RayTracing.md) |
| 8.15 | GPUScene 数据上传与渲染绑定 | [Chapter08-15-GPUScene.md](Chapter08-15-GPUScene.md) |

---

## 附录：关键源码文件索引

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
| `Renderer/Private/GPUScene.h/cpp` | GPUScene 缓冲分配、Scene/动态 Primitive 上传、实例清理与 GPU 写回 |
| `Renderer/Public/GPUSceneWriter.h` | GPUScene 写回委托与参数结构定义 |
| `Renderer/Private/RayTracing/*.h/cpp` | 硬件光追场景、RTPSO、SBT 与各效果 Pass |
| `Renderer/Private/Lumen/*HardwareRayTracing*.cpp` | Lumen 硬件光追路径 |
| `Renderer/Private/PathTracing.cpp` | 路径追踪渲染器 |
| `Renderer/Public/MeshPassProcessor.h/cpp` | Mesh Drawing Pipeline |
| `Renderer/Private/MeshDrawCommands.h/cpp` | 绘制命令管理 |
| `Renderer/Private/PostProcess/*.h/cpp` | 后处理效果 |
| `Renderer/Private/SkyAtmosphereRendering.h/cpp` | 天空大气 |
| `Renderer/Private/VolumetricCloudRendering.h/cpp` | 体积云 |
| `Renderer/Private/VolumetricFog.h/cpp` | 体积雾 |
| `Renderer/Private/LightMapRendering.h/cpp` | Lightmap 渲染集成 |
| `Renderer/Private/PrecomputedVolumetricLightmap.cpp` | 体积光照贴图运行时 |
| `RenderCore/Public/GBufferInfo.h` | GBuffer 布局定义 |
| `Engine/Public/LightMap.h` | FLightMap2D 光照贴图数据 |
| `Engine/Public/PrecomputedVolumetricLightmap.h` | 体积光照贴图数据结构 |
| `Programs/UnrealLightmass/Private/Lighting/*` | Lightmass 烘焙算法 |
| `Plugins/Experimental/GPULightmass/*` | GPU Lightmass 插件 |

### Shader 文件

| 文件路径 | 职责 |
|----------|------|
| `Shaders/Private/DeferredLightingCommon.ush` | 延迟光照公共函数 |
| `Shaders/Private/BasePassCommon.ush` | Base Pass 公共函数 |
| `Shaders/Private/ShadowProjectionCommon.ush` | 阴影投影公共函数 |
| `Shaders/Private/VirtualShadowMaps/*.usf/ush` | VSM Shader（37 个文件） |
| `Shaders/Private/RayTracing/*.usf/ush` | 通用硬件光追 Shader |
| `Shaders/Private/Lumen/*HardwareRayTracing*.usf/ush` | Lumen 硬件光追 Shader |
| `Shaders/Private/PostProcessCommon.ush` | 后处理公共函数 |
| `Shaders/Private/SkyAtmosphereCommon.ush` | 天空大气 Shader |
| `Shaders/Private/VolumetricCloudCommon.ush` | 体积云 Shader |
| `Shaders/Private/VolumetricFogCommon.ush` | 体积雾 Shader |
| `Shaders/Private/VolumetricLightmapShared.ush` | 体积光照贴图采样 Shader |
| `Shaders/Private/VolumetricLightmapStreaming.usf` | 体积光照贴图流送 Shader |

---

## 总结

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
7. **Lightmass** — 离线烘焙全局光照（Photon Mapping + Irradiance Cache + Final Gather）
8. **Volumetric Lightmap** — 自适应砖块稀疏体积光照，为动态物体提供预计算间接光
9. **Ray Tracing 基础设施** — 统一的 BLAS / TLAS、RTPSO 与 SBT，为阴影、SkyLight、Lumen HWRT、Path Tracing 提供底座
10. **GPUScene** — 将 Primitive / Instance / Payload / Light 数据统一镜像到 GPU，服务 Mesh Draw、实例剔除、VSM、Ray Tracing 与 Lumen
