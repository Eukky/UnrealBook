# 第28.1节 Unreal Insights：Trace 系统

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/ProfilingDebugging/CpuProfilerTrace.h`
> - `Engine/Source/Runtime/Core/Public/ProfilingDebugging/TraceAuxiliary.h`
> - `Engine/Source/Runtime/Core/Public/ProfilingDebugging/MemoryTrace.h`
> - `Engine/Source/Runtime/TraceLog/Public/Trace/Trace.h`

## 1. 概述

Unreal Insights 是 UE5 的主要性能分析工具，基于底层的 `UE::Trace` 系统构建。Trace 系统是一个高性能、低开销的事件记录框架，能够以极小的运行时成本捕获 CPU 时序、内存分配、资产加载、渲染统计等多维度数据，然后通过独立的 Insights 应用程序进行可视化分析。

## 2. Trace 系统架构

```
应用程序 (Game/Editor)
│
├─ UE_TRACE_EVENT 宏
│   ├─ CPU Timing Events
│   ├─ Memory Events
│   ├─ Loading Events
│   ├─ Counter Events
│   └─ Custom Events
│
├─ Trace Log (环形缓冲区)
│   └─ 高效的二进制序列化
│
├─ Transport Layer
│   ├─ File: 写入 .utrace 文件
│   ├─ Network: TCP 流送到 Insights
│   └─ Memory: 仅在内存中保留
│
└─ 分析端
    └─ Unreal Insights (独立应用)
        ├─ Timing Insights (CPU 时序)
        ├─ Memory Insights (内存分配)
        ├─ Loading Insights (资产加载)
        ├─ Asset Load Insights
        └─ Networking Insights
```

## 3. UE_TRACE_EVENT 宏系统

```cpp
// 定义 Trace 通道
UE_TRACE_CHANNEL(CpuChannel);
UE_TRACE_CHANNEL(MemoryChannel);
UE_TRACE_CHANNEL(LoadingChannel);

// 定义 Trace 事件
UE_TRACE_EVENT_BEGIN(CpuProfiler, EventSpec, Important)
    UE_TRACE_EVENT_FIELD(uint32, Id)
    UE_TRACE_EVENT_FIELD(Trace::AnsiString, Name)
UE_TRACE_EVENT_END()

// 发射事件
UE_TRACE_LOG(CpuProfiler, EventSpec, CpuChannel)
    << EventSpec.Id(SpecId)
    << EventSpec.Name(EventName);

// CPU Scope 宏（最常用）
TRACE_CPUPROFILER_EVENT_SCOPE(EventName)
// 等价于: SCOPED_NAMED_EVENT + UE::Trace 记录

// 带通道的 Scope 宏
TRACE_CPUPROFILER_EVENT_SCOPE_ON_CHANNEL(EventName, ChannelName)
```

## 4. FCpuProfilerTrace —— CPU 性能追踪

```cpp
struct FCpuProfilerTrace
{
    // 输出事件类型定义（Important Event - 缓存）
    static uint32 OutputEventType(
        const ANSICHAR* Name,
        const ANSICHAR* File = nullptr,
        uint32 Line = 0);

    // 动态事件类型（名称可变）
    static uint32 OutputDynamicEventType(
        const TCHAR* Name,
        const ANSICHAR* File = nullptr,
        uint32 Line = 0);

    // 开始/结束标记
    static void OutputBeginEvent(uint32 SpecId);
    static void OutputEndEvent();

    // 带元数据的事件
    static void OutputBeginEventWithMetadata(
        uint32 SpecId, uint32 MetadataId);
};
```

### 使用示例

```cpp
// 方式 1: 宏（推荐）
void UMySystem::Tick(float DeltaTime)
{
    TRACE_CPUPROFILER_EVENT_SCOPE(MySystem_Tick);
    // ... 业务代码 ...
}

// 方式 2: 手动 Scope
{
    static uint32 SpecId = FCpuProfilerTrace::OutputEventType(
        "CustomEvent", __FILE__, __LINE__);
    FCpuProfilerTrace::OutputBeginEvent(SpecId);
    // ... 代码 ...
    FCpuProfilerTrace::OutputEndEvent();
}

// 方式 3: 动态名称
void ProcessActor(AActor* Actor)
{
    TRACE_CPUPROFILER_EVENT_SCOPE_STR(*Actor->GetName());
    // ...
}
```

## 5. Trace 通道（Channel）

```
预定义通道:
├─ CpuChannel          - CPU 时序事件
├─ GpuChannel          - GPU 时序事件
├─ MemoryChannel       - 内存分配/释放
├─ LoadTimeChannel     - 资产加载时序
├─ AssetMetadataChannel - 资产元数据
├─ CountersChannel     - 性能计数器
├─ FileChannel         - 文件 I/O 操作
├─ BookmarkChannel     - 用户标记
├─ FrameChannel        - 帧边界事件
├─ RenderCommandsChannel - 渲染命令
└─ NetChannel          - 网络事件

