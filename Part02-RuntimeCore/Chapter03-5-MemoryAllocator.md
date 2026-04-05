# 第3.5节 内存分配器：FMalloc 层级结构

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/HAL/MemoryBase.h`（FMalloc 基类）
> - `Engine/Source/Runtime/Core/Public/HAL/MallocBinned2.h`（FMallocBinned2）
> - `Engine/Source/Runtime/Core/Public/HAL/MallocAnsi.h`（FMallocAnsi）
> - `Engine/Source/Runtime/Core/Private/HAL/MallocBinned2.cpp`

## 3.5.1 概述

UE5 实现了多层级的内存分配器体系，通过全局指针 `GMalloc` 统一管理。引擎根据平台和配置选择不同的分配器实现：

```
应用层代码
    |
    v
FMemory::Malloc / Free / Realloc
    |
    v
GMalloc (全局 FMalloc* 指针)
    |
    +---> FMallocBinned2    (默认 - 分桶分配器，大多数平台)
    +---> FMallocBinned3    (新一代分桶分配器)
    +---> FMallocMimalloc   (微软 mimalloc)
    +---> FMallocTBB        (Intel TBB 分配器)
    +---> FMallocAnsi       (标准 C malloc)
    +---> FMallocStomp      (调试 - 检测越界访问)
```

## 3.5.2 FMalloc 基类

所有分配器都继承自 `FMalloc`：

```cpp
// HAL/MemoryBase.h
class FMalloc : public FUseSystemMallocForNew, public FExec
{
public:
    // 核心分配接口
    virtual void*  Malloc(SIZE_T Size, uint32 Alignment) = 0;
    virtual void*  TryMalloc(SIZE_T Size, uint32 Alignment);
    virtual void*  Realloc(void* Ptr, SIZE_T NewSize, uint32 Alignment) = 0;
    virtual void*  TryRealloc(void* Ptr, SIZE_T NewSize, uint32 Alignment);
    virtual void   Free(void* Ptr) = 0;

    // 查询接口
    virtual bool   GetAllocationSize(void* Original, SIZE_T& SizeOut);
    virtual SIZE_T QuantizeSize(SIZE_T Count, uint32 Alignment);

    // 特性查询
    virtual bool   IsInternallyThreadSafe() const;
    virtual bool   ValidateHeap();

    // 统计
    virtual void   GetAllocatorStats(FGenericMemoryStats& Stats);
    virtual void   DumpAllocatorStats(FOutputDevice& Ar);

    // 描述
    virtual const TCHAR* GetDescriptiveName() = 0;
};
```

### GMalloc 全局指针

```cpp
// 全局分配器指针
namespace UE::Private
{
    CORE_API extern TSAN_ATOMIC(class FMalloc*) GMalloc;
}

// 对齐策略:
// DEFAULT_ALIGNMENT = 0   => 引擎规则：>= 16B 则 16 对齐，< 16B 则 8 对齐
// MIN_ALIGNMENT     = 8   => 最小保证 8 字节对齐
```

## 3.5.3 FMallocBinned2：分桶分配器

FMallocBinned2 是 UE5 在大多数平台的默认分配器，使用**分桶（Binned）**策略将分配请求映射到预定义大小的 Pool 中：

### 核心常量

```cpp
#define UE_MB2_LARGE_ALLOC         65536      // 大分配阈值 (64KB)
#define UE_MB2_MAX_SMALL_POOL_SIZE (32768-16) // 最大小池大小 (~32KB)
#define UE_MB2_SMALL_POOL_COUNT    51         // 小池桶数量
```

### 分桶架构

```
分配请求路由:
+--------------------------------------------------+
| 请求大小 Size                                     |
+--------------------------------------------------+
        |
        |  Size <= UE_MB2_MAX_SMALL_POOL_SIZE (32KB)?
        |
    Yes |                              No
        v                              v
+------------------+         +-------------------+
| Small Pool 分配   |         | OS 直接分配        |
| (分桶 Pool)       |         | (mmap/VirtualAlloc)|
+------------------+         +-------------------+

