# 第8.15节 GPUScene 数据上传与渲染绑定

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/GPUScene.h/cpp`
>
> **相关路径**：
> - `Engine/Source/Runtime/Renderer/Public/GPUSceneWriter.h`
> - `Engine/Source/Runtime/Renderer/Private/PrimitiveSceneInfo.cpp`
> - `Engine/Source/Runtime/Renderer/Private/RendererScene.cpp`
> - `Engine/Source/Runtime/Renderer/Public/MeshPassProcessor.h`
> - `Engine/Source/Runtime/Renderer/Private/InstanceCulling/InstanceCullingContext.cpp`
> - `Engine/Source/Runtime/Renderer/Private/VirtualShadowMaps/VirtualShadowMapCacheManager.cpp`
> - `Engine/Source/Runtime/Renderer/Private/RayTracing/RayTracing.cpp`

---

## 8.15.1 GPUScene 在 Renderer 里的定位

GPUScene 不是 “Scene 的另一个名字”，也不是一个孤立的大 Pass。它更准确的定位是：

- 把 CPU 侧 `FPrimitiveSceneInfo`、实例数据、Lightmap 数据和 Light 数据整理成一组 GPU 全局缓冲。
- 用 `PrimitiveId` / `InstanceSceneDataOffset` 把这些数据暴露给 Mesh Draw、Instance Culling、Shadow、Ray Tracing、VSM、Lumen 等消费者。
- 把“场景数据上传”从“具体绘制 Pass”里抽离出来，避免每个 Pass 自己重复绑定 Primitive Uniform。

因此，GPUScene 的职责不是替代 Mesh Drawing Pipeline，而是给整个 Renderer 提供一份**统一的 GPU 侧场景镜像**。

可以把它抽象成下面这层关系：

```cpp
CPU Scene State
{
    FPrimitiveSceneInfo
    FInstanceSceneDataBuffers
    FLightSceneInfo
}
        ↓ 同步 / 上传
FGPUScene
{
    PrimitiveBuffer
    InstanceSceneDataBuffer
    InstancePayloadDataBuffer
    LightmapDataBuffer
    LightDataBuffer
}
        ↓ 通过 Scene UB / PrimitiveId / InstanceId 访问
