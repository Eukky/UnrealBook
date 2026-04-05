# 第29.6节 PC 端 Profile 技巧与优化实践

PC 平台是 Unreal Engine 开发中最常用的调试和性能分析环境。相比主机平台，PC 拥有更灵活的工具生态，但也面临硬件配置差异大、驱动兼容性复杂等挑战。本节将系统性地介绍 PC 端在内存（RAM）、显存（VRAM）、GPU 时间、CPU 时间等维度的 Profile 工具和优化技巧，所有内容均基于 UE5 源码的实际分析。

> **源码版本说明**：本章源码路径均基于 `E:\UnrealEngine`，对应 UE 5.x 主干版本。

---

## 29.6.1 内存（RAM）Profile 工具与优化

内存优化是 PC 端性能调优的第一道关卡。内存不足会导致频繁的 Page Fault、OS Swap、甚至 Out of Memory Crash。UE5 提供了从底层到上层的完整内存追踪体系。

### 29.6.1.1 LLM（Low Level Memory Tracker）

LLM 是 UE5 中最重要的底层内存追踪系统，它能够在极低开销下追踪引擎几乎所有内存分配的归属。

**源码位置**：
```
Engine/Source/Runtime/Core/Public/HAL/LowLevelMemTracker.h
Engine/Source/Runtime/Core/Public/HAL/LowLevelMemTrackerDefines.h
Engine/Source/Runtime/Core/Public/HAL/LowLevelMemStats.h
```

**启用条件**（来自 `LowLevelMemTrackerDefines.h`）：

```cpp
// LLM 在 Shipping 构建中默认关闭，在 Test 构建中默认开启
#define LLM_ENABLED_IN_CONFIG (
    !UE_BUILD_SHIPPING &&
    (!UE_BUILD_TEST || ALLOW_LOW_LEVEL_MEM_TRACKER_IN_TEST) &&
    WITH_ENGINE
)

// 最终启用判定
#define ENABLE_LOW_LEVEL_MEM_TRACKER (LLM_ENABLED_IN_CONFIG && PLATFORM_SUPPORTS_LLM)
```

**启用方法**：

| 方式 | 命令 | 说明 |
|------|------|------|
| 命令行启用 | `-llm` | 启动时激活 LLM 追踪 |
| Asset 追踪 | `-llmtagsets=assets` | 启用资产级别标签（开销较高） |
| UObject 类追踪 | `-llmtagsets=uobjectclasses` | 启用 UObject 类级别标签 |
| 运行时查看 | `stat LLM` | 显示 LLM 摘要统计 |
| 完整查看 | `stat LLMFULL` | 显示所有 LLM 标签的完整列表 |
| 资产查看 | `stat LLMAssets` | 显示资产级别的内存占用 |

**核心类：FLowLevelMemTracker**

```
Engine/Source/Runtime/Core/Public/HAL/LowLevelMemTracker.h
```

FLowLevelMemTracker 是一个全局单例，管理两个 Tracker：

```
+---------------------------+
|   FLowLevelMemTracker     |
|  (全局单例)                |
+---------------------------+
|                           |
|  ELLMTracker::Platform    |  <-- 追踪平台级内存（OS 分配）
|  ELLMTracker::Default     |  <-- 追踪引擎级内存（FMalloc 分配）
|                           |
+---------------------------+
```

**LLM 标签体系：ELLMTag 枚举**

ELLMTag 定义在 `LowLevelMemTracker.h` 中，通过 `LLM_ENUM_GENERIC_TAGS` 宏展开。以下是核心标签分类：

```
标签名                    | 描述                        | Summary 分组
--------------------------+-----------------------------+----------------------
Total                     | 总内存                       | TrackedTotalSummary
Untracked                 | 未追踪内存                    | TrackedTotalSummary
WorkingSetSize            | 工作集大小                    | TrackedTotalSummary
FMalloc                   | FMalloc 分配器总量             | -
FMallocUnused             | FMalloc 未使用内存             | EngineSummary
ThreadStack               | 线程栈                       | EngineSummary
ProgramSize               | 程序代码段大小                 | EngineSummary
Audio                     | 音频系统                      | AudioSummary
AudioSoundWaves           | 音频波形数据                   | AudioSummary
Networking                | 网络系统                      | NetworkingSummary
Meshes                    | 网格数据                      | MeshesSummary
Shaders                   | Shader 代码                   | EngineSummary
PSO                       | Pipeline State Object        | EngineSummary
Textures                  | 纹理数据                      | TexturesSummary
TextureMetaData           | 纹理元数据                    | TexturesSummary
VirtualTextureSystem      | Virtual Texture 系统          | TexturesSummary
RenderTargets             | Render Target                | EngineSummary
UObject                   | UObject 通用分配              | UObjectSummary
Animation                 | 动画数据                      | AnimationSummary
StaticMesh                | StaticMesh 类属性             | StaticMeshSummary
Materials                 | 材质系统                      | MaterialsSummary
Particles                 | 粒子系统                      | ParticlesSummary
Niagara                   | Niagara 粒子                 | NiagaraSummary
Physics / Chaos           | 物理系统                      | PhysicsSummary
UI                        | 用户界面                      | UISummary
NavigationRecast          | 导航网格                      | NavigationSummary
GC                        | 垃圾回收系统                   | EngineSummary
AsyncLoading              | 异步加载                      | EngineSummary
AssetRegistry             | 资产注册表                    | EngineSummary
SceneRender               | 场景渲染                      | EngineSummary
StreamingManager          | 流送管理器                    | EngineSummary
```

此外还有大量 Physics 子标签（Chaos 系列）和 Audio 子标签，总计超过 80 个内置标签。

**自定义标签**

UE5 提供了两套自定义标签机制：

1. **通过 ELLMTag 枚举范围**（传统方式）：
   - Platform Tags: 111-149
   - Project Tags: 150-255

2. **通过 LLM_DEFINE_TAG 宏**（推荐方式）：

```cpp
// 定义标签（在 .cpp 文件中）
LLM_DEFINE_TAG(MyGame_Combat, TEXT("Combat"), TEXT("MyGame"));

// 声明标签（在 .h 文件中）
LLM_DECLARE_TAG(MyGame_Combat);

// 使用标签
void UCombatComponent::DoAttack()
{
    LLM_SCOPE_BYTAG(MyGame_Combat);
    // ... 此作用域内的所有分配都归属于 MyGame_Combat
}
```

3. **通过 Stat 标签**（需要 `LLM_ALLOW_STATS=1`）：

```cpp
// 使用已有的 Stat 作为 LLM 标签
LLM_SCOPED_TAG_WITH_STAT(STAT_MyCustomStat, ELLMTracker::Default);

// 一步定义并使用
LLM_SCOPED_SINGLE_STAT_TAG(Stat_MyCombatMemory);
```

**实战：定位内存泄漏**

```
步骤 1: 启动时加入 -llm 参数
步骤 2: 运行游戏，执行 stat LLM 查看各分类内存
步骤 3: 持续观察，记录随时间只增不减的分类
步骤 4: 针对可疑分类，使用 -llmtagsets=assets 获取资产级追踪
步骤 5: 执行 stat LLMAssets 查看具体哪些资产占用持续增长
步骤 6: 通过 LLM_SCOPE_BYTAG 在可疑代码路径添加自定义标签细化追踪
```

### 29.6.1.2 memreport 命令

`memreport` 是 UE5 内置的综合内存报告命令，能够一次性生成完整的内存快照。

**使用方式**：

```
memreport              -- 基础内存报告
memreport -full        -- 完整内存报告（推荐）
```

**报告内容（-full 模式下包含）**：

```
+--------------------------------------------------+
| memreport -full 输出结构                           |
+--------------------------------------------------+
|                                                    |
| 1. Platform Memory Stats                           |
|    - 物理内存总量 / 已用 / 可用                      |
|    - 虚拟内存总量 / 已用 / 可用                      |
|    - 页面文件信息                                   |
|                                                    |
| 2. FMalloc Stats                                   |
|    - 当前分配总量 / 分配次数                         |
|    - 分配器内部碎片                                  |
|                                                    |
| 3. Object Counts (按 UClass 分组)                   |
|    - 每种 UObject 类型的实例数量                     |
|    - 每种类型的总内存占用                            |
|                                                    |
| 4. Texture Memory                                  |
|    - 按 TextureGroup 分组的纹理统计                  |
|    - Streaming / NonStreaming 纹理大小               |
|                                                    |
| 5. Render Target Memory                            |
|    - 每个 RT 的分辨率、格式、内存                    |
|                                                    |
| 6. Mesh Memory                                     |
|    - StaticMesh / SkeletalMesh 逐个统计             |
|                                                    |
| 7. Audio Memory                                    |
|    - SoundWave 逐资产统计                           |
|                                                    |
| 8. LLM 分类汇总                                    |
|                                                    |
+--------------------------------------------------+
```

