# 第5.10节 定时器管理器 FTimerManager

> **源码路径**：`Engine/Source/Runtime/Engine/Public/TimerManager.h`
> **辅助文件**：`TimerManager.cpp`

## 5.10.1 概述

`FTimerManager` 是 UE5 提供的定时器管理系统，允许在指定延迟后执行函数，支持单次和循环调用。它是 `Delay`、`SetTimer` 蓝图节点的底层实现，在 `UWorld::Tick()` 中每帧驱动。

## 5.10.2 FTimerManager 类定义

```cpp
// TimerManager.h
class FTimerManager : public FNoncopyable
{
public:
    // ============ 设置定时器 ============
    /** 设置定时器（委托版本） */
    void SetTimer(
        FTimerHandle& InOutHandle,           // 输出句柄
        FTimerDelegate const& InDelegate,    // 回调委托
        float InRate,                        // 间隔（秒）
        bool InbLoop,                        // 是否循环
        float InFirstDelay = -1.f            // 首次延迟（-1表示同InRate）
    );

    /** 设置定时器（对象+函数名版本） */
    void SetTimer(
        FTimerHandle& InOutHandle,
        UObject* InObj,
        FName InFunctionName,
        float InRate,
        bool InbLoop,
        float InFirstDelay = -1.f
    );

    /** 设置定时器（Lambda版本） */
    template<typename... VarTypes>
    void SetTimer(
        FTimerHandle& InOutHandle,
        FTimerDynamicDelegate InDynDelegate,
        float InRate,
        bool InbLoop
    );

    // ============ 下一帧执行 ============
    void SetTimerForNextTick(FTimerDelegate const& InDelegate);
    void SetTimerForNextTick(UObject* InObj, FName InFunctionName);

    // ============ 清除/查询 ============
    void ClearTimer(FTimerHandle& InHandle);
    void ClearAllTimersForObject(const void* Object);
    void PauseTimer(FTimerHandle InHandle);
    void UnPauseTimer(FTimerHandle InHandle);
    bool IsTimerActive(FTimerHandle InHandle) const;
    bool IsTimerPaused(FTimerHandle InHandle) const;
    float GetTimerRate(FTimerHandle InHandle) const;
    float GetTimerElapsed(FTimerHandle InHandle) const;
    float GetTimerRemaining(FTimerHandle InHandle) const;
    bool TimerExists(FTimerHandle InHandle) const;

    // ============ 内部Tick ============
    void Tick(float DeltaTime);

private:
    /** 活跃定时器列表 */
    TSparseArray<FTimerData> ActiveTimerHeap;

    /** 待添加的定时器（避免Tick中修改ActiveTimerHeap） */
    TArray<FTimerData> PendingTimerList;

    /** 暂停的定时器 */
    TSparseArray<FTimerData> PausedTimerList;

    /** 内部计时 */
    double InternalTime;
};
```

## 5.10.3 FTimerHandle

```cpp
// FTimerHandle 是定时器的唯一标识符
struct FTimerHandle
{
    /** 唯一句柄值 */
    uint64 Handle;

    bool IsValid() const { return Handle != 0; }
    void Invalidate() { Handle = 0; }

    // 每次 SetTimer 调用都会生成新的唯一 Handle
    // 使用递增计数器确保唯一性
    static FTimerHandle GenerateNewHandle();
};
```

## 5.10.4 FTimerData：定时器内部数据

```cpp
struct FTimerData
{
    /** 定时器是否循环 */
    bool bLoop;

    /** 是否在暂停中需要保持 */
    bool bRequiresDelegate;

    /** 定时器状态 */
    ETimerStatus Status;  // Active, Paused, Pending, Executing

    /** 间隔时间（秒） */
    float Rate;

    /** 到期时间（InternalTime + Rate） */
    double ExpireTime;

    /** 回调委托 */
    FTimerUnifiedDelegate Delegate;

    /** 定时器句柄 */
    FTimerHandle Handle;

    /** 管理级别（关联的对象引用，用于自动清理） */
    ETimerObjectLevel TimerObjectLevel;
};
```

## 5.10.5 FTimerManager::Tick() 流程

