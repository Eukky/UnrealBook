# 第29.7节 移动端 Profile 技巧与优化实践

> **摘要**：移动端（iOS / Android）的性能优化与 PC 有本质差异。Tile-Based GPU 架构、统一内存（UMA）、有限的带宽与功耗预算，使得移动端的瓶颈分布和优化策略与桌面平台截然不同。本节基于 UE5 源码，系统讲解移动端专用的 Memory、VRAM、Bandwidth 和 GPU Time 的 Profile 工具与优化技巧，并给出一套可落地的检查清单。

---

## 29.7.1 移动端性能特点与瓶颈分析

### 移动端 GPU 架构差异

移动端 GPU 几乎全部采用 **Tile-Based Deferred Rendering (TBDR)** 架构，这是理解一切移动端优化的基础。

#### TBDR 架构核心原理

```
PC (Immediate Mode Renderer):
  顶点处理 → 光栅化 → 逐像素着色 → 写入 Framebuffer（显存）
  每个三角形独立处理，直接读写显存

Mobile (Tile-Based Deferred Rendering):
  Pass 1 - Tiling:   顶点处理 → 生成 Tile 列表（记录哪些三角形影响哪个 Tile）
  Pass 2 - Rendering: 逐 Tile 加载到 On-Chip Memory → 光栅化 + 着色 → 写回主存
```

三大移动 GPU 厂商的 Tile 实现：

| GPU 厂商 | 代表型号 | Tile 大小 | 特点 |
|----------|---------|----------|------|
| **Qualcomm Adreno** | Adreno 730/740/750 | 可变（通常 256x256） | FlexRender 混合模式，支持 Direct Rendering 回退 |
| **ARM Mali** | Mali-G78/G710/G720 | 16x16 像素 | 经典 TBDR，Transaction Elimination 检测未变化 Tile |
| **Apple GPU (PowerVR 衍生)** | A15/A16/A17 Pro/M1/M2 | 32x32 像素 | 最激进的 TBDR，Hidden Surface Removal (HSR) 硬件级消除 Overdraw |

#### On-Chip Tile Memory vs 主存带宽

TBDR 的核心优势在于 **On-Chip Tile Memory**：

- **On-Chip Memory 带宽**：数百 GB/s（片上 SRAM，零延迟）
- **主存（DRAM）带宽**：25-50 GB/s（移动端 LPDDR5）
- 差距约 **10-20 倍**

当渲染操作能在 Tile 内完成（不需要写回主存再读取），性能大幅提升。反之，如果一个 Pass 的输出必须写回主存、再由下一个 Pass 读取（称为 **Resolve**），就会消耗大量带宽。

> **关键结论**：带宽是移动端首要瓶颈，而非 ALU 计算能力。

#### 与 PC Immediate Mode Renderer 的核心区别

| 维度 | PC (IMR) | 移动 (TBDR) |
|------|----------|-------------|
| 渲染流程 | 逐三角形即时渲染 | 两阶段：先 Tiling，再逐 Tile 渲染 |
| 主要瓶颈 | ALU、显存带宽（但带宽充裕） | DRAM 带宽、Tile 内存大小 |
| Overdraw 处理 | 依赖 Early-Z（软件排序） | HSR 硬件级消除（Apple）/ Early-Z |
| Render Target 切换 | 相对低代价 | 高代价（需要 Resolve 整个 Framebuffer） |
| Depth Prepass | 通常有益 | TBDR 的 HSR 已优化，可能不需要 |
| 多 Pass 渲染 | 常见模式 | 应尽量合并为 Subpass |

#### 移动端 GPU 典型性能指标

以 2024 年主流旗舰 SoC 为参考：

```
Qualcomm Snapdragon 8 Gen 3 (Adreno 750):
  - 像素填充率: ~16 GPixel/s
  - 三角形吞吐: ~4 GTri/s
  - 内存带宽: 51.2 GB/s (LPDDR5X)
  - FP32: 4.0 TFLOPS

Apple A17 Pro:
  - 像素填充率: ~24 GPixel/s
  - 三角形吞吐: ~6 GTri/s
  - 内存带宽: 34.1 GB/s (LPDDR5)
  - FP32: 2.15 TFLOPS

Samsung Exynos 2400 (Mali-G720 MC12):
  - 像素填充率: ~12 GPixel/s
  - 三角形吞吐: ~3 GTri/s
  - 内存带宽: 51.2 GB/s (LPDDR5X)
```

注意：尽管 Apple GPU 的内存带宽数值最低，但其 TBDR 实现最为高效，实际可用带宽利用率最高。

### 移动端内存架构

#### 统一内存架构（UMA）

移动端采用 **Unified Memory Architecture (UMA)**，CPU 与 GPU 共享同一块物理内存。这意味着：

1. **没有独立显存**：GPU 纹理、Buffer 等直接分配在系统内存中
2. **无需 CPU↔GPU 拷贝**：共享地址空间，但仍需同步
3. **总内存预算 = CPU + GPU**：二者竞争同一资源池

```
PC 架构:
  CPU ─── 系统内存 (16-64 GB DDR5)
  GPU ─── 独立显存 (8-24 GB GDDR6X)

移动端 UMA 架构:
  CPU ┐
      ├── 共享内存 (4-8 GB LPDDR5)
  GPU ┘
```

#### iOS 内存压力系统

iOS 使用 **Jetsam** 机制管理内存压力：

```
Memory Warning Level:
  Level 0: 正常
  Level 1: 低内存警告 → 应用收到 UIApplicationDidReceiveMemoryWarningNotification
  Level 2: 关键级别 → 系统开始杀后台进程
  Level 3: 临界级别 → 可能杀前台应用

iOS 内存限制（近似值，因设备而异）:
  iPhone 13 (4GB 总内存): 应用可用约 1.4-1.8 GB
  iPhone 14 Pro (6GB 总内存): 应用可用约 2.8-3.5 GB
  iPhone 15 Pro (8GB 总内存): 应用可用约 3.5-4.5 GB
  iPad Pro M2 (8/16GB): 应用可用约 5-6 GB
```

iOS 对内存超限采取强杀策略（OOM Kill），没有 Swap 机制。一旦超出 Jetsam 阈值，应用立即被终止。

#### Android 内存管理

Android 使用 **Low Memory Killer (LMK)** 或 **lmkd** 守护进程：

```
内存管理层级:
  /proc/meminfo          → 系统整体内存信息
  /proc/<pid>/status     → 进程 VmRSS / VmSize
  dumpsys meminfo        → 进程详细内存分解
  dumpsys procstats      → 长期内存统计

Android 内存预算（经验值）:
  低端设备 (3-4 GB): 应用目标 < 800 MB
  中端设备 (6 GB):   应用目标 < 1.2 GB
  高端设备 (8-12 GB): 应用目标 < 2.0 GB
```

Android 有 zRAM 压缩和 Swap 机制，但频繁触发会导致严重卡顿。

#### 典型内存预算建议

```
+------------------+----------+-----------+-----------+
| 类别             | 低端设备 | 中端设备  | 高端设备  |
+------------------+----------+-----------+-----------+
| 纹理 (Textures)  | 200 MB   | 400 MB    | 600 MB    |
| Mesh 数据         | 80 MB    | 150 MB    | 250 MB    |
| 动画数据          | 30 MB    | 60 MB     | 100 MB    |
| 音频数据          | 20 MB    | 40 MB     | 60 MB     |
| Shader / PSO      | 30 MB    | 50 MB     | 80 MB     |
| UI                | 30 MB    | 50 MB     | 80 MB     |
| 引擎 + 框架开销   | 150 MB   | 200 MB    | 250 MB    |
| GC / UObject      | 60 MB    | 80 MB     | 120 MB    |
| 其他 / 余量       | 100 MB   | 170 MB    | 260 MB    |
+------------------+----------+-----------+-----------+
| 总计             | ~700 MB  | ~1.2 GB   | ~1.8 GB   |
+------------------+----------+-----------+-----------+
```

---

## 29.7.2 移动端内存 Profile 工具

### UE 内置工具

#### `stat LLM` — Low Level Memory Tracker

`stat LLM` 在移动端同样适用，且是最重要的内存分析工具。它按 Tag 分类统计所有内存分配：

```cpp
// 通用 LLM Tags（所有平台通用）
// Engine/Source/Runtime/Core/Public/HAL/LowLevelMemTracker.h
ELLMTag::Textures
ELLMTag::Meshes
ELLMTag::Audio
ELLMTag::Animation
ELLMTag::Shaders
ELLMTag::RenderTargets
ELLMTag::PSO
// ... 等等
```