**报告文件位置**：

```
{ProjectDir}/Saved/Profiling/MemReports/
文件名格式: MemReport-{Date}-{Time}.memreport
```

**实战技巧**：

- 在不同游戏阶段（主菜单、游戏开始、游戏中期、关卡切换后）各抓一份 `memreport -full`，对比各阶段的内存增量
- 特别关注关卡切换后内存是否回到基线水平——如果持续增长，说明存在泄漏

### 29.6.1.3 obj list 命令

`obj list` 是追踪 UObject 数量和内存的利器，比 memreport 更加灵活。

**常用命令**：

```
obj list                           -- 列出所有 UObject 类型的实例数量和内存
obj list Class=Texture2D           -- 只列出 Texture2D 实例
obj list Class=StaticMesh          -- 只列出 StaticMesh 实例
obj list Class=SkeletalMesh        -- 只列出 SkeletalMesh 实例
obj list Class=Material            -- 只列出 Material 实例
obj list Class=MaterialInstance    -- 只列出 MaterialInstance 实例
obj list -alphasort                -- 按名称字母序排序
obj list -csv                      -- CSV 格式输出（方便导入 Excel 分析）
```

**输出格式示例**：

```
Class          Count   NumKB   MaxKB   ResExcKB  ResExcDedSysKB  ResExcShrSysKB
Texture2D      1523    245678  245678  312456    0               0
StaticMesh     867     156234  156234  0         0               0
Material       423     34567   34567   0         0               0
...
```

**实战：找出内存大户**

```
步骤 1: obj list                    -- 获取全局概览
步骤 2: 按 NumKB 列降序排序，找到占用最大的类型
步骤 3: 对大户类型细查：obj list Class=Texture2D
步骤 4: 检查是否有不该存在于内存中的资产（如已离开视野的关卡资产）
步骤 5: 使用 obj refs Name=SomeTexture 检查引用链
```

### 29.6.1.4 Unreal Insights Memory Trace

Unreal Insights 的 Memory Trace 是 UE5 最强大的内存分析工具，提供时间线级别的内存分配追踪。

**源码位置**：

```
Engine/Source/Runtime/Core/Public/ProfilingDebugging/MemoryTrace.h
```

**启用方法**：

```
-trace=memory                      -- 只追踪内存
-trace=default,memory              -- 追踪默认事件+内存
-trace=cpu,memory                  -- 追踪 CPU + 内存
```

**核心架构**：

```
MemoryTrace.h 定义了内存追踪的底层接口：

enum EMemoryTraceRootHeap : uint8
{
    SystemMemory,   // RAM
    VideoMemory,    // VRAM
};

enum class EMemoryTraceInit : uint8
{
    Disabled     = 0,
    AllocEvents  = 1 << 0,   // 分配事件
    Callstacks   = 1 << 1,   // 调用栈
    Tags         = 1 << 2,   // 标签
    Probing      = 1 << 3,   // 探测
    Full         = AllocEvents|Callstacks|Tags|Probing,
    Light        = AllocEvents|Tags,
};
```

**关键 API**（由 MemoryTrace 内部调用，一般不需要手动使用）：

```cpp
// 追踪分配事件
MemoryTrace_Alloc(uint64 Address, uint64 Size, uint32 Alignment,
                  HeapId RootHeap = EMemoryTraceRootHeap::SystemMemory);

// 追踪释放事件
MemoryTrace_Free(uint64 Address,
                 HeapId RootHeap = EMemoryTraceRootHeap::SystemMemory);

// 注册自定义 Heap
HeapId MemoryTrace_HeapSpec(HeapId ParentId, const TCHAR* Name,
                            EMemoryTraceHeapFlags Flags);

// 标记分配为 Heap（用于追踪子分配器）
MemoryTrace_MarkAllocAsHeap(uint64 Address, HeapId Heap);
```

**在 Insights 中分析**：

```
+-------------------------------------------------------------------+
|  Unreal Insights - Memory Panel                                    |
+-------------------------------------------------------------------+
|                                                                     |
|  Timeline View:                                                     |
|  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~                       |
|  |  Total Memory  ----+                                            |
|  |                     \                                           |
|  |                      +---- 分配高峰 (关卡加载)                    |
|  |                     /                                           |
|  |               ----+                                             |
|  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~                       |
|  时间轴                                                             |
|                                                                     |
|  Callstack View:                                                    |
|  - 每次分配的完整调用栈                                               |
|  - 按大小排序找到最大的分配                                           |
|  - 按计数排序找到最频繁的分配                                         |
|                                                                     |
|  Allocation Lifetime:                                               |
|  - 短寿命分配（临时分配/释放）                                        |
|  - 长寿命分配（可能的泄漏）                                          |
|                                                                     |
+-------------------------------------------------------------------+
```

### 29.6.1.5 Malloc 调试代理

UE5 提供了一系列 Malloc 代理（Proxy），用于检测各种内存错误。它们是 FMalloc 的包装器，在正常分配器外层添加检测逻辑。

**源码位置**：

```
Engine/Source/Runtime/Core/Public/HAL/MallocLeakDetection.h
Engine/Source/Runtime/Core/Public/HAL/MallocStomp.h
Engine/Source/Runtime/Core/Public/HAL/MallocStomp2.h
Engine/Source/Runtime/Core/Public/HAL/MallocDoubleFreeFinder.h
Engine/Source/Runtime/Core/Public/HAL/MallocFrameProfiler.h
```

| 工具 | 启用方式 | 功能 | 开销 |
|------|----------|------|------|
| **MallocLeakDetection** | `-malloc=leakdetection` | 追踪所有分配/释放的调用栈，检测泄漏 | 高 |
| **FMallocStomp** | `-stompmalloc` | 在每次分配的边界放置不可访问的 Guard Page，读写越界立即触发 Access Violation | 极高 |
| **FMallocStomp2** | `-stomp2malloc` | FMallocStomp 的改进版，仅在 Editor + Windows 平台可用（`WITH_MALLOC_STOMP2 = WITH_EDITOR && PLATFORM_WINDOWS`） | 极高 |
| **FMallocDoubleFreeFinder** | `-doublefreefindermalloc` | 追踪所有分配/释放，检测同一指针被释放两次 | 高 |
| **FMallocFrameProfiler** | `-mallocframeprofiler` | 逐帧统计分配次数和调用栈，找出高频分配热点 | 中 |

**FMallocStomp 工作原理**（来自 `MallocStomp.h`）：

```
普通分配:
[   用户数据   ]

FMallocStomp 分配:
[   用户数据   ][ Guard Page (不可访问) ]
                 ^
                 写到这里会立即触发 Access Violation

好处：越界写在发生的瞬间就会 Crash，而不是等到后续某个不相关的操作才出错。
```

**FMallocLeakDetection 使用示例**：

```cpp
// FMallocLeakDetection 的核心数据结构
struct FCallstackTrack
{
    static constexpr int32 Depth = 32;  // 调用栈深度
    uint64 Callstack[Depth];
    uint32 FirstFrame;     // 首次分配帧
    uint32 LastFrame;      // 最后一次分配帧
    uint64 Size;           // 总大小
    uint32 Count;          // 分配次数
    float BytesPerFrame;   // 每帧增长速率（线性拟合）
};

// 使用 MALLOCLEAK_IGNORE_SCOPE 排除已知的误报
void FNamePool::AllocateEntry()
{
    MALLOCLEAK_IGNORE_SCOPE();  // FName 表只增不减，不算泄漏
    // ...
}
```

### 29.6.1.6 内存优化技巧（PC）

**1. UObject 数量控制**

UObject 数量直接影响 GC 扫描时间。PC 端虽然 CPU 较强，但数万个 UObject 的 GC 仍会造成明显卡顿。

```
优化策略：
- 使用 obj list 统计 UObject 总数，目标控制在 50000 以下
- 用 FStructs 替代仅存数据的小型 UObject
- 对象池（Object Pool）减少频繁创建/销毁
- Actor 合并：将多个小 Actor 合并为一个管理 Actor
```

**2. TArray/TMap 容器 Shrink 策略**

```cpp
// TArray 在 Remove 后不会自动释放内存
TArray<FItem> Items;
Items.Remove(SomeItem);
Items.Shrink();           // 释放多余容量

// 或者在大量操作后一次性收缩
Items.Compact();          // 移除空洞
Items.Shrink();           // 释放容量

// 预分配避免反复扩容
Items.Reserve(ExpectedCount);
```

**3. 资产引用管理**

