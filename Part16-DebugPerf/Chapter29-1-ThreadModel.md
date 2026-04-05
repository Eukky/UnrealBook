# 第29.1节 渲染线程与游戏线程的并行模型

> **源码路径**：
> - `Engine/Source/Runtime/RenderCore/Public/RenderingThread.h`
> - `Engine/Source/Runtime/RenderCore/Private/RenderingThread.cpp`
> - `Engine/Source/Runtime/RHI/Public/RHICommandList.h`
> - `Engine/Source/Runtime/Core/Public/Async/TaskGraphInterfaces.h`

## 1. 概述

UE5 采用三线程并行模型：Game Thread（游戏线程）、Render Thread（渲染线程）和 RHI Thread（图形 API 线程）。这三个线程通过帧流水线（Frame Pipeline）重叠执行，使得 CPU 利用率最大化。理解这个并行模型是进行 CPU 性能优化的基础。

## 2. 三线程模型

```
时间 ──────────────────────────────────────────────>

Game Thread:
├─ Frame N ─────────┤ Frame N+1 ─────────┤ Frame N+2 ──
│  Tick/Physics/AI  │  Tick/Physics/AI   │

Render Thread:
         ├─ Frame N ─────────┤ Frame N+1 ─────────┤
         │  Scene Traverse   │  Scene Traverse   │
         │  Draw Commands    │  Draw Commands    │

RHI Thread:
                  ├─ Frame N ─────────┤ Frame N+1 ──
                  │  Submit to GPU    │  Submit to GPU
                  │  State Changes    │

GPU:
                           ├─ Frame N ─────────┤
                           │  Vertex/Pixel/CS  │
                           │  Present          │
```

## 3. 帧流水线 (Frame Pipeline)

```
Frame N 的生命周期:
┌───────────────────────────────────────────────────────┐
│  Game Thread (Frame N)                                │
│  ├─ TickActors()                                      │
│  ├─ UpdatePhysics()                                   │
│  ├─ UpdateAnimation()                                 │
│  ├─ SendAllEndOfFrameUpdates()                       │
│  │   └─ ENQUEUE_RENDER_COMMAND(UpdateTransforms)      │
│  │       // 将场景变换数据传送给 Render Thread         │
│  └─ FrameSync (等待 Render Thread 完成 Frame N-1)    │
└───────────────────────────────────────────────────────┘
                    │ (排队渲染命令)
                    ▼
┌───────────────────────────────────────────────────────┐
│  Render Thread (Frame N)                              │
│  ├─ ProcessOctree() / 场景遍历                        │
│  ├─ InitViews() / 可见性计算                          │
│  ├─ FDeferredShadingSceneRenderer::Render()           │
│  │   ├─ PrePass (Z-PrePass)                          │
│  │   ├─ BasePass (GBuffer)                            │
│  │   ├─ Lighting                                      │
│  │   ├─ Translucency                                  │
│  │   └─ PostProcess                                   │
│  └─ RHI Command 排队                                  │
└───────────────────────────────────────────────────────┘
                    │ (排队 RHI 命令)
                    ▼
┌───────────────────────────────────────────────────────┐
│  RHI Thread (Frame N)                                 │
│  ├─ 翻译渲染命令为图形 API 调用                       │
│  ├─ SetRenderTarget / SetShader / DrawIndexed         │
│  └─ 提交命令缓冲区到 GPU                              │
└───────────────────────────────────────────────────────┘
                    │ (GPU 执行)
                    ▼
┌───────────────────────────────────────────────────────┐
│  GPU (Frame N)                                        │
│  ├─ 执行顶点/像素/计算着色器                          │
│  ├─ 写入 RenderTarget                                 │
│  └─ Present (交换缓冲区)                              │
└───────────────────────────────────────────────────────┘
```

## 4. ENQUEUE_RENDER_COMMAND —— 跨线程命令

```cpp
// Game Thread 向 Render Thread 发送命令的核心机制
ENQUEUE_RENDER_COMMAND(UpdatePrimitiveTransform)(
    [Component = this](FRHICommandListImmediate& RHICmdList)
    {
        // 此 Lambda 在 Render Thread 上执行
        // 可以安全访问渲染数据
        FPrimitiveSceneProxy* Proxy = Component->SceneProxy;
        if (Proxy)
        {
            Proxy->SetTransform(NewTransform);
        }
    }
);

// 渲染命令队列（FIFO）
// Game Thread 生产 → Render Thread 消费
// 无锁队列实现（TLockFreePointerListFIFO）
```

## 5. 线程同步点

```
帧同步策略:
┌────────────────────────────────────────────┐
│ Game Thread          Render Thread          │
│                                            │
│ Frame N              Frame N-1             │
│ ├─ 生成渲染数据       ├─ 渲染 Frame N-1    │
│ ├─ ...               ├─ ...               │
│ └─ FlushRenderingCommands()                │
│     │                 │                     │
│     └──── 等待 ───────┘                     │
│     (确保 Render Thread 消费完               │
│      所有 Frame N-1 的命令)                  │
│                                            │
│ Frame N+1             Frame N              │
│ ├─ 开始新帧           ├─ 开始渲染 Frame N  │
└────────────────────────────────────────────┘

同步 API:
├─ FlushRenderingCommands()     // 阻塞等待所有命令完成
├─ FRenderCommandFence          // 细粒度的渲染栅栏
│   ├─ BeginFence()             // 插入栅栏
│   └─ Wait()                  // 等待栅栏完成
└─ FFrameEndSync                // 帧结束同步
```