在移动端使用 `stat LLM` 的方法：

```
# 通过 USB 连接后，在 Console 中输入：
stat LLM
stat LLMFULL        # 完整版，包含所有子 Tag

# 或启动参数添加：
-LLM               # 启用 LLM
-LLMCSV            # 同时输出 CSV 文件
```

#### `memreport -full` — 移动端内存报告

```
# Console 命令：
memreport -full

# 输出文件位置：
# Android: /sdcard/Android/data/<package>/files/Saved/Profiling/MemReports/
# iOS: Documents/Saved/Profiling/MemReports/

# 报告包含：
# - 所有 UObject 按类型统计
# - 纹理内存按 TextureGroup 统计
# - RHI 资源统计
# - 配置的 Pool Size
# - Streaming 信息
```

#### `stat Memory` — 内存概览

```
stat Memory
# 显示：
# - Used Physical: 已用物理内存
# - Available Physical: 可用物理内存
# - Used Virtual: 已用虚拟内存
# - Peak Used Physical: 峰值物理内存
```

#### Unreal Insights Memory Trace

需通过 USB 连接进行远程 Trace：

```
# Android 设备通过 adb 转发 Trace 端口：
adb forward tcp:1980 tcp:1980

# 或使用文件 Trace（设备本地保存后拉取）：
# 启动参数：
-trace=memory -tracefile=memory_trace.utrace

# 之后用 adb pull 将文件拉取到 PC 分析
```

### Android 平台工具

#### `adb shell dumpsys meminfo` — 进程内存详情

```bash
# 查看特定包名的内存详情
adb shell dumpsys meminfo com.yourcompany.yourgame

# 输出示例：
# App Summary
#                        Pss(KB)
#                        ------
#    Java Heap:           12340
#    Native Heap:        456780  ← UE 主要内存在此
#    Code:                89012
#    Stack:                3456
#    Graphics:           234567  ← GPU 资源
#    Private Other:       67890
#    System:              12345
#    Total:              876390
```

#### `adb shell cat /proc/meminfo` — 系统内存

```bash
adb shell cat /proc/meminfo
# MemTotal / MemFree / MemAvailable / Buffers / Cached
```

#### Android Studio Profiler

Android Studio 自带的 Profiler 支持实时内存监控。选择 **Native Memory** 模式可查看 C++ 层（即 UE 引擎）的内存分配。需要编译 Debug 或 Development 配置。

#### Perfetto / Systrace — 系统级 Trace

Perfetto 是 Android 的下一代系统 Trace 工具。UE5 通过 `FAndroidProfiler` 直接集成了 Perfetto API：

```cpp
// Engine/Source/Runtime/Core/Public/Android/AndroidProfiler.h

// FAndroidProfiler 封装了 Android 原生的 Perfetto capture API
// 支持三种 Profiling 模式：
class FAndroidProfiler
{
public:
    struct FProfileResults
    {
        FString ProfileName;  // 会话标识
        FString Error;        // 错误信息
        FString FilePath;     // 输出文件路径
    };

    // 启动 Perfetto 捕获
    // ArgsString 格式:
    //   "callstack [optional args]"  — 调用栈采样
    //   "heap [optional args]"       — 堆内存 Profiling
    //   "system [optional args]"     — 系统级 Trace
    //
    // 可选参数（空格分隔）:
    //   duration=x                   — 持续时间（秒），默认 10
    //   buffersize=x                 — 缓冲区大小（KB），默认 1000
    //   profilename=x                — 会话名称，默认 'profile'
    //   samplingfreq=x               — callstack 模式的采样频率，默认 100
    //   samplingintervalbytes=x      — heap 模式的采样粒度，默认 100
    //   bufferfillpolicy=[ringbuffer|discard]  — system 模式的缓冲策略
    static FString StartCapture(const FString& Args,
        TUniqueFunction<void(const FProfileResults& Results)> OnFinish);

    // 停止指定会话
    static void StopCapture(const FString& ProfileName);
};
```

使用示例：

```cpp
// 启动 30 秒的调用栈 Profiling，采样频率 1000Hz
FString Name = FAndroidProfiler::StartCapture(
    TEXT("callstack samplingfreq=1000 duration=30"),
    [](const FAndroidProfiler::FProfileResults& Results)
    {
        if (Results.Error.IsEmpty())
        {
            UE_LOG(LogTemp, Log, TEXT("Profile saved to: %s"), *Results.FilePath);
        }
    });

// 提前停止
FAndroidProfiler::StopCapture(Name);
```

#### Android Heap Profiling

UE5 还集成了 Android 的 Heap Profiling 接口，可以将 UE 的自定义 Allocator 暴露给 Android 的 heapprofd：

```cpp
// Engine/Source/Runtime/Core/Private/Android/AndroidHeapProfiling.h

// 创建自定义 Heap 标识
uint32_t CreateHeap(const TCHAR* AllocatorName);

// 报告分配/释放事件
extern bool (*AHeapProfileReportAllocation)(uint32_t heap_id, uint64_t alloc_id, uint64_t size);
extern void (*AHeapProfileReportFree)(uint32_t heap_id, uint64_t alloc_id);

// FMallocProfilingProxy 模板代理：
// 自动将 UE 的 Malloc/Realloc/Free 操作报告给 heapprofd
template <class T>
struct FMallocProfilingProxy : public T
{
    virtual void* Malloc(SIZE_T Size, uint32 Alignment) final
    {
        void* Ptr = T::Malloc(Size, Alignment);
        AHeapProfileReportAllocation(HeapId, (uint64_t)Ptr, Size);
        return Ptr;
    }

    virtual void Free(void* Ptr) final
    {
        AHeapProfileReportFree(HeapId, (uint64_t)Ptr);
        T::Free(Ptr);
    }
    // ... Realloc 类似
};
```

通过 Perfetto UI 或 Android Studio 可以查看这些自定义 Heap 的内存分配情况。

#### 厂商 GPU 工具

- **Mali Graphics Debugger / ARM Mobile Studio**：ARM Mali GPU 的官方分析工具，支持帧捕获、Shader 分析、内存统计
- **Adreno GPU Profiler / Snapdragon Profiler**：Qualcomm Adreno GPU 的官方工具，支持实时 GPU 计数器和帧捕获

### iOS 平台工具

#### Xcode Memory Graph

在 Xcode 中运行时，点击 Debug Navigator → Memory → **Capture Memory Graph**：

- 展示所有对象的引用图
- 可以检测 Retain Cycle（引用循环）
- 显示 Malloc 分配的堆块
- 可以导出 `.memgraph` 文件离线分析

#### Xcode Instruments

Instruments 提供多个内存分析模板：

- **Allocations**：跟踪所有内存分配（Malloc/Free），可以按 Category/Call Tree 分析
- **Leaks**：检测内存泄漏（可达性分析）
- **VM Tracker**：虚拟内存区域分析，显示 Dirty/Swapped/Resident 内存
- **Metal System Trace**：GPU + CPU 联合 Trace，显示 GPU 命令队列、编码器、资源使用

#### Metal GPU Profiler

Xcode 的 GPU Profiler 提供逐 Pass 的 GPU 分析：

- 每个 Render Pass 的耗时
- Shader 编译信息
- 纹理和 Buffer 资源列表
- Pipeline State 统计

#### AppleLLM — Apple 平台 LLM 集成

```cpp
// Engine/Source/Runtime/Core/Public/Apple/AppleLLM.h

// Apple 平台扩展的 LLM Tags
enum class ELLMTagApple : LLM_TAG_TYPE
{
    ObjectiveC = (LLM_TAG_TYPE)ELLMTag::PlatformTagStart,
    // ObjectiveC 运行时分配（使用 Instruments 查看详细分解）

    AppleMetalTagsStart,   // Metal 相关 Tag 的保留区间
    AppleMetalTagsEnd,
    Count
};

// 使用宏标记 Apple 平台特有的内存作用域
#define LLM_SCOPE_APPLE(Tag) LLM_SCOPE((ELLMTag)Tag)
```

Metal 子系统进一步细分：

```cpp
// Engine/Source/Runtime/Apple/MetalRHI/Private/MetalLLM.h

enum class ELLMTagMetal : LLM_TAG_TYPE
{
    Buffers = (LLM_TAG_TYPE)ELLMTagApple::AppleMetalTagsStart,
    Textures,           // Metal 纹理
    Heaps,              // Metal Heap 分配
    RenderTargets,      // Render Target
    AccelerationStructures, // Ray Tracing 加速结构
    Count
};

namespace MetalLLM
{
    void LogAllocTexture(MTL::Texture* Texture);
    void LogFreeTexture(MTL::Texture* Texture);
    void LogAllocBufferNative(MTL::Buffer* Buffer);
    void LogFreeBufferNative(MTL::Buffer* Buffer);
    void LogAllocHeap(MTL::Heap* Heap);
    void LogAliasTexture(MTL::Texture* Texture);
}
```

