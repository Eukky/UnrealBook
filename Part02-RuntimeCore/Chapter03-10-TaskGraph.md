# 第3.10节 TaskGraph 并行调度系统

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Async/TaskGraphInterfaces.h`
> - `Engine/Source/Runtime/Core/Public/Async/TaskGraphFwd.h`
> - `Engine/Source/Runtime/Core/Public/Async/Fundamental/Task.h`
> - `Engine/Source/Runtime/Core/Public/Async/Fundamental/Scheduler.h`
> - `Engine/Source/Runtime/Core/Public/Async/ParallelFor.h`

## 3.10.1 概述

TaskGraph 是 UE5 的核心并行调度系统。与普通线程池不同，TaskGraph 支持**任务依赖关系**，可以构建有向无环图（DAG）来描述复杂的并行工作流。引擎的许多关键系统（物理、动画、渲染命令生成）都依赖 TaskGraph 进行并行化。

```
TaskGraph 核心概念:

Task A ----+
           |---> Task C ---> Task D
Task B ----+

A 和 B 可以并行执行
C 必须等待 A 和 B 都完成
D 必须等待 C 完成
```

## 3.10.2 ENamedThreads：命名线程

TaskGraph 管理若干**命名线程**和一组**工作线程**：

```cpp
namespace ENamedThreads
{
    enum Type : int32
    {
        // 命名线程
        RHIThread,                    // RHI 命令提交线程
        GameThread,                   // 游戏主线程
        ActualRenderingThread,        // 渲染线程

        AnyThread = 0xff,             // 任意工作线程

        // 队列
        MainQueue  = 0x000,           // 主队列
        LocalQueue = 0x100,           // 本地队列

        // 任务优先级
        NormalTaskPriority = 0x000,
        HighTaskPriority   = 0x200,

        // 线程优先级
        NormalThreadPriority     = 0x000,
        HighThreadPriority       = 0x400,
        BackgroundThreadPriority = 0x800,

        // 常用组合
        GameThread_Local = GameThread | LocalQueue,
        AnyHiPriThreadNormalTask = AnyThread | HighThreadPriority | NormalTaskPriority,
        AnyHiPriThreadHiPriTask  = AnyThread | HighThreadPriority | HighTaskPriority,
        AnyBackgroundThreadNormalTask = AnyThread | BackgroundThreadPriority | NormalTaskPriority,
    };
}
```

### 线程模型

```
+------------------------------------------+
| Named Threads (命名线程)                  |
|   GameThread       - 游戏逻辑主线程       |
|   RenderThread     - 渲染命令线程         |
|   RHIThread        - RHI 提交线程         |
+------------------------------------------+
| Worker Threads (工作线程)                 |
|   AnyThread[0]     - 通用工作线程         |
|   AnyThread[1]     - 通用工作线程         |
|   ...                                     |
|   AnyThread[N-1]   - (N = CPU 核心数 - 2) |
+------------------------------------------+
| Background Threads (后台线程)             |
|   低优先级工作线程                         |
+------------------------------------------+
```

## 3.10.3 TGraphTask：任务模板

### 用户任务定义

```cpp
class FMyGraphTask
{
public:
    // 任务体 - 在调度线程上执行
    void DoTask(ENamedThreads::Type CurrentThread, const FGraphEventRef& MyCompletionGraphEvent)
    {
        // 执行实际工作
        ComputeResult();

        // 可以在此创建后续任务并添加为 MyCompletionGraphEvent 的依赖
    }

    // 指定此任务应在哪个线程执行
    static ENamedThreads::Type GetDesiredThread()
    {
        return ENamedThreads::AnyThread;  // 任意工作线程
    }

    // 统计 ID
    TStatId GetStatId() const
    {
        RETURN_QUICK_DECLARE_CYCLE_STAT(FMyGraphTask, STATGROUP_TaskGraphTasks);
    }

    // 获取任务名称（调试用）
    static const TCHAR* GetTaskName()
    {
        return TEXT("FMyGraphTask");
    }
};
```

### 创建和调度任务

```cpp
// 无依赖的独立任务
FGraphEventRef TaskEvent = TGraphTask<FMyGraphTask>::CreateTask()
    .ConstructAndDispatchWhenReady(/* 构造函数参数 */);

// 带依赖的任务（等待 Prerequisites 完成后执行）
FGraphEventArray Prerequisites;
Prerequisites.Add(PreviousTaskEvent1);
Prerequisites.Add(PreviousTaskEvent2);

