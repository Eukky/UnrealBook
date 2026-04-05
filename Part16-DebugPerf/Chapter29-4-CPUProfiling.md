# 第29.4节 CPU Profiling

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Async/TaskGraphInterfaces.h`
> - `Engine/Source/Runtime/Engine/Private/TickTaskManager.cpp`
> - `Engine/Source/Runtime/Engine/Classes/Engine/SignificanceManager.h`
> - `Engine/Source/Runtime/Core/Public/ProfilingDebugging/CpuProfilerTrace.h`

## 1. 概述

CPU Profiling 是定位和解决帧率问题的核心技能。UE5 提供了从宏观的 stat 命令到微观的 Insights 分析等多层工具。本节聚焦于 CPU 侧的性能分析方法论：如何识别瓶颈、利用 TaskGraph 并行化、通过 Significance Manager 降低 Tick 频率，以及处理常见的 CPU 性能问题。

## 2. CPU Profiling 工作流

```
[1] 识别问题
    stat unit → 确认是 Game Thread / Render Thread 瓶颈
    │
    ├─ Game > Draw 和 GPU → Game Thread 瓶颈
    └─ Draw > Game 和 GPU → Render Thread 瓶颈

[2] 定位热点
    stat game / stat anim / stat physics → 大分类
    │
    └─ Unreal Insights → 精确定位函数级热点

[3] 分析原因
    Insights 调用树/火焰图 → 理解调用链
    │
    └─ 确定是 算法复杂度 / 数据量 / 同步等待

[4] 优化
    ├─ 算法优化
    ├─ 并行化（TaskGraph）
    ├─ 减少工作量（Significance / LOD）
    └─ 缓存结果

[5] 验证
    重新 Profile → 确认改善效果
```

## 3. 常见 Game Thread 热点

```
典型 Game Thread 帧分解:
┌────────────────────────────────────────────────────┐
│ Game Thread Frame (16.67ms 目标 @ 60fps)            │
│                                                    │
│ ├─ World Tick [3-5ms]                              │
│ │   ├─ Actor Tick                                  │
│ │   ├─ Component Tick                              │
│ │   └─ Timer Tick                                  │
│ │                                                  │
│ ├─ Physics [2-4ms]                                 │
│ │   ├─ Simulation Step                             │
│ │   ├─ Overlap/Hit Events                          │
│ │   └─ Physics Sub-stepping                        │
│ │                                                  │
│ ├─ Animation [1-3ms]                               │
│ │   ├─ AnimInstance Update                         │
│ │   └─ Parallel Eval Kick + Completion             │
│ │                                                  │
│ ├─ AI [1-2ms]                                      │
│ │   ├─ Behavior Tree Tick                          │
│ │   ├─ EQS Queries                                 │
│ │   └─ Navigation                                  │
│ │                                                  │
│ ├─ GC [0-10ms] (周期性)                             │
│ │                                                  │
│ ├─ Blueprint VM [0.5-2ms]                          │
│ │                                                  │
│ └─ Render Sync Wait [0-5ms]                        │
│     └─ 等待 Render Thread 完成上一帧               │
└────────────────────────────────────────────────────┘
```

## 4. TaskGraph 利用率优化

```cpp
// 将重负载工作分发到 Worker Thread

// 方式 1: ParallelFor
ParallelFor(NumItems, [&](int32 Index)
{
    // 在 Worker Thread 上并行处理
    ProcessItem(Items[Index]);
});

// 方式 2: FFunctionGraphTask
FGraphEventArray Prerequisites;
for (int32 i = 0; i < NumTasks; ++i)
{
    FGraphEventRef Task = FFunctionGraphTask::CreateAndDispatchWhenReady(
        [i, &Data]()
        {
            ProcessChunk(Data, i);
        },
        TStatId(),
        nullptr,
        ENamedThreads::AnyBackgroundHiPriTask
    );
    Prerequisites.Add(Task);
}
// 在 Game Thread 等待所有任务完成
FTaskGraphInterface::Get().WaitUntilTasksComplete(
    Prerequisites, ENamedThreads::GameThread);

// 方式 3: UE::Tasks (UE5 新 API)
UE::Tasks::FTask Task = UE::Tasks::Launch(
    UE_SOURCE_LOCATION,
    [&]() { HeavyWork(); }
);
Task.Wait(); // 或 Task.IsCompleted()
```

## 5. Significance Manager —— Tick 频率优化

```cpp
// USignificanceManager 根据玩家距离/可见性/重要性
// 动态调整对象的 Tick 频率

UCLASS()
class USignificanceManager : public USubsystem
{
    // 注册对象到 Significance 系统
    void RegisterObject(
        UObject* Object,
        FName Tag,
        FSignificanceFunction SignificanceFunction,
        FPostSignificanceFunction PostSignificanceFunction);

    // Significance 计算函数
    // 返回值越高越重要，越低越不重要
    float CalculateSignificance(const FTransform& ViewPoint,
                                 const FTransform& ObjectTransform);
};