这些 Tag 可以在 `stat LLM` 中以 Platform Tag 的形式查看。

### 内存优化技巧（移动端）

#### 纹理压缩格式

纹理是移动端最大的内存消耗项，选择正确的压缩格式至关重要：

```
+----------------+----------+----------+----------+------------------+
| ASTC 块大小    | 压缩比   | BPP      | 质量     | 适用场景         |
+----------------+----------+----------+----------+------------------+
| ASTC 4x4       | 8:1      | 8 bpp    | 最高     | UI / 法线贴图    |
| ASTC 6x6       | ~14:1    | 3.56 bpp | 高       | 角色 Diffuse     |
| ASTC 8x8       | 16:1     | 2 bpp    | 中       | 场景贴图         |
| ASTC 12x12     | ~36:1    | 0.89 bpp | 低       | 远景/地形        |
+----------------+----------+----------+----------+------------------+
| ETC2 (RGB)     | 6:1      | 4 bpp    | 中       | Android 回退     |
| ETC2 (RGBA)    | 4:1      | 8 bpp    | 中       | Android 带 Alpha |
+----------------+----------+----------+----------+------------------+
```

**法线贴图特殊处理**：PC 上常用 BC5（双通道）存储法线，但移动端不支持 BC5。推荐方案：

- 使用 ASTC 4x4 存储 RG 通道，Shader 中重建 Z 分量
- `Z = sqrt(1 - R*R - G*G)`
- 避免使用 ASTC 8x8+ 压缩法线贴图（会产生明显瑕疵）

#### Texture Streaming Pool 配置

```ini
; 移动端建议值（DefaultEngine.ini 或 DeviceProfiles.ini）

; 低端设备
r.Streaming.PoolSize=256

; 中端设备
r.Streaming.PoolSize=384

; 高端设备
r.Streaming.PoolSize=512

; 根据设备内存自动限制（推荐开启）
r.Streaming.LimitPoolSizeToVRAM=1

; Mesh Streaming Pool
r.Streaming.PoolSizeForMeshes=64

; 相关 CVar（来自 TextureStreamingHelpers.cpp）
r.Streaming.PoolSize.VRAMPercentageClamp=0  ; VRAM 百分比上限
```

#### Mesh LOD 策略

移动端**不支持 Nanite**（Nanite 依赖 Compute Shader 和大量显存），传统 LOD 至关重要：

```ini
; 移动端 LOD 距离缩放（使模型更早切换到低 LOD）
r.StaticMeshLODDistanceScale=1.5    ; >1 表示更积极地降低 LOD
r.SkeletalMeshLODDistanceScale=1.5

; 自动 LOD 生成（编辑器中）:
; Static Mesh Editor → LOD Settings → Auto Generate LODs
; 建议为移动端生成 3-4 级 LOD：
;   LOD0: 原始面数
;   LOD1: 50% 面数
;   LOD2: 25% 面数
;   LOD3: 10% 面数（远景）
```

#### 动画压缩

```
ACL (Animation Compression Library) 是 UE5 的默认动画压缩方案，
移动端建议使用最高压缩比配置。

相关源码: Engine/Source/Runtime/Engine/Public/Animation/AnimationStreaming.h
FAnimationStreamingManager 管理动画数据的流式加载：
  - 按需加载动画 Chunk
  - 控制同时加载的动画数量
  - 自动卸载不活跃的动画数据
```

#### 音频优化

```cpp
// Engine/Source/Runtime/Engine/Public/AudioStreamingCache.h
// FAudioChunkCache: 固定大小的 LRU 缓存，管理压缩音频数据块

// 移动端音频优化建议：
// 1. 降低采样率: 44.1kHz → 22.05kHz（对话/音效足够）
// 2. 使用 Opus/Vorbis 压缩
// 3. 开启流式音频（避免一次性加载整个音频文件）
// 4. 减少同时播放的音源数量
```

#### 其他内存优化

- **材质实例化**：使用 Material Instance 而非独立 Material，减少 Shader 变体数量和编译产物占用
- **World Partition 流送**：移动端应配置更小的流送距离和更积极的卸载策略
- **UObject 数量控制**：大量 UObject 会增加 GC 暂停时间，尽量减少同时加载的 UObject 数量（目标 < 100K）

---

## 29.7.3 移动端显存（VRAM/UMA）Profile 与优化

### 移动端显存的特殊性

在 UMA 架构下，"显存"并非独立的物理存在，GPU 直接使用系统内存。但实际使用中仍有几个关键差异：

1. **对齐要求**：GPU 纹理的内存对齐要求通常比 CPU 数据更严格（如 64KB 对齐），实际内存占用可能大于逻辑大小
2. **格式转换**：某些纹理格式在 GPU 内部可能需要 Swizzle 布局，与线性布局相比有额外开销
3. **iOS Metal vs Android Vulkan**：
   - Metal：使用 `MTLResource` 管理，支持 Shared / Private / Memoryless 存储模式
   - Vulkan：使用 `VkDeviceMemory`，通过 Memory Type 选择 Device Local / Host Visible 等

### Profile 工具

#### `stat RHI` — GPU 资源统计

```
stat RHI
# 显示：
# - Render target memory: Render Target 总内存
# - Texture memory: 纹理总内存
# - DrawPrimitive calls: Draw Call 数量
# - Triangles drawn: 三角形数量
```

#### `stat TextureGroup` — 按组查看纹理内存

```
stat TextureGroup
# 按 TextureLODGroup 分组显示：
# - TEXTUREGROUP_World: 场景贴图
# - TEXTUREGROUP_Character: 角色贴图
# - TEXTUREGROUP_UI: UI 贴图
# - TEXTUREGROUP_Lightmap: 光照贴图
# 每组显示：当前加载量 / 流送池限制 / 纹理数量
```

#### 平台原生工具

- **RenderDoc**（Android Vulkan）：支持帧捕获、资源查看器（Texture Viewer 查看每张纹理的格式/大小/Mip 链）
- **Xcode Metal Debugger**（iOS）：在 Xcode 的 GPU Frame Capture 中查看所有 Metal 资源及其内存占用
- **Snapdragon Profiler**（Adreno）：提供显存分配/释放时间线和资源详情

### 显存优化技巧

#### 纹理分辨率限制

```ini
; 全局最大纹理尺寸
r.MaxTextureDimension=2048     ; 移动端建议最大 2048（低端设备可设为 1024）

; 按 TextureLODGroup 配置 LODBias（DeviceProfiles.ini 中）
; LODBias=1 表示强制降一级 Mip（分辨率减半）
[IOS DeviceProfile]
+TextureLODGroups=(Group=TEXTUREGROUP_World,MinLODSize=1,MaxLODSize=2048,LODBias=1)
+TextureLODGroups=(Group=TEXTUREGROUP_Character,MinLODSize=1,MaxLODSize=2048,LODBias=0)
+TextureLODGroups=(Group=TEXTUREGROUP_UI,MinLODSize=1,MaxLODSize=1024,LODBias=0)
+TextureLODGroups=(Group=TEXTUREGROUP_Lightmap,MinLODSize=1,MaxLODSize=1024,LODBias=1)
```

#### Render Target 优化

移动端 Render Target 是显存消耗的大户。关键优化策略：

**前向渲染（无 GBuffer）**：

移动端默认使用前向渲染（Forward Rendering），不需要 GBuffer，显存占用远低于延迟渲染。

**移动端延迟渲染（Memoryless Attachments）**：

UE5 的移动端延迟渲染模式利用 `TexCreate_Memoryless` 标记 GBuffer：

```cpp
// Engine/Source/Runtime/Renderer/Private/SceneTextures.cpp

// 移动端延迟渲染时，DepthAux 等中间 RT 标记为 Memoryless
ETextureCreateFlags MemorylessFlag = TexCreate_None;
if (IsMobileDeferredShadingEnabled(Config.ShaderPlatform)
    || (Config.NumSamples > 1 && Config.bMemorylessMSAA))
{
    MemorylessFlag = TexCreate_Memoryless;
}

// Engine/Source/Runtime/RHI/Public/RHIDefinitions.h
// TexCreate_Memoryless = 1ull << 12
// 标记为 Memoryless 的纹理只存在于 Tile Memory 中，
// 不占用实际 DRAM，写回时被丢弃
```