```cpp
void FTimerManager::Tick(float DeltaTime)
{
    // 1. 更新内部时间
    InternalTime += DeltaTime;

    // 2. 将 PendingTimerList 中的定时器合并到 ActiveTimerHeap
    for (FTimerData& Timer : PendingTimerList)
    {
        ActiveTimerHeap.Add(MoveTemp(Timer));
    }
    PendingTimerList.Empty();

    // 3. 处理到期的定时器
    while (ActiveTimerHeap.Num() > 0)
    {
        FTimerData& Top = ActiveTimerHeap.Top();

        // 检查是否到期
        if (Top.ExpireTime > InternalTime)
        {
            break;  // 堆顶未到期，后面的更不会到期
        }

        // 取出到期定时器
        FTimerData Timer = ActiveTimerHeap.Pop();

        // 标记为正在执行
        Timer.Status = ETimerStatus::Executing;

        // 执行回调
        Timer.Delegate.Execute();

        // 如果是循环定时器，重新入堆
        if (Timer.bLoop && Timer.Status != ETimerStatus::Cleared)
        {
            Timer.ExpireTime = InternalTime + Timer.Rate;
            Timer.Status = ETimerStatus::Active;
            ActiveTimerHeap.Add(MoveTemp(Timer));
        }
    }
}
```

### Tick 时序图

```
帧N (DeltaTime = 0.016s):
  InternalTime: 5.000 → 5.016

  ActiveTimerHeap (按ExpireTime排序):
  ┌──────────────────────────────────────────┐
  │ Timer_A: ExpireTime=5.010, Rate=1.0, Loop│ ← 到期!
  │ Timer_B: ExpireTime=5.015, Rate=0.5, Once│ ← 到期!
  │ Timer_C: ExpireTime=5.500, Rate=2.0, Loop│ ← 未到期
  │ Timer_D: ExpireTime=6.000, Rate=5.0, Once│ ← 未到期
  └──────────────────────────────────────────┘

  执行:
    Timer_A.Delegate.Execute()  → 循环, 重入堆 (ExpireTime=6.016)
    Timer_B.Delegate.Execute()  → 单次, 移除

  帧N结束后的堆:
  ┌──────────────────────────────────────────┐
  │ Timer_C: ExpireTime=5.500                │
  │ Timer_D: ExpireTime=6.000                │
  │ Timer_A: ExpireTime=6.016 (重新计算)      │
  └──────────────────────────────────────────┘
```

## 5.10.6 使用示例

### 基本用法

```cpp
// 获取 TimerManager
FTimerManager& TimerManager = GetWorld()->GetTimerManager();
// 或
FTimerManager& TimerManager = GetWorldTimerManager();

// ---- 单次延迟调用 ----
FTimerHandle TimerHandle;
GetWorldTimerManager().SetTimer(
    TimerHandle,
    this,
    &AMyActor::OnTimerExpired,
    2.0f,      // 2秒后执行
    false      // 不循环
);

// ---- 循环调用 ----
FTimerHandle LoopHandle;
GetWorldTimerManager().SetTimer(
    LoopHandle,
    this,
    &AMyActor::OnHeartbeat,
    0.5f,      // 每0.5秒
    true       // 循环
);

// ---- Lambda 版本 ----
FTimerHandle LambdaHandle;
GetWorldTimerManager().SetTimer(
    LambdaHandle,
    FTimerDelegate::CreateLambda([this]()
    {
        UE_LOG(LogTemp, Log, TEXT("Timer fired!"));
        DoSomething();
    }),
    1.0f,
    false
);

// ---- 首次延迟不同于循环间隔 ----
FTimerHandle DelayedLoopHandle;
GetWorldTimerManager().SetTimer(
    DelayedLoopHandle,
    this,
    &AMyActor::OnPeriodicCheck,
    1.0f,      // 循环间隔
    true,      // 循环
    5.0f       // 首次延迟5秒
);
```

### 控制定时器

