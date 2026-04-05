# 第29.3节 内存优化

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/HAL/LowLevelMemTracker.h`
> - `Engine/Source/Runtime/Core/Public/HAL/MallocAnsi.h`
> - `Engine/Source/Runtime/Core/Public/ProfilingDebugging/MemoryTrace.h`
> - `Engine/Source/Runtime/Core/Public/HAL/MemoryBase.h`

## 1. 概述

内存是游戏运行的关键资源，特别是在主机和移动平台上。UE5 提供了多层级的内存监控和优化工具，从底层的 LLM（Low Level Memory Tracker）到高级的内存分析器，帮助开发者精确追踪和优化内存使用。

## 2. UE5 内存分配器架构

```
应用层 (new/delete/malloc/free)
│
├─ FMemory::Malloc() / FMemory::Free()
│   │
│   └─ FMalloc* (全局分配器接口)
│       │
│       ├─ FMallocBinned3 (默认 - 桶式分配器)
│       │   ├─ 小对象: 桶分配 (< 256KB)
│       │   │   └─ 不同大小的内存池
│       │   └─ 大对象: 直接 OS 分配
│       │
│       ├─ FMallocMimalloc (可选 - mimalloc)
│       │   └─ 现代高性能分配器
│       │
│       ├─ FMallocTBB (可选 - Intel TBB)
│       │
│       ├─ FMallocAnsi (调试用 - 标准 C malloc)
│       │
│       └─ FMallocProfiler (Profiling 包装器)
│           └─ 记录每次分配/释放
│
└─ 平台 Virtual Memory API
    ├─ VirtualAlloc (Windows)
    ├─ mmap (Linux/Mac)
    └─ Platform Memory API (Console)
```

## 3. LLM (Low Level Memory Tracker)

LLM 是 UE5 中最精确的内存追踪系统，能够将每一个分配归类到预定义的标签（Tag）中：

```cpp
// LLM 标签定义
LLM_DECLARE_TAG_API(UObject, CORE_API);
LLM_DECLARE_TAG_API(Textures, ENGINE_API);
LLM_DECLARE_TAG_API(Audio, ENGINE_API);
LLM_DECLARE_TAG_API(Meshes, ENGINE_API);
LLM_DECLARE_TAG_API(Animation, ENGINE_API);
LLM_DECLARE_TAG_API(Physics, ENGINE_API);
LLM_DECLARE_TAG_API(Particles, ENGINE_API);
LLM_DECLARE_TAG_API(UI, ENGINE_API);

// 使用 LLM Scope 标记分配
{
    LLM_SCOPE(ELLMTag::Textures);
    // 此作用域内的所有内存分配都计入 Textures 标签
    Texture = new FTextureData(Width, Height);
}

// 自定义标签
LLM_DEFINE_TAG(MySystem);
{
    LLM_SCOPE_BYTAG(MySystem);
    // 自定义标签追踪
}
```

### LLM 统计输出

```
stat llm 显示内容:
┌──────────────────────────────────────────┐
│ Total          : 2,048.0 MB              │
│ ├─ Tracked     : 1,856.0 MB             │
│ │  ├─ UObject  :   312.0 MB             │
│ │  ├─ Textures :   640.0 MB             │
│ │  ├─ Meshes   :   256.0 MB             │
│ │  ├─ Audio    :    64.0 MB             │
│ │  ├─ Animation:    96.0 MB             │
│ │  ├─ Physics  :    48.0 MB             │
│ │  ├─ Particles:    32.0 MB             │
│ │  └─ Other    :   408.0 MB             │
│ └─ Untracked   :   192.0 MB             │
└──────────────────────────────────────────┘
```

## 4. 内存统计命令

```
// 基础内存统计
stat memory             // 内存概览
stat memoryplatform     // 平台特定内存
stat llm               // LLM 标签统计
stat llmfull           // LLM 完整标签（含子标签）
stat llmplatform       // 平台 LLM 统计
stat llmoverhead       // LLM 自身开销

// 对象内存统计
obj list               // 列出所有 UObject 及大小
obj list class=Texture2D // 按类过滤
memreport -full         // 生成完整内存报告

// 纹理统计
stat textures          // 纹理内存统计
ListTextures           // 列出所有纹理及大小