```
硬引用（Hard Reference）：
  - 立即加载目标资产到内存
  - 引用链上的所有资产都会被加载
  - 使用 UPROPERTY() 直接引用

软引用（Soft Reference / TSoftObjectPtr）：
  - 不立即加载，按需异步加载
  - 不增加引用计数
  - 使用 TSoftObjectPtr<UTexture2D> 声明

优化策略：
  - Blueprint 中的变量默认是硬引用 —— 审计 Blueprint 引用链
  - 使用 Asset Audit 工具（编辑器内置）检查引用关系
  - Size Map 工具可视化查看资产占用
```

**4. 纹理 Mip 策略**

```
- 限制最大纹理 Mip Level: r.Streaming.MaxLevelTextureSize
- 通过 Texture Group 分组控制不同类型纹理的最大分辨率
- LODBias 对非关键纹理降低 Mip 级别
- 使用 Virtual Texture 减少常驻内存
```

**5. Shader 内存（PSO 缓存）**

```
- PSO 缓存可以很大（数百 MB），通过以下方式控制：
  - 裁剪不需要的 Shader Permutation（在 Project Settings 中关闭未使用的功能）
  - 使用 r.Shaders.Optimize=1 优化 Shader 代码大小
  - 清理过时的 PSO 缓存文件
```

**6. World Partition 内存管理**

```
- 大世界场景使用 World Partition 按需加载/卸载 Cell
- 配置 Loading Range 和 Data Layers 控制同时加载的区域
- 监控 Streaming 状态：stat Streaming
- 确保 Cell 切换时旧 Cell 资产被正确卸载
```

---

## 29.6.2 显存（VRAM）Profile 工具与优化

PC 端显存管理比主机更复杂，因为 GPU 显存不足时 Windows 会自动将资源迁移到系统内存，导致严重的性能下降而非直接 Crash。因此，显存 Profile 对 PC 端至关重要。

### 29.6.2.1 stat RHI / stat TextureGroup

**stat RHI**

`stat RHI` 是查看 GPU 资源显存占用的最直接工具。

**源码位置**：

```
Engine/Source/Runtime/RHI/Public/RHIStats.h
```

`stat RHI` 显示的统计项来自以下 STAT 声明：

```cpp
// 纹理内存
DECLARE_MEMORY_STAT_POOL(TEXT("Texture 2D Memory"),         STAT_TextureMemory2D,       STATGROUP_RHI, MCR_GPU);
DECLARE_MEMORY_STAT_POOL(TEXT("Texture 3D Memory"),         STAT_TextureMemory3D,       STATGROUP_RHI, MCR_GPU);
DECLARE_MEMORY_STAT_POOL(TEXT("Texture Cube Memory"),       STAT_TextureMemoryCube,     STATGROUP_RHI, MCR_GPU);

// Render Target 内存
DECLARE_MEMORY_STAT_POOL(TEXT("Render Target 2D Memory"),   STAT_RenderTargetMemory2D,  STATGROUP_RHI, MCR_GPU);
DECLARE_MEMORY_STAT_POOL(TEXT("Render Target 3D Memory"),   STAT_RenderTargetMemory3D,  STATGROUP_RHI, MCR_GPU);
DECLARE_MEMORY_STAT_POOL(TEXT("Render Target Cube Memory"), STAT_RenderTargetMemoryCube,STATGROUP_RHI, MCR_GPU);

// Buffer 内存
DECLARE_MEMORY_STAT_POOL(TEXT("Vertex Buffer Memory"),      STAT_VertexBufferMemory,    STATGROUP_RHI, MCR_GPU);
DECLARE_MEMORY_STAT_POOL(TEXT("Index Buffer Memory"),       STAT_IndexBufferMemory,     STATGROUP_RHI, MCR_GPU);
DECLARE_MEMORY_STAT_POOL(TEXT("Uniform Buffer Memory"),     STAT_UniformBufferMemory,   STATGROUP_RHI, MCR_GPU);
DECLARE_MEMORY_STAT_POOL(TEXT("Structured Buffer Memory"),  STAT_StructuredBufferMemory,STATGROUP_RHI, MCR_GPU);

// UAV 和光追
DECLARE_MEMORY_STAT_POOL(TEXT("UAV Texture Memory"),        STAT_UAVTextureMemory,      STATGROUP_RHI, MCR_GPU);
DECLARE_MEMORY_STAT_POOL(TEXT("RT Accel Struct Memory"),    STAT_RTAccelerationStructureMemory, STATGROUP_RHI, MCR_GPU);

// Descriptor Heap
DECLARE_DWORD_ACCUMULATOR_STAT(TEXT("Sampler Descriptors"),   STAT_SamplerDescriptorsAllocated,  STATGROUP_RHI);
DECLARE_DWORD_ACCUMULATOR_STAT(TEXT("Resource Descriptors"),  STAT_ResourceDescriptorsAllocated, STATGROUP_RHI);

// DrawCall 统计
DECLARE_DWORD_COUNTER_STAT(TEXT("DrawPrimitive calls"), STAT_RHIDrawPrimitiveCalls, STATGROUP_RHI);
DECLARE_DWORD_COUNTER_STAT(TEXT("Triangles drawn"),     STAT_RHITriangles,          STATGROUP_RHI);
```

**FTextureMemoryStats 结构**（`RHIStats.h`）：

```cpp
struct FTextureMemoryStats
{
    int64 DedicatedVideoMemory;   // 独占显存（-1 未知）
    int64 DedicatedSystemMemory;  // 独占系统内存
    int64 SharedSystemMemory;     // 共享系统内存
    int64 TotalGraphicsMemory;    // 可用图形总内存
    uint64 StreamingMemorySize;   // 流送纹理已用
    uint64 NonStreamingMemorySize;// 非流送纹理已用
    int64 LargestContiguousAllocation; // 最大连续可用块
    int64 TexturePoolSize;        // 纹理池大小限制（0 = 无限制）
};
```

**D3D 显存统计**（仅 Windows / D3D12）：

```cpp
// RHIStats.h - PLATFORM_MICROSOFT 专属
struct FD3DMemoryStats
{
    uint64 BudgetLocal;     // OS 分配的本地显存预算
    uint64 BudgetSystem;    // OS 分配的系统内存预算
    uint64 UsedLocal;       // 已使用本地显存
    uint64 UsedSystem;      // 已使用系统内存
    uint64 DemotedLocal;    // 超预算的本地显存（被降级到系统内存）
    uint64 DemotedSystem;   // 超预算的系统内存
    uint64 AvailableLocal;  // 可用本地显存
    uint64 AvailableSystem; // 可用系统内存
};
```

可通过 `stat D3DMemory` 查看以上信息。这对于诊断显存超预算问题非常关键——当 `DemotedLocal > 0` 时，说明 GPU 资源已经被迁移到系统内存，性能会严重下降。

**stat TextureGroup**

按纹理分组查看显存占用：

```
stat TextureGroup
```

显示每个 TextureGroup（World/Character/Weapon/Vehicle/UI/Lightmap/Shadowmap 等）的纹理数量、总大小、流送状态。

### 29.6.2.2 Texture Streaming 管理

Texture Streaming 是 PC 端显存管理的核心机制，允许引擎根据可见性和距离动态调整纹理 Mip 级别。

**核心类**：

```
Engine/Source/Runtime/Engine/Private/Streaming/StreamingManagerTexture.h  -- FRenderAssetStreamingManager
Engine/Source/Runtime/Engine/Private/Streaming/TextureStreamingHelpers.cpp -- CVar 定义
```

**关键 CVar 表**：

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Streaming.PoolSize` | -1 | 纹理流送池大小(MB)，-1=自动 |
| `r.Streaming.PoolSizeForMeshes` | -1 | Mesh 独立池大小(MB)，<0=共享池 |
| `r.Streaming.PoolSizeForVirtualTextures` | 0 | VT 距离流送池大小(MB) |
| `r.Streaming.PoolSize.VRAMPercentageClamp` | 1024 | VRAM 百分比上限(MB) |
| `r.Streaming.MaxNumTexturesToStreamPerFrame` | - | 每帧流送纹理数量限制 |
| `r.Streaming.MaxTempMemoryAllowed` | 50 | 临时流送内存限制(MB) |
| `r.Streaming.HLODStrategy` | 0 | HLOD 流送策略 |
| `r.Streaming.BoostPlayerTextures` | 3.0 | 玩家附近纹理优先级倍数 |
| `r.Streaming.LimitPoolSizeToVRAM` | 0 | 限制池大小不超过 VRAM |
| `r.Streaming.FullyLoadUsedTextures` | 0 | 完全加载已使用纹理 |

**流送状态查看**：

```
stat Streaming        -- 查看整体流送统计
stat StreamingDetails -- 查看详细流送信息
```

**实战：诊断纹理模糊问题**

纹理模糊（Blurry Textures）是 PC 端最常见的显存相关问题。诊断流程：

```
步骤 1: stat Streaming
  → 检查 "Over Budget" 是否 > 0
  → 如果 Over Budget，说明流送池不够大

