# 第8.14节 Ray Tracing（硬件光追）渲染流程源码解析

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/RayTracing/`
>
> **相关路径**：
> - `Engine/Source/Runtime/Renderer/Private/DeferredShadingRenderer.cpp`
> - `Engine/Source/Runtime/Renderer/Private/SceneVisibility.cpp`
> - `Engine/Source/Runtime/Renderer/Private/Lumen/*HardwareRayTracing*.cpp`
> - `Engine/Source/Runtime/Renderer/Private/PathTracing.cpp`

---

## 8.14.1 本章讨论的边界

当前 UE5 Renderer 中的 Ray Tracing 并不是一个孤立的 “全屏 Pass”，而是一套跨多个阶段复用的基础设施：

1. 先决定本帧哪些 View 真的需要光追。
2. 再从可见 Primitive 中收集光追实例，准备 BLAS / TLAS。
3. 接着按本帧要执行的效果组装 RTPSO 与 Shader Binding Table（SBT）。
4. 最后由阴影、AO、SkyLight、Translucency、Lumen HWRT、Path Tracing 等 Pass 复用这套场景与绑定数据。

因此，本章聚焦的是 **Renderer 里的硬件光追运行时流程**，重点分析：

- `RayTracing.cpp`：实例收集与场景选项
- `RayTracingScene.cpp`：TLAS 资源与 Build
- `RayTracingMaterialHitShaders.cpp`：RTPSO / HitGroup 绑定
- `RayTracingShaderBindingTable.cpp`：SBT 管理
- 各种具体效果 Pass 如何消费 TLAS

本章**不展开**以下内容：

- `ScreenSpaceRayTracing.cpp` 一类屏幕空间 fallback
- `Lightmass` / `GPULightmass` 这类离线或半离线光照计算
- RHI 层 DXR / Vulkan RT 的平台后端实现细节

需要特别说明的是：在当前这份源码树里，**实时反射主线已经主要落在 Lumen Hardware Ray Tracing**，因此“反射”部分会以 `LumenReflectionHardwareRayTracing.cpp` 为主，而不是旧版独立的 `RayTracingReflections.cpp`。

---

## 8.14.2 源文件布局

### C++ 文件

| 文件 | 职责 |
|------|------|
| `RayTracing/RayTracing.h/cpp` | 组织每帧 Ray Tracing 收集任务；把 View、Primitive、SceneOptions 串起来 |
| `RayTracing/RayTracingScene.h/cpp` | 维护 `FRayTracingScene`；负责 TLAS 实例缓冲、Scratch Buffer、TLAS Build |
| `RayTracing/RayTracingMaterialHitShaders.h/cpp` | 材质命中组、默认 Hit Shader、RTPSO 创建、HitGroup 绑定 |
| `RayTracing/RayTracingShaderBindingTable.h/cpp` | 持久/瞬时 SBT 分配、Dirty 追踪、Record 管理 |
| `RayTracing/RayTracingDynamicGeometryUpdateManager.cpp` | 动态几何 BLAS 更新 |
| `RayTracing/RayTracingShadows.cpp` | 光追阴影 |
| `RayTracing/RayTracingAmbientOcclusion.cpp` | RTAO |
| `RayTracing/RaytracingSkylight.cpp` | 光追 SkyLight |
| `RayTracing/RayTracingPrimaryRays.cpp` | 光追主射线；主要给半透明等路径使用 |
| `RayTracing/RayTracingDebug.cpp` | 光追调试 / 可视化 |
| `DeferredShadingRenderer.cpp` | 把 TLAS 更新、RTPSO/SBT 绑定、各光追效果调度嵌入主 `Render()` |
| `Lumen/LumenHardwareRayTracingCommon.h/cpp` | Lumen HWRT 的公共 dispatch 包装 |
| `Lumen/LumenReflectionHardwareRayTracing.cpp` | Lumen 硬件光追反射 |
| `Lumen/LumenScreenProbeHardwareRayTracing.cpp` | Screen Probe Gather 的 HWRT 路径 |
| `Lumen/LumenRadianceCacheHardwareRayTracing.cpp` | Radiance Cache 的 HWRT 路径 |
| `Lumen/LumenSceneDirectLightingHardwareRayTracing.cpp` | Lumen 场景直接光的 HWRT 路径 |
| `PathTracing.cpp` | Path Tracer；复用 TLAS 与材质命中组，但拥有独立积分流程 |

### Shader 文件

| 文件 | 职责 |
|------|------|
| `Shaders/Private/RayTracing/*.usf/ush` | 通用硬件光追 Shader：RGS / Miss / HitGroup / 公共工具 |
| `Shaders/Private/Lumen/*HardwareRayTracing*.usf/ush` | Lumen HWRT 专用 Shader |
| `Shaders/Private/Nanite/NaniteRayTracing.usf` | Nanite 光追辅助 Shader |

---

## 8.14.3 Full Pipeline 与 Inline 两条执行路线

UE 在 Renderer 中把硬件光追分成两条兼容路线：

### 1. Full Pipeline

也就是标准 DXR / Vulkan RT Pipeline 路径，需要：

- Ray Generation Shader
- Miss Shader
- Hit Group
- RTPSO
- SBT

绝大多数传统硬件光追效果都走这条路径，例如：

- 光追阴影
- RTAO
- 光追 SkyLight
- 光追半透明
- Path Tracing
- Lumen Hardware Ray Tracing 的多数 Pass

### 2. Inline Ray Tracing

Inline 路径本质上是把光追查询嵌进 Compute Shader。它不一定需要完整的 RayGen/Miss/HitGroup 组合，但某些 RHI 仍可能要求 Inline SBT。

当前源码里可以明显看到 Inline 路径的典型使用点：

- `RayTracingShadows.cpp` 中的 `FOcclusionCS`
- `DeferredShadingRenderer.cpp` 中对 Inline SBT 的准备
- Lumen / MegaLights / 调试路径对 Inline 能力的检测

对应的统一开关逻辑在：

- `ShouldRenderRayTracingEffectInternal()`
- `r.RayTracing.AllowPipeline`
- `r.RayTracing.AllowInline`

也就是说，一个效果是否能运行，不仅取决于它自己是否启用，还取决于：

1. 当前平台支不支持 Full Pipeline / Inline。
2. 该效果声明了哪类 `ERayTracingPipelineCompatibilityFlags`。
3. 本帧 View 是否允许光追。

---

## 8.14.4 每帧总体调用链

从 `FDeferredShadingSceneRenderer::Render()` 往下看，当前源码里的 Ray Tracing 主链可以概括为：

```cpp
BeginInitViews()
{
    InitializeRayTracingFlags_RenderThread();

    RayTracing::CreateGatherInstancesTaskData(...);
    RayTracing::AddView(...);
    RayTracing::BeginGatherInstances(...);
}

// EndInitViews / Render 前半段
RayTracing::FinishGatherInstances(...);

DispatchRayTracingWorldUpdates(...)
{
    // BLAS / TLAS 更新
    DynamicGeometryUpdateManager->AddDynamicGeometryUpdatePass(...);
    RayTracingScene.Update(...);
    RayTracingScene.Build(...);
}

SetupRayTracingLightDataForViews(...);

// 在真正需要 RT 数据前，按需同步
SetupRayTracingRenderingData(...)
{
    WaitForDynamicBindings(...);
    SetupRayTracingPipelineStatesAndSBT(...);
    FinishGatherVisibleShaderBindings(...);
    SetupMaterialRayTracingHitGroupBindings(...);
    SetupLumenHardwareRayTracingHitGroupBindings(...);
    SetRayTracingBindings / CommitShaderBindingTable(...);
}

// 后续各效果消费 TLAS / SBT / RTPSO
RenderRayTracingShadows(...)
RenderRayTracingAmbientOcclusion(...)
RenderRayTracingSkyLight(...)
RenderRayTracingTranslucency(...)
RenderLumenHardwareRayTracing*(...)
RenderPathTracing(...)
```

这里最关键的一点是：**UE 不会在固定的单个阶段等待 TLAS 完成**。它会尽量早地启动 `DispatchRayTracingWorldUpdates()`，让 BLAS / TLAS Build 与 Base Pass、异步计算等工作重叠；然后只在“真正要用到 RT 数据”的位置才调用 `SetupRayTracingRenderingData()` 做同步。

这也是当前 Renderer 中光追流程看起来“分散在多个 Phase 中”的根本原因。

---

## 8.14.5 启用判定：哪些 View 会进入光追路径

### 入口：`InitializeRayTracingFlags_RenderThread()`

这一步发生在 `BeginInitViews()` 阶段，它会为每个 View 计算两个关键布尔值：

- `View.bHasAnyRayTracingPass`
- `View.bHasRayTracingShadows`

同时为整个 `ViewFamily` 设置：

- `FamilyPipelineState[bRayTracing]`
- `FamilyPipelineState[bRayTracingShadows]`

核心判定逻辑来自 `AnyRayTracingPassEnabled()`：

```cpp
bViewHasRayTracing =
    PathTracing
 || RayTracingDebug
 || RayTracingSkyLight
 || RayTracingAO
 || RayTracingTranslucency
 || RayTracingShadows
 || PluginRayTracingGI
 || Lumen::AnyLumenHardwareRayTracingPassEnabled(...)
 || MegaLights::UseHardwareRayTracing(...);
```

### `ShouldRenderRayTracingEffect()` 的职责

这个函数并不只判断 “功能开关是否打开”，还会进一步确认：

1. 当前 ShaderPlatform 是否开启 `r.RayTracing`
2. 当前 View 是否允许光追（`View.IsRayTracingAllowedForView()`）
3. 平台是否支持 Full Pipeline / Inline
4. `r.RayTracing.ForceAllRayTracingEffects` 是否做了全局覆盖

因此，Ray Tracing 在 UE 中是一个**View 级别 + Family 级别共同裁决**的系统，不是简单地看一个全局 CVar。

### SkyLight 是一个特殊例外

`ShouldRenderRayTracingSkyLight()` 之所以被单独处理，是因为它会影响 SkyLight 是否在 Base Pass 里执行，进而影响静态 Mesh Element 的缓存组织方式。也就是说：

- 阴影 / AO / 半透明等效果大多可以按 View 选择。
- Ray Tracing SkyLight 会牵涉 Base Pass 配置，因此更像是 **Scene 级别配置**。

这也是源码中专门保留 `ShouldRenderRayTracingSkyLightEffect()` 的原因。

---

## 8.14.6 实例收集：从 View 可见性到 `FRayTracingScene`

### 1. `CreateGatherInstancesTaskData()` 与 `AddView()`

当 `FamilyPipelineState[bRayTracing]` 为真时，`DeferredShadingRenderer.cpp` 会：

```cpp
InitViewTaskDatas.RayTracingGatherInstances = RayTracing::CreateGatherInstancesTaskData(...);

for (FViewInfo& View : Views)
{
    RayTracing::AddView(..., View, DiffuseIndirectMethod, ReflectionsMethod);
}
```

`AddView()` 做了两件事：

1. 把 `View` 注册到 `FGatherInstancesTaskData`
2. 为该 View 构造一份 `RayTracing::FSceneOptions`

### 2. `FSceneOptions` 决定“场景里要放什么”

`FSceneOptions` 是本帧光追场景裁剪规则的入口，主要决定：

- `bTranslucentGeometry`
- `bIncludeSky`
- `bLightingChannelsUsingAHS`

它会综合以下需求：

- Lumen HWRT 是否需要半透明 / Far Field
- 光追阴影是否需要透明投射
- 光追半透明是否启用
- Path Tracing / Debug 模式是否需要把更多几何体塞进 BVH
- `r.RayTracing.ExcludeTranslucent`
- `r.RayTracing.ExcludeSky`

所以，**光追场景并不是简单镜像主场景**，而是按当前效果裁出来的一份“只保留必要几何”的专用 Scene。

### 3. `BeginGatherInstances()`：并行收集 Primitive

`RayTracing::BeginGatherInstances()` 会启动多组任务，主要包括：

- `GatherRelevantPrimitives()`：找出和当前 View 相关的 Primitive
- `GatherRelevantStaticPrimitives()`：收集静态几何
- 动态实例收集任务：`FDynamicRayTracingInstancesContext`
- Nanite coarse mesh streaming handle 统计

这里的设计重点是：

- **静态 / 动态 / Cached Primitive 分开走**
- **每个 View 单独算相关性**
- **多 View 时对 Dirty Cached Primitive 去重**

### 4. `FinishGatherInstances()`：把最终实例写进光追场景

`FinishGatherInstances()` 在 `Render()` 前段被调用，它会：

1. `RayTracingSBT.ResetDynamicAllocationData()`
2. `RayTracingScene.LockCachedInstances()`
3. 启动动态几何更新事务 `BeginUpdate()`
4. 把动态实例写入 `RayTracingScene`
5. 把静态实例 / Cached 实例写入 `RayTracingScene`
6. 为每个 View 汇总 `VisibleRayTracingShaderBindings`
7. 异步启动 `RayTracingScene.InitTask = BuildInitializationData(...)`

注意这里的时序要求非常严格：**实例必须先写入 Scene，之后才能做 `BuildInitializationData()`**。源码里专门用 pipe 和 task event 把这条顺序固定下来。

### 5. `FRayTracingScene` 的核心组织方式

`FRayTracingScene` 不是“只有一个 TLAS”的简单封装，它包含多层：

```cpp
ERayTracingSceneLayer
├── Base
├── Decals
└── FarField
```

并且每层都带有按 View 组织的 `FLayerView`：

```cpp
FRayTracingScene
├── Layers[]
│   ├── Instances
│   ├── GeometryHandles
│   └── Views[]
│       ├── InstanceBufferBuilder
│       ├── InstanceBuffer
│       ├── HitGroupContributionsBuffer
│       ├── BuildScratchBuffer
│       ├── RayTracingSceneRHI
│       └── VisibleInstances
└── ViewParameters[]
    ├── CullingParameters
    └── PreViewTranslation
```

这解释了两个常见现象：

1. Shader 里经常看到 `ERayTracingSceneLayer::Base` / `FarField`
2. TLAS 实际上是“按 Layer、按 View”组织出来的，而不是全局唯一对象

---

## 8.14.7 BLAS / TLAS 更新：`DispatchRayTracingWorldUpdates()`

收集完实例后，主渲染流程会尽早调用：

```cpp
bool bNeedToSetupRayTracingRenderingData =
    DispatchRayTracingWorldUpdates(GraphBuilder, DynamicGeometryScratchBuffer, ...);
```

这是当前源码中真正开始构建光追场景 GPU 资源的入口。

### 1. 先等 `InitTask`

函数一开始会等待：

```cpp
RayTracingScene.InitTask.Wait();
```

这意味着前面异步做的 `BuildInitializationData()` 必须先完成，实例描述符的 CPU 侧元数据必须先就绪，后续 GPU Build 才能继续。

### 2. 强制处理待建 BLAS

```cpp
GRayTracingGeometryManager->ForceBuildIfPending(...);
```

如果某些几何体这一帧被引用，但它们的底层 RayTracingGeometry 还挂着 pending build，这里会强制推进 BLAS 构建，避免 TLAS 引用到未完成的底层几何。

### 3. Nanite 也在这里接入

`DispatchRayTracingWorldUpdates()` 里还会调用：

- `Nanite::GRayTracingManager.UpdateStreaming(...)`
- `Nanite::GRayTracingManager.ProcessUpdateRequests(...)`
- `Nanite::GRayTracingManager.ProcessBuildRequests(...)`

也就是说，Nanite 的光追代理和普通静态 Mesh 的光追几何并不是两套完全分离的系统，而是在这里汇合进统一的 TLAS 更新阶段。

### 4. 动态几何更新 Pass

```cpp
DynamicGeometryUpdateManager->AddDynamicGeometryUpdatePass(...);
```

这个 Pass 负责本帧动态几何的 BLAS 更新，例如：

- Skeletal Mesh
- 动态变形几何
- GPU Skin Cache 相关数据

### 5. `RayTracingScene.Update()`：准备 TLAS 资源

`FRayTracingScene::Update()` 做的是 **Build 前的资源准备**，包括：

- 创建 `FRayTracingSceneRHI`
- 为 TLAS 结果分配 Scene Buffer
- 分配 `BuildScratchBuffer`
- 分配 `InstanceBuffer`
- 需要时分配 `HitGroupContributionsBuffer`
- 需要时分配 `InstanceExtraDataBuffer`
- 需要时准备 tracing feedback / debug buffer

同时，它会把 `FRayTracingInstanceBufferBuilder` 交给 RDG / RHI 线程去填充上传缓冲，然后执行：

```cpp
InstanceBufferBuilder.BuildRayTracingInstanceBuffer(...)
```

这一步才真正生成 TLAS 所需的 Instance Descriptor。

### 6. `RayTracingScene.Build()`：真正执行 TLAS Build

`FRayTracingScene::Build()` 会遍历所有 Layer / View，把以下信息打包进 `FRayTracingSceneBuildParams`：

- Scene
- ScratchBuffer
- InstanceBuffer
- HitGroupContributionsBuffer
- ReferencedGeometries

然后调用：

```cpp
RHICmdList.BuildAccelerationStructure(...)
// 或
RHICmdList.BuildAccelerationStructures(...)
```

到这里，TLAS 才真正落到 GPU。

---

## 8.14.8 RTPSO 与 SBT：`SetupRayTracingRenderingData()`

如果说 `DispatchRayTracingWorldUpdates()` 解决的是“场景能不能 trace”，那么 `SetupRayTracingRenderingData()` 解决的就是“trace 到命中点后，该执行哪个材质 / 哪个 HitGroup”。

### 1. 先等待动态绑定任务

```cpp
RayTracing::WaitForDynamicBindings(...)
```

原因是动态 Mesh Batch 在并行任务里可能还在生成新的材质绑定信息。如果不等它们完成，就有可能在创建 RTPSO 时遗漏本帧实际会用到的材质 Hit Shader。

### 2. `SetupRayTracingPipelineStatesAndSBT()`

这是整个 RTPSO / SBT 组织的总入口。它会：

1. 收集本帧所有可能用到的 RayGen Shader
2. 创建通用材质 RTPSO
3. 创建 Lumen Minimal Payload RTPSO
4. 视平台能力决定分配 Persistent SBT 还是 Transient SBT
5. 视情况准备 Inline SBT

RayGen Shader 的收集方式非常直接：

```cpp
PrepareRayTracingShadows(...)
PrepareRayTracingAmbientOcclusion(...)
PrepareRayTracingSkyLight(...)
PrepareRayTracingTranslucency(...)
PrepareLumenHardwareRayTracing*(...)
PrepareMegaLightsHardwareRayTracing(...)
PreparePathTracing(...)
```

也就是说，**UE 先反向收集“本帧有哪些 RayGen 可能被 dispatch”，再去组装一个能覆盖这些 RayGen 的 RTPSO**。

### 3. 为什么会有两套 RTPSO / SBT

当前 `FViewInfo` 里至少有两套与光追相关的数据：

| 字段 | 用途 |
|------|------|
| `View.MaterialRayTracingData` | 通用材质路径；给阴影、AO、SkyLight、Primary Rays、Path Tracing 等使用 |
| `View.LumenRayTracingData` | Lumen HWRT 专用；通常走更小的 payload 与更轻的 hit group |

这背后的原因是：Lumen 并不总需要完整材质 payload。为了减轻 payload 大小、局部绑定和 shader library 压力，Lumen 会单独维护一条更“瘦”的硬件光追材质管线。

### 4. `FRayTracingPipelineStateInitializer`

RTPSO 的输入由 `FRayTracingPipelineStateInitializer` 描述：

```cpp
class FRayTracingPipelineStateInitializer
{
    void SetRayGenShaderTable(...);
    void SetMissShaderTable(...);
    void SetHitGroupTable(...);
    void SetCallableTable(...);

    const FRHIShaderBindingLayout* ShaderBindingLayout;
    uint32 GetMaxLocalBindingDataSize() const;
};
```

它本质上定义了四张表：

- RayGen 表
- Miss 表
- HitGroup 表
- Callable 表

PipelineStateCache 会根据这些表的签名做缓存和复用。

### 5. 非阻塞 RTPSO 与 Fallback RTPSO

`CreateMaterialRayTracingMaterialPipeline()` 里支持非阻塞创建：

- 如果新 RTPSO 已经在缓存中，则直接拿到
- 如果新 RTPSO 还没准备好，则退回上一帧兼容的 `FallbackPipelineState`

源码里甚至显式记录了：

```cpp
Scene->LastRayTracingMaterialPipelineSignature
```

这就是为什么在材质发生变化的帧，Path Tracing 可能会触发 accumulation invalidation。

### 6. `FinishGatherVisibleShaderBindings()` 与 Dirty Binding

在 RTPSO 就绪后，Renderer 会把所有 View 可见的 `FRayTracingShaderBindingData` 合并出来，并交给：

```cpp
Scene->RayTracingSBT.GetDirtyBindings(...)
```

它只返回真正“脏掉”的 SBT Record，避免每帧全量重绑。

### 7. `SetupMaterialRayTracingHitGroupBindings()`

这里会把每个可见 ShaderBinding 对应到最终的 HitGroup：

- 默认 opaque / hidden hit shader
- 真实材质 hit shader
- Path Tracing decal callable / hit shader
- Nanite 相关 uniform buffer

本质上，它解决的是：

> “这条 SBT Record 在当前 RTPSO 里究竟应该跳到哪个 HitGroup，并携带哪些局部 Uniform Buffer？”

### 8. `SetRayTracingBindings`

最后，RDG 会插入 `SetRayTracingBindings` Pass，在 RHI 时间线里：

- 设置 Miss Shader
- 合并 Local Shader Binding
- `CommitShaderBindingTable(...)`

到这一步，后续任何 `RayTraceDispatch(...)` 才真正拥有可执行的命中组绑定。

---

## 8.14.9 Render() 里的“延迟同步点”

这是当前 Renderer Ray Tracing 流程里最容易看漏、但也最值得讲清楚的部分。

主渲染函数并不会在 `DispatchRayTracingWorldUpdates()` 之后马上无脑执行 `SetupRayTracingRenderingData()`，而是用：

```cpp
bool bNeedToSetupRayTracingRenderingData = ...;
```

把“是否已经完成 RT 绑定准备”延迟到真正需要的时刻。

### 当前源码里主要有 5 个同步点

1. **Lumen Scene Lighting / MegaLights 提前需求**

   如果 Lumen 场景直接光或 MegaLights 体积路径立刻要用 RT 数据，就在 Base Pass 前后提前同步。

2. **Lumen Async Compute 需求**

   如果 Lumen HWRT 要走异步计算，那么在 `DispatchAsyncLumenIndirectLightingWork()` 之前同步。

3. **ShadowDepth 之后的 Lumen HWRT Shadows**

   某些场景需要等阴影图完成后再进行 HWRT 相关工作，于是这里再做一次判断。

4. **ViewExtension 的 `PostTLASBuild_RenderThread()`**

   如果某个 ViewExtension 订阅了 TLAS Build 后回调，那么在调用它之前必须确保 `SetupRayTracingRenderingData()` 已经执行。

5. **Deferred Lighting 前的最终兜底**

   如果前面都没强制同步，那么在正式进入 Lighting 前统一补上。

### 这套设计的意义

它让光追场景的构建尽可能与下面这些工作重叠：

- Base Pass
- 阴影图绘制
- Lumen 异步计算
- 体积云异步计算
- MegaLights 采样

换句话说，UE 的 Ray Tracing 流程不是“先全建好，再统一消费”，而是：

> **先尽早发起 TLAS / SBT 准备，再把真正的同步点推迟到消费前最后一刻。**

这是一种非常典型的 Renderer 级流水线调度策略。

---

## 8.14.10 各效果 Pass 如何消费 TLAS

### 8.14.10.1 光追阴影

入口大致在 `LightRendering.cpp -> RenderRayTracingShadows()`。

核心 Shader 是：

- Full Pipeline：`FOcclusionRGS`
- Inline 路径：`FOcclusionCS`

其典型输入包括：

- `TLAS = View.GetRayTracingSceneLayerViewChecked(ERayTracingSceneLayer::Base)`
- Light 参数
- SceneTextures
- LightingChannels
- Hair / Substrate / Nanite Uniform Buffer

最终执行逻辑是：

```cpp
if (bInlineRayTracing)
{
    Dispatch(FOcclusionCS);
}
else
{
    RHICmdList.RayTraceDispatch(
        View.MaterialRayTracingData.PipelineState,
        RayGenerationShader,
        View.MaterialRayTracingData.ShaderBindingTable,
        ...);
}
```

如果 `r.RayTracing.Shadows.EnableMaterials=0`，它会退回一条最小化 pipeline，只绑定默认 HitGroup / MissShader。

### 8.14.10.2 RTAO

入口在 `RenderDiffuseIndirectAndAmbientOcclusion()` 内部调用的 `RenderRayTracingAmbientOcclusion()`。

核心 Shader：

- `FRayTracingAmbientOcclusionRGS`

流程很直接：

1. 绑定 Base TLAS
2. 输出 AO Mask + HitDistance
3. 调用 denoiser

与阴影类似，关闭材质支持后也会临时组装一条“默认 hit shader”专用 pipeline。

### 8.14.10.3 Ray Tracing SkyLight

入口：

- `DeferredShadingRenderer.cpp`
- `RenderRayTracingSkyLight()`

核心 Shader：

- `FRayTracingSkyLightRGS`

这条路径有一个很特别的优化点：**Decoupled Sample Generation**。也就是先通过 `GenerateSkyLightVisibilityRays()` 预生成采样方向，再在 RayGen Pass 中做真正的可见性 / 遮挡追踪。

输出结果通常包括：

- Sky Occlusion / Diffuse Indirect
- Ray Distance
- 后续 Denoiser 输入

### 8.14.10.4 光追半透明

入口：

- `RenderRayTracingTranslucency()`
- `RenderRayTracingPrimaryRaysView()`

核心 Shader：

- `FRayTracingPrimaryRaysRGS`

这条路径会在半透明阶段解析 SceneColor，然后发射 Primary Rays 处理：

- Refraction
- 直接光 / 间接光
- 阴影
- Sky Sample

它复用的是 `View.MaterialRayTracingData` 这套完整材质管线。

### 8.14.10.5 Lumen Hardware Ray Tracing

Lumen 的硬件光追路径并不直接在 `RayTracing/` 目录下完成，而是通过：

- `LumenHardwareRayTracingCommon.h`
- `LumenReflectionHardwareRayTracing.cpp`
- `LumenScreenProbeHardwareRayTracing.cpp`
- `LumenRadianceCacheHardwareRayTracing.cpp`
- `LumenSceneDirectLightingHardwareRayTracing.cpp`

在 `LumenHardwareRayTracingCommon.h` 里可以看到统一 dispatch 逻辑：

```cpp
Pipeline = View.MaterialRayTracingData.PipelineState;
SBT      = View.MaterialRayTracingData.ShaderBindingTable;

if (bUseMinimalPayload)
{
    Pipeline = View.LumenRayTracingData.PipelineState;
    SBT      = View.LumenRayTracingData.ShaderBindingTable;
}

RHICmdList.RayTraceDispatch(Pipeline, RayGenShader, SBT, ...);
```

这意味着 Lumen 可以按 Pass 选择：

- 用完整材质 payload
- 或用 Lumen 专用 minimal payload

同时，Lumen 常常同时访问：

- `ERayTracingSceneLayer::Base`
- `ERayTracingSceneLayer::FarField`

因此它也是当前 Renderer 中最深度使用多层 TLAS 的系统之一。

### 8.14.10.6 Path Tracing

`RenderPathTracing()` 虽然在产品形态上更像一个独立渲染器，但它依然复用了：

- `Scene->RayTracingScene.GetLayerView(...)`
- `View.MaterialRayTracingData.PipelineState`
- `View.MaterialRayTracingData.ShaderBindingTable`

也就是说，Path Tracer 与实时硬件光追并不是两套完全分裂的底座；它们共享：

- TLAS
- 材质 HitGroup
- SBT 分配器

差别主要在于：

- Path Tracer 有自己的积分循环
- 有自己的累积状态与重置逻辑
- 使用不同的 RayGen / Miss / Callable 组合

---

## 8.14.11 常用调试与性能开关

| CVar | 作用 |
|------|------|
| `r.RayTracing` | 总开关 |
| `r.RayTracing.AllowPipeline` | 是否允许 Full Pipeline |
| `r.RayTracing.AllowInline` | 是否允许 Inline Ray Tracing |
| `r.RayTracing.AsyncBuild` | 是否允许异步构建加速结构 |
| `r.RayTracing.ForceAllRayTracingEffects` | 强制开关所有光追效果 |
| `r.RayTracing.Scene.BuildMode` | TLAS Build 偏向 FastBuild 还是 FastTrace |
| `r.RayTracing.DebugForceOpaque` | 强制所有实例视为 opaque，禁用 AHS |
| `r.RayTracing.DebugDisableTriangleCull` | 禁止背面裁剪，强制双面 |
| `r.RayTracing.Shadows.EnableMaterials` | 光追阴影是否使用真实材质命中组 |
| `r.RayTracing.SkyLight` | 光追 SkyLight 开关 |
| `r.RayTracing.AmbientOcclusion` | RTAO 开关 |
| `r.RayTracing.Translucency` | 光追半透明开关 |

阅读源码时，如果发现某条路径“明明有函数却没跑到”，优先检查这类 CVar，再看 `ShouldRenderRayTracingEffect()` 的判定。

---

## 8.14.12 小结

把当前 Renderer 里的 Ray Tracing 流程压缩成一句话，就是：

> **先按 View 和效果需求裁出一份光追场景，再异步构建 BLAS / TLAS，随后按本帧实际会 dispatch 的 RayGen 反向组装 RTPSO 与 SBT，最后由阴影、AO、SkyLight、Translucency、Lumen、Path Tracing 等多个系统共同消费。**

因此，理解 UE5 硬件光追的关键并不是去找“唯一的 Ray Tracing 主函数”，而是要抓住这五个核心节点：

1. `InitializeRayTracingFlags_RenderThread()`
2. `RayTracing::FinishGatherInstances()`
3. `DispatchRayTracingWorldUpdates()`
4. `SetupRayTracingRenderingData()`
5. `RenderRayTracing* / RenderLumenHardwareRayTracing* / RenderPathTracing()`

一旦把这五个节点串起来，整个 Renderer 中的硬件光追主线就会非常清晰。