// 流送统计
stat streaming         // 流送内存池状态
stat streamingdetails  // 详细流送信息
r.Streaming.PoolSize   // 纹理流送池大小 (MB)
```

## 5. 纹理内存管理

纹理通常是游戏中最大的内存消耗者：

```
纹理内存优化策略:
┌──────────────────────────────────────────────────────┐
│ 1. 纹理流送 (Texture Streaming)                       │
│    ├─ 根据距离和屏幕占比自动加载/卸载 Mip Level       │
│    ├─ 流送池大小: r.Streaming.PoolSize (默认 1024MB)  │
│    └─ 优先级基于: 可见性 × 屏幕占比 × 材质优先级     │
│                                                      │
│ 2. Virtual Textures                                   │
│    ├─ 仅加载可见的纹理页面 (Tile)                     │
│    ├─ Runtime Virtual Texture (RVT)                   │
│    └─ 大幅减少大世界的纹理内存                        │
│                                                      │
│ 3. 压缩格式选择                                       │
│    ├─ BC7 (PC): 高质量，8 bpp                        │
│    ├─ ASTC (Mobile): 可配置 4-8 bpp                  │
│    ├─ BC1 (PC Low): 4 bpp                            │
│    └─ 选择合适的压缩格式可节省 50-75% 内存            │
│                                                      │
│ 4. 纹理尺寸预算                                       │
│    ├─ 设定每类资产的最大纹理尺寸                      │
│    ├─ 使用 MaxTextureSize 限制                       │
│    └─ LOD Bias 减少远处物体的纹理精度                 │
└──────────────────────────────────────────────────────┘
```

## 6. Mesh 内存管理

```
Mesh 内存优化:
├─ LOD 系统
│   ├─ 远处使用低面数 LOD
│   ├─ 自动 LOD 生成 (Nanite 或传统 LOD)
│   └─ LOD 过渡距离调优
│
├─ Nanite (UE5)
│   ├─ 虚拟几何体系统
│   ├─ 仅渲染可见的三角形集群
│   ├─ GPU 驱动的 LOD
│   └─ 内存使用取决于可见集群数
│
├─ Instance Static Mesh
│   ├─ 多实例共享一份 Mesh 数据
│   ├─ 相比独立 Actor 节省大量内存
│   └─ HISM (Hierarchical ISM) 支持 LOD
│
└─ 网格压缩
    ├─ 顶点属性量化 (float → half)
    ├─ 索引缓冲优化 (32-bit → 16-bit)
    └─ 法线八面体编码 (3 float → 2 byte)
```

## 7. Memory Insights

```
Unreal Insights 的 Memory 视图:
├─ 分配时间线
│   └─ 显示每个 LLM 标签随时间的内存变化
│
├─ 分配热点
│   └─ 按 Callstack 聚合显示最大的分配来源
│
├─ 生命周期分析
│   └─ 追踪对象从分配到释放的完整生命周期
│
└─ 碎片化分析
    └─ 显示内存碎片化程度

启用: -trace=memory
分析: 打开 .utrace 文件 → Memory Insights Tab
```

## 8. 内存预算管理

```
典型的平台内存预算 (示例):
┌────────────────────────────────────────┐
│ Platform: PlayStation 5 (16 GB)        │
├────────────────────────────────────────┤
│ OS Reserved     :  1,024 MB            │
│ Engine Core     :    512 MB            │
│ Textures        :  4,096 MB            │
│ Meshes          :  2,048 MB            │
│ Audio           :    512 MB            │
│ Animation       :    256 MB            │
│ Physics         :    256 MB            │
│ World Data      :  1,024 MB            │
│ UI              :    256 MB            │
│ Particles       :    256 MB            │
│ Streaming Pool  :  2,048 MB            │
│ Headroom        :  1,024 MB            │
│ TOTAL           : ~13,312 MB           │
└────────────────────────────────────────┘
```

## 9. 常见内存问题诊断

```
问题 1: 内存泄漏
  诊断: UObject 数量持续增长 (obj list)
  原因: Root 引用未释放 / 循环引用 / Delegate 绑定
  工具: obj refs / Memory Insights / memreport

问题 2: 纹理内存超标
  诊断: stat llm 中 Textures 占比过高
  原因: 纹理尺寸过大 / 流送池不足 / 未压缩
  工具: ListTextures / stat streaming

问题 3: 内存碎片化
  诊断: 总分配量远小于进程内存
  原因: 频繁小对象分配/释放
  工具: FMallocBinned3 统计 / Memory Insights

问题 4: 加载峰值过高
  诊断: 关卡加载时内存峰值超限
  原因: 同时加载过多资产
  工具: Loading Insights / stat streaming
```

## 10. 内存优化检查清单

```
□ 设定各类资产的内存预算
□ 配置合适的纹理流送池大小
□ 检查并优化大纹理 (>2K)
□ 启用纹理压缩
□ 使用 LOD 系统
□ 启用 Nanite (适用时)
□ 使用 ISM 替代大量独立 Actor
□ 检查 UObject 泄漏 (定期 obj list)
□ 配置 LLM 追踪自定义系统
□ 在目标平台上验证内存使用
□ 设置内存水位告警
```

## 11. 小结

UE5 内存优化的核心工具和策略：

| 工具 | 用途 | 适用阶段 |
|------|------|---------|
| **LLM** | 按标签追踪所有内存分配 | 开发全程 |
| **stat llm** | 实时内存分类显示 | 运行时监控 |
| **Memory Insights** | 深度内存分析 | 性能调优 |
| **memreport** | 生成完整内存报告 | 定期审查 |
| **obj list** | UObject 统计 | 泄漏检测 |
| **纹理流送** | 自动纹理 LOD 管理 | 运行时 |
| **Virtual Texture** | 大世界纹理优化 | 开放世界 |
