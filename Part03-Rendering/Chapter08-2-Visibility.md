# 第8.2节 可见性、遮挡与实例剔除

> **主源码路径**：
> - `Engine/Source/Runtime/Renderer/Private/SceneVisibility.h/cpp`
> - `Engine/Source/Runtime/Renderer/Private/SceneVisibilityPrivate.h`
> - `Engine/Source/Runtime/Renderer/Private/SceneOcclusion.cpp`
>
> **相关路径**：
> - `Engine/Source/Runtime/Renderer/Private/HZB.cpp`
> - `Engine/Source/Runtime/Renderer/Private/RendererScene.cpp`
> - `Engine/Source/Runtime/Renderer/Private/InstanceCulling/InstanceCullingManager.cpp`
> - `Engine/Source/Runtime/Renderer/Private/InstanceCulling/InstanceCullingContext.cpp`
> - `Engine/Source/Runtime/Renderer/Private/InstanceCulling/InstanceCullingOcclusionQuery.cpp`

---

## 8.2.1 这一章实际在讲什么

UE 的“可见性”不是单一算法，而是一条由多个阶段串联起来的流水线：

- 先做显式过滤，例如 `HiddenPrimitives`、`ShowOnlyPrimitives`、自定义可见性查询和冻结视图。
- 再做几何级别剔除，例如视锥剔除、距离剔除、HLOD 可见性切换。
- 然后做遮挡级别剔除，例如预计算可见性、HZB、硬件遮挡查询、移动端反馈式遮挡。
- 最后在 Primitive 已经确定大体可见之后，再进入 GPUScene / Instance Culling，把“这个 Primitive 下哪些实例真正需要画”继续压缩。

所以这章讲的是 Renderer 主线里的 **primitive 级可见性 + instance 级二次压缩**。Nanite 自己的 cluster culling、Ray Tracing 自己的 instance culling 不在这里展开。

从当前源码看，剔除方案可以粗分成下面几类：

| 方案 | 主入口 | 粒度 | 作用 |
|------|--------|------|------|
| 显式过滤 | `IsPrimitiveHidden` / `CustomVisibilityQuery` / `ViewState->bIsFrozen` | Primitive | 先把明确不该出现的对象排掉 |
| 八叉树 + 视锥剔除 | `CullOctree` / `FrustumCull` / `IsPrimitiveVisible` | Octree Node / Primitive | 最基础的几何可见性测试 |
| 距离剔除 | `FrustumCull` / `ComputeDistances` | Primitive | 近裁剪、远裁剪、距离淡入淡出 |
| HLOD 可见性切换 | `FLODSceneTree::UpdateVisibilityStates` | HLOD Node / Primitive | 控制 HLOD 节点和子节点谁显示 |
| 预计算可见性 | `ResolvePrecomputedVisibilityData` / `PrecomputedOcclusionCull` | Primitive | 使用离线烘焙得到的可见位集 |
| HZB 遮挡 | `FGPUOcclusionPacket::OcclusionCullPrimitive` + `RenderHzb` | Primitive | 桌面端主流遮挡剔除路径 |
| 硬件遮挡查询 | `BeginOcclusionTests` + `RHIGetRenderQueryResult` | Primitive / Sub-primitive | 传统 render query 回读 |
| 移动端反馈式遮挡 | `FOcclusionFeedback` | Primitive | ES3.1 路径上的反馈缓冲遮挡 |
| 实例剔除 | `BeginDeferredCulling` / `BuildRenderingCommandsInternal` | Instance | 基于 GPUScene 做实例压缩与间接绘制 |
| 实例遮挡查询 | `FInstanceCullingOcclusionQueryRenderer::Render` | Instance | 试验性的逐实例遮挡裁剪 |

---

## 8.2.2 在 `Render()` 主流程中的位置

这一章最容易看乱的地方，是“当前帧剔除”和“当前帧提交下一次遮挡测试”混在了一起。把主时间线拆开看就清楚了：