## 6. 异步计算队列 (Async Compute)

```
UE5 支持独立的异步计算队列，与图形管线并行执行:

Graphics Queue:        Async Compute Queue:
├─ BasePass           │
├─ Shadow Maps        ├─ SSAO 计算
├─ Lighting           ├─ Volumetric Fog
├─ (wait for AC)      │  (并行执行)
├─ 合成 SSAO 结果    ├─ (完成)
└─ PostProcess        └─

// 代码中标记异步计算
FRDGBuilder& GraphBuilder = ...;
GraphBuilder.AddPass(
    RDG_EVENT_NAME("SSAO"),
    Parameters,
    ERDGPassFlags::AsyncCompute,  // ← 异步计算标志
    [](FRHIComputeCommandList& RHICmdList)
    {
        // 在异步计算队列执行
    }
);
```

## 7. TaskGraph 并行化

```
UE5 使用 TaskGraph 在多个 Worker Thread 上并行执行:

Game Thread 中的并行:
├─ Physics (PhysX/Chaos 内部并行)
├─ Animation (ParallelAnimEvaluation)
├─ Component Tick (ParallelTickComponents)
└─ AI (PathFinding 异步)

Render Thread 中的并行:
├─ Mesh Draw Command 构建 (并行)
├─ 遮挡查询处理 (并行)
├─ Shadow Setup (并行)
└─ PSO 预缓存 (后台)

// TaskGraph 使用示例
FGraphEventRef CompletionEvent = FFunctionGraphTask::CreateAndDispatchWhenReady(
    [](ENamedThreads::Type CurrentThread, const FGraphEventRef& Event)
    {
        // 在 Worker Thread 上执行
        HeavyComputation();
    },
    TStatId(),
    nullptr,
    ENamedThreads::AnyBackgroundHiPriTask
);
```

## 8. 帧延迟 (Frame Latency)

```
由于三线程流水线，输入到显示存在延迟:

Frame N (输入) → Frame N+1 (渲染) → Frame N+2 (GPU) → 显示
              │                                          │
              └───────── 2-3 帧延迟 ────────────────────┘

减少延迟的策略:
├─ r.OneFrameThreadLag=0    // 禁用帧延迟（牺牲吞吐量）
├─ r.GTSyncType=1           // 更紧密的 GT/RT 同步
├─ NVIDIA Reflex 集成       // GPU 侧延迟优化
└─ 在 Game Thread 末尾采样输入 // 减少输入采样延迟
```

## 9. 常见并行问题

```
问题 1: Game Thread 瓶颈
  症状: stat unit 显示 Game > Draw 和 GPU
  表现: Render Thread 和 GPU 有空闲期
  解决: 优化 Tick、减少 Actor 数量、使用并行 Tick

问题 2: Render Thread 瓶颈
  症状: stat unit 显示 Draw > Game 和 GPU
  表现: Game Thread 被 FlushRenderingCommands 阻塞
  解决: 减少 Draw Call、合批、简化材质

问题 3: GPU 瓶颈
  症状: stat unit 显示 GPU > Game 和 Draw
  表现: CPU 有空闲期，GPU 满载
  解决: 降分辨率、LOD、Shader 优化

问题 4: 同步等待过长
  症状: stat unit 显示 Frame > max(Game, Draw, GPU)
  表现: 线程间等待浪费时间
  解决: 平衡各线程负载，减少同步点
```

## 10. 线程命名与调试

```cpp
// UE5 核心线程命名
NamedThreads:
├─ GameThread (GT)        - 主线程
├─ ActualRenderingThread  - 渲染线程
├─ RHIThread              - RHI 线程
├─ AudioThread            - 音频线程
└─ StatsThread            - 统计线程

// Worker 线程池
WorkerThreads:
├─ TaskGraph Workers (0..N) - 通用 Worker
├─ Background Workers       - 后台低优先级
└─ IO Dispatch Thread       - I/O 调度

// 在 Insights 中可清晰看到每个线程的执行时间线
```

## 11. 小结

UE5 的三线程并行模型是其高性能渲染的基础：

| 线程 | 职责 | 延迟 |
|------|------|------|
| Game Thread | Tick/Physics/AI/动画更新 | Frame N |
| Render Thread | 场景遍历/Draw Command 生成 | Frame N (延迟1帧) |
| RHI Thread | 图形 API 调用翻译/提交 | Frame N (延迟2帧) |
| GPU | 着色器执行/帧缓冲区写入 | Frame N (延迟2-3帧) |

性能优化的关键是确保三个线程负载均衡，避免某个线程成为瓶颈导致其他线程空等。
