# 第6.3节 FRHICommandList 与渲染命令提交

> **源码路径**：`Engine/Source/Runtime/RHI/Public/RHICommandList.h`、`RHIContext.h`
> **核心类**：`FRHICommandListBase`、`FRHIComputeCommandList`、`FRHICommandList`、`FRHICommandListImmediate`

---

## 1. 命令列表层级体系

UE5 的命令列表遵循严格的继承关系，从基础命令列表到功能最丰富的 Immediate 模式：

```
FRHICommandListBase
    │
    ├── FRHIComputeCommandList        ← Compute 专用命令
    │       │
    │       └── FRHICommandList       ← Graphics + Compute 命令
    │               │
    │               └── FRHICommandListImmediate  ← 立即模式，支持阻塞等待
    │
    └── (内部: 命令分配器、内存栈、状态追踪)
```

---

## 2. FRHICommandListBase 基础设施

```cpp
// Engine/Source/Runtime/RHI/Public/RHICommandList.h
class FRHICommandListBase
{
protected:
    // 命令存储：线性内存分配器
    FRHICommandListAllocator CommandAllocator;

    // 管线标识
    ERHIPipeline ActivePipeline;

    // Breadcrumb 调试
    FRHIBreadcrumbNode* BreadcrumbNode;

public:
    // 提交命令列表到 RHI 线程
    void FinishRecording();

    // Transition 资源状态
    void Transition(TArrayView<const FRHITransitionInfo> Infos);

    // Uniform Buffer 操作
    FUniformBufferRHIRef CreateUniformBuffer(const void* Contents,
        const FRHIUniformBufferLayout* Layout,
        EUniformBufferUsage Usage);
};
```

---

## 3. FRHIComputeCommandList — Compute 命令

```cpp
class FRHIComputeCommandList : public FRHICommandListBase
{
public:
    // 设置 Compute Shader
    void SetComputeShader(FRHIComputeShader* Shader);

    // 分派 Compute
    void DispatchComputeShader(uint32 ThreadGroupCountX,
                               uint32 ThreadGroupCountY,
                               uint32 ThreadGroupCountZ);

    // 间接分派
    void DispatchIndirectComputeShader(FRHIBuffer* ArgumentBuffer,
                                       uint32 ArgumentOffset);

    // UAV / SRV 绑定
    void SetUAVParameter(FRHIComputeShader* Shader, uint32 UAVIndex,
                         FRHIUnorderedAccessView* UAV);
    void SetShaderResourceViewParameter(FRHIComputeShader* Shader,
                                        uint32 SRVIndex,
                                        FRHIShaderResourceView* SRV);

    // GPU Fence
    void WriteGPUFence(FRHIGPUFence* Fence);
};
```

---

## 4. FRHICommandList — Graphics + Compute 命令

```cpp
class FRHICommandList : public FRHIComputeCommandList
{
public:
    // Pipeline State
    void SetGraphicsPipelineState(FRHIGraphicsPipelineState* PSO,
                                  uint32 StencilRef);

    // 绘制
    void DrawPrimitive(uint32 BaseVertexIndex,
                       uint32 NumPrimitives,
                       uint32 NumInstances);
    void DrawIndexedPrimitive(FRHIBuffer* IndexBuffer,
                              int32 BaseVertexIndex,
                              uint32 FirstInstance,
                              uint32 NumVertices,
                              uint32 StartIndex,
                              uint32 NumPrimitives,
                              uint32 NumInstances);

    // Render Pass
    void BeginRenderPass(const FRHIRenderPassInfo& Info,
                         const TCHAR* Name);
    void EndRenderPass();

    // 视口与裁剪
    void SetViewport(float MinX, float MinY, float MinZ,
                     float MaxX, float MaxY, float MaxZ);
    void SetScissorRect(bool bEnable,
                        uint32 MinX, uint32 MinY,
                        uint32 MaxX, uint32 MaxY);

    // Vertex / Index Buffer
    void SetStreamSource(uint32 StreamIndex, FRHIBuffer* VertexBuffer,
                         uint32 Offset);
};
```

---

## 5. FRHICommandListImmediate — 立即模式

`FRHICommandListImmediate` 是渲染线程使用的主要命令列表，具有特殊的阻塞等待能力：

```cpp
class FRHICommandListImmediate : public FRHICommandList
{
public:
    // 立即提交所有已录制命令
    void ImmediateFlush(EImmediateFlushType::Type FlushType);

    // 阻塞等待 GPU 完成
    void BlockUntilGPUIdle();

    // 提交并开始新命令列表
    void SubmitCommandsAndFlushGPU();

    // 用于跨线程提交
    void EnqueueLambda(TFunction<void(FRHICommandListImmediate&)>&& Lambda);
};
```