```cpp
Frame N
│
├── SceneRendering.cpp
│   LaunchVisibilityTasks(...)
│   ├── 为每个 View 创建 FVisibilityViewPacket
│   ├── ResolvePrecomputedVisibilityData(...)
│   └── BeginInitVisibility()
│       ├── 初始化 PrimitiveVisibilityMap / PrimitiveViewRelevanceMap ...
│       ├── HLOD UpdateVisibilityStates()
│       ├── CullOctree()
│       ├── FrustumCull()
│       ├── PrecomputedOcclusionCull()
│       ├── OcclusionCull()
│       └── ComputeAndMarkRelevance()
│
├── SceneVisibility.cpp
│   EndInitViews(...)
│   └── Finish() 等待可见性任务结束，后续 Pass 开始信任这些结果
│
└── SceneOcclusion.cpp / HZB.cpp
    RenderOcclusion(...)
    ├── BeginOcclusionTests(...)     // 当前帧提交硬件 query
    ├── RenderHzb(...)               // 当前帧构建 HZB
    └── FenceOcclusionTests(...)     // 把结果留给后续帧读取
```

换句话说：

- `LaunchVisibilityTasks()` 这条链读取的是**历史遮挡结果**，用于决定“这一帧先画谁”。
- `RenderOcclusion()` 这条链利用**这一帧已经得到的深度**，生成新的 HZB 或新的 query，给后续帧使用。

这是 UE 可见性系统最关键的时序特征：**剔除依赖上一帧/历史结果，提交依赖当前帧深度**。

---

## 8.2.3 任务框架与可见性输出

### 1. `FVisibilityTaskData::LaunchVisibilityTasks`

`SceneRendering.cpp` 在场景更新阶段调用 `LaunchVisibilityTasks(...)`。进入 `SceneVisibility.cpp` 之后，会为每个有效 View 创建一个 `FVisibilityViewPacket`，每个包都带着自己的任务事件：

- `Tasks.LightVisibility`
- `Tasks.FrustumCull`
- `Tasks.OcclusionCull`
- `Tasks.ComputeRelevance`

这里还会提前做一件很重要的事：

```cpp
ViewPacket.View.PrecomputedVisibilityData =
    ViewPacket.ViewState->ResolvePrecomputedVisibilityData(ViewPacket.View, &Scene);
```

也就是说，预计算可见性数据不是在“遮挡阶段”才去找，而是在每个 View 的可见性任务包创建时就先解析好。

### 2. `FVisibilityViewPacket::BeginInitVisibility`

真正的每 View 初始化发生在 `BeginInitVisibility()`。它会初始化一批后续阶段共享的结果位图：

- `View.PrimitiveVisibilityMap`
  当前 View 里 primitive 是否可见，这是最核心的输出。
- `View.PrimitiveDefinitelyUnoccludedMap`
  哪些 primitive 被认定为“明确未遮挡”；如果整个 View 关闭了 occlusion query，会直接初始化为全 true。
- `View.PotentiallyFadingPrimitiveMap`
  距离剔除和 HLOD 淡入淡出时使用。
- `View.PrimitiveRayTracingVisibilityMap`
  在同一轮 primitive 遍历中顺手维护一份给 Ray Tracing 用的可见集合。
- `View.PrimitiveViewRelevanceMap`
  可见性结束后继续给 Mesh Pass relevance 过滤使用。

这一步本质上是在构造“本帧 View 的可见性工作集”。

### 3. 并行与串行两种调度

`FVisibilityTaskConfig` 决定可见性是在 Render Thread 串行跑，还是拆成多个任务并行跑。当前源码里并不是所有平台都能用并行方案，例如：

- 移动平台默认不走并行 occlusion culling。
- 某些可视化调试模式打开时也会退回串行。
- 自定义可见性查询如果不是线程安全的，也会限制并行化。

因此 UE 的可见性系统不只是“做什么剔除”，还包含“这些剔除以什么任务拓扑执行”。

---

## 8.2.4 显式过滤：最先发生但最容易被忽略的一层

不是所有剔除都来自数学测试。当前源码里，很多 primitive 在进入视锥测试前就可能被排除。

### 1. `IsPrimitiveHidden`

`SceneVisibility.cpp` 里的 `IsPrimitiveHidden(...)` 负责处理两类最直接的过滤：

- `View.HiddenPrimitives`
  只要 primitive 的 `PrimitiveComponentId` 在这个集合里，立刻判定为隐藏。
- `View.ShowOnlyPrimitives`
  如果 View 开了 show-only 模式，那么不在白名单里的 primitive 一律隐藏。

这层过滤最常见于 editor 预览、SceneCapture、自定义渲染隔离。

### 2. `CustomVisibilityQuery`

`IsPrimitiveVisible(...)` 在做盒体/球体测试之前，会先检查：

```cpp
View.CustomVisibilityQuery->IsVisible(VisibilityId, Bounds)
```