FGraphEventRef TaskEvent = TGraphTask<FMyGraphTask>::CreateTask(&Prerequisites)
    .ConstructAndDispatchWhenReady(ConstructorArg1, ConstructorArg2);

// 等待任务完成
FTaskGraphInterface::Get().WaitUntilTaskCompletes(TaskEvent);

// 等待多个任务完成
FTaskGraphInterface::Get().WaitUntilTasksComplete(
    MoveTemp(TaskEvents),
    ENamedThreads::GameThread  // 在 GameThread 上等待
);
```

## 3.10.4 FGraphEventRef：任务完成事件

```cpp
// FGraphEventRef 是 TRefCountPtr<FGraphEvent> 的别名
// FGraphEvent 内部:
class FGraphEvent : public TIntrusiveLinkedList<FGraphEvent>
{
    TClosableLockFreePointerListUnorderedSingleConsumer<FBaseGraphTask, 0>
        SubsequentList;           // 等待此事件的后续任务列表
    FGraphEventArray EventsToWaitFor;  // 此事件依赖的其他事件
    TAtomic<int32> ReferenceCount;     // 引用计数
};

// 依赖链:
// TaskA 完成 -> 触发 EventA
// EventA 被添加到 TaskB 的 Prerequisites 中
// TaskB 的所有 Prerequisites 都触发后, TaskB 开始执行
```

## 3.10.5 任务调度流程

```
TGraphTask<T>::CreateTask(&Prerequisites).ConstructAndDispatchWhenReady(Args...)
    |
    v
1. 构造 TGraphTask<T> 实例
    |
    v
2. 检查 Prerequisites:
    |
    | 所有 Prerequisites 已完成?
    |   Yes -> 立即 QueueTask()
    |   No  -> 注册为 Prerequisites 的后续任务
    |           (当最后一个 Prerequisite 完成时自动 QueueTask)
    v
3. QueueTask():
    |
    | GetDesiredThread() 返回什么?
    |
    | Named Thread (如 GameThread):
    |   -> 加入该命名线程的任务队列
    |   -> 命名线程在空闲时处理队列
    |
    | AnyThread:
    |   -> 加入全局工作线程队列
    |   -> 任意空闲工作线程取出执行
    v
4. 工作线程/命名线程执行:
    |
    v
5. T::DoTask(CurrentThread, CompletionEvent)
    |
    v
6. 任务完成 -> 触发 CompletionEvent
    |
    v
7. 通知所有注册在此事件上的后续任务
    -> 如果后续任务的所有依赖都满足，将其入队执行
```

## 3.10.6 在命名线程上执行任务

```cpp
// 在 GameThread 上执行（从其他线程投递）
class FGameThreadTask
{
public:
    void DoTask(ENamedThreads::Type, const FGraphEventRef&)
    {
        // 此代码保证在 GameThread 上执行
        UpdateUIFromGameThread();
    }

    static ENamedThreads::Type GetDesiredThread()
    {
        return ENamedThreads::GameThread;
    }

    FORCEINLINE TStatId GetStatId() const
    {
        RETURN_QUICK_DECLARE_CYCLE_STAT(FGameThreadTask, STATGROUP_TaskGraphTasks);
    }
};

// 从工作线程投递到 GameThread
TGraphTask<FGameThreadTask>::CreateTask()
    .ConstructAndDispatchWhenReady();

// 便捷函数：AsyncTask
AsyncTask(ENamedThreads::GameThread, []()
{
    // 在 GameThread 上执行的代码
    GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Red, TEXT("From GameThread!"));
});
```

## 3.10.7 ParallelFor

ParallelFor 基于 TaskGraph 实现数据并行：

```cpp
#include "Async/ParallelFor.h"

// 基本并行循环
ParallelFor(Items.Num(), [&Items](int32 Index)
{
    ProcessItem(Items[Index]);
});

// 带分块大小
ParallelFor(Items.Num(), [&Items](int32 Index)
{
    ProcessItem(Items[Index]);
}, /* bForceSingleThread = */ false);

// 使用 EParallelForFlags
ParallelFor(Items.Num(), [&Items](int32 Index)
{
    ProcessItem(Items[Index]);
},
EParallelForFlags::None);    // 默认：使用 TaskGraph 工作线程

// 带上下文的 ParallelFor
ParallelForWithTaskContext(
    ThreadContexts,    // 每个线程的上下文
    Items.Num(),
    [&Items](FMyContext& Ctx, int32 Index)
    {
        Ctx.Accumulate(ProcessItem(Items[Index]));
    }
);
```

### ParallelFor 内部原理

```
ParallelFor(N, Lambda):
    |
    v
