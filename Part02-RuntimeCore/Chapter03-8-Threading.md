# 第3.8节 多线程基础：FRunnable、FThread、FQueuedThreadPool

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/HAL/Runnable.h`
> - `Engine/Source/Runtime/Core/Public/HAL/RunnableThread.h`
> - `Engine/Source/Runtime/Core/Public/HAL/Thread.h`
> - `Engine/Source/Runtime/Core/Public/Misc/QueuedThreadPool.h`
> - `Engine/Source/Runtime/Core/Public/HAL/Event.h`
> - `Engine/Source/Runtime/Core/Public/HAL/CriticalSection.h`

## 3.8.1 概述

UE5 提供了多层次的多线程原语，从底层的线程抽象到高层的线程池：

```
多线程抽象层级
+----------------------------------------------+
| 高层 | TaskGraph (第3.10节)                    |
|      | FAsyncTask / FAutoDeleteAsyncTask       |
+----------------------------------------------+
| 中层 | FQueuedThreadPool (线程池)              |
|      | FThread (C++11 风格线程包装)             |
+----------------------------------------------+
| 底层 | FRunnable + FRunnableThread             |
|      | FEvent、FCriticalSection、FRWLock        |
+----------------------------------------------+
| OS   | pthread / Win32 Thread API              |
+----------------------------------------------+
```

## 3.8.2 FRunnable：可运行对象接口

FRunnable 定义了线程工作单元的标准接口：

```cpp
class FRunnable
{
public:
    // 在工作线程上调用 - 初始化线程局部资源
    virtual bool Init() { return true; }

    // 在工作线程上调用 - 执行实际工作
    // 返回值为退出码
    virtual uint32 Run() = 0;

    // 从外部线程调用 - 请求线程停止
    virtual void Stop() { }

    // 在工作线程上调用 - Run() 返回后的清理
    virtual void Exit() { }

    // 单线程模式下的回退接口
    virtual FSingleThreadRunnable* GetSingleThreadInterface() { return nullptr; }

    virtual ~FRunnable() = default;
};
```

### 生命周期时序

```
创建线程                工作线程执行
    |                       |
    |  FRunnableThread      |
    |  ::Create()           |
    |  -------------------> |
    |                       | Init()
    |                       |   |
    |                       |   v (成功)
    |                       | Run()  <-- 主循环
    |                       |   |
    | Stop() ------------> |   | (收到停止请求)
    |                       |   v
    |                       | Exit()
    |                       |   |
    | WaitForCompletion() <-|---+
    |                       |
```

### 使用示例

```cpp
class FMyWorker : public FRunnable
{
    TAtomic<bool> bShouldStop{false};
    FEvent* WorkEvent;

public:
    virtual bool Init() override
    {
        WorkEvent = FPlatformProcess::GetSynchEventFromPool();
        return true;
    }

    virtual uint32 Run() override
    {
        while (!bShouldStop)
        {
            // 等待工作信号
            WorkEvent->Wait(100);  // 100ms 超时

            // 执行工作
            ProcessPendingTasks();
        }
        return 0;
    }

    virtual void Stop() override
    {
        bShouldStop = true;
        WorkEvent->Trigger();  // 唤醒等待
    }

    virtual void Exit() override
    {
        FPlatformProcess::ReturnSynchEventToPool(WorkEvent);
    }
};
```

## 3.8.3 FRunnableThread：平台线程包装

```cpp
// 创建线程
FMyWorker* Worker = new FMyWorker();
FRunnableThread* Thread = FRunnableThread::Create(
    Worker,                    // FRunnable 实例
    TEXT("MyWorkerThread"),    // 线程名称（调试用）
    0,                         // 栈大小（0 = 默认）
    TPri_Normal,               // 线程优先级
    FPlatformAffinity::GetNoAffinityMask() // CPU 亲和性
);

// 等待线程完成
Thread->WaitForCompletion();

