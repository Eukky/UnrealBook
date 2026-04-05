# 第28.2节 stat 命令族与性能计数器

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Stats/Stats.h`
> - `Engine/Source/Runtime/Core/Public/Stats/StatsData.h`
> - `Engine/Source/Runtime/Core/Public/Stats/StatsCommand.h`
> - `Engine/Source/Runtime/Core/Public/Stats/StatsSystemTypes.h`

## 1. 概述

`stat` 命令族是 UE5 中最直观的运行时性能监控手段，在游戏画面上实时叠加显示各种性能计数器。底层由 Stats System 驱动，通过 `DECLARE_STATS_GROUP` / `DECLARE_CYCLE_STAT` 等宏声明统计项，运行时自动收集并在 HUD 上渲染。

## 2. Stats System 架构

```
声明层 (宏)
├─ DECLARE_STATS_GROUP()           // 声明统计组
├─ DECLARE_CYCLE_STAT()            // 声明周期统计
├─ DECLARE_FLOAT_ACCUMULATOR_STAT() // 声明浮点累加器
├─ DECLARE_DWORD_COUNTER_STAT()    // 声明整数计数器
└─ DECLARE_MEMORY_STAT()           // 声明内存统计

收集层
├─ SCOPE_CYCLE_COUNTER()           // 作用域周期计数
├─ INC_DWORD_STAT()               // 递增整数统计
├─ SET_FLOAT_STAT()               // 设置浮点统计
└─ INC_MEMORY_STAT_BY()           // 增加内存统计

聚合层
├─ FStatsThread                    // 统计线程
├─ FStatFrameData                  // 每帧数据
└─ 统计消息合并与聚合

显示层
├─ stat 命令 → HUD 叠加渲染
├─ Unreal Insights → Trace 集成
└─ CSV Profiler → 文件输出
```

## 3. 统计声明宏

### 3.1 DECLARE_STATS_GROUP

```cpp
// 声明一个统计组
DECLARE_STATS_GROUP(
    TEXT("MySystem"),           // 描述文本
    STATGROUP_MySystem,         // 组标识符
    STATCAT_Advanced            // 分类
);

// 宏展开为:
struct FStatGroup_STATGROUP_MySystem
{
    static const char* GetGroupName() { return "STATGROUP_MySystem"; }
    static const TCHAR* GetDescription() { return TEXT("MySystem"); }
    static bool IsDefaultEnabled() { return true; }
};
```

### 3.2 DECLARE_CYCLE_STAT

```cpp
// 声明一个周期统计（测量函数执行时间）
DECLARE_CYCLE_STAT(
    TEXT("My Tick"),             // 描述
    STAT_MyTick,                // 统计标识符
    STATGROUP_MySystem          // 所属组
);

// 使用: 自动测量作用域执行时间
void UMySystem::Tick(float DeltaTime)
{
    SCOPE_CYCLE_COUNTER(STAT_MyTick);
    // ... 代码 ...
} // 离开作用域时自动记录耗时
```

### 3.3 其他统计类型

```cpp
// 浮点累加器
DECLARE_FLOAT_ACCUMULATOR_STAT(TEXT("Frame Time"), STAT_FrameTime, STATGROUP_Engine);
SET_FLOAT_STAT(STAT_FrameTime, DeltaTime * 1000.f); // 毫秒

// 整数计数器
DECLARE_DWORD_COUNTER_STAT(TEXT("Draw Calls"), STAT_DrawCalls, STATGROUP_Engine);
INC_DWORD_STAT(STAT_DrawCalls);
INC_DWORD_STAT_BY(STAT_DrawCalls, BatchCount);

// 内存统计
DECLARE_MEMORY_STAT(TEXT("Texture Memory"), STAT_TextureMemory, STATGROUP_Memory);
INC_MEMORY_STAT_BY(STAT_TextureMemory, TextureSize);
DEC_MEMORY_STAT_BY(STAT_TextureMemory, TextureSize);
```

## 4. 常用 stat 命令

### 4.1 总览命令

```
stat unit              // 帧时间分解（Game/Render/GPU/Frame）
stat unitgraph         // 帧时间图表
stat fps               // FPS 显示
stat hitches           // 卡顿检测
```

### 4.2 渲染相关

```
stat scenerendering    // 场景渲染统计（Draw Call 数、三角形数等）
stat gpu               // GPU 统计（各 Pass 耗时）
stat rhi               // RHI 资源统计
stat D3D12RHI          // D3D12 特定统计
stat particles         // 粒子系统统计
stat initviews         // 视图初始化（剔除、遮挡）
stat lightrendering    // 光照渲染统计
stat shadowrendering   // 阴影渲染统计
```

### 4.3 游戏逻辑相关

```
stat game              // 游戏线程统计
stat ai                // AI 系统统计
stat physics           // 物理系统统计
stat anim              // 动画系统统计
stat net               // 网络统计
stat audio             // 音频系统统计
```

### 4.4 内存相关

```
stat memory            // 内存概览
stat memoryplatform    // 平台内存统计
stat memorystatic      // 静态内存分配
stat sceneMemory       // 场景内存统计
stat streaming         // 流送统计
stat streamingdetails  // 流送详细信息
```

## 5. stat unit 详解

```
stat unit 显示内容:
┌─────────────────────────────────────┐
│ Frame: 16.67 ms                     │  ← 总帧时间
│ Game:   5.23 ms                     │  ← 游戏线程耗时
│ Draw:   4.12 ms                     │  ← 渲染线程耗时
│ GPU:    8.34 ms                     │  ← GPU 耗时
│ RHIT:   2.11 ms                     │  ← RHI 线程耗时
│ DynRes: 100.0%                      │  ← 动态分辨率
│ Swap:   0.00 ms                     │  ← 交换缓冲区
└─────────────────────────────────────┘