这说明自定义可见性查询不是“取代视锥剔除”，而是插在标准视锥剔除前面的一层附加过滤。只要自定义查询返回 false，后面的球体测试、盒体测试都不会再跑。

### 3. Frozen View

在非 Shipping / Test 构建里，`BeginInitVisibility()` 会检查：

- `ViewState->bIsFrozen`
- `ViewState->FrozenPrimitives`

如果 View 被冻结，UE 会直接复用被冻结时记录的 primitive 集合，而不是继续做实时视锥剔除。这是 editor 和调试可见性时非常实用的一条旁路。

### 4. Always Visible 快路径

当前场景还维护了一个 `Scene.PrimitivesAlwaysVisibleOffset`。在这个偏移之后的 primitive 会走 `UpdateAlwaysVisible(...)` 快路径，而不是和前面的普通 primitive 完全同构地参与可见性测试。

它不是一种新的剔除算法，但它说明 UE 会在场景组织层面就把“总是需要参与”的 primitive 分出来，减少主剔除循环的负担。

---

## 8.2.5 视锥剔除：Renderer 的第一层几何过滤

### 1. `CullOctree` 先做节点级预过滤

如果 `GFrustumCullUseOctree` 打开，`BeginInitVisibility()` 会先调用 `CullOctree(...)` 对 `Scene.PrimitiveOctree` 做一次节点级遍历。

这里有两个关键点：

- `OutVisibleNodes` 对每个 octree node 记录两位状态：
  一位表示节点是否在视锥内，一位表示节点是否“部分越界”。
- 如果父节点已经完全包含在视锥内，子节点就不用再重复做完整相交测试。

所以 UE 不是“先遍历全部 primitive 再顺手看一下 octree”，而是先用八叉树把 primitive 的测试范围尽量缩小。

### 2. `FrustumCull` 才是真正的大循环

`FrustumCull(...)` 是 primitive 级可见性的大循环。它按 bit word 分块遍历 `PrimitiveVisibilityMap`，这也是它容易并行化的原因。

在单个 primitive 上，判断顺序大致如下：

1. `IsPrimitiveHidden(...)` 处理显式隐藏。
2. 检查包围球半径是否为 0，零尺寸直接剔除。
3. 如果启用了 HLOD 强制显示/隐藏，先按 HLOD 状态修正。
4. 如果启用了 octree，则根据节点是否完全在视锥内决定是否还需要做 primitive 级视锥测试。
5. 调用 `IsPrimitiveVisible(...)` 做真正的球体/盒体测试。
6. 如果视锥通过，再进入距离剔除。

### 3. `IsPrimitiveVisible` 的测试顺序

`IsPrimitiveVisible(...)` 内部顺序非常明确：

1. `CustomVisibilityQuery`
2. 可选的 `IntersectSphere`
3. `IntersectBox8Plane` 或 `ViewCullingFrustum.IntersectBox`

这里的几个开关分别对应：

- `bUseCustomCulling`
- `bUseSphereTestFirst`
- `bUseFastIntersect`

其中 `bUseFastIntersect` 只有在视锥面被整理成 8 个 plane 且开关允许时才会启用，也就是走更快的 8 plane box test。

### 4. 视锥剔除不只决定 Raster，可顺手维护其他消费者

在支持 Ray Tracing 的构建下，`FrustumCull(...)` 还会同步维护 `View.PrimitiveRayTracingVisibilityMap`。这说明 primitive 可见性遍历是一个公共生产阶段，多个消费者都会顺手从这轮循环里拿结果，而不是每条管线各做一遍。

---

## 8.2.6 距离剔除：和视锥剔除写在同一个循环里

距离剔除不是独立 Pass，而是 `FrustumCull(...)` 里的后半段逻辑。

### 1. 数据来源

`RendererScene.cpp` 会把每个 primitive 的距离参数写到 `Scene.PrimitiveBounds`：

- `MinDrawDistance`
- `MaxDrawDistance`
- `MaxCullDistance`

在可见性阶段，`FrustumCull(...)` 会进一步乘上：

```cpp
MaxDrawDistanceScale =
    ViewDistanceScale *
    CalculateFieldOfViewDistanceScale(View.DesiredFOV);
```

所以最终生效的剔除距离，不只是 Actor/Component 自己的设置，还会叠加可伸缩性配置和 FOV 缩放。

### 2. `ComputeDistances`