Small Pool 分桶:
Bucket[0]  = 16 bytes
Bucket[1]  = 32 bytes
Bucket[2]  = 48 bytes
Bucket[3]  = 64 bytes
...
Bucket[50] = 32752 bytes

请求 Size -> 向上取整到最近的 Bucket 大小
例: 请求 20 bytes -> 分配 Bucket[1] = 32 bytes
```

### FPoolInfo 结构

```cpp
struct FPoolInfo
{
    uint16      Taken;          // 此 Pool 中已分配的元素数量
    ECanary     Canary;         // 调试标记（检测内存损坏）
    uint32      AllocSize;      // 分配大小
    FFreeBlock* FirstFreeBlock; // 空闲块链表头
    FPoolInfo*  Next;           // 下一个 Pool
    FPoolInfo** PtrToPrevNext;  // 双向链表的反向指针
};
```

### Pool 内存布局

```
FPoolTable (每个 Bucket 大小一个)
+---------------------------+
| FPoolInfo* FirstPool      | --> Pool 链表
| FPoolInfo* ExhaustedPool  | --> 已满的 Pool 链表
| uint32 BlockSize          | --> 此桶的块大小
+---------------------------+

单个 Pool (一般为一个 OS Page = 64KB):
+------------------------------------------------------------------+
| Block[0] | Block[1] | Block[2] | ... | Block[N]                  |
+------------------------------------------------------------------+
   ^- 可能已分配     ^- 空闲 (在 FreeList 中)     ^- 已分配

FFreeBlock (空闲块):
+---------------------------+
| FFreeBlock* NextFreeBlock |  下一个空闲块
| uint32 NumFreeBlocks      |  从此块起连续的空闲块数
| EBlockCanary Canary       |  调试标记
+---------------------------+
```

### 分配与释放流程

```
Malloc(Size, Alignment):
1. 如果 Size > UE_MB2_MAX_SMALL_POOL_SIZE:
   -> 直接调用 OS 分配 (VirtualAlloc/mmap)
   -> 指针高位标记为 "大分配"

2. 否则查找对应的 SmallPoolTable:
   -> BucketIndex = SizeToPoolTable[Size]
   -> Pool = PoolTable[BucketIndex].FirstPool
   -> Block = Pool->FirstFreeBlock->AllocateBin()
   -> 更新空闲链表和计数器
   -> 返回 Block 指针

Free(Ptr):
1. 检查指针对齐:
   -> 如果 (Ptr & (UE_MB2_LARGE_ALLOC-1)) == 0: 大分配
      -> OS 释放
   -> 否则: 小池分配
      -> 通过指针地址计算所属 Pool
      -> 将块归还到 FreeList
      -> 如果 Pool 完全空闲，可能归还给 OS
```

## 3.5.4 其他分配器

### FMallocAnsi

最简单的分配器，直接封装标准 C 的 `malloc`/`free`/`realloc`：

```cpp
class FMallocAnsi final : public FMalloc
{
    virtual void* Malloc(SIZE_T Size, uint32 Alignment) override;
    virtual void  Free(void* Ptr) override;
    // 对于需要特殊对齐的分配，使用 _aligned_malloc (Windows)
    // 或 posix_memalign (Linux/Mac)
};
```

### FMallocMimalloc

基于微软的 [mimalloc](https://github.com/microsoft/mimalloc) 库，性能优秀的通用分配器：

```
特点:
- 无锁或低锁的线程本地分配
- 优秀的多线程扩展性
- 内存碎片低
- UE5 在某些平台上可配置为默认分配器
```

### FMallocTBB

基于 Intel TBB（Threading Building Blocks）的 scalable_malloc：

```
特点:
- 为多线程高并发场景优化
- 线程本地缓存减少竞争
- 在核心数多的服务器上表现优秀
```

### FMallocStomp（调试）

调试专用分配器，在每次分配的边界放置保护页（Guard Page）：

```
Stomp 分配器内存布局:
+---------+-------------------+---------+
| Guard   | User Data         | Guard   |
| Page    | (实际可用内存)     | Page    |
| (不可读) |                   | (不可读) |
+---------+-------------------+---------+

