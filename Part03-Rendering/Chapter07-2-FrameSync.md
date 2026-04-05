# 第7.2节 FRenderCommandFence 与帧同步

> **源码路径**：`Engine/Source/Runtime/RenderCore/Public/RenderCommandFence.h`、`RenderingThread.h`
> **核心类**：`FRenderCommandFence`、`FFrameEndSync`

---

## 1. FRenderCommandFence 概述

`FRenderCommandFence` 是游戏线程等待渲染线程完成特定工作的同步原语。它在渲染命令队列中插入一个"栅栏"标记，游戏线程可以查询或阻塞等待该标记被渲染线程消费。

```
游戏线程:                    渲染线程:
    │                           │
    │ BeginFence()              │
    │ ──插入 Fence──────────▶   │
    │                           │ 处理 Cmd A
    │ ... 继续其他工作 ...      │ 处理 Cmd B
    │                           │ 到达 Fence 标记 ✓
    │ Wait()                    │
    │ ──阻塞/轮询──────────▶   │
    │ ◀──Fence 已完成───────── │
    │ 继续                      │
```

---

## 2. 核心 API

```cpp
class FRenderCommandFence
{
public:
    // 在渲染命令队列中插入一个 Fence
    // bSyncToRHIAndGPU: 是否同时等待 RHI 线程和 GPU
    void BeginFence(bool bSyncToRHIAndGPU = false);

    // 阻塞当前线程直到 Fence 完成
    // bProcessGameThreadTasks: 等待期间是否处理游戏线程任务
    void Wait(bool bProcessGameThreadTasks = false) const;

    // 非阻塞查询 Fence 是否已完成
    bool IsFenceComplete() const;

private:
    // 内部使用 FGraphEvent 实现同步
    FGraphEventRef CompletionEvent;
    mutable FEvent* WriteRequest;
};
```

---

## 3. 使用场景

### 3.1 资源卸载同步

```cpp
class UMyComponent : public UActorComponent
{
    FRenderCommandFence ReleaseResourcesFence;

    void BeginDestroy() override
    {
        Super::BeginDestroy();
        // 通知渲染线程释放资源
        ReleaseRenderResources();
        // 插入 Fence
        ReleaseResourcesFence.BeginFence();
    }

    bool IsReadyForFinishDestroy() override
    {
        // 只有当渲染线程完成资源释放后才能销毁
        return Super::IsReadyForFinishDestroy()
            && ReleaseResourcesFence.IsFenceComplete();
    }
};
```

### 3.2 帧同步

```cpp
// 确保上一帧的渲染命令全部完成
FRenderCommandFence FrameFence;
FrameFence.BeginFence();
// ... 游戏逻辑 ...
FrameFence.Wait();  // 阻塞直到渲染线程追上
```

### 3.3 读回 GPU 数据

```cpp
// 请求 GPU 数据读回
ENQUEUE_RENDER_COMMAND(ReadbackRequest)([...](FRHICommandListImmediate& RHICmdList)
{
    RHICmdList.CopyToStagingBuffer(GpuBuffer, StagingBuffer);
});

// 插入 Fence 等待读回完成
FRenderCommandFence ReadbackFence;
ReadbackFence.BeginFence(true);  // bSyncToRHIAndGPU = true
ReadbackFence.Wait();

// 安全读取数据
void* Data = RHILockStagingBuffer(StagingBuffer);
```

---

## 4. 帧同步策略：FFrameEndSync

`FFrameEndSync` 控制帧间同步策略：

```cpp
// Engine/Source/Runtime/RenderCore/Public/RenderingThread.h
namespace FFrameEndSync
{
    enum class EFlushMode
    {
        EndFrame,  // 帧结束时同步（允许流水线深度）
        Threads    // 完全线程同步（等待所有 CPU 渲染工作完成）
    };

    // 根据模式执行同步
    void Sync(EFlushMode FlushMode);
};
```

