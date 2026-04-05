# 第7.1节 渲染线程与游戏线程通信模型

> **源码路径**：`Engine/Source/Runtime/RenderCore/Public/RenderingThread.h`、`RenderCommandFence.h`
> **核心类/宏**：`ENQUEUE_RENDER_COMMAND`、`FRenderCommandFence`、`FlushRenderingCommands()`

---

## 1. 双线程架构概述

UE5 采用经典的双线程（可选三线程）渲染架构：游戏线程（Game Thread）负责逻辑更新，渲染线程（Render Thread）负责生成渲染命令：

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  游戏线程     │      │  渲染线程     │      │  RHI 线程    │
│  Game Thread │      │  Render Thread│     │  RHI Thread  │
│              │      │              │      │              │
│  Tick 逻辑   │─────▶│  场景更新    │─────▶│  API 提交    │
│  物理/AI/动画│  命令 │  绘制准备    │  命令 │  D3D12/Vulkan│
│  组件更新    │  队列 │  RDG 构建    │  队列 │  命令执行    │
└──────────────┘      └──────────────┘      └──────────────┘
     帧 N                  帧 N-1                帧 N-2
```

关键全局变量：

```cpp
// Engine/Source/Runtime/RenderCore/Public/RenderingThread.h

// 渲染线程是否在独立线程中运行
extern RENDERCORE_API bool GIsThreadedRendering;