帧时间 = max(Game, Draw, GPU)
如果 Game > Draw 和 GPU → CPU (Game Thread) 瓶颈
如果 Draw > Game 和 GPU → CPU (Render Thread) 瓶颈
如果 GPU > Game 和 Draw → GPU 瓶颈
```

## 6. FStatFrameData —— 帧数据

```cpp
// 每帧收集的统计数据
struct FStatFrameData
{
    // 帧编号
    int64 FrameNumber;

    // 所有线程的统计消息
    TArray<FStatMessage> Messages;

    // 聚合后的统计条目
    TMap<FName, FStatEntry> AggregatedData;
};

// 统计消息
struct FStatMessage
{
    FName StatName;                    // 统计名称
    EStatDataType::Type Type;          // 数据类型
    EStatOperation::Type Operation;    // 操作类型 (Set/Add/Subtract)
    union
    {
        int64 IntValue;
        double DoubleValue;
    };
    int64 Timestamp;                   // 时间戳
};
```

## 7. SCOPE_CYCLE_COUNTER 实现

```cpp
// SCOPE_CYCLE_COUNTER 宏的实现原理
#define SCOPE_CYCLE_COUNTER(Stat) \
    FScopeCycleCounter CycleCount_##Stat(GET_STATID(Stat));

struct FScopeCycleCounter
{
    FStatId StatId;
    uint64 StartCycles;

    FScopeCycleCounter(FStatId InStatId)
        : StatId(InStatId)
        , StartCycles(FPlatformTime::Cycles64())
    {
        // 记录开始时间
        // 同时触发 Trace 事件（如果 Insights 连接）
        TRACE_BEGIN_REGION(StatId);
    }

    ~FScopeCycleCounter()
    {
        // 计算耗时并发送统计消息
        uint64 EndCycles = FPlatformTime::Cycles64();
        uint64 ElapsedCycles = EndCycles - StartCycles;
        FThreadStats::AddMessage(StatId,
            EStatOperation::CycleScopeEnd, ElapsedCycles);
        TRACE_END_REGION();
    }
};
```

## 8. CSV Profiler 集成

```cpp
// CSV Profiler 可以将统计数据导出为 CSV 文件
// 适合离线分析和图表生成

// 启用: 控制台输入 csvprofile start
// 停止: csvprofile stop
// 输出: Saved/Profiling/CSV/profile_YYYYMMDD_HHMMSS.csv

// 代码中添加 CSV 统计
CSV_SCOPED_TIMING_STAT(MyCategory, MyTimer);
CSV_CUSTOM_STAT(MyCategory, MyCounter, Value, ECsvCustomStatOp::Set);
```

## 9. 条件编译

```cpp
// Stats 系统可以在 Shipping 版本中完全移除
#if STATS
    #define STAT(x) x
    #define SCOPE_CYCLE_COUNTER(Stat) ...
    #define INC_DWORD_STAT(Stat) ...
#else
    #define STAT(x)
    #define SCOPE_CYCLE_COUNTER(Stat)
    #define INC_DWORD_STAT(Stat)
#endif

// STATS 宏默认在 Development/Debug 中为 1
// 在 Test/Shipping 中为 0
```

## 10. 自定义统计组示例

```cpp
// MySystem.h
DECLARE_STATS_GROUP(TEXT("Combat System"), STATGROUP_Combat, STATCAT_Advanced);
DECLARE_CYCLE_STAT(TEXT("Damage Calculation"), STAT_DamageCalc, STATGROUP_Combat);
DECLARE_CYCLE_STAT(TEXT("Hit Detection"), STAT_HitDetect, STATGROUP_Combat);
DECLARE_DWORD_COUNTER_STAT(TEXT("Active Projectiles"), STAT_Projectiles, STATGROUP_Combat);

// MySystem.cpp
void UCombatSystem::CalculateDamage()
{
    SCOPE_CYCLE_COUNTER(STAT_DamageCalc);
    // ...
}

void UCombatSystem::DetectHits()
{
    SCOPE_CYCLE_COUNTER(STAT_HitDetect);
    INC_DWORD_STAT_BY(STAT_Projectiles, ActiveProjectiles.Num());
    // ...
}

// 控制台输入: stat Combat
// 即可看到 Combat 组的所有统计
```

## 11. 小结

UE5 的 stat 命令族和性能计数器系统是日常性能监控的核心工具：

1. **宏驱动** —— 声明和使用都通过宏完成，简洁高效
2. **零开销移除** —— Shipping 版本中完全编译移除
3. **实时 HUD** —— 在游戏画面上直接叠加显示
4. **Insights 集成** —— 同一套统计数据可在 Insights 中深入分析
5. **可扩展** —— 项目可以自由添加自定义统计组和统计项