GBuffer（A/B/C/D）在 Tile 内完成使用后丢弃，不写回主存：

```cpp
// SceneTextures.cpp 中的 Memoryless 检查
// GBufferA/B/C/D 均可标记为 Memoryless
!EnumHasAnyFlags(SceneTextures->GBufferA->Desc.Flags, TexCreate_Memoryless)
!EnumHasAnyFlags(SceneTextures->GBufferB->Desc.Flags, TexCreate_Memoryless)
!EnumHasAnyFlags(SceneTextures->GBufferC->Desc.Flags, TexCreate_Memoryless)
!EnumHasAnyFlags(SceneTextures->GBufferD->Desc.Flags, TexCreate_Memoryless)
```

**后处理降分辨率**：

```ini
; 移动端后处理渲染分辨率
r.MobileContentScaleFactor=0.8   ; 80% 渲染分辨率
; 或使用 Screen Percentage
r.ScreenPercentage=80
```

**SceneColor 格式选择**：

```
格式比较（1920x1080 单帧 SceneColor）:
  R11G11B10F:  ~7.9 MB  — HDR，无 Alpha，带宽最小
  RGBA16F:     ~15.8 MB — 完整 HDR + Alpha，2 倍内存
  R8G8B8A8:    ~7.9 MB  — LDR，适合非 HDR 移动端

移动端 HDR 建议使用 R11G11B10F 格式以节省带宽。
```

#### Shader 内存

```ini
; 通过 Material Quality Level 裁剪不需要的 Shader 变体
r.MaterialQualityLevel=0        ; 0=Low, 1=Medium, 2=High, 3=Epic

; 限制着色路径（减少编译的 Shader 变体）
r.Mobile.ShadingPath=0          ; 0=Forward, 1=Deferred

; 禁用不需要的 Feature 以减少 Shader 变体
r.Mobile.EnableMovableSpotlightsShadow=0
r.Mobile.EnableMovablePointLightsShadows=0
r.Mobile.EnableCapsuleShadows=0
r.Mobile.EnableCapsuleDirectShadows=0
r.Mobile.ScreenSpaceReflections=0
```

#### Mesh 内存

```
优化策略：
  - 使用 16-bit Index Buffer（顶点数 < 65536 时自动使用）
  - 顶点格式压缩：FP16 位置、Packed Normal (10:10:10:2)
  - 设置面数预算：
    - 主角: 15K-30K 三角形
    - NPC: 5K-15K 三角形
    - 背景物体: 500-5K 三角形
    - 整个场景: 总可见三角形 < 500K (中端) / < 1M (高端)
```

---

## 29.7.4 移动端带宽 Profile 与优化

### 带宽是移动端首要瓶颈

#### 为什么带宽比计算更重要

移动端 GPU 的 ALU 计算能力增长速度远超内存带宽增长速度：

```
过去 5 年的增长趋势：
  GPU 算力: 每代增长 30-50%
  DRAM 带宽: 每代增长 10-20%

结果：大多数移动端游戏的瓶颈在带宽而非 ALU
```

#### 典型移动端带宽对比

```
+-----------------------------+--------------+
| 平台                        | DRAM 带宽    |
+-----------------------------+--------------+
| 移动端 LPDDR5               | 25-51 GB/s   |
| 移动端 LPDDR5X (旗舰)       | 51-77 GB/s   |
| PC DDR5 (双通道)            | 50-90 GB/s   |
| PC GDDR6X (RTX 4090)       | 1008 GB/s    |
+-----------------------------+--------------+
```

移动端的 DRAM 带宽仅为 PC 独立显卡的 **1/15 到 1/30**。

#### 每帧带宽预算估算

```
示例：1080p @ 60fps，移动端带宽 51.2 GB/s

每帧可用带宽 = 51.2 / 60 ≈ 853 MB/帧

一次全屏 RGBA16F 读+写 = 1920 * 1080 * 8 * 2 ≈ 31.6 MB
一次全屏深度读（32-bit）= 1920 * 1080 * 4 ≈ 7.9 MB

如果后处理链有 5 次全屏 Pass:
  5 * 31.6 ≈ 158 MB（仅后处理）

加上 BasePass 纹理采样、Shadow Map 读取等，
实际每帧带宽消耗可以轻松达到 500-800 MB

所以带宽预算极其紧张！
```

### Profile 工具

#### ARM Streamline（Mali GPU 带宽计数器）

ARM Mobile Studio 中的 Streamline 工具提供 Mali GPU 的硬件计数器：

```
关键计数器：
  External read bytes    — 从 DRAM 读取的总字节数
  External write bytes   — 写入 DRAM 的总字节数
  External read stalls   — DRAM 读取等待周期
  External write stalls  — DRAM 写入等待周期
  L2 cache hit rate      — GPU L2 缓存命中率
  Tile buffer load/store — Tile 加载/存储次数
```

#### Snapdragon Profiler Bandwidth Counters

Qualcomm Snapdragon Profiler 提供 Adreno GPU 的带宽计数器：

```
关键指标：
  VBIF Read Total (bytes/sec)    — GPU 从 DRAM 读取带宽
  VBIF Write Total (bytes/sec)   — GPU 写入 DRAM 带宽
  SP Memory Read (bytes/cycle)   — Shader Processor 内存读取
  TP Memory Read (bytes/cycle)   — Texture Processor 内存读取
  RB (Render Backend) bandwidth  — 后端写入带宽
```

#### Metal Performance 计数器

iOS Metal 在 Xcode GPU Profiler 中提供带宽相关计数器：

```
关键计数器：
  Tiler: Input / Output bytes       — Tiling 阶段数据量
  Renderer: Read / Write bandwidth   — 渲染阶段带宽
  Texture Sample bandwidth           — 纹理采样带宽
  Buffer Read / Write bandwidth      — Buffer 读写带宽
```

### 带宽优化技巧

#### Subpass 利用（Vulkan / Metal）

Subpass 是移动端带宽优化的核心机制。在 TBDR 架构中，同一个 Render Pass 内的多个 Subpass 可以在 Tile Memory 中直接传递数据，无需写回 DRAM：

```cpp
// UE5 中的 Subpass 支持

// Engine/Source/Runtime/Renderer/Private/MobileBasePassRendering.cpp
// Tonemap Subpass: 将 Tonemapping 合并到 BasePass 的 Render Pass 中
static TAutoConsoleVariable<int32> CVarMobileTonemapSubpass(
    TEXT("r.Mobile.TonemapSubpass"),
    0,  // 默认关闭
    TEXT(" Whether to enable mobile tonemap subpass \n")
    TEXT(" 0 = Off [default]\n")
    TEXT(" 1 = On"),
    ECVF_Scalability | ECVF_RenderThreadSafe);

// MobileShadingRenderer.cpp 中的 Subpass 逻辑
bTonemapSubpass = IsMobileTonemapSubpassEnabled(ShaderPlatform, ...)
    && ViewFamily.bResolveScene;
bTonemapSubpassInline = IsMobileTonemapSubpassEnabledInline(
    ShaderPlatform, ..., NumMSAASamples) && bTonemapSubpass;
```

Subpass 的带宽节省效果：

```
无 Subpass（传统多 Pass）:
  BasePass → 写回 SceneColor(DRAM) → 读取 SceneColor → Tonemap → 写回 Final
  带宽: 全屏写 + 全屏读 + 全屏写 = 3 次全屏传输

使用 Tonemap Subpass:
  BasePass → [Tile Memory 中直接传递] → Tonemap → 写回 Final
  带宽: 1 次全屏写
  节省: 约 2 次全屏传输 ≈ 2 * 8MB (1080p RGBA8) = 16MB/帧
```

**前向渲染单 Pass 优势**：

前向渲染天然适合移动端，整个 BasePass 在一个 Render Pass 中完成，所有光照计算在 Tile 内完成。

**延迟渲染 Subpass 模式**：

UE5 移动端延迟渲染利用 FramebufferFetch / InputAttachment：

```cpp
// MobileShadingRenderer.cpp
// 检查是否支持 FramebufferFetch
if (MobileAllowFramebufferFetch(ShaderPlatform))
{
    // 使用 FramebufferFetch，GBuffer 在 Tile 内直接读取
    // 3 个 Subpass 在同一 Render Pass 内完成：
    //   Subpass 0: 写入 GBuffer (A/B/C/D)
    //   Subpass 1: 读取 GBuffer，计算光照，写入 SceneColor
    //   Subpass 2: (可选) Tonemap
    // GBuffer 不需要写回 DRAM！
}
```