全局获取 Immediate Command List：

```cpp
// 渲染线程使用此函数获取当前帧的命令列表
FRHICommandListImmediate& RHICmdList =
    GetImmediateCommandList_ForRenderCommand();
```

---

## 6. 命令提交模式

### 6.1 Immediate 模式（立即提交）

```
游戏线程                    渲染线程                     RHI 线程
    |                          |                            |
    |  ENQUEUE_RENDER_COMMAND  |                            |
    |  ─────────────────────>  |                            |
    |                          | RHICmdList.DrawXxx()       |
    |                          | RHICmdList.SetXxx()        |
    |                          |                            |
    |                          | ImmediateFlush()           |
    |                          | ──────────────────────>    |
    |                          |                            | Execute()
    |                          |                            | → Context
```

### 6.2 Deferred 模式（延迟提交）

在 Parallel Rendering 场景中，多个工作线程可以各自录制独立的 `FRHICommandList`，最终合并到 Immediate 列表提交：

```
Worker Thread 1:  FRHICommandList CmdList1;
                  CmdList1.DrawPrimitive(...);
                  CmdList1.FinishRecording();

Worker Thread 2:  FRHICommandList CmdList2;
                  CmdList2.DrawPrimitive(...);
                  CmdList2.FinishRecording();

Render Thread:    RHICmdList.QueueAsyncCommandListSubmit({CmdList1, CmdList2});
                  RHICmdList.ImmediateFlush(EImmediateFlushType::FlushRHIThread);
```

---

## 7. 命令内存管理

命令存储使用紧凑的线性内存分配器，避免频繁的 `new/delete`：

```
FRHICommandList 内存布局:
┌────────────────────────────────────────────────┐
│  Cmd1  │  Cmd2  │  Cmd3  │  ...  │   (空闲)   │
│ Header │ Header │ Header │       │             │
│ +Data  │ +Data  │ +Data  │       │             │
└────────────────────────────────────────────────┘
         ← 线性增长，执行后重置指针 →

每个命令对象:
┌──────────────────────┐
│ VTable/ExecuteFunc   │  ← 执行函数指针
│ NextOffset           │  ← 链表偏移
│ Command-Specific     │  ← 命令参数
│ Data                 │
└──────────────────────┘
```

---

## 8. ERHIThreadMode — RHI 线程模式

```cpp
// Engine/Source/Runtime/RHI/Public/RHICommandList.h
enum class ERHIThreadMode
{
    None,              // 无独立 RHI 线程，渲染线程直接执行
    DedicatedThread,   // 专用 RHI 线程
    Tasks              // 通过 TaskGraph 分发
};
```

不同模式下命令执行路径：

```
模式 None:
    渲染线程 → 直接调用 Context::Execute()

模式 DedicatedThread:
    渲染线程 → 录制命令 → RHI 线程 → Context::Execute()

模式 Tasks:
    渲染线程 → 录制命令 → TaskGraph → Context::Execute()
```

---

## 9. Pipeline 管线选择

RHI 支持 Graphics 和 AsyncCompute 两条管线：

```cpp
// Engine/Source/Runtime/RHI/Public/RHIPipeline.h
enum class ERHIPipeline : uint8
{
    Graphics     = 1 << 0,
    AsyncCompute = 1 << 1,
    None = 0,
    All  = Graphics | AsyncCompute,
    Num  = 2
};
```

Async Compute 命令通过独立的命令列表提交，与 Graphics 管线并行执行：

```cpp
// 使用 Async Compute
FRHIComputeCommandList& AsyncCmdList =
    FRHICommandListImmediate::GetAsyncComputeCommandList();
AsyncCmdList.SetComputeShader(MyComputeShader);
AsyncCmdList.DispatchComputeShader(GroupX, GroupY, GroupZ);
```

---

## 10. 调试与性能分析

### Breadcrumb 追踪

```cpp
// 在命令列表中插入调试标记
RHICmdList.PushBreadcrumb(TEXT("SceneRendering::BasePass"));
// ... 执行命令 ...
RHICmdList.PopBreadcrumb();
```

### RHI 命令统计

```cpp
// 编译时开启
#define RHI_STATS 1
// 每个 RHI 命令自动添加 Cycle Counter
RHISTAT(DrawPrimitive);
```

---

## 11. 小结

`FRHICommandList` 体系是 UE5 渲染命令从录制到执行的核心通道。通过层级继承（Base → Compute → Graphics → Immediate），在保证类型安全的同时提供了从简单 Compute 分派到复杂图形渲染的完整命令支持。延迟执行模式使得多线程并行录制成为可能，而线性内存分配器确保了命令录制的极低开销。