步骤 2: stat TextureGroup
  → 查看哪组纹理占用最多
  → 是否有不需要高分辨率的纹理组占用了过多空间

步骤 3: 检查 r.Streaming.PoolSize 设置
  → 对于 8GB VRAM 的 GPU，建议设置为 2048-3072
  → 对于 4GB VRAM 的 GPU，建议设置为 1024-1536

步骤 4: 验证修复
  → r.Streaming.PoolSize 2048
  → 等待几秒让纹理流送完成
  → 观察模糊纹理是否变清晰

常见原因：
  - PoolSize 设置过小
  - 场景中使用了过多 4K 纹理
  - Lightmap 分辨率设置过高
  - BoostPlayerTextures 值过大导致远处纹理被降级
```

### 29.6.2.3 Nanite 显存管理

Nanite 使用独立的流送系统管理其几何数据的显存。

**源码位置**：

```
Engine/Source/Runtime/Engine/Private/Rendering/NaniteStreamingManager.cpp
```

**关键 CVar 表**：

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Nanite.Streaming.StreamingPoolSize` | 512 | Nanite 流送池大小(MB)，不含 Root Pages |
| `r.Nanite.Streaming.MaxPendingPages` | 128 | 最大等待安装的页面数 |
| `r.Nanite.Streaming.MaxPageInstallsPerFrame` | 128 | 每帧最大页面安装数 |
| `r.Nanite.Streaming.NumInitialRootPages` | 2048 | 初始 Root Page 数量 |
| `r.Nanite.Streaming.NumInitialImposters` | 2048 | 初始 Imposter 数量 |
| `r.Nanite.Streaming.DynamicallyGrowAllocations` | 1 | 允许动态增长分配 |
| `r.Nanite.Streaming.BandwidthLimit` | -1.0 | 带宽限制(MB/s)，负值=无限 |
| `r.Nanite.Streaming.Async` | 1 | 异步流送（避免阻塞渲染线程） |
| `r.Nanite.Streaming.Imposters` | 1 | 启用 Imposter（远景优化） |

**注意事项**（来自源码注释）：

```
"Be careful with setting this close to the GPU resource size limit
(typically 2-4GB) as root pages are allocated from the same physical buffer."
```

Root Pages 和 Streaming Pages 共享同一个物理 Buffer。如果 StreamingPoolSize 设置过大，可能导致 Root Pages 分配失败。

**查看 Nanite 流送状态**：

```
stat NaniteStreaming
```

**实战：大场景 Nanite 显存预算调优**

```
场景规模        | 建议 StreamingPoolSize | 建议 NumInitialRootPages
小型(< 1km^2)  | 256-512 MB             | 1024
中型(1-4 km^2) | 512-1024 MB            | 2048
大型(> 4 km^2) | 1024-2048 MB           | 4096

调优步骤：
1. stat NaniteStreaming 观察 "Pages Streamed In/Out" 频率
2. 如果频繁 Stream In/Out（每帧 > 50 pages），增大 StreamingPoolSize
3. 如果 Root Pages 报满，增大 NumInitialRootPages
4. MaxPageInstallsPerFrame 影响流送时的 CPU/GPU 开销
   - 值太大：流送更快但单帧开销高
   - 值太小：流送慢但更平滑
   - 建议保持默认 128，仅在出现弹窗式加载时调整
```

### 29.6.2.4 Virtual Texture 显存管理

Virtual Texture (VT) 系统使用页面化的方式管理超大纹理，只将可见区域加载到显存。

**关键 CVar**：

| CVar | 说明 |
|------|------|
| `r.VT.PoolAutoGrow` | VT 页面池是否自动增长 |
| `r.VT.PoolSizeScale` | VT 池大小缩放系数 |
| `r.VT.MaxAnisotropy` | VT 最大各向异性过滤 |
| `r.VT.Borders` | VT 页面边界大小 |
| `r.VT.TileSize` | VT 页面尺寸 |

**查看 VT 状态**：

```
stat VTP       -- Virtual Texture Page 统计
stat VTMemory  -- Virtual Texture 内存统计
```

### 29.6.2.5 Render Target 内存

Render Target 是显存中的另一个大户，特别是在使用 Deferred Rendering + 后处理链时。

**关键 CVar**：

| CVar | 说明 |
|------|------|
| `r.SceneRenderTargetResizeMethod` | RT 分配策略：0=固定，1=扩展不缩小，2=动态 |
| `r.GBufferFormat` | GBuffer 格式（影响显存和带宽） |
| `r.MSAA.CompositingSampleCount` | MSAA 采样数（倍增 RT 内存） |

**GBuffer 格式对显存的影响**（以 1920x1080 为例）：

```
分辨率 1920x1080，不含 Depth：

GBuffer 组成（默认 Deferred）:
+-------------------+----------+-----------+
| Buffer            | 格式      | 大小/帧   |
+-------------------+----------+-----------+
| SceneColor        | RGBA16F  | ~16 MB    |
| GBufferA (Normal) | RGB10A2  | ~8 MB     |
| GBufferB (Metal)  | RGBA8    | ~8 MB     |
| GBufferC (BaseCol) | RGBA8   | ~8 MB     |
| GBufferD (Custom) | RGBA8    | ~8 MB     |
| SceneDepth        | D32F_S8  | ~8 MB     |
| Velocity          | RG16F    | ~8 MB     |
+-------------------+----------+-----------+
| 合计              |          | ~64 MB    |
+-------------------+----------+-----------+

4K 分辨率 (3840x2160):
以上数值 x4 = ~256 MB（仅 GBuffer，不含后处理）
```

**后处理 RT 优化**：

```
- 使用 r.ScreenPercentage 降低内部渲染分辨率
- Bloom / DOF / Motion Blur 可以在半分辨率执行
- TAA 的历史 Buffer 额外占用一个 SceneColor 大小的 RT
- Lumen 的 Screen Probe / Radiance Cache 占用额外 RT
```

### 29.6.2.6 显存优化技巧（PC）

**1. 纹理压缩格式选择**

PC 平台主要使用 BC (Block Compression) 系列格式：

```
+--------+----------+--------+------+---------------------------------+
| 格式    | 比率     | 质量   | Alpha | 适用场景                         |
+--------+----------+--------+------+---------------------------------+
| BC1    | 8:1      | 低     | 1-bit| 非透明/简单透明纹理               |
| BC3    | 4:1      | 中     | 8-bit| 带平滑 Alpha 的纹理              |
| BC4    | 2:1(单通道)| 中   | 无   | 灰度图/高度图/粗糙度              |
| BC5    | 2:1(双通道)| 中   | 无   | Normal Map（只需 RG 通道）        |
| BC6H   | 6:1      | 高     | 无   | HDR 纹理（HDRI/Lightmap）         |
| BC7    | 4:1      | 高     | 8-bit| 高质量 Color+Alpha（推荐默认）    |
+--------+----------+--------+------+---------------------------------+

优化建议：
  - Normal Map: 使用 BC5（比 BC7 更小，且 Normal Map 只需要两个通道）
  - 粗糙度/AO 单通道图: 使用 BC4
  - 普通 Color Map（无 Alpha）: BC1（最省）或 BC7（最优质量/大小比）
  - HDR 环境贴图: BC6H
  - 带 Alpha 的 UI 纹理: BC7
```

**2. Mip 级别控制**

```
// 全局限制纹理最大尺寸
r.MaxAnisotropy=8
r.Streaming.MaxLevelTextureSize=4096

// LODBias 降低特定纹理组的 Mip
r.Streaming.LODBias.World=0
r.Streaming.LODBias.Character=0
r.Streaming.LODBias.Weapon=-1        // 武器纹理可以更高分辨率
r.Streaming.LODBias.UI=0
```

**3. Nanite 替代传统 LOD**

```
传统 LOD 方案：
  LOD0: 100K 三角形 (全精度)
  LOD1: 50K 三角形
  LOD2: 10K 三角形
  LOD3: 2K 三角形
  → 所有 LOD 级别的 Mesh 数据都需要常驻显存

Nanite 方案：
  → 只有 Root Pages 常驻，其余按需流送
  → 显存占用可控（由 StreamingPoolSize 决定）
  → 无 LOD 弹跳
```

**4. PSO 缓存管理**

```
PSO (Pipeline State Object) 缓存文件位置:
{ProjectDir}/Saved/CollectedPSOs/

清理过时缓存：
  - 大版本更新后删除旧 PSO 缓存
  - 使用 r.ShaderPipelineCache.LogPSO=1 记录实际使用的 PSO
  - 裁剪未使用的 Shader Permutation

减少 Shader 变体：
  - 在 Project Settings 中关闭未使用的渲染功能
  - 使用 Material Quality Level 减少低端机材质复杂度
  - ShaderPermutation 插件分析未使用的变体
```