// 清理
delete Thread;
delete Worker;
```

### 线程优先级

```cpp
enum EThreadPriority
{
    TPri_Normal,             // 普通优先级
    TPri_AboveNormal,        // 高于普通
    TPri_BelowNormal,        // 低于普通
    TPri_Highest,            // 最高
    TPri_Lowest,             // 最低
    TPri_SlightlyBelowNormal,// 略低于普通
    TPri_TimeCritical,       // 时间关键
};
```

## 3.8.4 FThread：C++11 风格线程

FThread 提供了类似 `std::thread` 的简洁接口：

```cpp
// 创建并启动线程
FThread MyThread(
    TEXT("MyThread"),
    [this]()
    {
        // 线程工作函数
        while (bRunning)
        {
            DoWork();
        }
    }
);

// 等待线程结束
MyThread.Join();

// 或分离线程
// MyThread.Detach();  // 注意：通常不推荐

// 链式配置
FThread ConfiguredThread(
    TEXT("ConfiguredThread"),
    []() { /* work */ },
    FThread::Params()
        .SetStackSize(256 * 1024)
        .SetPriority(TPri_BelowNormal)
        .SetAffinity(FPlatformAffinity::GetMainGameMask())
);
```

## 3.8.5 FQueuedThreadPool：线程池

### 接口设计

```cpp
class FQueuedThreadPool
{
public:
    // 创建线程池
    virtual bool Create(
        uint32 NumQueuedThreads,     // 工作线程数量
        uint32 StackSize = 0,        // 栈大小
        EThreadPriority Priority = TPri_Normal,
        const TCHAR* Name = TEXT("UnknownPool")
    ) = 0;

    // 添加工作项
    virtual void AddQueuedWork(
        IQueuedWork* Work,
        EQueuedWorkPriority Priority = EQueuedWorkPriority::Normal
    ) = 0;

    // 尝试取消工作项
    virtual bool RetractQueuedWork(IQueuedWork* Work) = 0;

    // 获取线程数量
    virtual int32 GetNumThreads() const = 0;

    // 销毁线程池
    virtual void Destroy() = 0;
};

// 工作项接口
class IQueuedWork
{
public:
    virtual void DoThreadedWork() = 0;  // 在线程池线程上执行
    virtual void Abandon() = 0;         // 取消时调用
};
```

### 全局线程池

```cpp
// 引擎提供的全局线程池
extern CORE_API FQueuedThreadPool* GThreadPool;           // 通用线程池
extern CORE_API FQueuedThreadPool* GBackgroundPriorityThreadPool; // 后台优先级线程池
extern CORE_API FQueuedThreadPool* GIOThreadPool;         // IO 密集型线程池

// 线程池工作流程:
//
// AddQueuedWork(Work)
//     |
//     v
// +-------------------+
// | 工作队列 (优先级)   |
// +-------------------+
//     |
//     v  (空闲工作线程取出)
// +--------+ +--------+ +--------+ +--------+
// | Worker | | Worker | | Worker | | Worker |
// | Thread | | Thread | | Thread | | Thread |
// +--------+ +--------+ +--------+ +--------+
//     |
//     v
// Work->DoThreadedWork()
// (完成后线程回到空闲状态)
```

### 优先级

```cpp
enum class EQueuedWorkPriority : uint8
{
    Blocking = 0,   // 阻塞级 - 最高
    Highest  = 1,
    High     = 2,
    Normal   = 3,   // 默认
    Low      = 4,
    Lowest   = 5,
    Count
};
```

## 3.8.6 同步原语

### FEvent：事件信号

```cpp
// 获取事件（从池中复用）
FEvent* Event = FPlatformProcess::GetSynchEventFromPool(false); // false = 手动重置

// 等待事件
Event->Wait();                  // 无限等待
Event->Wait(1000);              // 1000ms 超时
bool bTriggered = Event->Wait(FTimespan::FromMilliseconds(500));

// 触发事件
Event->Trigger();               // 唤醒一个（或所有）等待者

// 重置事件
Event->Reset();

// 归还到池
FPlatformProcess::ReturnSynchEventToPool(Event);
```

### FCriticalSection：互斥锁

```cpp
FCriticalSection Mutex;

// 手动加锁/解锁
Mutex.Lock();
// ... 临界区代码 ...
Mutex.Unlock();

// RAII 风格（推荐）
{
    FScopeLock Lock(&Mutex);
    // ... 临界区代码 ...
}  // 自动解锁