如果 `GDistanceCullToSphereEdge` 打开，UE 会用 `ComputeDistances(...)` 计算包围球边缘到相机的最近/最远距离，而不是只看球心距离。这样做能减少“大物体球心已经超线但边缘还贴着视野”的错误剔除。

### 3. 远裁剪、近裁剪、淡入淡出

当前源码里距离剔除至少包含三层行为：

- `bFarDistanceCulled`
  超过 `MaxCullDistance` 后直接剔除。
- `bNearDistanceCulled`
  落在 `MinDrawDistance` 内侧时剔除。
- `PotentiallyFadingPrimitiveMap`
  如果 primitive 处在 fade 区间，并且 proxy 声明 `IsUsingDistanceCullFade()`，就打上潜在淡入淡出标记。

因此距离剔除不是简单的“大于某个半径就没了”，而是同时承担了：

- 可见性过滤
- 淡入淡出过渡
- 给后续材质/mesh pass 提供 fade 状态

---

## 8.2.7 HLOD：不是附加优化，而是直接改写可见性集合

### 1. `UpdateVisibilityStates` 在剔除前就运行

`BeginInitVisibility()` 中，如果场景的 `SceneLODHierarchy` 处于激活状态，会先调用：

```cpp
FLODSceneTree::UpdateVisibilityStates(View, Tasks.LightVisibility);
```

这一步不是“视锥剔除做完以后再补一刀”，而是先把当前 View 的 HLOD 状态计算出来，然后再让 `FrustumCull(...)` 使用。

### 2. `FHLODVisibilityState` 的作用

`UpdateVisibilityStates(...)` 会在 `ViewState` 里维护一组位图：

- `PrimitiveFadingLODMap`
- `PrimitiveFadingOutLODMap`
- `ForcedVisiblePrimitiveMap`
- `ForcedHiddenPrimitiveMap`

这些位图的意义是：

- 哪些 HLOD 节点正在淡入淡出
- 哪些原始子节点必须暂时继续保留
- 哪些 primitive 已经应该被 HLOD 节点替换掉

### 3. `FrustumCull` 会直接尊重 HLOD 结果

在 `FrustumCull(...)` 里：

- `HLODState->IsNodeForcedVisible(Index)` 会让节点跳过普通距离剔除。
- `HLODState->IsNodeForcedHidden(Index)` 会直接把 primitive 判成不可见。

这说明 HLOD 在源码中的地位不是“后处理裁剪”，而是**正面参与 primitive 是否可见的主判定**。

### 4. HLOD 还会联动阴影缓存

`UpdateVisibilityStates(...)` 里还有一条很关键的副作用：当 HLOD 可见内容发生切换时，会收集需要刷新缓存阴影的 primitive。也就是说，HLOD 切换不仅影响主视图可见性，还影响阴影缓存是否失效。

---

## 8.2.8 预计算可见性：静态场景的离线位集裁剪

### 1. `ResolvePrecomputedVisibilityData`

当前 View 如果有 `ViewState`，`LaunchVisibilityTasks()` 会先调用：

```cpp
ViewState->ResolvePrecomputedVisibilityData(View, &Scene)
```

这段逻辑位于 `SceneOcclusion.cpp`，核心流程是：

1. 检查 `InScene->PrecomputedVisibilityHandler` 是否存在。
2. 检查 `r.AllowPrecomputedVisibility` 和 `EngineShowFlags.PrecomputedVisibility`。
3. 用 `View.CullingOrigin` 计算自己落在哪个 bucket / cell。
4. 找到 cell 对应的数据 chunk，必要时做 zlib 解压。
5. 把结果缓存在 `ViewState` 里，避免同 bucket/chunk 反复解压。

因此预计算可见性本质上是：

- 先根据相机所在 cell 找到一段离线位集
- 再按 primitive 的 `VisibilityId` 去查 bit

### 2. `PrecomputedOcclusionCull`

真正把这些 bit 用起来的是 `PrecomputedOcclusionCull(...)`。它会遍历当前仍然可见的 primitive，并检查：

- `EOcclusionFlags::CanBeOccluded`
- `EOcclusionFlags::HasPrecomputedVisibility`

只有同时满足这两个标记的 primitive，才会去查 `View.PrecomputedVisibilityData[ByteIndex] & BitMask`。

如果对应 bit 为 0，primitive 会被直接从 `PrimitiveVisibilityMap` 里清掉。

### 3. 这条路径的定位