---

## 29.6.3 GPU 时间 Profile 工具

GPU 时间分析是优化渲染性能的核心。UE5 提供了从引擎内置到第三方工具的完整 GPU 性能分析方案。

### 29.6.3.1 ProfileGPU 命令

`ProfileGPU` 是 UE5 内置的 GPU 帧分析命令。

**使用方式**：

```
ProfileGPU        -- 在控制台执行，或按 Ctrl+Shift+, 快捷键
```

执行后会在日志中输出当前帧的 GPU 时间分解，同时弹出一个可视化窗口（编辑器模式下）。

**输出格式示例**：

```
  1.23ms   Scene (Total)
    0.15ms   PrePass DDM_AllOpaqueNoVelocity
    0.45ms   BasePass
      0.12ms   Opaque
      0.33ms   Masked
    0.08ms   ShadowDepths
    0.22ms   Lighting
      0.05ms   DirectLighting
      0.17ms   IndirectLighting (Lumen)
    0.03ms   HZB
    0.18ms   PostProcessing
      0.05ms   Bloom
      0.03ms   Tonemap
      0.08ms   TSR
    0.02ms   Translucency
```

**关键 CVar**：

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.ProfileGPU.Sort` | 0 | 排序方式：0=时间序, 1=按耗时, 2=按图元数, 3=按顶点数 |
| `r.ProfileGPU.Root` | - | 过滤根节点名称，只显示匹配的子树 |
| `r.ProfileGPU.ThresholdPercent` | - | 最小显示百分比阈值 |
| `r.ProfileGPU.ShowStats` | - | 显示 DrawCall/Dispatch 统计 |

**实战：定位 GPU 瓶颈 Pass**

```
步骤 1: ProfileGPU
  → 找到耗时最长的 Pass

步骤 2: 按 r.ProfileGPU.Sort 1 重新执行
  → 按耗时降序排列

步骤 3: 常见瓶颈分析

  BasePass 过慢:
  → DrawCall 过多? → stat SceneRendering 检查
  → Shader 过于复杂? → RenderDoc 分析
  → Over-shading? → 检查材质复杂度

  ShadowDepths 过慢:
  → 阴影分辨率过高? → r.Shadow.MaxResolution
  → 级联阴影层数过多? → r.Shadow.CSM.MaxCascades
  → 动态阴影对象过多? → 使用 Distance Field Shadows

  Lighting (Lumen) 过慢:
  → Lumen 质量过高? → r.Lumen.DiffuseIndirect.Allow
  → Screen Probe 分辨率? → r.Lumen.ScreenProbeGather.DownsampleFactor
  → 反射质量? → r.Lumen.Reflections.Allow

  PostProcessing 过慢:
  → TSR 开销大? → 考虑切换到 FXAA/TAA
  → DOF/MotionBlur? → 在低端配置中禁用
```

### 29.6.3.2 stat GPU

`stat GPU` 提供实时的 GPU 各 Pass 耗时监控。

```
stat GPU
```

**常见 Pass 列表及含义**：

```
+---------------------+------------------------------------------+
| Pass 名称            | 描述                                      |
+---------------------+------------------------------------------+
| BasePass            | 基础几何渲染（GBuffer 填充）                |
| ShadowDepths        | 阴影深度图渲染                             |
| Lighting            | 光照计算                                   |
| PostProcessing      | 后处理链                                   |
| Translucency        | 半透明渲染                                 |
| HZB                 | Hierarchical Z-Buffer 构建                |
| Lumen              | Lumen GI / 反射                           |
| Nanite              | Nanite 光栅化                             |
| NaniteDepth         | Nanite 深度渲染                            |
| VirtualShadowMap    | VSM 渲染                                  |
| Atmosphere          | 大气渲染                                   |
| VolumetricFog       | 体积雾                                     |
| ReflectionEnv       | 环境反射                                   |
| ScreenSpaceReflections | 屏幕空间反射                             |
| TSR                 | Temporal Super Resolution                 |
| GPUScene            | GPU Scene 更新                            |
+---------------------+------------------------------------------+
```

### 29.6.3.3 stat SceneRendering

```
stat SceneRendering
```

显示渲染场景的统计信息：

```
- Mesh Draw Calls: 总 DrawCall 数量
- Triangles Drawn: 绘制三角形总数
- Visible Static Mesh Elements: 可见静态网格元素数
- Visible Dynamic Primitives: 可见动态图元数
- Mesh Draw Command Memory: MeshDrawCommand 内存占用
```

**优化目标参考**：

```
60fps 目标下的参考上限：
  DrawCalls:     < 5000（理想 < 3000）
  Triangles:     < 10M（开启 Nanite 可更高）
  Visible Meshes: < 5000
```

### 29.6.3.4 RenderDoc 集成

UE5 内置了 RenderDoc 插件，支持在编辑器中直接捕获 GPU 帧。

**插件位置**：

```
Engine/Plugins/Developer/RenderDocPlugin/
```

**启用方法**：

```
1. 确保 RenderDoc 已安装
2. 在 Edit > Plugins 中启用 "RenderDoc" 插件
3. 编辑器工具栏出现 RenderDoc 捕获按钮
4. 或者使用控制台命令：renderdoc.CaptureFrame
```

**分析技巧**：

```
RenderDoc 帧捕获分析流程：

1. Event Browser:
   → 按 Pass 层级浏览所有 GPU 事件
   → 找到耗时最长的 DrawCall

2. Pipeline State:
   → 查看 Shader 输入输出
   → 检查 Render Target 绑定
   → 确认混合状态和深度测试设置

3. Mesh Viewer:
   → 查看单个 DrawCall 的顶点/索引数据
   → 确认 Overdraw 情况

4. Texture Viewer:
   → 查看每个 Render Target 的内容
   → 确认 GBuffer 数据正确性

5. Shader Debugger:
   → 逐像素调试 Shader 执行
   → 查看 Shader 中的临时变量值

实用技巧：
  - 使用 EID (Event ID) 范围过滤快速定位
  - 对比连续帧的 Pipeline State 变化
  - 使用 Overlay 功能可视化 Wireframe/Overdraw/Depth
```

### 29.6.3.5 Unreal Insights GPU Trace

Unreal Insights 的 GPU Trace 提供时间线级别的 GPU 性能分析。

**启用方法**：

```
-trace=gpu                    -- 只追踪 GPU
-trace=default,gpu            -- 追踪默认事件 + GPU
-trace=cpu,gpu                -- 追踪 CPU + GPU（推荐，可看到同步点）
```

**源码位置**：

```
Engine/Source/Runtime/RHI/Public/GpuProfilerTrace.h
Engine/Source/Runtime/RHI/Public/RHIBreadcrumbs.h
```

**在 Insights 中分析**：

```
+---------------------------------------------------------------+
|  Unreal Insights - GPU Timeline                                |
+---------------------------------------------------------------+
|                                                                 |
|  CPU Timeline:                                                  |
|  [Game Thread] [---Update---][--Tick--]                         |
|  [Render Thread] [---Visibility---][---Draw---]                |
|  [RHI Thread]    [---Submit---][---Present---]                 |
|                                                                 |
|  GPU Timeline:                                                  |
|  [BasePass     ][Shadow][Lighting   ][Post]                    |
|                                                                 |
|  关键分析点：                                                    |
|  1. CPU 和 GPU 的重叠程度（Pipeline 效率）                       |
|  2. GPU Bubble（GPU 等待 CPU 提交命令的空闲时间）                 |
|  3. 各 Pass 的绝对耗时和占比                                     |
|                                                                 |
+---------------------------------------------------------------+
```

### 29.6.3.6 NVIDIA Nsight / AMD RGP / PIX 集成

**NVIDIA Nsight Graphics**

```
使用方式：
1. 安装 Nsight Graphics
2. 在 Nsight 中启动 UE5 编辑器或 Game
3. 使用 Nsight 的 Frame Capture 功能
4. 分析 GPU Trace / Shader Profiler / Range Profiler

优势：
  - Warp/Thread 级别的 Shader 执行分析
  - GPU 硬件计数器（Occupancy / Cache Hit Rate 等）
  - Memory 带宽分析
```

**AMD Radeon GPU Profiler (RGP)**

```
使用方式：
1. 安装 Radeon Developer Tool Suite
2. 通过 Radeon Developer Panel 连接到运行中的 UE5
3. 捕获帧并在 RGP 中分析

优势：
  - AMD GPU 硬件级别的 Wavefront 分析
  - Cache 命中率统计
  - 异步计算（Async Compute）可视化
```

**PIX on Windows（D3D12）**

```
启用自动捕获：
r.D3D12.AutoPixCapture=1