// 是否应该使用多线程渲染（可由命令行/控制台切换）
extern RENDERCORE_API bool GUseThreadedRendering;
```

---

## 2. ENQUEUE_RENDER_COMMAND 宏

这是游戏线程向渲染线程发送命令的核心机制：

```cpp
// 使用示例
ENQUEUE_RENDER_COMMAND(UpdateMyComponent)(
    [MyData = CapturedData](FRHICommandListImmediate& RHICmdList)
    {
        // 此 Lambda 在渲染线程执行
        // RHICmdList 是渲染线程的命令列表
        UpdateRenderState(MyData, RHICmdList);
    }
);
```

### 宏展开原理

```cpp
#define ENQUEUE_RENDER_COMMAND(TypeName) \
    /* 在编辑器/调试模式记录命令名称 */ \
    EnqueueUniqueRenderCommand<TypeName>(TEXT(#TypeName), \
        /* lambda 参数紧跟其后 */ )
```

内部实现会将 Lambda 包装为任务对象，入队到渲染线程的命令队列：

```
游戏线程:
    ENQUEUE_RENDER_COMMAND(Xxx)(Lambda)
        |
        ├── 创建 FRenderCommand 任务
        ├── 捕获 Lambda 及其闭包数据
        └── 入队到渲染线程任务管线

渲染线程:
    ProcessRenderCommands()
        |
        ├── 从队列取出 FRenderCommand
        ├── 执行 Lambda(RHICmdList)
        └── 释放命令对象
```

### 执行条件

```cpp
#define ShouldExecuteOnRenderThread() \
    (LIKELY(GIsThreadedRendering || !IsInGameThread()))
```

- 多线程模式：命令入队到渲染线程
- 单线程模式：命令立即在当前线程执行

---

## 3. 命令队列实现

渲染命令通过 Task Pipe 传输，确保顺序执行：

```cpp
// 渲染命令使用 UE::Tasks::FPipe 保证顺序
namespace UE { namespace Tasks {
    class FPipe;  // 串行执行的任务管道
}}
```

```
游戏线程 ──push──▶ [Task Pipe] ──pop──▶ 渲染线程
                    │ Cmd1 │
                    │ Cmd2 │
                    │ Cmd3 │
                    │ ...  │
```

---

## 4. 双缓冲与三缓冲

### 帧流水线

```
双缓冲模式 (Frame Pipelining Depth = 1):
    Game Thread:  [Frame N  ] [Frame N+1] [Frame N+2]
    Render Thread:           [Frame N  ] [Frame N+1]
                              ↑同步点

三缓冲模式 (Frame Pipelining Depth = 2):
    Game Thread:  [Frame N  ] [Frame N+1] [Frame N+2] [Frame N+3]
    Render Thread:           [Frame N  ] [Frame N+1] [Frame N+2]
    RHI Thread:                         [Frame N  ] [Frame N+1]
                                         ↑更长的流水线，更高吞吐
```

### 帧同步

```cpp
// Engine/Source/Runtime/RenderCore/Public/RenderingThread.h
namespace FFrameEndSync
{
    enum class EFlushMode
    {
        EndFrame, // 等待 N-m 帧完成
        Threads   // 等待所有渲染工作完成（不含 GPU）
    };

    void Sync(EFlushMode FlushMode);
};
```

---

## 5. FlushRenderingCommands()

阻塞游戏线程直到所有渲染命令执行完毕：

```cpp
// 阻塞等待所有渲染命令完成
extern RENDERCORE_API void FlushRenderingCommands();
```

调用场景：
- 资源卸载前确保渲染线程不再引用
- 切换渲染配置需要同步
- 编辑器中 PIE 启动/停止

```
游戏线程:                渲染线程:
    │                       │
    │ FlushRenderingCommands()
    │ ──────等待──────────▶ │
    │                       │ 执行完所有命令
    │ ◀────通知完成───────── │
    │ 继续                  │
```

**警告**：频繁调用 `FlushRenderingCommands()` 会破坏流水线并行度，导致严重性能下降。

---

## 6. 渲染线程初始化与关闭

```cpp
// 引擎启动时初始化渲染线程
extern RENDERCORE_API void InitRenderingThread();

// 引擎关闭时停止渲染线程
extern RENDERCORE_API void ShutdownRenderingThread();

// 每帧更新渲染线程配置
extern RENDERCORE_API void LatchRenderThreadConfiguration();
```

初始化时序：

```
FEngineLoop::PreInit()
    │
    ├── 初始化 RHI (GDynamicRHI)
    │
    ├── InitRenderingThread()
    │       ├── 创建渲染线程
    │       ├── 设置 GIsThreadedRendering = true
    │       └── 启动命令处理循环
    │
    └── 渲染线程就绪
```

---

## 7. 场景代理模式

游戏线程和渲染线程通过 **Proxy（代理）模式** 共享数据，避免直接竞争：

```
游戏线程对象:                 渲染线程代理:
┌───────────────────┐        ┌───────────────────┐
│ UPrimitiveComponent│       │ FPrimitiveSceneProxy│
│                   │─创建──▶│                   │
│ Transform         │        │ LocalToWorld      │
│ Material          │        │ MaterialInterface │
│ Bounds            │        │ Bounds            │
└───────────────────┘        └───────────────────┘
    所有权: 游戏线程              所有权: 渲染线程
```

数据更新通过 `ENQUEUE_RENDER_COMMAND` 发送到渲染线程：

```cpp
// 更新 Transform
ENQUEUE_RENDER_COMMAND(UpdateTransform)(
    [Proxy = SceneProxy, NewTransform](FRHICommandListImmediate& RHICmdList)
    {
        Proxy->SetTransform(NewTransform);
    }
);
```

---

## 8. 常见陷阱与最佳实践

### 数据生命周期

```
错误: 在 Lambda 中捕获局部变量引用
    int LocalData = 42;
    ENQUEUE_RENDER_COMMAND(Bad)([&LocalData](...) {
        // 危险! LocalData 可能已销毁
    });

正确: 值捕获
    int LocalData = 42;
    ENQUEUE_RENDER_COMMAND(Good)([LocalData](...) {
        // 安全，Lambda 持有副本
    });
```

### 线程检查

```cpp
// 确保在正确的线程执行
check(IsInGameThread());         // 游戏线程断言
check(IsInRenderingThread());    // 渲染线程断言
check(IsInRHIThread());          // RHI 线程断言
```

### 避免频繁同步

```
不推荐:
    for (每个对象)
        ENQUEUE + Flush  // 每次都同步，破坏并行

推荐:
    for (每个对象)
        ENQUEUE          // 只入队
    // 帧末自然同步
```

---

## 9. 小结

UE5 的游戏线程-渲染线程通信模型基于命令队列异步通信，通过 `ENQUEUE_RENDER_COMMAND` 宏实现类型安全的 Lambda 传递。双缓冲/三缓冲流水线确保两个线程可以最大程度并行工作。Proxy 模式将数据所有权清晰划分，避免了复杂的锁机制。理解这套通信模型是掌握 UE5 渲染架构的前提。
