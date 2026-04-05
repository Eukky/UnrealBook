# 第3.9节 异步任务框架：FAsyncTask、FNonAbandonableTask

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Async/AsyncWork.h`
> - `Engine/Source/Runtime/Core/Public/Misc/IQueuedWork.h`
> - `Engine/Source/Runtime/Core/Public/Misc/QueuedThreadPool.h`

## 3.9.1 概述

FAsyncTask 是 UE5 中最常用的异步工作模板之一，它将用户自定义的工作逻辑包装为可提交到线程池（FQueuedThreadPool）的任务。框架提供两种变体：

```
+-------------------------------------------------------+
| FAsyncTask<TTask>                                      |
|   - 调用者持有任务所有权                                 |
|   - 可等待完成、取消、同步执行                            |
|   - 任务完成后由调用者决定销毁时机                        |
+-------------------------------------------------------+
| FAutoDeleteAsyncTask<TTask>                            |
|   - 任务完成后自动 delete this                          |
|   - "发射并遗忘" (fire and forget) 模式                 |
|   - 无需调用者管理生命周期                               |
+-------------------------------------------------------+

两者都组合了用户的 TTask 类（通常继承自 FNonAbandonableTask）
```

## 3.9.2 FNonAbandonableTask：任务基类

用户的工作类通常继承自 FNonAbandonableTask：

```cpp
class FNonAbandonableTask
{
public:
    // 表示此任务不可被放弃
    bool CanAbandon() { return false; }
    void Abandon() { }
};
```

### 自定义任务模板

```cpp
class FMyComputeTask : public FNonAbandonableTask
{
    // 声明为友元以允许框架访问私有方法
    friend class FAsyncTask<FMyComputeTask>;
    friend class FAutoDeleteAsyncTask<FMyComputeTask>;

    // 任务数据
    TArray<float> InputData;
    float Result;

    // 构造函数 - 接收任务参数
    FMyComputeTask(const TArray<float>& InData)
        : InputData(InData)
        , Result(0.f)
    {
    }

    // 核心工作函数 - 在线程池线程上执行
    void DoWork()
    {
        for (float Val : InputData)
        {
            Result += FMath::Sqrt(Val);
        }
    }

    // 统计 ID（用于性能分析）
    FORCEINLINE TStatId GetStatId() const
    {
        RETURN_QUICK_DECLARE_CYCLE_STAT(FMyComputeTask, STATGROUP_ThreadPoolAsyncTasks);
    }
};
```

## 3.9.3 FAsyncTask：手动管理生命周期

### 基本使用

```cpp
// 1. 创建任务
FAsyncTask<FMyComputeTask>* Task =
    new FAsyncTask<FMyComputeTask>(MyInputData);

// 2a. 在后台线程池执行
Task->StartBackgroundTask();

// 2b. 或指定线程池
Task->StartBackgroundTask(GIOThreadPool);

// 2c. 或同步执行（当前线程）
Task->StartSynchronousTask();

// 3. 检查是否完成
if (Task->IsDone())
{
    // 获取结果
    float Result = Task->GetTask().Result;
}

// 4. 等待完成（阻塞）
Task->EnsureCompletion();
float Result = Task->GetTask().Result;

// 5. 清理
delete Task;
```

### 内部实现

```
FAsyncTask<TTask> 内部结构:
+-------------------------------------------+
| TTask Task                                 |  用户任务实例（组合，非继承）
| FThreadSafeCounter WorkNotFinishedCounter  |  完成标记 (1=进行中, 0=完成)
| FEvent* DoneEvent                          |  完成事件信号
| FQueuedThreadPool* QueuedPool              |  提交到的线程池
+-------------------------------------------+

执行流程:
StartBackgroundTask()
    |
    v
QueuedPool->AddQueuedWork(this)
    |
    v  (线程池工作线程)
DoThreadedWork()
    |
    v
CaptureInheritedContext()  // 捕获上下文（如 LLM Tag）
FScopeCycleCounter(...)    // 性能统计
Task.DoWork()              // 调用用户工作函数
    |
    v
WorkNotFinishedCounter.Decrement()  // 标记完成
DoneEvent->Trigger()                // 触发完成事件
```

### 取消与等待

```cpp
// EnsureCompletion 的行为:
// 1. 如果任务尚未开始执行，尝试从队列中撤回
// 2. 如果撤回成功，在当前线程同步执行
// 3. 如果已在执行中，等待完成
Task->EnsureCompletion(/* bDoWorkOnThisThreadIfNotStarted = true */);

// 尝试取消（仅当任务尚未开始时有效）
bool bCancelled = Task->Cancel();
```

## 3.9.4 FAutoDeleteAsyncTask：自动删除任务

"发射并遗忘"模式 -- 任务完成后自动释放内存：

```cpp
// 创建并启动（注意：使用 new，因为会自动 delete）
(new FAutoDeleteAsyncTask<FMyComputeTask>(MyInputData))->StartBackgroundTask();

// 或同步执行
(new FAutoDeleteAsyncTask<FMyComputeTask>(MyInputData))->StartSynchronousTask();

// 注意：启动后不再持有指针引用
// 无法查询进度、无法获取结果、无法取消
```

### 内部实现

```cpp
template<typename TTask>
class FAutoDeleteAsyncTask : private IQueuedWork
{
    TTask Task;

    void DoWork()
    {
        // 恢复继承的上下文
        UE::FInheritedContextScope Scope = RestoreInheritedContext();
        FScopeCycleCounter Counter(Task.GetStatId(), true);

        Task.DoWork();

        delete this;  // 关键：工作完成后自动删除
    }