#### Memoryless Render Target

标记为 `TexCreate_Memoryless` 的纹理不分配实际 DRAM，只存在于 Tile Memory 中：

```cpp
// Engine/Source/Runtime/RHI/Public/RHIDefinitions.h
// Memoryless = 1ull << 12
// 只在 Tile Memory 中存在，Render Pass 结束后内容被丢弃

// 适用场景：
// 1. GBuffer（延迟模式下，光照计算后不再需要）
// 2. MSAA Resolve 的中间目标
// 3. Depth Aux（已在 Shader 中使用过的辅助深度）
```

```cpp
// MobileShadingRenderer.cpp 中的 MSAA Memoryless 设置
SceneTexturesConfig.bMemorylessMSAA =
    !(bRequiresMultiPass || bShouldCompositeEditorPrimitives
      || bRequireSeparateViewPass);
// 当不需要多 Pass 时，MSAA 中间 Target 可以是 Memoryless
```

#### MSAA 注意事项

MSAA 在移动端的代价主要在带宽（而非计算）：

```
MSAA 带宽乘数:
  2x MSAA: 约 2 倍 Framebuffer 带宽
  4x MSAA: 约 4 倍 Framebuffer 带宽

但 TBDR 的优化可以减轻：
  - Memoryless MSAA Target: 不写回 DRAM
  - On-Chip MSAA Resolve: 在 Tile 内完成 Resolve

移动端 AA 建议:
  - 优先使用 FXAA（后处理 AA，带宽代价最小）
  - 或使用 TAA（但移动端性能需测试）
  - MSAA 2x 可接受，4x 在移动端通常太贵
  - 最低端设备考虑完全禁用 AA
```

#### 减少 Overdraw

```
Overdraw 在移动端的代价:
  每层 Overdraw = 额外的 Shader 执行 + 纹理采样带宽

优化策略:
  1. 不透明物体前到后排序（UE5 已默认实现）
     r.Mobile.MeshSortingMethod 控制排序方式
  2. 半透明物体数量控制（移动端目标 < 20 个同屏半透明物体）
  3. 粒子效果 Overdraw 限制:
     - 使用更少、更大的粒子替代大量小粒子
     - 粒子 Shader 尽量简单
     - 避免全屏粒子效果
  4. Apple GPU 的 HSR (Hidden Surface Removal):
     - 硬件级别消除被遮挡的 Fragment
     - 但半透明物体不受 HSR 保护
```

#### 纹理带宽

```
更高压缩比 = 更少的纹理带宽:
  RGBA8 (未压缩):    32 bpp → 基准
  ASTC 4x4:           8 bpp → 带宽减少 75%
  ASTC 8x8:           2 bpp → 带宽减少 93.75%

Mip 级别正确使用:
  - 确保所有运行时纹理生成了完整的 Mip 链
  - 避免在远处物体上采样 Mip 0（浪费带宽且可能产生闪烁）
  - Streaming 系统自动管理 Mip 加载级别
```

#### 分辨率控制

```ini
; 移动端渲染分辨率缩放
r.MobileContentScaleFactor=1.0   ; 1.0=原生分辨率, 0.75=75%
; 注意: 此 CVar 在 iOS 上使用，Android 使用 r.Mobile.DesiredResX/Y

; 动态分辨率（根据 GPU 负载自动调整）
r.DynamicRes.OperationMode=2     ; 2=基于 GPU 时间
r.DynamicRes.MinScreenPercentage=60
r.DynamicRes.MaxScreenPercentage=100
```

---

## 29.7.5 移动端 GPU 时间 Profile

### UE 内置工具

#### `stat GPU` — GPU Pass 耗时

```
stat GPU
# 显示每个 GPU Pass 的耗时(ms):
#   Prepass: 0.5ms
#   BasePass: 3.2ms
#   Shadow Depths: 1.1ms
#   Translucency: 0.8ms
#   Post Processing: 1.5ms
#   ...
```

#### `stat SceneRendering` — 场景渲染统计

```
stat SceneRendering
# 关键指标：
#   RenderViewFamily: 总渲染耗时
#   InitViews: 可见性计算
#   Mesh Draw Calls: Draw Call 数量
#   Triangles drawn: 渲染的三角形数
```

#### `ProfileGPU` — 详细 GPU 分析

```
ProfileGPU
# 或快捷键 Ctrl+Shift+,
# 弹出 GPU Visualizer 窗口
# 显示每个 Pass 和子 Pass 的 GPU 耗时树形结构
```

### 平台原生 GPU Profiler

#### Xcode GPU Profiler（iOS / Metal）

Xcode 的 GPU Profiler 是 iOS 上最强大的 GPU 分析工具：

```
使用方法:
  1. Xcode → Debug → Capture GPU Workload（或点击相机图标）
  2. 捕获一帧后，查看 GPU Timeline

提供信息:
  - 逐 Render Pass / Compute Pass 耗时
  - 逐 Draw Call 耗时
  - Shader Profiler: 每个 Shader 的 ALU / 纹理 / 带宽开销
  - Pipeline State 对象信息
  - Vertex / Fragment Shader 的执行统计
  - 纹理/Buffer 资源绑定情况
```

#### Snapdragon Profiler（Android / Adreno）

```
功能:
  - 实时 GPU 硬件计数器（无需帧捕获）
  - Render Stage 分析
  - GPU 频率/利用率/温度实时监控

关键计数器:
  SP busy           — Shader Processor 利用率
  TP busy           — Texture Processor 利用率
  RB busy           — Render Backend 利用率
  GPU busy          — 整体 GPU 利用率
  Pixel throughput  — 每秒渲染像素数
  Vertex throughput — 每秒处理顶点数
  Fragment ALU instructions — 每像素 ALU 指令数
```

#### ARM Mobile Studio / Streamline（Android / Mali）

```
Streamline 关键计数器:
  GPU active                — GPU 活跃周期百分比
  Fragment active           — Fragment Shader 活跃时间
  Non-fragment active       — Vertex/Compute 活跃时间
  Tiler active              — Tiling 阶段活跃时间

  Fragment FPK active       — Forward Pixel Kill（类似 HSR）活跃时间
  Fragment shaded quads     — 实际着色的 Quad 数量
  Fragment rasterized quads — 光栅化的 Quad 数量（比较两者可得 Overdraw）

  Tile buffer loads         — Tile 加载次数（理想为每 Tile 1 次）
  Tile buffer stores        — Tile 存储次数
```

#### RenderDoc（Android Vulkan）

```
使用方式:
  1. 在 Android 设备上安装 RenderDoc 的 interceptor layer
  2. 通过 RenderDoc PC 端远程连接
  3. 捕获帧并分析

功能:
  - 完整的帧捕获
  - 逐 Draw Call 的状态查看
  - Shader 反汇编和调试
  - 纹理/Buffer 内容查看
  - Pipeline State 检查
  - Mesh Viewer（查看输入输出顶点数据）
```

### GPU 优化技巧（移动端）

#### 减少 DrawCall

```
移动端 DrawCall 预算:
  低端设备: < 200 Draw Calls
  中端设备: < 400 Draw Calls
  高端设备: < 800 Draw Calls

减少方法:
  1. HISM (Hierarchical Instanced Static Mesh):
     - 相同 Mesh + 相同材质自动 Instancing
     - 植被/道具等大量重复物体首选
  2. Merge Actor (编辑器工具):
     - 将多个 Static Mesh 合并为一个
     - 减少 DrawCall 但增加内存
  3. 材质合并:
     - 使用 Texture Atlas 减少材质数量
     - Material Instance 共享同一 Parent Material
```

#### Shader 复杂度控制

```
移动端 Shader 指令预算（每像素）:
  ALU 指令:     < 128（理想 < 64）
  Texture 采样: < 16（理想 < 8）
  寄存器使用:   < 16 GPR（超出会降低 Occupancy）

简化策略:
  1. 使用 Mobile 材质质量级别:
     - 简化 PBR: MobileGGX 替代完整 GGX BRDF
     - 减少纹理层数（最多 3-4 张纹理）
     - 简化法线映射（减少 Tangent Space 计算）

  2. 避免动态分支:
     - if/for 在移动端 GPU 代价很高
     - Mali GPU 的 Warp 大小为 16 线程
     - 一个 Warp 中任何线程需要执行的分支，所有线程都要执行
     - 使用 lerp/step/saturate 替代 if

  3. 精度控制:
     - 尽量使用 half (FP16) 替代 float (FP32)
     - 大多数颜色/法线运算 FP16 足够
     - 仅位置/深度运算需要 FP32
```