预计算可见性不是替代视锥剔除，而是接在视锥剔除之后、GPU 遮挡之前的一次“CPU 侧静态遮挡裁剪”。它更适合：

- 遮挡关系稳定的静态场景
- 已经构建过 visibility cells 的内容

在动态场景占比高的项目里，这条路径的重要性通常会低于 HZB，但源码里它仍然是完整的一层正式阶段。

---

## 8.2.9 GPU 遮挡剔除：当前帧读历史，当前帧再提交新测试

### 1. 开关入口：`DoOcclusionQueries`

遮挡测试总开关非常直白：

```cpp
return GOcclusionCullEnabled && !ViewFamily.EngineShowFlags.DisableOcclusionQueries;
```

也就是 `r.AllowOcclusionQueries` 和 show flag 两边都得允许。

### 2. `FGPUOcclusionState` 决定本帧用哪种后端

在 `SceneVisibility.cpp` 中构造 `FGPUOcclusionState` 时，会决定：

- 是否使用 HZB
- 是否允许 sub-primitive query
- 是否启用 round-robin occlusion
- 需要缓存多少帧 query 结果

HZB 的关键条件大致是：

- 平台不是 OpenGL
- 平台支持 HZB occlusion
- `r.HZBOcclusion` 不为 0
- 如果 `r.HZBOcclusion == 2`，会强制开启

也就是说，HZB 不是“永远必走”，而是当前平台和开关共同决定的后端。

### 3. `FGPUOcclusion::Map`：先把历史结果映射出来

当前帧 primitive 遮挡判断开始前，UE 会先把上一轮可用的结果映射出来：

- ES3.1 且开启反馈式遮挡时，调用 `OcclusionFeedback.ReadbackResults(...)`
- HZB 模式下，调用 `ViewState.HZBOcclusionTests.MapResults(...)`
- 否则后续使用传统 `RHIGetRenderQueryResult(...)` 读取 render query

这一步之后，`FGPUOcclusionPacket::OcclusionCullPrimitive(...)` 才能用历史结果决定当前 primitive 的遮挡状态。

### 4. `OcclusionCullPrimitive` 才是 primitive 遮挡主判定

单个 primitive 的遮挡判断流程大致如下：

1. 跳过 `IsForceHidden`。
2. 如果 proxy 支持 sub-primitive query，则把一个 primitive 拆成多个 query bounds。
3. 查找/创建 `FPrimitiveOcclusionHistory`。
4. 从三种历史来源里读取上次结果：
   - `FOcclusionFeedback`
   - `FHZBOcclusionTester`
   - `FRHIRenderQuery`
5. 如果离相机太近、穿过近裁剪面，直接视为不做遮挡测试。
6. 否则为当前帧提交新的遮挡测试：
   - `AddOcclusionFeedback(...)`
   - `AddHZBBounds(...)`
   - `AddOcclusionQuery(...)`

这里还有两个很有意思的细节：

- 近距离物体会因为 `NeverOcclusionTestDistanceSquared` 等条件被视为“明确可见”，避免遮挡测试本身带来的误杀和延迟。
- 对允许 approximate occlusion 的 primitive，硬件 query 可以走 grouped query，减少 query 数量；而需要精确结果的 primitive 会坚持 individual query。

### 5. HZB 和传统硬件 query 的差别

两条路径都挂在 `OcclusionCullPrimitive(...)` 下面，但行为不同：

- HZB 路径是把包围盒加入 `HZBOcclusionTests`，后续统一提交。
- 传统 query 路径是给 primitive 分配 `FRHIRenderQuery`，之后通过 `RHIGetRenderQueryResult(...)` 回读 sample 数。

因此它们共享的是“primitive 历史与调度框架”，不是共享完全相同的执行后端。

### 6. `RenderOcclusion` 与 `RenderHzb`

`FDeferredShadingSceneRenderer::RenderOcclusion(...)` 发生在 Base Pass 之后。更准确地说：

1. 如果本帧开启了 occlusion testing，会先生成必要的 small depth，并执行 `AllocateOcclusionTests(...)`、`BeginOcclusionTests(...)`。
2. 无论是否开启 testing，都会调用 `RenderHzb(...)` 构建当前帧 HZB。
3. 如果本帧开启了 occlusion testing，最后再调用 `FenceOcclusionTests(...)` 推入带缓冲的 fence 队列。