或通过编程方式：
// 在代码中插入 PIX 标记
#include "pix3.h"
PIXBeginEvent(CommandList, PIX_COLOR(255,0,0), "MyPass");
// ... 渲染代码 ...
PIXEndEvent(CommandList);

UE5 自动为所有 RDG Pass 添加了 PIX 标记。
```

### 29.6.3.7 GPU Crash 调试

当 GPU 崩溃（Device Removed / TDR）时，常规调试手段无法获取有用信息。UE5 集成了多种 GPU Crash 调试工具。

**源码位置**：

```
Engine/Source/Runtime/RHI/Public/RHIBreadcrumbs.h
Engine/Source/Runtime/RHICore/Public/RHICoreNvidiaAftermath.h
Engine/Source/Runtime/RHICore/Public/RHICoreIntelBreadcrumbs.h
```

**GPU Breadcrumbs 系统**

```cpp
// RHIBreadcrumbs.h
// Breadcrumbs 基础设施的编译开关
#define WITH_RHI_BREADCRUMBS (UE_BUILD_DEBUG || UE_BUILD_DEVELOPMENT || WITH_PROFILEGPU || ...)
#define WITH_RHI_BREADCRUMBS_FULL (WITH_RHI_BREADCRUMBS && (...))

// FRHIBreadcrumbData_Location 记录每个 GPU 命令的源码位置
struct FRHIBreadcrumbData_Location
{
    ANSICHAR const* File;  // 源文件名
    uint32 Line;           // 行号
};
```

**主要 CVar**：

| CVar | 说明 |
|------|------|
| `r.GPUCrashDebugging` | GPU Crash 调试主开关 |
| `r.GPUCrashDebugging.Aftermath` | 启用 NVIDIA Aftermath |
| `r.GPUCrashDebugging.Aftermath.Callstack` | Aftermath 调用栈追踪 |
| `r.GPUCrashDebugging.Aftermath.Markers` | Aftermath 标记 |
| `r.GPUCrashDebugging.Aftermath.Tracking` | Aftermath 资源追踪 |

**NVIDIA Aftermath**（来自 `RHICoreNvidiaAftermath.h`）：

```
NVIDIA Aftermath 可以在 GPU Crash 后：
  1. 报告最后执行成功的 GPU 命令（通过 Breadcrumb 标记）
  2. 报告导致 Crash 的 Shader 信息
  3. 提供 GPU 状态快照

启用方式：
  -gpucrashdebugging
  或在 DefaultEngine.ini 中设置：
  [/Script/Engine.RendererSettings]
  r.GPUCrashDebugging=1
```

**GPU Crash 诊断流程**：

```
1. 启用 GPU Crash Debugging:
   启动参数加入 -gpucrashdebugging

2. 重现 Crash

3. 查看输出日志:
   → "GPU Crashed at breadcrumb: XXX"
   → 最后成功的 Pass 名称
   → 可能导致问题的 Shader

4. 常见 GPU Crash 原因:
   → 无限循环 Shader（TDR 超时）
   → 访问已释放的 GPU 资源
   → Buffer Overflow（超出 SRV/UAV 边界）
   → D3D12 Resource State 转换错误
```

---

## 29.6.4 CPU Profile 工具

### 29.6.4.1 stat unit / stat unitgraph

`stat unit` 是最基础也最重要的性能诊断命令，一眼判断瓶颈在哪个线程。

```
stat unit         -- 显示各线程帧时间
stat unitgraph    -- 显示帧时间图表
```

**输出解读**：

```
+--------------------------------------------+
| stat unit 输出                              |
+--------------------------------------------+
| Frame:   16.67 ms    (60 fps)              |
| Game:    4.20 ms     ← Game Thread         |
| Draw:    3.50 ms     ← Render Thread       |
| RHI:     1.20 ms     ← RHI Thread          |
| GPU:     12.80 ms    ← GPU 时间             |
| RHIT:    0.80 ms     ← RHI Thread idle     |
| DynRes:  100%        ← 动态分辨率比例        |
+--------------------------------------------+

瓶颈判断规则：
  Frame 时间 ≈ max(Game, Draw, GPU)

  如果 Game 最大  → CPU Game Thread 瓶颈
  如果 Draw 最大  → CPU Render Thread 瓶颈
  如果 GPU 最大   → GPU 瓶颈
  如果都很大      → 全面瓶颈，需要综合优化
```

### 29.6.4.2 Unreal Insights CPU Trace

Unreal Insights 是 UE5 最强大的 CPU 性能分析工具。

**启用方法**：

```
-trace=cpu                      -- 追踪 CPU 事件
-trace=default                  -- 追踪默认事件集（包含 CPU）
-trace=cpu,gpu,memory           -- 追踪 CPU + GPU + 内存
-tracehost=127.0.0.1            -- 实时发送到 Insights 工具
-tracefile=MyTrace.utrace        -- 保存到文件
```

**分析流程**：

```
1. 打开 Unreal Insights 工具
   → {Engine}/Binaries/Win64/UnrealInsights.exe

2. 加载 .utrace 文件或连接到实时会话

3. Timing View:
   → 时间线显示所有线程的活动
   → 鼠标框选放大到感兴趣的帧

4. 分析慢帧:
   → 找到超过预算的帧
   → 展开线程查看函数调用层级
   → 找到耗时最长的函数

5. 聚合分析:
   → Timers Panel 按总耗时排序
   → 找出累计耗时最多的函数
   → 区分 Inclusive Time（包含子调用）和 Exclusive Time（自身耗时）

6. 多线程分析:
   → 检查线程间的依赖等待
   → 查找 Lock Contention（锁竞争）
   → 确认 Task Graph 任务分布是否均匀
```

### 29.6.4.3 CSV Profiler

CSV Profiler 适合长时间运行的自动化性能测试，输出结构化数据便于分析趋势。

**使用方式**：

```
// 控制台命令
csvprofile start              -- 开始记录
csvprofile stop               -- 停止记录

// 命令行参数
-csvGPU                       -- 记录 GPU 数据到 CSV
-csvNoProcessing              -- 跳过后处理直接输出原始数据

// 带时间限制
csvprofile start duration=60  -- 记录 60 秒
```

**输出位置**：

```
{ProjectDir}/Saved/Profiling/CSV/
文件名格式: {Date}_{Time}_{MapName}.csv
```

**CSV 分析**：

```
CSV 数据可以直接导入 Excel/Python 进行分析：

import pandas as pd
df = pd.read_csv('profile.csv')

# 找出平均帧时间
print(df['FrameTime'].mean())

# 找出 99th percentile 帧时间
print(df['FrameTime'].quantile(0.99))

# 绘制帧时间曲线
df['FrameTime'].plot()
```

**批量性能测试脚本**：

```
// 在自动化脚本中使用
-ExecCmds="csvprofile start,Delay 300,csvprofile stop,quit"
-Unattended -nosound -windowed -resx=1920 -resy=1080
```

### 29.6.4.4 外部 CPU Profiler

UE5 支持多种外部 CPU Profiler 的集成。

**Superluminal**

```
集成方式：
  - UE5 引擎内置了 Superluminal 外部 Profiler 支持
  - 启动游戏后在 Superluminal 中 Attach 到进程
  - UE5 的 SCOPED_NAMED_EVENT 和 stat 宏会自动转为 Superluminal 标记

优势：
  - 极低采样开销
  - 支持 Wait 分析（线程等待可视化）
  - 系统级上下文切换追踪
```

**Intel VTune**

```
集成方式：
  - UE5 支持 VTune 的 ITT API
  - 通过 VTune 启动或 Attach UE5 进程

优势：
  - CPU 微架构级分析（Cache Miss / Branch Misprediction）
  - 适合优化 CPU 密集型代码
  - 支持 GPU Offload 分析
```

**FramePro**

```
集成方式：
  - 通过 FramePro 插件集成
  - 低开销的实时性能监控

优势：
  - 游戏专用设计
  - 支持自定义计数器
  - 实时网络连接