Render Passes
{
    BasePass / Shadow / Translucency
    Instance Culling
    Ray Tracing
    VSM / Lumen / RVT ...
}
```

当前源码里，GPUScene 的更新并不是集中在单一位置完成，而是拆成两段：

1. `RendererScene.cpp` 中的 **Scene Update 路径**：负责持久 scene primitive、实例槽位和灯光数据。
2. `DeferredShadingRenderer.cpp` 中的 **View Render 路径**：负责每个 View 的 dynamic primitive 上传。

---

## 8.15.2 源文件布局

### C++ 文件

| 文件 | 职责 |
|------|------|
| `GPUScene.h/cpp` | GPUScene 主体；管理缓冲分配、dirty 列表、Scene/动态 Primitive 上传、GPU 写回、调试渲染 |
| `GPUSceneWriter.h` | GPUScene 写回委托 `FGPUSceneWriteDelegate` 与参数结构定义 |
| `PrimitiveSceneInfo.cpp` | 分配 / 释放 GPUScene 实例槽位；Primitive 请求 GPUScene 更新 |
| `RendererScene.cpp` | 场景更新主链；调用 `OnPreSceneUpdate`、`OnPostSceneUpdate`、`GPUScene.Update` |
| `MeshPassProcessor.h` | `FMeshDrawCommandPrimitiveIdInfo` 与 `bUseGPUScene`，把 PrimitiveId 传入绘制命令 |
| `InstanceCulling/InstanceCullingContext.cpp` | 基于 GPUScene 构建实例剔除命令 |
| `VirtualShadowMapCacheManager.cpp` | 在 `PostGPUSceneUpdate` 阶段依赖正确的实例范围更新 VSM 状态 |
| `RayTracing/RayTracing.cpp` | 对 Ray Tracing 动态几何调用 `UploadDynamicPrimitiveShaderDataForView(..., true)` |

---

## 8.15.3 核心数据结构

### 1. `FGPUSceneResourceParameters`

这是 Shader 侧看到的 GPUScene 入口。它把 GPUScene 暴露成一组 SRV/UAV 资源和一份公共参数：

```cpp
FGPUSceneResourceParameters
{
    CommonParameters
    GPUSceneInstanceSceneData
    GPUSceneInstancePayloadData
    GPUScenePrimitiveSceneData
    GPUSceneLightmapData
    GPUSceneLightData
}
```

其中 `CommonParameters` 负责传递：

- 当前 `GPUSceneFrameNumber`
- 最大实例 ID / 最大持久 Primitive 索引
- Instance 数据的 tile/stride 信息
- Lightmap 数据上界

也就是说，Shader 并不是拿到一个“对象数组”，而是拿到一组**可通过索引随机访问的结构化 Buffer**。

### 2. `FGPUScenePrimitiveCollector`

这是每个 View 收集 dynamic primitive 的容器。它负责：

- `Add(...)`：先把 Primitive Uniform、实例数、Payload 数据、GPU 写回委托暂存在 CPU 侧。
- `Commit()`：进入 `BeginRender/EndRender` 区间后，真正向 GPUScene 申请 PrimitiveId 和实例槽位。
- `GetPrimitiveIdRange()` / `GetInstanceSceneDataOffset()`：在 Commit 之后给调用方返回可用的 GPUScene 区间。

当前一帧里常见的两个 collector 是：

- `View.DynamicPrimitiveCollector`
- `View.RayTracingDynamicPrimitiveCollector`

### 3. `FGPUSceneDynamicContext`

这个类不直接持有 GPU 资源，而是管理当前渲染器生命周期里所有动态上传数据的所有权。它的作用是：

- 给 `FGPUScenePrimitiveCollector` 分配 `FUploadData`
- 在析构或 `Release()` 时，把动态分配的实例槽位和 payload 槽位统一归还

因此，dynamic primitive 的 GPUScene 生命周期本质上是**跟着 renderer frame / scene renderer 生命周期走的**。

### 4. `FGPUScene`

`FGPUScene` 是总控对象。它内部真正维护了：

- GPU 缓冲：`PrimitiveBuffer`、`InstanceSceneDataBuffer`、`InstancePayloadDataBuffer`、`LightmapDataBuffer`、`LightDataBuffer`
- CPU 侧上传状态：`PrimitivesToUpdate`、`PrimitiveDirtyState`、`InstanceRangesToClear`
- 动态 Primitive 偏移：`DynamicPrimitivesOffset`
- 延迟 GPU 写回：`DeferredGPUWritePassDelegates`
- 分配器：实例 / payload / lightmap 的 span allocator

需要特别记住两个字段：

- `DynamicPrimitivesOffset`：当前帧动态 Primitive 的起始偏移，永远接在 `Scene.GetMaxPersistentPrimitiveIndex()` 后面。
- `SceneFrameNumber`：记录 GPUScene 更新到哪一帧，用于校验数据新鲜度。

---

## 8.15.4 GPU 缓冲布局

GPUScene 的核心不是某个类，而是它维护的这几块缓冲：

| 缓冲 | 内容 | 索引方式 |
|------|------|------|
| `PrimitiveBuffer` | `FPrimitiveSceneShaderData`，记录 Primitive 级别的着色参数 | `PrimitiveId` |
| `InstanceSceneDataBuffer` | `FInstanceSceneShaderData`，记录实例变换、可见性、随机数、flags 等 | `InstanceId` |
| `InstancePayloadDataBuffer` | 每实例 custom data / dynamic data 等扩展 payload | `InstancePayloadDataOffset + stride` |
| `LightmapDataBuffer` | `FLightmapSceneShaderData` | Lightmap 索引 |
| `LightDataBuffer` | `FLightSceneData` | `LightId` |

### `PrimitiveId` 和 `InstanceId` 的关系

一个 Primitive 在 `PrimitiveBuffer` 中只有一份记录，但它可以对应多个实例。Primitive 记录里会回写：

- `InstanceSceneDataOffset`
- `NumInstanceSceneDataEntries`
- `InstancePayloadDataOffset`
- `InstancePayloadDataStride`

所以 shader 的访问模式通常是：

```cpp
PrimitiveData = PrimitiveSceneData[PrimitiveId];
InstanceData  = InstanceSceneData[PrimitiveData.InstanceSceneDataOffset + LocalInstanceIndex];
```

这也是 `FMeshDrawCommandPrimitiveIdInfo` 必须同时携带 `DrawPrimitiveId` 和 `InstanceSceneDataOffset` 的原因。

### SOA / Tile / Reserved Resource

`UpdateBufferAllocations()` 里可以看到，实例数据缓冲并不只有一种布局：

- 默认可以走传统的结构化上传路径
- 当 `r.GPUScene.InstanceDataTileSizeLog2 > 0` 时，会进入 tiled layout
- 如果 RHI 支持并且开启 `r.GPUScene.UseReservedResources`，还会尝试用 reserved resource 分配

也就是说，GPUScene 的实例缓冲已经不是“简单 resize 一个 StructuredBuffer”这么朴素，而是在为大规模实例场景做显存管理准备。

---

## 8.15.5 生命周期：Scene Update 与 Render 两个时段

GPUScene 的时序最好拆成两段看。

### 1. Scene Update 阶段

这部分发生在 `RendererScene.cpp` 的场景更新主链里：

```cpp
FScene::UpdateAllPrimitiveSceneInfos()
{
    GPUScene.OnPreSceneUpdate(...);
    FPrimitiveSceneInfo::AllocateGPUSceneInstances(...);
    GPUScene.OnPostSceneUpdate(...);
    GPUScene.Update(...);
    SceneExtensionsUpdaters.PostGPUSceneUpdate(...);
}
```

这里负责的是：

- 处理新增 / 删除 / 更新过的持久 Primitive
- 给实例数据分配或释放持久槽位
- 把 Light 数据同步进 `LightDataBuffer`
- 让依赖 GPUScene 的 scene extension（例如 VSM 失效逻辑）在上传后继续工作

### 2. Render 阶段

这部分发生在 `FDeferredShadingSceneRenderer::Render()` 中：

```cpp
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
    UpdateSceneUniformBuffer(...);
    InstanceCullingManager.BeginDeferredCulling(...);
}
```

这里负责的是：

- 打开 `BeginRender/EndRender` 区间
- 把每个 View 收集到的 dynamic primitive 写进 GPUScene
- 再让后续的 Mesh Draw / Instance Culling / Opaque / Shadow / Translucency 去消费这些索引

所以 GPUScene 不是一个单独 Phase，而是夹在**Scene 更新**和**View 绘制**之间的共享基础设施。

---

## 8.15.6 持久 Primitive 更新链

### 1. 分配 / 释放实例槽位

`FPrimitiveSceneInfo::AllocateGPUSceneInstances()` 会读取 `GetInstanceDataHeader()`，然后完成三件事：

1. 给 Primitive 分配 `InstanceSceneDataOffset`
2. 如果有 payload，再分配 `InstancePayloadDataOffset`
3. 强制调用 `Scene->GPUScene.AddPrimitiveToUpdate(..., ChangedAll)`

它还会同步更新 Lumen scene 中的实例偏移，说明 GPUScene 实例 ID 已经被其它系统当作共享索引使用。

释放路径 `FreeGPUSceneInstances()` 则会把 payload 和 instance 槽位对称回收。

### 2. dirty 标记

持久 Primitive 并不是“改了就立刻上传”，而是先记脏：

- `FPrimitiveSceneInfo::RequestGPUSceneUpdate()` 直接转发到 `Scene->GPUScene.AddPrimitiveToUpdate(...)`
- `FGPUScene::OnPreSceneUpdate()` 把更新 / 删除命令转换成 `ChangedAll` 或 `Removed`
- `FGPUScene::OnPostSceneUpdate()` 把新加入的 Primitive 标记为 `AddedMask`

因此，GPUScene 的更新调度是**change set 驱动**的，而不是每个调用点各自立刻写 GPU。

### 3. `FGPUScene::UpdateInternal()` 的主流程

`GPUScene.Update()` 最终会进入 `UpdateInternal()`。可以把它压缩成下面这条链：

```cpp
UpdateInternal()
{
    if (bUpdateAllPrimitives)
    {
        标记所有 Primitive 为 ChangedAll;
        记录需要清空的实例区间;
    }

    SceneFrameNumber = Scene.GetFrameNumber();
    清理越界 / 已删除的 PrimitiveId;

    Adapter = FUploadDataSourceAdapterScenePrimitives(...);
    BufferState = UpdateBufferAllocations(...);

    AddClearInstancesPass(...);
    UploadGeneral(..., Adapter, ...);

    Execute UpdatesFromCompute GPU writers;
}
```

这里有几个关键点：

- `UpdateBufferAllocations()` 不只是扩容 Buffer，还会同步更新 `SceneUB.Set(SceneUB::GPUScene, ShaderParameters)`。
- `AddClearInstancesPass()` 会先把需要失效的实例 ID 清掉，避免旧实例范围残留。
- `UpdatesFromCompute` 允许某些实例数据通过 GPU 写回路径更新，而不是完全走 CPU upload。

### 4. 灯光数据单独更新

`FGPUScene::OnPostLightSceneInfoUpdate()` 会调用 `UpdateGPULights()`。它把 `FLightSceneInfoCompact` 打包成 `FLightSceneData`，再写入 `LightDataBuffer`。

这说明 GPUScene 不只关心 Primitive/Instance，也负责给 shader 暴露统一的 Light 数据入口。

---

## 8.15.7 Dynamic Primitive 更新链

dynamic primitive 是 GPUScene 里最容易误解的一段，因为它不是场景持久数据，而是**每个 View 临时收集、当前 renderer 生命周期内有效**的数据。

### 1. 收集：`FGPUScenePrimitiveCollector::Add()`

`Add()` 会先把下面这些信息攒在 `FUploadData` 里：

- `FPrimitiveUniformShaderParameters`
- 实例数量
- 本地实例偏移与 payload 偏移
- `FMeshBatchDynamicPrimitiveData`
- 可选的 `DataWriterGPU`

注意这里还没有真正写 GPU，只是在 collector 里累计待上传数据。

### 2. Commit：申请动态区间

`Commit()` 必须发生在 `BeginRender/EndRender` 区间内。它最终走到 `FGPUScene::CommitPrimitiveCollector()`：

- 动态 PrimitiveId 从 `DynamicPrimitivesOffset` 开始分配
- 实例数据和 payload 数据从当前 allocator 中申请一段连续空间
- 返回 `PrimitiveIdRange`

也就是说，dynamic primitive 在 GPUScene 里并不是单独一套 Buffer，而是**接在 persistent primitive 后面的一段临时区间**。

### 3. 上传：`UploadDynamicPrimitiveShaderDataForViewInternal()`

真正上传时，GPUScene 会根据 `bRayTracing` 选择：

- 普通路径：`View.DynamicPrimitiveCollector`
- 光追路径：`View.RayTracingDynamicPrimitiveCollector`

然后按下面顺序执行：

```cpp
UploadDynamicPrimitiveShaderDataForViewInternal()
{
    if (!Collector.bCommitted)
    {
        Collector.Commit();
    }

    if (bNeedsUpload)
    {
        BufferState = UpdateBufferAllocations(..., View.GetSceneUniforms());
        AddClearInstancesPass(...);
        UploadGeneral(..., FUploadDataSourceAdapterDynamicPrimitives, ...);
    }

    FillSceneUniformBuffer(..., View.GetSceneUniforms());
    执行立即 GPU 写回或登记延迟 GPU 写回;
}
```

几个值得单独记住的点：

- 它会自动 Commit，避免某些调用点只是为了确保 View 的 SceneUB 正确而忘记提交。
- `View.GetSceneUniforms()` 会在这里被刷新，所以 dynamic primitive 上传后当前 View 才真正拿到正确的 GPUScene 参数。
- Ray Tracing 的动态几何并不复用普通 collector，而是单独走 `bRayTracing = true` 的路径。

### 4. 生命周期回收

动态上传的数据最终由 `FGPUSceneDynamicContext::Release()` 统一回收：

- 释放 instance scene data 槽位
- 释放 instance payload 槽位
- 删除 `FUploadData`

这也解释了为什么 `BeginRender/EndRender` 要严格成对出现：它不仅是一次上传窗口，也是动态 GPUScene 区间的生命周期边界。

---

## 8.15.8 `UploadGeneral()`：场景与动态共享的上传引擎

`UploadGeneral()` 是整个 GPUScene 设计里最值得注意的一层抽象。它通过 adapter 抹平了两种数据源：

- `FUploadDataSourceAdapterScenePrimitives`
- `FUploadDataSourceAdapterDynamicPrimitives`

于是 scene primitive 和 dynamic primitive 能共用一条上传管线。

它的大致步骤是：

1. 为每个待上传 Primitive 生成 `FPrimitiveUploadInfoHeader`
2. 统计 Primitive / Instance / Payload / Lightmap 的总上传量
3. 初始化 scatter uploader
4. 在 command list setup task 中锁定上传缓冲
5. 用 `ParallelForTemplate` 构建 Primitive 数据与实例数据
6. 把 payload / lightmap 数据一起散写到目标 Buffer

核心伪代码如下：

```cpp
UploadGeneral(Adapter)
{
    Build PrimitiveUploadInfos;

    PrimitiveUploader.Begin(...);
    InstanceSceneUploader.BeginPreSized(...);
    InstancePayloadUploader.BeginPreSized(...);
    LightmapUploader.Begin(...);

    GraphBuilder.AddCommandListSetupTask(...)
    {
        Lock upload buffers;
        Build primitive shader data;
        Build instance scene data;
        Write payload data;
        Write lightmap data;
    }
}
```

这条路径里还有两个实现细节值得注意：

- 当上传量超过 `r.GPUScene.ParallelUpdate` 阈值时，会进入并行构建路径。
- 对 payload 和 instance buffer 都有越界裁剪逻辑，避免超过 `MAX_INSTANCE_ID` 或 payload buffer 上限时继续散写。

所以，GPUScene 的“统一上传”并不是简单的 `memcpy`，而是一套带并行切分、scatter 写入和溢出保护的上传框架。

---

## 8.15.9 GPU 写回：`FGPUSceneWriteDelegate`

除了 CPU 上传，GPUScene 还支持“上传后再用 GPU 补写”的扩展接口，这部分定义在 `GPUSceneWriter.h` 中。

### 1. 参数结构

`FGPUSceneWriteDelegateParams` 会提供：

- `PersistentPrimitiveId`
- `InstanceSceneDataOffset`
- `NumCustomDataFloats`
- `PackedInstanceSceneDataFlags`
- `GPUWritePass`
- `View`
- `GPUSceneWriterUB`

也就是说，委托拿到的是**一次受限的 GPUScene 写入口**，而不是任意裸 UAV。

### 2. 立即写回与延迟写回

在 dynamic primitive 上传路径里，如果 `DataWriterGPU` 已绑定，就会继续看它的 `DataWriterGPUPass`：

- `None` 或写回时机已经过去：立刻执行
- 否则：存入 `DeferredGPUWritePassDelegates[PassIndex]`

后续再由 `ExecuteDeferredGPUWritePass()` 在更晚的渲染阶段统一冲刷。

当前 `DeferredShadingRenderer.cpp` 里可以看到，Renderer 会在 `PostOpaqueRendering` 阶段尝试执行一次延迟 GPUScene 写回。

### 3. 为什么需要这层机制

这套设计主要解决两类问题：

- 某些 dynamic primitive 的最终实例数据更适合在 GPU 上补写
- 某些写回必须等到更晚的渲染阶段才能保证依赖资源已经就绪

所以 GPUScene 不是只支持 “CPU 准备好所有数据再一次性上传”，而是预留了**上传 + GPU 补写**的混合模式。

---

## 8.15.10 与其它渲染子系统的关系

| 子系统 | GPUScene 的关系 |
|------|------|
| Mesh Draw | `FMeshDrawCommandPrimitiveIdInfo` 持有 `DrawPrimitiveId`、`ScenePrimitiveId`、`InstanceSceneDataOffset`，shader 通过这些索引回查 GPUScene |
| Instance Culling | 大量 Pass 通过 `BuildRenderingCommands(GraphBuilder, Scene->GPUScene, ...)` 构建剔除命令；并且 `BeginDeferredCulling()` 必须发生在 GPUScene 与 SceneUB 更新之后 |
| Ray Tracing | 光追动态几何走 `View.RayTracingDynamicPrimitiveCollector`，并调用 `UploadDynamicPrimitiveShaderDataForView(..., true)` |
| Virtual Shadow Maps | `FVirtualShadowMapInvalidationSceneUpdater::PostGPUSceneUpdate()` 依赖 GPUScene 的实例范围来重建每 View 的实例状态位图 |
| Lumen | `AllocateGPUSceneInstances()` 会同步更新 Lumen scene 的实例偏移；部分 Lumen 渲染路径也直接消费 dynamic collector 的实例范围 |

这里最关键的结论是：

- Mesh Draw 负责生成 draw command
- GPUScene 负责提供 draw command 通过索引访问的场景数据
- Instance Culling / VSM / Ray Tracing / Lumen 则把这份数据继续复用到各自的 GPU 逻辑里

因此，GPUScene 是多个渲染子系统共享的数据中枢，而不是只服务 Base Pass。

---

## 8.15.11 调试与性能开关

GPUScene.cpp 里挂了不少直接有用的 CVar：

- `r.GPUScene.UploadEveryFrame`：强制每帧全量上传，适合调试 dirty 逻辑
- `r.GPUScene.ParallelUpdate`：控制并行上传阈值
- `r.GPUScene.DebugMode`：绘制 GPUScene 调试信息
- `r.GPUScene.DebugDrawRange`：限制调试绘制距离
- `r.GPUScene.Lights.AsyncSetup`：灯光数据是否异步打包
- `r.GPUScene.InstanceDataTileSizeLog2`：实例数据 tile 大小
- `r.GPUScene.UseReservedResources`：是否优先用 reserved resource
- `r.GPUScene.MaxPooledUploadBufferSize`：上传缓冲池上限

此外，源码里还专门保留了几类溢出告警：

- 实例 ID 溢出
- payload buffer 溢出
- light data 溢出

这说明 GPUScene 在 UE5 里已经被当成“大规模场景”的关键基础设施，而不是只给中小场景准备的简单缓存。

---

## 8.15.12 小结

把 GPUScene 看懂之后，再看 Renderer 里的很多流程会清楚很多：

1. GPUScene 不是单独的渲染阶段，而是横跨 Scene Update 和 Render 的共享场景数据层。
2. 它把持久 Primitive 和动态 Primitive 统一映射到一组 GPU Buffer，再通过 `PrimitiveId` / `InstanceId` 暴露给各类 Pass。
3. `UploadGeneral()` 让 scene primitive 与 dynamic primitive 共用一条上传引擎，这是它能服务 Mesh Draw、Instance Culling、VSM、Ray Tracing、Lumen 的核心原因。
4. `FGPUSceneWriteDelegate` 又在这套上传模型之上补上了 GPU 写回扩展，使 GPUScene 既能做静态镜像，也能容纳更晚阶段的 GPU 侧修正。

如果说 Mesh Drawing Pipeline 解决的是“怎么把 Mesh 组织成可复用的 Draw Command”，那么 GPUScene 解决的就是“这些 Draw Command 在 GPU 上到底从哪里拿到统一的 Primitive / Instance 场景数据”。