#### Early-Z / HSR 利用

```
TBDR 的 Hidden Surface Removal (HSR) 优化:

Apple GPU:
  - 硬件级 HSR，自动消除被遮挡的 Fragment
  - 不透明物体的排序几乎不影响（HSR 已处理）
  - 但半透明物体不受 HSR 保护

Mali GPU:
  - Forward Pixel Kill (FPK): 类似 HSR 但不如 Apple 彻底
  - 前到后排序仍然有益

Adreno GPU:
  - Low Resolution Z (LRZ): 基于 Tile 的 Early-Z 优化
  - 配合 Depth Prepass 效果更好

Depth Prepass 在移动端的考量:
  - TBDR 的 HSR 已经优化了 Overdraw
  - 额外的 Depth Prepass 会增加顶点处理量和 Tiling 开销
  - 通常不建议在 Apple GPU 上使用
  - 在 Adreno/Mali 上可能有益（取决于场景复杂度）

r.Mobile.EarlyZPass 控制是否启用
```

#### Post-Processing 精简

```cpp
// Engine/Source/Runtime/Renderer/Private/PostProcess/PostProcessMobile.cpp

// 移动端后处理建议:
// 1. 禁用 DOF (Depth of Field) — 带宽代价高
// 2. 禁用 Motion Blur — 需要 Velocity Buffer
// 3. Bloom 降分辨率:
//    - 使用多级降采样（UE5 默认实现）
//    - BloomSetup 变体由 CVarMobileSupportBloomSetupRareCases 控制
// 4. Tonemap Subpass 优化:
//    - r.Mobile.TonemapSubpass=1 将 Tonemap 合并到 BasePass
//    - 避免额外的 RT 切换，节省一次全屏读写
// 5. Eye Adaptation (自动曝光):
//    - r.Mobile.EyeAdaptation=0 可禁用
//    - 启用时使用 Buffer 方式而非 Texture（节省带宽）

// 可用的 PostProcess 变体（来自源码注释）:
// 1  = Bloom
// 3  = Bloom + SunShaft
// 5  = Bloom + Dof
// 7  = Bloom + Dof + SunShaft
// 9  = Bloom + EyeAdaptation
// 11 = Bloom + SunShaft + EyeAdaptation
// 13 = Bloom + Dof + EyeAdaptation
// 15 = Bloom + SunShaft + Dof + EyeAdaptation
```

---

## 29.7.6 移动端特有优化策略总结

### 设备分级策略

UE5 的 **DeviceProfile** 系统是移动端设备分级的核心：

```cpp
// Engine/Source/Runtime/Engine/Classes/DeviceProfiles/DeviceProfile.h

UCLASS(config=DeviceProfiles, perObjectConfig, MinimalAPI)
class UDeviceProfile : public UTextureLODSettings
{
    // 设备类型标识（IOS / Android / Windows 等）
    UPROPERTY(VisibleAnywhere, config)
    FString DeviceType;

    // 父 Profile 名称（支持继承链）
    UPROPERTY(EditAnywhere, config)
    FString BaseProfileName;

    // 该 Profile 关联的 CVar 集合
    UPROPERTY(EditAnywhere, config)
    TArray<FString> CVars;

    // 设备匹配规则
    UPROPERTY(EditAnywhere, config)
    TArray<FDPMatchingRulestruct> MatchingRules;
};
```

配置示例（`DefaultDeviceProfiles.ini`）：

```ini
; 分级: Low / Medium / High / Ultra

[Android_Low DeviceProfile]
DeviceType=Android
BaseProfileName=Android
+CVars=r.MaterialQualityLevel=0
+CVars=r.Streaming.PoolSize=256
+CVars=r.MobileContentScaleFactor=0.6
+CVars=r.ShadowQuality=0
+CVars=r.Mobile.AmbientOcclusion=0

[Android_Medium DeviceProfile]
DeviceType=Android
BaseProfileName=Android
+CVars=r.MaterialQualityLevel=1
+CVars=r.Streaming.PoolSize=384
+CVars=r.MobileContentScaleFactor=0.8
+CVars=r.ShadowQuality=2
+CVars=r.Mobile.AmbientOcclusion=0

[Android_High DeviceProfile]
DeviceType=Android
BaseProfileName=Android
+CVars=r.MaterialQualityLevel=2
+CVars=r.Streaming.PoolSize=512
+CVars=r.MobileContentScaleFactor=1.0
+CVars=r.ShadowQuality=3
+CVars=r.Mobile.AmbientOcclusion=1

; iOS 设备按型号匹配
[IOS_iPhone13 DeviceProfile]
DeviceType=IOS
BaseProfileName=IOS_High
; MatchingRules 可以根据 GPU Family / SoC 型号自动匹配
```

#### 运行时 Scalability 切换

```cpp
// 运行时可以通过代码切换:
UDeviceProfileManager::Get().SetActiveDeviceProfile(NewProfile);

// 或通过 Console 命令:
// r.SetRes 1920x1080
// sg.ResolutionQuality 80
// sg.ViewDistanceQuality 1
// sg.ShadowQuality 1
// sg.PostProcessQuality 1
// sg.TextureQuality 1
// sg.EffectsQuality 1
```

### 帧率目标

#### 30 FPS vs 60 FPS 的性能预算

```
+------------------+-----------+-----------+
| 指标             | 30 FPS    | 60 FPS    |
+------------------+-----------+-----------+
| 帧时间预算       | 33.3 ms   | 16.6 ms   |
| 目标帧时间       | < 30 ms   | < 14 ms   |
| CPU 预算         | ~20 ms    | ~10 ms    |
| GPU 预算         | ~25 ms    | ~12 ms    |
| 后处理预算       | ~5 ms     | ~2 ms     |
| DrawCall 预算    | ~500      | ~300      |
| 三角形预算       | ~1M       | ~500K     |
+------------------+-----------+-----------+

注意: CPU 和 GPU 可以并行执行，总帧时间取 max(CPU, GPU)
```

```ini
; 锁帧设置
t.MaxFPS=30       ; 锁定 30 FPS
; 或
t.MaxFPS=60       ; 锁定 60 FPS

; iOS 上还需要配合:
; Project Settings → iOS → Frame Rate Limit
```

#### 自适应帧率策略

```
策略: 根据设备温度/GPU 负载动态切换帧率目标

高性能模式: 60 FPS + 高画质
降级模式1: 60 FPS + 降低画质
降级模式2: 45 FPS + 中画质
降级模式3: 30 FPS + 中画质
省电模式:  30 FPS + 低画质

触发条件:
  - 连续 N 帧 GPU 时间超过预算
  - 设备温度超过阈值
  - 电池电量低于阈值
```

### 热控与功耗

#### 移动端热降频问题

移动端长时间高负载会导致 SoC 降频（Thermal Throttling），这是 PC 上不存在的问题：

```
典型降频过程:
  0-3 分钟:  满频运行，GPU 性能 100%
  3-5 分钟:  开始轻微降频，GPU 性能 80-90%
  5-10 分钟: 明显降频，GPU 性能 60-70%
  10+ 分钟:  稳定在持续工作频率，GPU 性能 50-60%

影响:
  - 帧率从 60 FPS 降至 30-40 FPS
  - 用户体验急剧下降
```

#### 优化建议

```
1. 留出热预算裕度:
   - 建议 GPU 利用率 < 70%（而非 100%）
   - 确保在持续降频后仍能维持目标帧率

2. 帧时间稳定性 > 绝对帧率:
   - 稳定 30 FPS 的用户体验远优于波动的 40-60 FPS
   - 避免帧时间 Spike（单帧超过 2x 平均帧时间）

3. 针对持续工作频率优化:
   - 不要只在刚启动时测试性能
   - 至少运行 15-20 分钟后再进行性能评估
   - 使用 Snapdragon Profiler / Streamline 观察 GPU 频率曲线

4. 利用 VSync 间隙:
   - 如果 GPU 在 VSync 前完成，自动降频省电
   - 这也是锁帧有益的原因之一
```

### 完整移动端优化检查清单