```

---

## 29.6.5 动态分辨率与性能缩放

### 29.6.5.1 Dynamic Resolution

Dynamic Resolution 允许引擎根据 GPU 负载自动调整渲染分辨率，维持目标帧率。

**源码位置**：

```
Engine/Source/Runtime/Engine/Public/DynamicResolutionState.h
Engine/Source/Runtime/Engine/Public/DynamicResolutionProxy.h
```

**IDynamicResolutionState 接口**：

```cpp
// DynamicResolutionState.h
class IDynamicResolutionState
{
public:
    virtual void ResetHistory() = 0;
    virtual bool IsSupported() const = 0;
    virtual void SetupMainViewFamily(FSceneViewFamily& ViewFamily) = 0;
    virtual void SetTemporalUpscaler(const ITemporalUpscaler* InTemporalUpscaler) = 0;

protected:
    virtual DynamicRenderScaling::TMap<float> GetResolutionFractionsApproximation() const = 0;
    virtual DynamicRenderScaling::TMap<float> GetResolutionFractionsUpperBound() const = 0;
    virtual void SetEnabled(bool bEnable) = 0;
    virtual bool IsEnabled() const = 0;
    virtual void ProcessEvent(EDynamicResolutionStateEvent Event) = 0;
};
```

**关键 CVar**：

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.DynamicRes.OperationMode` | 0 | 0=关闭, 1=基于游戏用户设定, 2=基于 Heuristic |
| `r.DynamicRes.FrameTimeBudget` | 33.3 | GPU 帧时间预算(ms)，超过则降低分辨率 |
| `r.DynamicRes.MinResolution` | 50 | 最低分辨率百分比 |
| `r.DynamicRes.MaxResolution` | 100 | 最高分辨率百分比 |
| `r.DynamicRes.ChangePercentageThreshold` | 2 | 变化阈值百分比（避免频繁微调） |
| `r.ScreenPercentage` | 100 | 基础屏幕百分比（Static Resolution Scale） |
| `r.DynamicRes.IncreaseBudget` | - | 分辨率上升的宽松度 |
| `r.DynamicRes.DecreaseBudget` | - | 分辨率下降的激进度 |

**实战：不同场景配置**

```
配置示例 - 60fps 目标：
  r.DynamicRes.OperationMode=1
  r.DynamicRes.FrameTimeBudget=16.0
  r.DynamicRes.MinResolution=67       -- 最低约 67%（视觉可接受下限）
  r.DynamicRes.MaxResolution=100
  r.ScreenPercentage=100

配置示例 - 30fps 目标（高质量模式）：
  r.DynamicRes.OperationMode=1
  r.DynamicRes.FrameTimeBudget=33.0
  r.DynamicRes.MinResolution=80
  r.DynamicRes.MaxResolution=100
  r.ScreenPercentage=100

配置示例 - 搭配 TSR/DLSS 使用：
  r.DynamicRes.OperationMode=1
  r.DynamicRes.FrameTimeBudget=16.0
  r.DynamicRes.MinResolution=50       -- TSR/DLSS 可以从更低分辨率超采样
  r.DynamicRes.MaxResolution=100
  r.ScreenPercentage=100

注意：TSR/DLSS/FSR 等 Temporal Upscaler 的存在使得更低的 MinResolution
成为可能，因为它们能从低分辨率重建出高质量图像。
```

### 29.6.5.2 Scalability Settings

UE5 的 Scalability 系统提供了预设的质量等级，适用于不同硬件配置。

**核心 CVar**：

```
+-----------------------------------+------+------+------+------+------+
| CVar                              | Low  | Med  | High | Epic | Cine |
+-----------------------------------+------+------+------+------+------+
| sg.ResolutionQuality              |   0  |   1  |   2  |   3  |   4  |
| sg.ViewDistanceQuality            |   0  |   1  |   2  |   3  |   4  |
| sg.AntiAliasingQuality            |   0  |   1  |   2  |   3  |   4  |
| sg.ShadowQuality                  |   0  |   1  |   2  |   3  |   4  |
| sg.GlobalIlluminationQuality      |   0  |   1  |   2  |   3  |   4  |
| sg.ReflectionQuality              |   0  |   1  |   2  |   3  |   4  |
| sg.PostProcessQuality             |   0  |   1  |   2  |   3  |   4  |
| sg.TextureQuality                 |   0  |   1  |   2  |   3  |   4  |
| sg.EffectsQuality                 |   0  |   1  |   2  |   3  |   4  |
| sg.FoliageQuality                 |   0  |   1  |   2  |   3  |   4  |
| sg.ShadingQuality                 |   0  |   1  |   2  |   3  |   4  |
+-----------------------------------+------+------+------+------+------+
```

**Scalability 配置文件**：

```
配置文件位置：
  Engine/Config/BaseScalability.ini          -- 引擎默认
  {Project}/Config/DefaultScalability.ini    -- 项目覆盖

格式示例：
[ShadowQuality@0]                ; Low
r.Shadow.MaxResolution=512
r.Shadow.CSM.MaxCascades=1
r.Shadow.RadiusThreshold=0.06

[ShadowQuality@3]                ; Epic
r.Shadow.MaxResolution=2048
r.Shadow.CSM.MaxCascades=10
r.Shadow.RadiusThreshold=0.01
```

**自定义 Scalability Group**：

```ini
; 在 DefaultScalability.ini 中添加自定义分组
[MyCustomQuality@0]
r.MyCustom.FeatureLevel=0
r.MyCustom.DetailLevel=0

[MyCustomQuality@3]
r.MyCustom.FeatureLevel=3
r.MyCustom.DetailLevel=3
```

**Scalability 运行时控制**：

```cpp
// C++ 中设置质量等级
UGameUserSettings* Settings = GEngine->GetGameUserSettings();
Settings->SetShadowQuality(3);  // Epic
Settings->ApplySettings(true);

// Blueprint 中
Set Shadow Quality → 3
Apply Settings
```

---

## 29.6.6 常见 PC 性能问题诊断流程

以下是一个完整的 PC 端性能诊断决策流程：

```
                        +-----------------------+
                        |    stat unit          |
                        |    查看帧时间          |
                        +-----------+-----------+
                                    |
                    +---------------+---------------+
                    |               |               |
              Frame > Budget?   哪个最大?       全部都大?
                    |               |               |
                   Yes         +----+----+     综合优化
                    |          |    |    |
                    v          v    v    v
              +----------+ +------+ +--------+ +--------+
              | 帧率正常  | | Game | | Draw   | | GPU    |
              | 无需优化  | | 最大  | | 最大    | | 最大   |
              +----------+ +--+---+ +---+----+ +---+----+
                              |         |          |
                              v         v          v
                     +--------+---+ +---+------+ +-+--------+
                     | CPU Game   | | CPU Render| | GPU      |
                     | 瓶颈       | | 瓶颈      | | 瓶颈     |
                     +-----+------+ +----+-----+ +----+-----+
                           |              |            |
                           v              v            v
              +------------+--+  +--------+---+ +-----+--------+
              | Insights      |  | stat Scene |  | ProfileGPU  |
              | CPU Trace     |  | Rendering  |  | stat GPU    |
              | 定位热点函数    |  | DrawCall   |  | 定位热点    |
              +-------+-------+  | 数量分析    |  | Pass       |
                      |          +------+------+  +------+-----+
                      |                 |                |
                      v                 v                v
              +-------+-------+ +------+------+ +-------+------+
              | 常见原因：     | | 常见原因：   | | 常见原因：    |
              | - Tick 过重    | | - DrawCall多| | - 纹理/Shader|
              | - 物理模拟多   | | - 可见性慢   | |   过于复杂   |
              | - AI 寻路重    | | - 动态对象多 | | - 阴影分辨率高|
              | - BP 逻辑多    | | - Occlusion | | - Lumen 质量 |
              | - GC 停顿     | |   查询慢    | | - 后处理过重  |
              +---------------+ +-------------+ | - Over-shading|
                                                +--------------+

                        +---------------------+
                        |  内存/显存问题诊断    |
                        +----------+----------+
                                   |
                    +--------------+--------------+
                    |                             |
                    v                             v
            +-------+--------+          +---------+--------+
            | 内存(RAM)问题    |          | 显存(VRAM)问题    |
            +-------+--------+          +---------+--------+
                    |                             |
                    v                             v
            +-------+--------+          +---------+--------+
            | stat LLM       |          | stat RHI         |
            | memreport -full|          | stat TextureGroup|
            | obj list       |          | stat D3DMemory   |
            +-------+--------+          +---------+--------+
                    |                             |
                    v                             v
            +-------+--------+          +---------+--------+
            | 定位大户分类    |          | 定位大户类型      |
            | Textures?      |          | 纹理/RT/Buffer?  |
            | UObject?       |          | Nanite Pool?     |
            | Audio?         |          | VT Pages?        |
            | Navigation?    |          | PSO Cache?       |
            +-------+--------+          +---------+--------+
                    |                             |
                    v                             v
            +-------+--------+          +---------+--------+
            | 针对性优化：    |          | 针对性优化：       |
            | - 资产软引用   |          | - 纹理压缩格式   |
            | - UObject 数量 |          | - Streaming Pool |
            | - 容器 Shrink  |          | - RT 分辨率      |
            | - Mip 策略     |          | - Shader 变体裁剪|
            +----------------+          +------------------+
```

### 29.6.6.1 完整诊断 Checklist

以下是一份可直接使用的诊断清单：