```cpp
// 清除定时器
GetWorldTimerManager().ClearTimer(TimerHandle);

// 暂停/恢复
GetWorldTimerManager().PauseTimer(TimerHandle);
GetWorldTimerManager().UnPauseTimer(TimerHandle);

// 查询状态
bool bActive = GetWorldTimerManager().IsTimerActive(TimerHandle);
float Remaining = GetWorldTimerManager().GetTimerRemaining(TimerHandle);
float Elapsed = GetWorldTimerManager().GetTimerElapsed(TimerHandle);
float Rate = GetWorldTimerManager().GetTimerRate(TimerHandle);

// 下一帧执行
GetWorldTimerManager().SetTimerForNextTick(this, &AMyActor::OnNextTick);
GetWorldTimerManager().SetTimerForNextTick(
    FTimerDelegate::CreateLambda([]() { /* ... */ }));

// 清除对象的所有定时器（通常在EndPlay中调用）
void AMyActor::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    GetWorldTimerManager().ClearAllTimersForObject(this);
    Super::EndPlay(EndPlayReason);
}
```

## 5.10.7 定时器精度与 Tick 的关系

```
定时器精度受帧率影响:

60 FPS (DeltaTime ≈ 0.0167s):
  ├── 定时器精度 ≈ ±16.7ms
  └── 设置0.5s的定时器，实际可能在0.483~0.517s触发

30 FPS (DeltaTime ≈ 0.0333s):
  ├── 定时器精度 ≈ ±33.3ms
  └── 精度更低

关键点:
  • 定时器在 UWorld::Tick() 中检查，不是独立线程
  • 定时器触发时间 = 上次Tick + DeltaTime ≥ ExpireTime
  • 如果DeltaTime很大（卡顿），可能跳过多个定时器周期
  • 循环定时器的累计误差不会累积（每次重新计算ExpireTime）
```

### 与 Tick 的比较

```
┌───────────────────────────────────────────────────┐
│ 方式              │ 精度    │ 适用场景            │
├──────────────────┼────────┼────────────────────┤
│ Actor::Tick       │ 每帧   │ 持续更新（移动等）   │
│ Timer(循环)       │ 帧级   │ 低频周期性检查       │
│ Timer(单次)       │ 帧级   │ 延迟执行             │
│ Delay节点(蓝图)   │ 帧级   │ Latent延迟           │
│ FPlatformProcess  │ OS级   │ 精确等待(阻塞线程)   │
│ ::Sleep           │        │                     │
└───────────────────────────────────────────────────┘
```

## 5.10.8 定时器与对象生命周期

```
UObject 被 GC 回收时，关联的定时器会怎样？

┌─────────────────────────────────────────────────────┐
│ 安全性:                                              │
│                                                     │
│ • 绑定到 UObject 的定时器（通过 SetTimer(UObject*)）│
│   会在对象被标记为 PendingKill 时自动清除            │
│                                                     │
│ • Lambda 捕获 this 指针的定时器:                     │
│   ⚠️ 不安全！Lambda不知道对象已销毁                  │
│   ✅ 最佳实践: 在 EndPlay 中 ClearAllTimersForObject │
│                                                     │
│ • 蓝图定时器:                                       │
│   自动关联到所属Actor，Actor销毁时自动清除            │
└─────────────────────────────────────────────────────┘
```

```cpp
// 安全模式: 使用弱引用
TWeakObjectPtr<AMyActor> WeakThis(this);
GetWorldTimerManager().SetTimer(Handle,
    FTimerDelegate::CreateLambda([WeakThis]()
    {
        if (AMyActor* StrongThis = WeakThis.Get())
        {
            StrongThis->DoSomething();
        }
    }),
    1.0f, false);
```

## 5.10.9 内部堆结构

```
FTimerManager 使用最小堆（按 ExpireTime 排序）:

              Timer_A (5.010)           ← 堆顶（最早到期）
             /              \
      Timer_B (5.500)    Timer_C (6.000)
       /
Timer_D (7.200)

每次 Tick 只需检查堆顶:
  if (Top.ExpireTime > InternalTime)
      break;  // O(1) 退出

Pop 和 Push 操作: O(log N)
  N = 活跃定时器数量

对于大量定时器（1000+），堆结构确保高效的到期检查
```

## 5.10.10 小结

`FTimerManager` 提供了基于堆排序的高效定时器管理，支持单次/循环、暂停/恢复、首次延迟等功能。定时器精度受帧率限制（帧级粒度），在 `UWorld::Tick()` 中驱动。关键注意点：使用 `FTimerHandle` 管理定时器生命周期，在 `EndPlay` 中清除所有定时器以避免悬垂回调，Lambda 定时器需特别注意对象生命周期安全。