```
+----------+----------------------------------------+-------------+----------+
| 类别     | 检查项                                  | 移动端建议值 | 优先级   |
+----------+----------------------------------------+-------------+----------+
| 纹理     | 使用 ASTC 压缩格式                      | 6x6 或 8x8  | P0       |
|          | 纹理最大尺寸限制                        | 2048        | P0       |
|          | Streaming Pool 配置                     | 256-512 MB  | P0       |
|          | 法线贴图使用 ASTC 4x4                   | 是          | P1       |
|          | 确保 Mip 链完整                         | 是          | P1       |
+----------+----------------------------------------+-------------+----------+
| Mesh     | 场景总三角形数控制                      | < 500K      | P0       |
|          | LOD 级别配置（3-4 级）                  | 是          | P0       |
|          | 使用 16-bit Index Buffer                | 自动        | P1       |
|          | 顶点格式压缩                            | FP16/Packed | P1       |
+----------+----------------------------------------+-------------+----------+
| 材质     | Material Quality Level 分级             | Low/Medium  | P0       |
|          | Shader 指令数（ALU < 128）              | < 128       | P0       |
|          | 纹理采样数（< 8）                       | < 8         | P1       |
|          | 避免动态分支                            | 是          | P1       |
|          | 使用 half 精度                          | 尽可能      | P1       |
+----------+----------------------------------------+-------------+----------+
| 光照     | 动态光源数量限制                        | < 4         | P0       |
|          | 阴影距离缩短                            | 视场景      | P0       |
|          | Shadow Map 分辨率限制                   | 1024        | P1       |
|          | 使用 Lightmap 替代动态光照              | 尽可能      | P1       |
+----------+----------------------------------------+-------------+----------+
| 阴影     | CSM 级联数控制                          | 2-3 级      | P0       |
|          | Shadow Map 分辨率                       | 512-1024    | P0       |
|          | 阴影距离                                | < 50m       | P1       |
+----------+----------------------------------------+-------------+----------+
| 后处理   | 禁用 DOF/MotionBlur                     | 建议禁用    | P0       |
|          | Bloom 保留（低分辨率）                  | 是          | P1       |
|          | Tonemap Subpass 启用                    | 建议开启    | P1       |
|          | 后处理降分辨率                          | 50-75%      | P2       |
+----------+----------------------------------------+-------------+----------+
| 音频     | 采样率降低                              | 22.05 kHz   | P1       |
|          | 使用压缩格式                            | Opus/Vorbis | P1       |
|          | 流式加载                                | 是          | P1       |
|          | 同时播放音源数限制                      | < 16        | P2       |
+----------+----------------------------------------+-------------+----------+
| 动画     | ACL 最高压缩比                          | 是          | P1       |
|          | 动画流式加载                            | 长动画      | P2       |
|          | 降低远处角色动画更新频率                | 是          | P2       |
+----------+----------------------------------------+-------------+----------+
| UI       | UI 纹理 Atlas 合并                      | 是          | P1       |
|          | 避免全屏 UI 叠加                        | 尽量        | P1       |
|          | UI 更新频率控制                         | 按需        | P2       |
+----------+----------------------------------------+-------------+----------+
| 内存     | 总内存 < 设备限制 70%                   | 是          | P0       |
|          | UObject 数量控制                        | < 100K      | P1       |
|          | World Partition 流送距离                | 缩短        | P1       |
|          | 定期 memreport 检查                     | 是          | P1       |
+----------+----------------------------------------+-------------+----------+
```

---

## 29.7.7 关键 CVar 速查表（移动端）

### 渲染质量

```ini
r.MaterialQualityLevel=0                    ; 材质质量: 0=Low 1=Med 2=High 3=Epic
r.Mobile.ShadingPath=0                      ; 着色路径: 0=Forward 1=Deferred
r.MobileContentScaleFactor=1.0              ; 渲染分辨率缩放（iOS）
r.ScreenPercentage=100                      ; 渲染分辨率百分比
r.Mobile.TonemapSubpass=0                   ; Tonemap Subpass: 0=Off 1=On
r.Mobile.UseHWsRGBEncoding=0               ; 硬件 sRGB 编码
r.Mobile.DisableVertexFog=1                 ; 禁用顶点雾（使用单独 Pass）
r.Mobile.PropagateAlpha=0                   ; Alpha 传播: 0=Off 1=On
```

### 内存与流送

```ini
r.Streaming.PoolSize=512                    ; 纹理流送池大小（MB）
r.Streaming.PoolSizeForMeshes=64            ; Mesh 流送池大小（MB）
r.Streaming.LimitPoolSizeToVRAM=1           ; 根据设备自动限制
r.Streaming.PoolSize.VRAMPercentageClamp=0  ; VRAM 百分比上限
r.MaxTextureDimension=2048                  ; 最大纹理尺寸
r.StaticMeshLODDistanceScale=1.0            ; 静态 Mesh LOD 距离缩放
r.SkeletalMeshLODDistanceScale=1.0          ; 骨骼 Mesh LOD 距离缩放
```

### 阴影

```ini
r.ShadowQuality=3                           ; 阴影质量: 0-5
r.Mobile.Shadow.CSMShaderCullingMethod=1    ; CSM 剔除方法
r.Mobile.AllowDistanceFieldShadows=0        ; Distance Field 阴影
r.Mobile.EnableMovableSpotlightsShadow=0    ; 可移动 SpotLight 阴影
r.Mobile.EnableMovablePointLightsShadows=0  ; 可移动 PointLight 阴影
r.Mobile.MaxVisibleMovableSpotLightShadows=8; 最大可见可移动 SpotLight 阴影数
r.Mobile.SupportInsetShadows=0              ; Inset Shadow 支持
r.Mobile.ShadowmapRoundUpToPowerOfTwo=0     ; Shadowmap 对齐到 2 的幂次
```

### 后处理

```ini
r.Mobile.EyeAdaptation=1                   ; 自动曝光: 0=Off 1=On
r.Mobile.AmbientOcclusion=0                ; AO: 0=Off 1=On
r.Mobile.AmbientOcclusionTechnique=0        ; AO 技术: 0=SSAO 1=GTAO
r.Mobile.AmbientOcclusionQuality=0          ; AO 质量: 0=Low 1=Med 2=High
r.Mobile.SSAOHalfResolution=1               ; SSAO 半分辨率
r.Mobile.ScreenSpaceReflections=0           ; SSR: 0=Off 1=On
r.Mobile.ScreenSpaceReflections.Intensity=1 ; SSR 强度
r.Mobile.PixelFogQuality=0                  ; 像素雾质量
r.Mobile.MobileSupportBloomSetupRareCases=0 ; Bloom 稀有变体编译
```

### 光照

```ini
r.Mobile.Forward.EnableLocalLights=1        ; 启用前向局部光源
r.Mobile.Forward.LocalLightsSinglePermutation=0 ; 局部光源单排列
r.Mobile.EnableCapsuleShadows=0             ; 胶囊阴影
r.Mobile.EnableCapsuleDirectShadows=0       ; 胶囊直接阴影
r.Mobile.DistanceFieldAO=0                  ; Distance Field AO
r.Mobile.UseLightStencilCulling=0           ; 光源 Stencil 剔除
r.Mobile.UseClusteredDeferredShading_ToBeRemoved=0 ; Clustered Deferred
```

### 渲染 Pipeline

```ini
r.Mobile.ForceDepthResolve=0                ; 强制 Depth Resolve 方式
r.Mobile.AdrenoOcclusionMode=0              ; Adreno 遮挡查询模式
r.Mobile.CustomDepthForTranslucency=1       ; 半透明自定义深度
r.Mobile.XRMSAAMode=0                       ; XR MSAA 模式
r.Mobile.SceneDepthAux=1                    ; 辅助深度格式: 1=16F 2=32F
r.Mobile.EarlyZPass=0                       ; Early-Z Pass
r.Mobile.MeshSortingMethod=0               ; Mesh 排序方法
r.Mobile.EnableOcclusionExtraFrame=0        ; 遮挡查询额外帧延迟
```

### 调试

```ini
stat LLM                                    ; 内存分类统计
stat LLMFULL                                ; 完整内存统计
stat RHI                                    ; RHI 资源统计
stat GPU                                    ; GPU Pass 耗时
stat SceneRendering                         ; 场景渲染统计
stat TextureGroup                           ; 纹理组统计
stat Memory                                 ; 内存概览
memreport -full                             ; 完整内存报告
ProfileGPU                                  ; GPU Profiler
r.Mobile.Shadow.CSMShaderCullingDebugGfx=0  ; CSM 剔除调试可视化
```

### 帧率控制

```ini
t.MaxFPS=60                                 ; 最大帧率限制
r.DynamicRes.OperationMode=0                ; 动态分辨率: 0=Off 1=基于驱动 2=基于 GPU 时间
r.DynamicRes.MinScreenPercentage=60         ; 动态分辨率最小百分比
r.DynamicRes.MaxScreenPercentage=100        ; 动态分辨率最大百分比
```