    virtual void DoThreadedWork() override
    {
        DoWork();
    }

    virtual void Abandon() override
    {
        if (Task.CanAbandon())
        {
            Task.Abandon();
            delete this;
        }
        else
        {
            DoWork();  // 不可放弃的任务必须执行
        }
    }
};
```

## 3.9.5 优先级控制

```cpp
// 启动时指定优先级
Task->StartBackgroundTask(
    GThreadPool,
    EQueuedWorkPriority::High  // 高优先级
);

// FAutoDeleteAsyncTask 同样支持
(new FAutoDeleteAsyncTask<FMyTask>(Data))->StartBackgroundTask(
    GThreadPool,
    EQueuedWorkPriority::Low
);
```

## 3.9.6 与线程池的交互

```
                  FAsyncTask
                      |
                      | StartBackgroundTask(Pool)
                      v
              FQueuedThreadPool
              +-----------------------+
              | 工作队列 (优先级排序)   |
              | [High] [Normal] [Low] |
              +-----------------------+
                   |    |    |
                   v    v    v
              +------+------+------+
              |Worker|Worker|Worker|  线程池工作线程
              +------+------+------+
                   |
                   v
              IQueuedWork::DoThreadedWork()
                   |
                   v
              FAsyncTask::DoWork()
                   |
                   v
              TTask::DoWork()  (用户代码)
```

## 3.9.7 可放弃的任务

如果任务可以安全放弃（例如预缓存任务），可以重写 CanAbandon：

```cpp
class FMyCacheTask
{
    friend class FAutoDeleteAsyncTask<FMyCacheTask>;

    // 允许放弃
    bool CanAbandon() { return true; }

    void Abandon()
    {
        // 清理部分完成的工作
        PartialResults.Empty();
    }

    void DoWork()
    {
        // 缓存预加载工作...
    }

    FORCEINLINE TStatId GetStatId() const
    {
        RETURN_QUICK_DECLARE_CYCLE_STAT(FMyCacheTask, STATGROUP_ThreadPoolAsyncTasks);
    }
};
```

## 3.9.8 实际使用场景

### 场景 1：异步数据处理

```cpp
class FParseJsonTask : public FNonAbandonableTask
{
    friend class FAsyncTask<FParseJsonTask>;

    FString JsonString;
    TSharedPtr<FJsonObject> Result;

    FParseJsonTask(const FString& InJson) : JsonString(InJson) {}

    void DoWork()
    {
        TSharedRef<TJsonReader<>> Reader = TJsonReaderFactory<>::Create(JsonString);
        FJsonSerializer::Deserialize(Reader, Result);
    }

    FORCEINLINE TStatId GetStatId() const
    {
        RETURN_QUICK_DECLARE_CYCLE_STAT(FParseJsonTask, STATGROUP_ThreadPoolAsyncTasks);
    }
};

// 使用
auto* Task = new FAsyncTask<FParseJsonTask>(HugeJsonString);
Task->StartBackgroundTask();

// 在下一帧检查
if (Task->IsDone())
{
    TSharedPtr<FJsonObject> Json = Task->GetTask().Result;
    // 使用解析结果...
    delete Task;
}
```

### 场景 2：批量纹理压缩

```cpp
class FCompressTextureTask : public FNonAbandonableTask
{
    friend class FAutoDeleteAsyncTask<FCompressTextureTask>;

    TArray<uint8> RawPixels;
    TWeakObjectPtr<UTexture2D> TargetTexture;

    FCompressTextureTask(TArray<uint8>&& InPixels, UTexture2D* InTexture)
        : RawPixels(MoveTemp(InPixels))
        , TargetTexture(InTexture)
    {}

    void DoWork()
    {
        TArray<uint8> Compressed = CompressBC7(RawPixels);

        // 结果需要在 GameThread 上应用
        AsyncTask(ENamedThreads::GameThread, [this, Data = MoveTemp(Compressed)]()
        {
            if (TargetTexture.IsValid())
            {
                TargetTexture->UpdateResource(Data);
            }
        });
    }

    FORCEINLINE TStatId GetStatId() const
    {
        RETURN_QUICK_DECLARE_CYCLE_STAT(FCompressTextureTask, STATGROUP_ThreadPoolAsyncTasks);
    }
};

// 发射并遗忘
(new FAutoDeleteAsyncTask<FCompressTextureTask>(
    MoveTemp(Pixels), MyTexture))->StartBackgroundTask();
```

## 3.9.9 FAsyncTask vs TaskGraph

| 特性 | FAsyncTask | TaskGraph |
|------|-----------|-----------|
| 依赖关系 | 不支持 | 支持任务链 |
| 命名线程 | 不支持 | 支持（GameThread、RenderThread） |
| 优先级 | 支持 | 支持 |
| 适用场景 | 独立的后台计算 | 有依赖的并行工作流 |
| API 复杂度 | 简单 | 较复杂 |

## 3.9.10 小结

FAsyncTask 框架为异步工作提供了简洁而实用的抽象。FAsyncTask 适用于需要追踪结果和完成状态的场景，FAutoDeleteAsyncTask 适用于"发射并遗忘"的后台任务。两者都基于 FQueuedThreadPool 执行，开发者只需实现 DoWork() 方法即可将计算分配到后台线程。对于需要任务依赖关系的复杂并行场景，应使用 TaskGraph（第3.10节）。