而在 `DeferredShadingRenderer.cpp` 的 `RenderHzb(...)` 里，还会做两件后续帧要用的事：

- 把 `FurthestHZBTexture` 提取到 `View.ViewState->PrevFrameViewInfo.HZB`
- 如果 `ViewState->HZBOcclusionTests.GetNum() != 0`，调用 `ViewState->HZBOcclusionTests.Submit(GraphBuilder, View)`

所以整条 HZB 时序是：

```cpp
Frame N early:
    读取 Frame N-1 的 HZB / query 结果
    决定 Frame N 先画谁

Frame N later:
    利用 Frame N 深度构建 HZB
    提交 Frame N 的 HZB test / hardware query

Frame N+1 early:
    再把 Frame N 的结果读回来
```

这就是为什么 UE 的遮挡剔除天然带有一帧历史性。

### 7. `WaitOcclusionTests` / `FenceOcclusionTests`

源码里没有简单粗暴地每帧立刻堵住等 query，而是维护了一组 buffered fence。`WaitOcclusionTests(...)` 会尽量只等待当前 ViewState 真正需要的 fence，避免不同 view family 之间互相拖慢。

这说明 UE 可见性系统关心的不只是“能不能剔”，还很在意“剔除结果值不值得为它 stall GPU/RHI 线程”。

---

## 8.2.10 “Software Occlusion” 在当前源码里的真实含义

旧资料里经常把 UE 的遮挡系统泛称成“software occlusion”，但按当前这份源码，默认桌面 Renderer 的主路径并不是 CPU 光栅软件遮挡。

更准确地说，当前源码里与“软件/反馈式遮挡”最接近的是两条特定路径：

### 1. `FOcclusionFeedback`：移动端反馈式遮挡

`RendererScene.cpp` 里有明确注释：

```cpp
// OcclusionFeedback works only with mobile rendering atm
```

配套逻辑位于 `SceneOcclusion.cpp`：

- `BeginOcclusionScope(...)`
- `EndOcclusionScope(...)`
- `ReadbackResults(...)`
- `SubmitOcclusionDraws(...)`

这条路径当前主要服务于 ES3.1 / mobile 渲染，而不是桌面端通用可见性后端。

### 2. `InstanceCullingOcclusionQuery`：逐实例遮挡查询

`InstanceCullingOcclusionQuery.cpp` 的控制台变量直接写着：

```cpp
r.InstanceCulling.OcclusionQueries
```

描述是：

- `EXPERIMENTAL`
- “use per-instance software occlusion queries”

它的含义不是“整个 Renderer 改走 CPU software occlusion”，而是：

- 在 GPUScene 实例级数据之上
- 用更细粒度的逐实例遮挡测试
- 补足纯 HZB 在实例级别过于保守的问题

所以如果要准确描述当前 UE 的源码，应该说：

- 桌面端默认 primitive 遮挡主线是 HZB / hardware query
- 移动端有 `FOcclusionFeedback`
- 实例级还有一条实验性的 per-instance occlusion query

---

## 8.2.11 Instance Culling：Primitive 可见之后的第二次压缩

### 1. 它不是替代 SceneVisibility

`FInstanceCullingManager` 经常被误解成“新的可见性系统”。实际上它的定位更准确是：

- primitive 级可见性先由 `SceneVisibility.cpp` 决定大方向
- 然后实例级别再由 `Instance Culling` 在 GPU 上继续压缩

因此它不是替代 `PrimitiveVisibilityMap`，而是建立在其结果和 GPUScene 数据之上的第二层裁剪。

### 2. `BeginDeferredCulling`

`DeferredShadingRenderer.cpp` 在 `EndInitViews()` 前后会调用：

```cpp
InstanceCullingManager.BeginDeferredCulling(GraphBuilder);
```

`BeginDeferredCulling(...)` 做的事情包括：

- 等待 GPU Skin Cache 相关依赖
- 刷新 ViewDataManager 已注册的 view
- 检查 GPUScene 是否启用
- 检查场景中是否真的有实例，以及是否存在 culling view
- 如果条件满足，创建 `FInstanceCullingContext` 的 deferred context

也就是说，Instance Culling 不是永远都有工作，它是有一整套“是否值得启动”的前置门槛。

### 3. `BuildRenderingCommandsInternal`

真正的实例剔除核心在 `FInstanceCullingContext::BuildRenderingCommandsInternal(...)`。这里会：