---

## 29.7.8 关键源文件索引

### 移动端渲染器核心

```
移动端主渲染器:
  Engine/Source/Runtime/Renderer/Private/MobileShadingRenderer.cpp
  - FMobileSceneRenderer 的主入口
  - 管理前向/延迟渲染路径选择
  - Subpass / Tonemap Subpass 逻辑
  - Memoryless MSAA 配置

移动端 Base Pass:
  Engine/Source/Runtime/Renderer/Private/MobileBasePassRendering.h
  Engine/Source/Runtime/Renderer/Private/MobileBasePassRendering.cpp
  Engine/Source/Runtime/Renderer/Private/MobileBasePass.cpp
  - FMobileBasePassUniformParameters 定义
  - 前向渲染局部光源配置
  - Tonemap Subpass CVar
  - FramebufferFetch 支持检查

移动端延迟渲染:
  Engine/Source/Runtime/Renderer/Private/MobileDeferredShadingPass.h
  Engine/Source/Runtime/Renderer/Private/MobileDeferredShadingPass.cpp
  - 移动端延迟渲染 Pass 实现
  - Clustered Deferred Shading 支持
  - Light Stencil Culling
  - FramebufferFetch 分支逻辑
```

### 移动端后处理

```
移动端 Post Process:
  Engine/Source/Runtime/Renderer/Private/PostProcess/PostProcessMobile.h
  Engine/Source/Runtime/Renderer/Private/PostProcess/PostProcessMobile.cpp
  - 移动端专用 Uber Post Process
  - Bloom/Dof/SunShaft/EyeAdaptation 变体
  - MetalMSAAHDRDecode 支持
  - Memoryless RT 标记

移动端 AO:
  Engine/Source/Runtime/Renderer/Private/PostProcess/PostProcessAmbientOcclusionMobile.h
  Engine/Source/Runtime/Renderer/Private/PostProcess/PostProcessAmbientOcclusionMobile.cpp
  - SSAO / GTAO 移动端实现
  - 半分辨率 AO / Compute AO
```

### 移动端其他渲染模块

```
移动端 SSR:
  Engine/Source/Runtime/Renderer/Private/MobileSSR.h
  Engine/Source/Runtime/Renderer/Private/MobileSSR.cpp

移动端雾:
  Engine/Source/Runtime/Renderer/Private/MobileFogRendering.cpp

移动端阴影:
  Engine/Source/Runtime/Renderer/Private/ShadowSetupMobile.cpp

移动端半透明:
  Engine/Source/Runtime/Renderer/Private/MobileTranslucentRendering.cpp
  Engine/Source/Runtime/Renderer/Private/MobileSeparateTranslucencyPass.h
  Engine/Source/Runtime/Renderer/Private/MobileSeparateTranslucencyPass.cpp

移动端局部光源 Buffer:
  Engine/Source/Runtime/Renderer/Private/MobileLocalLightsBuffer.cpp

Scene Textures (Memoryless 逻辑):
  Engine/Source/Runtime/Renderer/Private/SceneTextures.cpp
  - GBuffer 的 Memoryless 标记
  - DepthAux 的 Memoryless 配置
  - MSAA Resolve 配置
```

### RHI 层

```
RHI 定义 (TexCreate_Memoryless 等):
  Engine/Source/Runtime/RHI/Public/RHIDefinitions.h

Metal RHI / LLM:
  Engine/Source/Runtime/Apple/MetalRHI/Private/MetalLLM.h
  Engine/Source/Runtime/Apple/MetalRHI/Private/MetalLLM.cpp
```

### 平台 Profile 集成

```
Android Profiler (Perfetto 集成):
  Engine/Source/Runtime/Core/Public/Android/AndroidProfiler.h
  Engine/Source/Runtime/Core/Private/Android/AndroidProfiler.cpp
  - FAndroidProfiler::StartCapture() / StopCapture()
  - callstack / heap / system 三种模式

Android Heap Profiling:
  Engine/Source/Runtime/Core/Private/Android/AndroidHeapProfiling.h
  Engine/Source/Runtime/Core/Private/Android/AndroidHeapProfiling.cpp
  - AHeapProfileReportAllocation() / AHeapProfileReportFree()
  - FMallocProfilingProxy 模板代理

Apple LLM:
  Engine/Source/Runtime/Core/Public/Apple/AppleLLM.h
  Engine/Source/Runtime/Core/Private/Apple/AppleLLM.cpp
  - ELLMTagApple 枚举
  - LLM_SCOPE_APPLE / LLM_PLATFORM_SCOPE_APPLE 宏

Metal LLM:
  Engine/Source/Runtime/Apple/MetalRHI/Private/MetalLLM.h
  Engine/Source/Runtime/Apple/MetalRHI/Private/MetalLLM.cpp
  - ELLMTagMetal: Buffers / Textures / Heaps / RenderTargets
  - MetalLLM::LogAllocTexture() / LogFreeTexture() 等
```

### DeviceProfile 系统

```
DeviceProfile 核心:
  Engine/Source/Runtime/Engine/Classes/DeviceProfiles/DeviceProfile.h
  Engine/Source/Runtime/Engine/Private/DeviceProfiles/DeviceProfile.cpp
  - UDeviceProfile 类定义
  - CVar 继承链处理

DeviceProfile Manager:
  Engine/Source/Runtime/Engine/Classes/DeviceProfiles/DeviceProfileManager.h
  Engine/Source/Runtime/Engine/Private/DeviceProfiles/DeviceProfileManager.cpp

DeviceProfile 匹配:
  Engine/Source/Runtime/Engine/Classes/DeviceProfiles/DeviceProfileMatching.h
  Engine/Source/Runtime/Engine/Private/DeviceProfiles/DeviceProfileMatching.cpp

DeviceProfile Fragment:
  Engine/Source/Runtime/Engine/Classes/DeviceProfiles/DeviceProfileFragment.h
```

### 流送系统

```
纹理流送:
  Engine/Source/Runtime/Engine/Private/Streaming/AsyncTextureStreaming.h
  Engine/Source/Runtime/Engine/Private/Streaming/AsyncTextureStreaming.cpp
  Engine/Source/Runtime/Engine/Private/Streaming/TextureStreamingHelpers.h
  Engine/Source/Runtime/Engine/Private/Streaming/TextureStreamingHelpers.cpp
  - r.Streaming.PoolSize 等 CVar 定义

动画流送:
  Engine/Source/Runtime/Engine/Public/Animation/AnimationStreaming.h
  Engine/Source/Runtime/Engine/Private/Animation/AnimationStreaming.cpp
  - FAnimationStreamingManager
  - FStreamingAnimationData

音频流送:
  Engine/Source/Runtime/Engine/Public/AudioStreaming.h
  Engine/Source/Runtime/Engine/Public/AudioStreamingCache.h
  Engine/Source/Runtime/Engine/Private/AudioStreaming.cpp
  Engine/Source/Runtime/Engine/Private/AudioStreamingCache.cpp
  - FAudioChunkCache: LRU 音频缓存
```

### 编辑器工具

```
DeviceProfile 编辑器:
  Engine/Source/Editor/DeviceProfileEditor/
  - SDeviceProfileEditor: 设备 Profile 编辑器 UI
  - DeviceProfileConsoleVariableColumn: CVar 列编辑
  - DeviceProfileTextureLODSettingsColumn: 纹理 LOD 设置列

Android DeviceProfile 校验:
  Engine/Source/Editor/DeviceProfileServices/Public/CheckAndroidDeviceProfileCommandlet.h
  Engine/Source/Editor/DeviceProfileServices/Private/CheckAndroidDeviceProfileCommandlet.cpp
```

---

## 29.7.9 小结

移动端性能优化的核心思路可以归纳为三个层次：

1. **带宽优先**：一切优化都应首先考虑带宽影响。纹理压缩、Subpass 合并、Memoryless RT、分辨率控制都是为了减少 DRAM 读写。

2. **热控感知**：移动端的持续性能（Sustained Performance）远比峰值性能重要。留出热预算裕度，确保帧时间稳定。

3. **分级策略**：利用 DeviceProfile 系统针对不同设备档次配置不同的渲染参数，是移动端保证广泛设备覆盖的关键。

UE5 在移动端渲染器中已经内置了大量优化（Tonemap Subpass、Memoryless GBuffer、FramebufferFetch 等），关键是理解这些机制的原理，并通过正确的 CVar 配置和 Profile 工具验证来充分利用它们。