将 N 项工作分成 NumWorkerThreads 个块
    |
    +---> Task[0]: Lambda(0..ChunkSize-1)
    +---> Task[1]: Lambda(ChunkSize..2*ChunkSize-1)
    +---> Task[2]: Lambda(2*ChunkSize..3*ChunkSize-1)
    +---> ...
    |
    v  (当前线程也参与执行一个块)
    |
    v  等待所有 Task 完成
```

## 3.10.8 UE::Tasks（新任务系统）

UE5 引入了新的任务 API（`UE::Tasks`），提供更现代的接口：

```cpp
#include "Tasks/Task.h"

using namespace UE::Tasks;

// 创建并启动任务
FTask Task = Launch(
    UE_SOURCE_LOCATION,       // 调试标识
    []()
    {
        // 任务工作
        return ComputeResult();
    }
);

// 等待完成
Task.Wait();

// 带返回值的任务
TTask<float> ResultTask = Launch(
    UE_SOURCE_LOCATION,
    []() -> float
    {
        return FMath::Sqrt(42.f);
    }
);
float Value = ResultTask.GetResult();  // 等待并获取结果

// 任务依赖
FTask A = Launch(UE_SOURCE_LOCATION, []() { StepA(); });
FTask B = Launch(UE_SOURCE_LOCATION, []() { StepB(); });
FTask C = Launch(
    UE_SOURCE_LOCATION,
    []() { StepC(); },
    Prerequisites(A, B)  // C 等待 A 和 B
);

// 管道（Pipeline）
FPipe MyPipe;
MyPipe.Launch(UE_SOURCE_LOCATION, []() { /* 按顺序执行 */ });
MyPipe.Launch(UE_SOURCE_LOCATION, []() { /* 保证在上一个之后 */ });
```

## 3.10.9 TaskGraph vs 线程池 vs UE::Tasks

```
+-------------------+-----------------------------------+
| 使用场景           | 推荐方案                           |
+-------------------+-----------------------------------+
| 简单后台计算       | FAsyncTask / FAutoDeleteAsyncTask |
| 有依赖的并行工作   | TaskGraph (TGraphTask)            |
| 数据并行循环       | ParallelFor                       |
| 命名线程投递       | AsyncTask() / TGraphTask          |
| 现代 API 偏好      | UE::Tasks::Launch                 |
| 精细线程控制       | FRunnable + FRunnableThread       |
+-------------------+-----------------------------------+
```

## 3.10.10 实际应用示例

### 引擎帧内并行

```
GameThread 帧内任务分配（简化）:

Frame N:
  [GameThread]
      |
      +-- 物理模拟 (PhysX TaskGraph tasks)
      +-- 动画更新 (Animation evaluation tasks)
      +-- AI 寻路  (Pathfinding tasks)
      |
      v
  等待所有并行任务完成
      |
      v
  收集结果，准备渲染数据
      |
      v
  提交渲染命令到 RenderThread
```

### 构建任务图

```cpp
// 三阶段管线：采集 -> 处理 -> 提交
FGraphEventRef GatherEvent = TGraphTask<FGatherDataTask>::CreateTask()
    .ConstructAndDispatchWhenReady(WorldData);

FGraphEventArray ProcessPrereqs;
ProcessPrereqs.Add(GatherEvent);

FGraphEventRef ProcessEvent = TGraphTask<FProcessDataTask>::CreateTask(&ProcessPrereqs)
    .ConstructAndDispatchWhenReady();

FGraphEventArray SubmitPrereqs;
SubmitPrereqs.Add(ProcessEvent);

// 提交必须在 RenderThread 上
FGraphEventRef SubmitEvent = TGraphTask<FSubmitRenderTask>::CreateTask(&SubmitPrereqs)
    .ConstructAndDispatchWhenReady();
// FSubmitRenderTask::GetDesiredThread() 返回 ActualRenderingThread
```

## 3.10.11 小结

TaskGraph 是 UE5 引擎并行化的核心基础设施。它通过任务依赖图实现了灵活的工作调度，支持命名线程和通用工作线程的混合调度模型。ParallelFor 简化了数据并行场景，UE::Tasks 提供了现代化的任务 API。理解 TaskGraph 的调度机制，对于优化引擎性能和实现高效的多线程逻辑至关重要。
