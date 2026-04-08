# 第8.1节 FSceneRenderer / FDeferredShadingSceneRenderer 总览

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/`

---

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

### 8.1.4 Ray Tracing 在主渲染流程中的挂点

Ray Tracing 在当前 Renderer 中不是单独的一个阶段，而是横跨 `InitViews`、Base Pass 前后、Lighting 以及 Path Tracing 的一套共享基础设施。按主流程看，关键挂点可以压缩为：

```cpp
BeginInitViews()
{
    InitializeRayTracingFlags_RenderThread();
    RayTracing::CreateGatherInstancesTaskData(...);
    RayTracing::AddView(...);
    RayTracing::BeginGatherInstances(...);
}

Render()
{
    RayTracing::FinishGatherInstances(...);
    DispatchRayTracingWorldUpdates(...);   // BLAS / TLAS 更新
    SetupRayTracingLightDataForViews(...); // Light Grid / Uniform
    SetupRayTracingRenderingData(...);     // RTPSO + SBT + HitGroup 绑定

    RenderRayTracingShadows(...);
    RenderRayTracingAmbientOcclusion(...);
    RenderRayTracingSkyLight(...);
    RenderRayTracingTranslucency(...);
    RenderLumenHardwareRayTracing*(...);
    RenderPathTracing(...);
}
```

需要注意的是，`SetupRayTracingRenderingData()` 并不会固定在单一 Phase 中同步，而是会尽可能推迟到“真正要消费 RT 数据”的最后一刻，这样 BLAS / TLAS 构建就能与 Base Pass、Lumen 异步计算、体积云等工作重叠。

关于这条链路的详细展开，见 [Chapter08-14-RayTracing.md](Chapter08-14-RayTracing.md)。

### 8.1.5 GPUScene 在主渲染流程中的挂点

GPUScene 在当前 Renderer 里同样不是一个独立 Phase，而是横跨 **Scene Update** 和 **View Render** 的共享数据层。主流程可以压缩成下面两条链：

```cpp
FScene::UpdateAllPrimitiveSceneInfos()
{
    GPUScene.OnPreSceneUpdate(...);          // Updated / Deleted -> dirty
    FPrimitiveSceneInfo::AllocateGPUSceneInstances(...);
    GPUScene.OnPostSceneUpdate(...);         // Added -> AddedMask
    GPUScene.Update(...);                    // 持久 Primitive / Light 数据上传
    SceneExtensionsUpdaters.PostGPUSceneUpdate(...);
}

FDeferredShadingSceneRenderer::Render()
{
    FGPUSceneScopeBeginEndHelper GPUSceneScopeBeginEndHelper(...);

    BeginInitViews(...);
    FinishGatherDynamicMeshElements(...);

    for (FViewInfo& View : AllViews)
    {
        Scene->GPUScene.UploadDynamicPrimitiveShaderDataForView(GraphBuilder, View);
    }

    ViewDataManager.InitInstanceState(...);
    GetSceneExtensionsRenderers().UpdateSceneUniformBuffer(...);
    InstanceCullingManager.BeginDeferredCulling(...);
}
```

这条顺序说明 GPUScene 的职责不是“替代 Mesh Draw”，而是先把 Scene Primitive 与 Dynamic Primitive 统一同步到 GPU Buffer，再把 `PrimitiveId` / `InstanceSceneDataOffset` 交给 Mesh Draw、Instance Culling、Shadow、Ray Tracing、VSM、Lumen 等后续消费者。

关于这条链路的详细展开，见 [Chapter08-15-GPUScene.md](Chapter08-15-GPUScene.md)。