// 使用示例
void AMyActor::BeginPlay()
{
    USignificanceManager::Get(GetWorld())->RegisterObject(
        this,
        TEXT("Enemy"),
        [](USignificanceManager::FManagedObjectInfo* Info,
           const FTransform& ViewPoint) -> float
        {
            // 基于距离计算重要性
            float Distance = FVector::Dist(
                Info->GetObject()->GetActorLocation(),
                ViewPoint.GetLocation());
            return FMath::Max(0.f, 1.f - Distance / 10000.f);
        },
        [](USignificanceManager::FManagedObjectInfo* Info,
           float OldSignificance, float NewSignificance,
           bool bFinal)
        {
            AMyActor* Actor = Cast<AMyActor>(Info->GetObject());
            if (NewSignificance < 0.1f)
                Actor->SetActorTickInterval(1.0f); // 低重要性: 1秒Tick一次
            else if (NewSignificance < 0.5f)
                Actor->SetActorTickInterval(0.1f); // 中重要性
            else
                Actor->SetActorTickInterval(0.0f); // 高重要性: 每帧Tick
        }
    );
}
```

## 6. Tick 优化策略

```
Tick 优化层级:
┌──────────────────────────────────────────┐
│ Level 1: 禁用不必要的 Tick              │
│  PrimaryActorTick.bCanEverTick = false;  │
│  PrimaryActorTick.bStartWithTickEnabled  │
│    = false;                              │
│  // 仅在需要时手动启用                    │
├──────────────────────────────────────────┤
│ Level 2: 降低 Tick 频率                  │
│  SetActorTickInterval(0.1f);  // 10Hz    │
│  // 远处/不重要的对象                     │
├──────────────────────────────────────────┤
│ Level 3: 条件 Tick                       │
│  仅在状态变化时 Tick                     │
│  使用 Timer 替代每帧 Tick                │
├──────────────────────────────────────────┤
│ Level 4: 事件驱动替代轮询               │
│  使用 Delegate/Event 替代每帧检查       │
│  OnOverlap 替代每帧距离检测              │
├──────────────────────────────────────────┤
│ Level 5: Significance Manager            │
│  动态调整大量对象的 Tick 频率            │
└──────────────────────────────────────────┘
```

## 7. Profile 数据收集

### 7.1 Unreal Insights

```
收集方式:
├─ 启动参数: -tracehost=127.0.0.1 -trace=default
├─ 控制台: Trace.Start 127.0.0.1
├─ 蓝图: Start Trace / Stop Trace
└─ 文件: -tracefile=MyProfile.utrace

分析要点:
├─ 帧时间线 → 找到耗时最长的帧
├─ 线程视图 → 查看各线程利用率
├─ 火焰图 → 定位热点函数
├─ 调用树 → 理解调用层级
└─ 统计聚合 → 平均/最大/中位数分析
```

### 7.2 stat 命令快速诊断

```
快速诊断流程:
1. stat unit           → 确认瓶颈线程
2. stat game           → Game Thread 大分类
3. stat anim           → 动画详细
4. stat physics        → 物理详细
5. stat initviews      → 可见性计算
6. stat scenerendering → 渲染统计
7. stat threading      → 线程利用率
```

## 8. 常见 CPU 瓶颈与解决方案

| 瓶颈 | 症状 | 解决方案 |
|------|------|---------|
| **Actor Tick 过多** | stat game 中 Tick 时间长 | Significance Manager + 条件 Tick |
| **物理仿真** | stat physics 中 StepSimulation 长 | 减少物理体 / 降低子步频率 |
| **动画求值** | stat anim 中 EvalAnim 长 | 并行求值 / 降低更新频率 |
| **蓝图开销** | Insights 显示 BP_xxx 耗时长 | 重构为 C++ / 减少 Tick |
| **AI 寻路** | stat ai 中 PathFinding 长 | 异步寻路 / 缓存路径 |
| **GC 暂停** | 周期性卡顿 | 增量 GC / 减少 UObject |
| **碰撞查询** | Overlap/Trace 耗时长 | 简化碰撞 / 减少查询频率 |
| **渲染线程** | Draw > Game | 合批 / 减少 Draw Call |

## 9. 性能预算模板

```
60fps 预算 (16.67ms/帧):
┌────────────────────────────────────────┐
│ Game Thread Budget: 12ms               │
│ ├─ Actor Tick:        3ms max         │
│ ├─ Physics:           3ms max         │
│ ├─ Animation:         2ms max         │
│ ├─ AI:                1ms max         │
│ ├─ Blueprint:         1ms max         │
│ ├─ GC (amortized):   0.5ms max       │
│ └─ Headroom:          1.5ms           │
│                                        │
│ Render Thread Budget: 12ms             │
│ ├─ InitViews:         2ms max         │
│ ├─ Draw Commands:     6ms max         │
│ ├─ Shadows:           2ms max         │
│ └─ Headroom:          2ms             │
└────────────────────────────────────────┘
```

## 10. 小结

CPU Profiling 的核心方法论：

1. **先宏观后微观** —— stat unit 确定瓶颈线程，再用 Insights 定位函数
2. **并行化** —— 利用 TaskGraph/ParallelFor 将工作分发到 Worker Thread
3. **减少工作量** —— Significance Manager + Tick 频率控制
4. **事件驱动** —— 用 Delegate/Event 替代每帧轮询
5. **预算管理** —— 为每个子系统设定明确的帧时间预算