任何越界读写都会立即触发 Page Fault -> 崩溃
-> 帮助定位内存越界问题
-> 性能极差，仅用于调试
```

## 3.5.5 FMemory 静态接口

应用层通常不直接访问 GMalloc，而是使用 `FMemory` 静态类：

```cpp
// 分配
void* Ptr = FMemory::Malloc(Size);
void* AlignedPtr = FMemory::Malloc(Size, 64);  // 64 字节对齐

// 重分配
Ptr = FMemory::Realloc(Ptr, NewSize);

// 释放
FMemory::Free(Ptr);

// 内存操作
FMemory::Memcpy(Dst, Src, Size);
FMemory::Memset(Ptr, 0, Size);
FMemory::Memmove(Dst, Src, Size);
int32 Cmp = FMemory::Memcmp(A, B, Size);

// 查询实际分配大小
SIZE_T ActualSize;
if (FMemory::GetAllocSize(Ptr, ActualSize)) { /* ... */ }
```

## 3.5.6 内存统计与追踪

### LLM（Low Level Memory Tracker）

```cpp
// 低层级内存追踪器 - 追踪所有内存分配的来源
LLM_SCOPE(ELLMTag::Meshes);    // 标记后续分配属于 Mesh 类别
void* MeshData = FMemory::Malloc(DataSize);

// 常用 LLM Tag
ELLMTag::Textures
ELLMTag::Meshes
ELLMTag::Audio
ELLMTag::Physics
ELLMTag::Animation
ELLMTag::UI
```

### 内存统计宏

```cpp
// 分配器级别的统计
#if UE_MB2_ALLOCATOR_STATS
    // FMallocBinned2 内部会追踪:
    // - 每个 Pool 的分配/释放次数
    // - 当前使用量 / 峰值使用量
    // - 碎片率
#endif

// 运行时查询
GMalloc->DumpAllocatorStats(*GLog);
```

## 3.5.7 选择分配器

引擎启动时通过命令行参数或平台配置选择分配器：

```
-ansimalloc       使用 FMallocAnsi
-mimalloc         使用 FMallocMimalloc
-tbbmalloc        使用 FMallocTBB
-stompmalloc      使用 FMallocStomp（调试）
-binned2          使用 FMallocBinned2（默认）
-binned3          使用 FMallocBinned3
```

### 平台默认分配器

```
Windows:   FMallocBinned2 (默认) / FMallocMimalloc (可选)
Linux:     FMallocBinned2
Mac:       FMallocBinned2
iOS:       FMallocBinned2
Android:   FMallocBinned2
Console:   平台专有分配器
```

## 3.5.8 内存分配器层级图

```
+----------------------------------------------------------+
|                     应用层代码                             |
|    new / delete / FMemory::Malloc / FMemory::Free        |
+----------------------------------------------------------+
                          |
                          v
+----------------------------------------------------------+
|              FMemory 静态接口层                            |
|    添加 LLM 追踪、AutoRTFM 支持、统计计数                  |
+----------------------------------------------------------+
                          |
                          v
+----------------------------------------------------------+
|              GMalloc (FMalloc* 全局指针)                   |
|    +-- FMallocBinned2 (分桶)                              |
|    +-- FMallocMimalloc (mimalloc)                         |
|    +-- FMallocTBB (Intel TBB)                             |
|    +-- FMallocAnsi (标准 C malloc)                        |
|    +-- FMallocStomp (调试保护页)                           |
+----------------------------------------------------------+
                          |
                          v
+----------------------------------------------------------+
|              操作系统内存接口                               |
|    VirtualAlloc / mmap / sbrk                             |
+----------------------------------------------------------+
```

## 3.5.9 小结

UE5 的内存分配器体系通过 FMalloc 抽象基类实现了可插拔的分配策略。FMallocBinned2 作为默认分配器，通过分桶策略在内存碎片和分配速度之间取得了良好平衡。多种分配器实现覆盖了从高性能生产环境到内存调试的各种需求。LLM 追踪系统则为内存优化提供了精细的分析能力。