- 绑定 `Scene` uniform buffer
- 绑定 `GPUScene.GetShaderParameters(GraphBuilder)`
- 上传 draw command 描述、payload、view id
- 创建 `InstanceIdsBuffer`
- 创建 `DrawIndirectArgsBuffer`
- 创建 `InstanceIdOffsetBuffer`

然后用 `FBuildInstanceIdBufferAndCommandsFromPrimitiveIdsCs` 这组 compute shader permutation 去做：

- primitive id 到 instance id 的展开
- 视锥/视图级实例过滤
- optional 的 WPO disable
- optional 的实例遮挡剔除
- draw args 中实例数量的原地更新

最终输出的是能直接给 mesh draw command 使用的：

- indirect draw args
- instance id buffer
- instance culling uniform buffer

### 4. HZB 在实例级也会被消费

如果：

- `PrevHZB.IsValid()`
- `IsOcclusionCullingEnabled()`

那么 `BuildRenderingCommandsInternal(...)` 会把前一帧 HZB 作为 shader 参数传进去。说明 HZB 不只服务 primitive 级遮挡，在实例级 compaction 时也会继续发挥作用。

### 5. `InstanceOcclusionQueryBuffer`

如果场景里已经有 `InstanceOcclusionQueryBuffer`，`BuildRenderingCommandsInternal(...)` 还会把它作为 SRV 绑定进去。也就是：

- primitive 级遮挡给“对象级别方向”
- HZB 给“较便宜的实例级保守过滤”
- instance occlusion query buffer 再给“更精细的逐实例可见结果”

这几层不是互斥关系，而是可以叠加。

---

## 8.2.12 实验性逐实例遮挡查询

### 1. `FInstanceCullingOcclusionQueryRenderer::Render`

这条路径位于 `InstanceCullingOcclusionQuery.cpp`。进入条件里有两个很关键的前提：

- 当前 View 必须兼容这条路径
- 必须已经有 scene depth 和有效的 `FurthestHZB`

源码里甚至直接 `checkf` 这两个条件成立。

### 2. 它的两段式流程

`Render(...)` 本质上分成两个阶段：

1. Compute 阶段
   先用 `FInstanceCullingOcclusionQueryCS` 过滤候选实例，准备 indirect args 和 instance id 列表。
2. Raster 阶段
   再用 `VS/PS` 画实例包围盒，把“是否可见”写进 `VisibleInstanceMaskBuffer`。

这里的输出不是直接改 `PrimitiveVisibilityMap`，而是一块和 GPUScene instance slot 对齐的 visibility mask buffer。

### 3. 为什么它存在

纯 HZB 做实例剔除时，通常只能基于比较保守的包围信息判断，容易保留太多实际已经被遮住的实例。`InstanceCullingOcclusionQuery` 这条路径的目标就是：

- 粒度更细
- 结果更准确
- 代价比单纯 HZB 更高

所以它目前被明确标成 `EXPERIMENTAL`。

### 4. 帧间结果传递

`EndFrame(...)` 会把当前帧生成的 `CurrentInstanceOcclusionQueryBuffer` 提取到外部资源，供下一帧实例剔除阶段继续使用。它和 primitive 级 occlusion history 一样，本质上也是一条跨帧反馈链。

---

## 8.2.13 一个总的理解框架

把整套系统压缩成一句话，可以这么理解：

```cpp
显式过滤
    -> 视锥 / 八叉树
    -> 距离剔除
    -> HLOD 强制显示 / 隐藏
    -> 预计算可见性
    -> GPU 遮挡历史判断
    -> 提交新的遮挡测试
    -> relevance / GDME
    -> GPUScene 基础上的实例级再次压缩
```

这也解释了为什么 UE 的“剔除”会分散在 `SceneVisibility.cpp`、`SceneOcclusion.cpp`、`HZB.cpp`、`InstanceCulling/*.cpp`、`RendererScene.cpp` 几个文件里：

- `SceneVisibility.cpp` 负责 primitive 可见集合的主判定
- `SceneOcclusion.cpp` 负责遮挡结果读回和当前帧 query/HZB 提交
- `HZB.cpp` 负责层级深度结构本身
- `RendererScene.cpp` 提供 primitive bounds、draw distance、scene organization 等基础数据
- `InstanceCulling/*.cpp` 负责 primitive 之后的实例级压缩

因此，UE Renderer 的剔除体系更像一条跨多个模块协作的流水线，而不是一个单独的 “Cull()” 函数。