```
[ ] 1. 基础信息收集
    [ ] stat unit — 记录 Game/Draw/GPU/Frame 时间
    [ ] stat fps — 确认帧率
    [ ] stat unitgraph — 观察帧时间波动

[ ] 2. GPU 分析（如果 GPU 瓶颈）
    [ ] ProfileGPU — 获取 Pass 分解
    [ ] stat GPU — 实时监控
    [ ] stat SceneRendering — DrawCall/Triangle 数量
    [ ] RenderDoc 帧捕获（如需深入分析）
    [ ] 检查 r.ScreenPercentage / Dynamic Resolution 设置

[ ] 3. CPU 分析（如果 Game/Draw 瓶颈）
    [ ] Unreal Insights -trace=cpu — 时间线分析
    [ ] stat Game — Game Thread 统计
    [ ] stat Anim — 动画系统开销
    [ ] stat Physics — 物理系统开销
    [ ] stat AI — AI 系统开销

[ ] 4. 内存分析
    [ ] stat LLM — LLM 分类统计
    [ ] memreport -full — 完整内存快照
    [ ] obj list — UObject 统计
    [ ] Insights -trace=memory — 内存时间线

[ ] 5. 显存分析
    [ ] stat RHI — GPU 资源统计
    [ ] stat TextureGroup — 纹理分组统计
    [ ] stat D3DMemory — D3D 显存预算
    [ ] stat Streaming — 纹理流送状态
    [ ] stat NaniteStreaming — Nanite 流送状态

[ ] 6. 优化验证
    [ ] 修改后重新 stat unit 对比
    [ ] CSV Profiler 长时间运行验证稳定性
    [ ] 不同硬件配置验证 Scalability 设置
```

### 29.6.6.2 性能预算参考

以下是 PC 端 60fps / 30fps 目标下的参考预算：

```
+----------------------------+-------------+-------------+
| 指标                        | 60fps 预算   | 30fps 预算  |
+----------------------------+-------------+-------------+
| Frame Time (total)         | < 16.67 ms  | < 33.33 ms  |
| Game Thread                | < 10.0 ms   | < 20.0 ms   |
| Render Thread              | < 10.0 ms   | < 20.0 ms   |
| GPU Time                   | < 14.0 ms   | < 30.0 ms   |
| DrawCalls                  | < 3000      | < 5000      |
| Triangles                  | < 5M        | < 10M       |
|   (Nanite 场景)            | 无硬限制     | 无硬限制     |
| RAM Usage                  | < 4 GB      | < 4 GB      |
| VRAM Usage                 | < 4 GB(8GB) | < 6 GB(8GB) |
| Texture Streaming Pool     | 2048 MB     | 3072 MB     |
| Nanite Streaming Pool      | 512 MB      | 1024 MB     |
+----------------------------+-------------+-------------+

注意：以上为参考值，实际预算需根据目标硬件和游戏类型调整。
```

### 29.6.6.3 常见陷阱与最佳实践

**1. Editor vs Standalone 性能差异**

```
编辑器中运行（PIE）的性能数据不可靠！常见差异：
  - Editor UI 占用 GPU 和 CPU 时间
  - Editor 保持加载大量未使用资产
  - Editor 的内存统计包含编辑器自身开销
  - Shader 编译在 Editor 中会导致卡顿

最佳实践：
  - 性能测试必须在 Standalone Game 模式下进行
  - 使用 -game 参数直接启动游戏模式
  - 或使用 Development Build 打包后测试
```

**2. Debug vs Development vs Shipping 差异**

```
Debug:       极慢（不做代码优化），仅用于调试逻辑
Development: 较快（有优化），保留调试工具，日常开发用
Test:        快（接近 Shipping），保留部分诊断工具
Shipping:    最快，移除所有调试代码和工具

性能测试应在 Development 或 Test 配置下进行。
Shipping 性能为最终产品性能。
```

**3. GPU Driver 注意事项**

```
PC 端独有的问题：
  - 不同 GPU 驱动版本可能导致性能差异 10-20%
  - NVIDIA / AMD / Intel 的驱动优化路径不同
  - 某些 CVar 在特定驱动下可能无效或行为不同
  - D3D11 和 D3D12 的性能特性完全不同

最佳实践：
  - 同时在 NVIDIA 和 AMD GPU 上测试
  - 记录驱动版本号
  - D3D12 下使用 -d3d12 参数
  - 关注 GPU Vendor 特定的优化 CVar
```

**4. 多显示器与窗口模式**

```
窗口模式对性能的影响：
  - Fullscreen Exclusive: 最佳性能，独占 GPU 输出
  - Windowed Fullscreen: 经过 DWM 合成，有额外开销
  - Windowed: 最差性能，受 DWM 和其他窗口影响

CVar 控制：
  r.FullScreenMode=0   -- Fullscreen
  r.FullScreenMode=1   -- Windowed Fullscreen
  r.FullScreenMode=2   -- Windowed

多显示器：
  - 编辑器在多显示器上会占用更多 GPU 资源
  - 性能测试时建议关闭额外显示器上的内容
```

---

## 29.6.7 实用命令速查表

最后，提供一份 PC 端 Profile 常用命令的快速参考表：

```
+================================+=============================================+
| 命令                            | 用途                                        |
+================================+=============================================+
| 帧率与线程                                                                    |
+--------------------------------+---------------------------------------------+
| stat unit                      | 查看各线程帧时间                              |
| stat unitgraph                 | 帧时间图表                                   |
| stat fps                       | 显示 FPS                                    |
+--------------------------------+---------------------------------------------+
| GPU 分析                                                                      |
+--------------------------------+---------------------------------------------+
| ProfileGPU                     | GPU 帧时间分解                               |
| stat GPU                       | GPU Pass 实时耗时                            |
| stat SceneRendering            | DrawCall / Triangle 统计                    |
| renderdoc.CaptureFrame         | RenderDoc 帧捕获                            |
+--------------------------------+---------------------------------------------+
| 内存分析                                                                      |
+--------------------------------+---------------------------------------------+
| stat LLM                       | LLM 内存分类摘要                             |
| stat LLMFULL                   | LLM 完整标签列表                             |
| stat LLMAssets                 | LLM 资产级别追踪                             |
| memreport -full                | 完整内存报告（写入文件）                       |
| obj list                       | UObject 统计                                |
| obj list Class=Texture2D       | 特定类型 UObject 统计                        |
+--------------------------------+---------------------------------------------+
| 显存分析                                                                      |
+--------------------------------+---------------------------------------------+
| stat RHI                       | GPU 资源显存统计                              |
| stat TextureGroup              | 纹理分组显存统计                              |
| stat D3DMemory                 | D3D 显存预算统计                              |
| stat Streaming                 | 纹理流送状态                                 |
| stat NaniteStreaming           | Nanite 流送状态                              |
| stat VTP                       | Virtual Texture Page 统计                   |
+--------------------------------+---------------------------------------------+
| CPU 分析                                                                      |
+--------------------------------+---------------------------------------------+
| stat Game                      | Game Thread 统计                            |
| stat Anim                      | 动画系统统计                                 |
| stat Physics                   | 物理系统统计                                 |
| stat AI                        | AI 系统统计                                  |
| csvprofile start/stop          | CSV Profiler 录制                           |
+--------------------------------+---------------------------------------------+
| 启动参数                                                                      |
+--------------------------------+---------------------------------------------+
| -llm                           | 启用 LLM 追踪                               |
| -llmtagsets=assets             | 启用资产标签                                 |
| -trace=cpu                     | Insights CPU 追踪                           |
| -trace=gpu                     | Insights GPU 追踪                           |
| -trace=memory                  | Insights 内存追踪                            |
| -trace=default,gpu,memory      | 完整追踪                                     |
| -stompmalloc                   | 启用内存越界检测                              |
| -stomp2malloc                  | 启用改进版越界检测（Editor + Windows）         |
| -doublefreefindermalloc        | 启用双重释放检测                              |
| -gpucrashdebugging             | 启用 GPU Crash 调试                         |
| -d3d12                         | 强制使用 D3D12                              |
+================================+=============================================+
```

---

## 小结

PC 端的 Profile 和优化是一项系统工程。核心思路可以概括为：

1. **先定位瓶颈维度**：通过 `stat unit` 判断是 CPU Game Thread、CPU Render Thread、还是 GPU 瓶颈
2. **再定位具体热点**：使用对应工具（Insights CPU Trace / ProfileGPU / stat RHI 等）找到具体的热点函数或 Pass
3. **针对性优化**：根据热点类型选择对应的优化策略
4. **验证效果**：优化后重新 Profile 确认效果，避免引入新问题
5. **建立预算体系**：为不同质量等级建立明确的性能预算，通过 Scalability 系统自动适配

PC 平台的优势在于工具生态丰富（RenderDoc / Nsight / RGP / PIX / Superluminal / VTune 等），充分利用这些工具可以大幅提升优化效率。同时，PC 硬件配置差异大的特点要求我们必须建立完善的 Scalability 体系，确保在不同配置下都能提供良好的体验。