### 帧节奏控制

```
无流水线 (r.OneFrameThreadLag=0):
    Game:   [F0]     [F1]     [F2]
    Render:      [F0]     [F1]     [F2]
    ← 每帧等待上一帧渲染完成 →

一帧延迟 (r.OneFrameThreadLag=1, 默认):
    Game:   [F0] [F1] [F2] [F3]
    Render:      [F0] [F1] [F2]
    ← 游戏线程领先渲染线程一帧 →

两帧延迟 (三缓冲):
    Game:   [F0] [F1] [F2] [F3] [F4]
    Render:      [F0] [F1] [F2] [F3]
    RHI:              [F0] [F1] [F2]
    ← 最大化并行度，增加延迟 →
```

---

## 5. Fence Bundler

为了减少频繁创建 Fence 的开销，UE5 提供了 Fence Bundler 机制：

```cpp
extern RENDERCORE_API void StartRenderCommandFenceBundler();
extern RENDERCORE_API void StopRenderCommandFenceBundler();
```

Bundler 将同一帧内的多个 `BeginFence()` 调用合并为单个同步点：

```
无 Bundler:
    BeginFence() → Fence1
    BeginFence() → Fence2
    BeginFence() → Fence3
    (3 个独立同步点)

有 Bundler:
    StartRenderCommandFenceBundler()
    BeginFence() → 合并 ─┐
    BeginFence() → 合并 ─┤── 单个 Fence
    BeginFence() → 合并 ─┘
    StopRenderCommandFenceBundler()
    (1 个同步点)
```

---

## 6. 与 FlushRenderingCommands 的关系

```
+------------------------------+-----------------------------+
| FlushRenderingCommands()     | FRenderCommandFence         |
+------------------------------+-----------------------------+
| 阻塞等待 ALL 渲染命令完成    | 等待特定 Fence 点完成       |
| 重量级操作                    | 轻量级同步                  |
| 破坏流水线并行               | 可以非阻塞查询              |
| 用于关键同步点               | 用于资源生命周期管理        |
| 等同于 BeginFence + Wait     | 更细粒度的控制              |
+------------------------------+-----------------------------+
```

---

## 7. GPU 同步

当 `BeginFence(bSyncToRHIAndGPU = true)` 时，Fence 不仅等待渲染线程完成命令录制，还等待 GPU 实际执行完毕：

```
bSyncToRHIAndGPU = false:
    等待: 游戏线程 → 渲染线程命令录制完成
    不等待: GPU 执行

bSyncToRHIAndGPU = true:
    等待: 游戏线程 → 渲染线程 → RHI 线程 → GPU 执行完成
    （完全同步，最重量级操作）
```

---

## 8. 调试工具

### Render Thread Idle 统计

```cpp
namespace ERenderThreadIdleTypes
{
    enum Type
    {
        WaitingForAllOtherSleep,  // 等待其他线程
        WaitingForGPUQuery,       // 等待 GPU 查询结果
        WaitingForGPUPresent,     // 等待 GPU Present
        Num
    };
}

// 累积渲染线程空闲周期数
extern RHI_API uint32 GRenderThreadIdle[ERenderThreadIdleTypes::Num];
```

### 控制台命令

```
stat RenderThread        // 渲染线程统计
stat RHIThreadIdleTime   // RHI 线程空闲时间
r.OneFrameThreadLag=1    // 帧延迟控制
```

---

## 9. 小结

`FRenderCommandFence` 提供了比 `FlushRenderingCommands()` 更精细的同步控制。通过 `BeginFence()` / `Wait()` / `IsFenceComplete()` 三个接口，游戏线程可以灵活地管理与渲染线程的同步时机。`FFrameEndSync` 控制帧间流水线深度，在延迟和吞吐量之间取得平衡。Fence Bundler 则优化了高频同步场景的开销。正确使用这些同步原语是实现高性能多线程渲染的关键。