通道控制:
├─ 启动参数: -trace=cpu,memory,loading
├─ 控制台: Trace.Enable cpu,memory
└─ 代码: UE::Trace::ToggleChannel(TEXT("cpu"), true);
```

## 6. FTraceAuxiliary —— Trace 管理

```cpp
class FTraceAuxiliary
{
public:
    // 连接类型
    enum class EConnectionType : uint8
    {
        Network,         // TCP 连接到 Insights
        File,            // 写入文件
        Relay,           // 自定义中继
        SecureNetwork    // 安全网络连接
    };

    // 启动 Trace
    static bool Start(EConnectionType Type,
                      const TCHAR* Target,
                      const TCHAR* Channels);

    // 停止 Trace
    static bool Stop();

    // 暂停/恢复
    static bool Pause();
    static bool Resume();

    // 获取当前状态
    static ETraceSystemStatus GetTraceSystemStatus();
};

// 启动示例
// 命令行: -tracehost=127.0.0.1 -trace=default,memory
// 代码:
FTraceAuxiliary::Start(
    FTraceAuxiliary::EConnectionType::Network,
    TEXT("127.0.0.1"),
    TEXT("default,memory"));
```

## 7. Memory Trace

```cpp
// 内存追踪自动集成到分配器
// 每次 malloc/free 都会记录:

// MemoryTrace.h
class FMemoryTrace
{
    // 记录分配
    static void Alloc(void* Address, SIZE_T Size, uint32 Alignment);

    // 记录释放
    static void Free(void* Address);

    // 记录重分配
    static void ReallocFree(void* Address);
    static void ReallocAlloc(void* Address, SIZE_T NewSize);

    // 标记分配所属的 Tag
    static void MarkAllocAsHeap(void* Address, FName HeapName);
};
```

## 8. 自定义 Trace 事件

```cpp
// 步骤 1: 定义通道
UE_TRACE_CHANNEL(MyGameChannel);

// 步骤 2: 定义事件
UE_TRACE_EVENT_BEGIN(MyGame, DamageEvent)
    UE_TRACE_EVENT_FIELD(uint64, Timestamp)
    UE_TRACE_EVENT_FIELD(float, DamageAmount)
    UE_TRACE_EVENT_FIELD(int32, InstigatorId)
    UE_TRACE_EVENT_FIELD(Trace::WideString, VictimName)
UE_TRACE_EVENT_END()

// 步骤 3: 发射事件
void ApplyDamage(float Amount, AActor* Instigator, AActor* Victim)
{
    UE_TRACE_LOG(MyGame, DamageEvent, MyGameChannel)
        << DamageEvent.Timestamp(FPlatformTime::Cycles64())
        << DamageEvent.DamageAmount(Amount)
        << DamageEvent.InstigatorId(Instigator->GetUniqueID())
        << DamageEvent.VictimName(*Victim->GetName());
}
```

## 9. Insights UI 功能

```
Unreal Insights 应用程序:
┌──────────────────────────────────────────────────────┐
│ Timing Insights (CPU 时序)                            │
│ ├─ 帧时间线视图 (Frame Timeline)                     │
│ ├─ 线程视图 (Thread View)                            │
│ │   ├─ Game Thread                                   │
│ │   ├─ Render Thread                                 │
│ │   └─ Worker Threads                                │
│ ├─ 调用树 (Callers/Callees)                          │
│ ├─ 火焰图 (Flame Graph)                             │
│ └─ 统计聚合 (Aggregation)                            │
│                                                      │
│ Memory Insights (内存)                                │
│ ├─ 分配时间线                                        │
│ ├─ Tag 分类视图                                      │
│ ├─ 分配大小分布                                      │
│ └─ Callstack 追踪                                    │
│                                                      │
│ Loading Insights (加载)                               │
│ ├─ 资产加载瀑布图                                    │
│ ├─ 依赖关系可视化                                    │
│ └─ I/O 统计                                          │
└──────────────────────────────────────────────────────┘
```

## 10. Trace 系统性能特性

| 特性 | 说明 |
|------|------|
| **低开销** | 关闭状态下几乎零开销（编译期移除） |
| **环形缓冲** | 固定内存使用，不会导致 OOM |
| **无锁写入** | 每线程独立缓冲区，无锁竞争 |
| **Important Events** | 关键事件缓存，确保不丢失 |
| **流式传输** | 支持实时 TCP 流送 |
| **选择性启用** | 按通道精确控制开销 |

## 11. 小结

UE::Trace 系统是 UE5 性能分析的基础设施：

1. **低侵入性** —— 宏驱动的事件记录，对运行时性能影响极小
2. **多维度** —— CPU、GPU、内存、加载、网络等全方位覆盖
3. **可扩展** —— 支持自定义通道和事件类型
4. **工业级工具** —— Unreal Insights 提供专业级的可视化分析能力
5. **Shipping 安全** —— 可通过编译宏在发行版中完全移除