// TryLock
if (Mutex.TryLock())
{
    // 获取到锁
    Mutex.Unlock();
}
```

### FRWLock：读写锁

```cpp
FRWLock RWLock;

// 读锁（多个读者可并行）
{
    FReadScopeLock ReadLock(RWLock);
    // ... 读取共享数据 ...
}

// 写锁（独占）
{
    FWriteScopeLock WriteLock(RWLock);
    // ... 修改共享数据 ...
}
```

### UE5 Mutex 新类型

```cpp
// UE5 新增的互斥锁类型（位于 Async/ 目录）
#include "Async/Mutex.h"
#include "Async/SharedMutex.h"
#include "Async/RecursiveMutex.h"
#include "Async/UniqueLock.h"

// 使用新 API
UE::FMutex Mtx;
{
    UE::TUniqueLock Lock(Mtx);
    // ... 临界区 ...
}

// 共享（读写）互斥
UE::FSharedMutex SharedMtx;
{
    UE::TSharedLock ReadLock(SharedMtx);    // 共享读
}
{
    UE::TUniqueLock WriteLock(SharedMtx);   // 独占写
}
```

## 3.8.7 TAtomic：原子操作

```cpp
#include "Templates/Atomic.h"

TAtomic<int32> Counter{0};

// 原子操作
Counter.IncrementExchange();  // ++Counter (返回旧值)
Counter.DecrementExchange();  // --Counter (返回旧值)
Counter.Store(42);            // 原子写入
int32 Val = Counter.Load();   // 原子读取

// Compare-and-Swap
int32 Expected = 10;
Counter.CompareExchange(Expected, 20);  // 如果是 10 则改为 20

// FPlatformAtomics 底层接口
FPlatformAtomics::InterlockedIncrement(&RawCounter);
FPlatformAtomics::InterlockedCompareExchange(&RawCounter, NewVal, OldVal);
```

## 3.8.8 FThreadSafeCounter

```cpp
// 简单的线程安全计数器封装
FThreadSafeCounter TaskCount;

TaskCount.Increment();            // 原子递增，返回新值
TaskCount.Decrement();            // 原子递减，返回新值
int32 Current = TaskCount.GetValue();  // 读取当前值
TaskCount.Set(0);                 // 设置值
TaskCount.Reset();                // 重置为 0
```

## 3.8.9 线程本地存储（TLS）

```cpp
// 平台 TLS
uint32 SlotIndex = FPlatformTLS::AllocTlsSlot();
FPlatformTLS::SetTlsValue(SlotIndex, MyData);
void* Data = FPlatformTLS::GetTlsValue(SlotIndex);
FPlatformTLS::FreeTlsSlot(SlotIndex);

// 线程 ID
uint32 ThreadId = FPlatformTLS::GetCurrentThreadId();
```

## 3.8.10 实用模式

### 生产者-消费者

```cpp
// 使用 TQueue (无锁 SPSC/MPSC 队列)
TQueue<FWorkItem, EQueueMode::Mpsc> WorkQueue;

// 生产者线程
WorkQueue.Enqueue(FWorkItem{...});
Event->Trigger();

// 消费者线程
FWorkItem Item;
while (WorkQueue.Dequeue(Item))
{
    ProcessItem(Item);
}
```

### 线程安全的单例

```cpp
class FMySingleton
{
    static FMySingleton* Instance;
    static FCriticalSection Mutex;

public:
    static FMySingleton& Get()
    {
        if (!Instance)
        {
            FScopeLock Lock(&Mutex);
            if (!Instance)  // 双重检查
            {
                Instance = new FMySingleton();
            }
        }
        return *Instance;
    }
};
```

## 3.8.11 小结

UE5 的多线程基础设施提供了从底层线程（FRunnable/FRunnableThread）到高层线程池（FQueuedThreadPool）的完整抽象。FThread 简化了线程创建，各种同步原语（FCriticalSection、FRWLock、FEvent、TAtomic）确保了数据安全。在实际开发中，应优先使用 TaskGraph（第3.10节）和 FAsyncTask（第3.9节），仅在需要精细控制时才直接使用底层线程 API。
