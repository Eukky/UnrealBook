# 第6.6节 Pipeline State Object (PSO) 缓存

> **源码路径**：`Engine/Source/Runtime/RHI/Public/PipelineStateCache.h`、`PipelineFileCache.h`、`BoundShaderStateCache.h`
> **核心类**：`FGraphicsPipelineStateInitializer`、`FPipelineFileCacheManager`、`FPSOPrecacheRequestResult`

---

## 1. PSO 概念

Pipeline State Object (PSO) 是现代图形 API（D3D12、Vulkan、Metal）的核心概念，将渲染管线的全部状态封装为一个不可变对象：

```
FGraphicsPipelineStateInitializer
    ├── Vertex Shader
    ├── Pixel Shader
    ├── Geometry Shader (可选)
    ├── Mesh Shader / Amplification Shader (可选)
    ├── Blend State
    ├── Rasterizer State
    ├── Depth Stencil State
    ├── Vertex Declaration (Input Layout)
    ├── Render Target Formats
    ├── Depth Stencil Format
    ├── MSAA Sample Count
    ├── Primitive Topology
    └── Stencil Reference Value
```

在底层 API 中，PSO 的创建通常耗时较长（可达数百毫秒），因此缓存和预编译至关重要。

---

## 2. FGraphicsPipelineStateInitializer

这是描述一个图形管线状态的初始化器：

```cpp
class FGraphicsPipelineStateInitializer
{
public:
    // Shader 阶段
    FRHIVertexShader*       VertexShaderRHI;
    FRHIPixelShader*        PixelShaderRHI;
    FRHIGeometryShader*     GeometryShaderRHI;
    FRHIMeshShader*         MeshShaderRHI;
    FRHIAmplificationShader* AmplificationShaderRHI;

    // 固定功能状态
    FRHIBlendState*         BlendState;
    FRHIRasterizerState*    RasterizerState;
    FRHIDepthStencilState*  DepthStencilState;

    // 输入布局
    FRHIVertexDeclaration*  VertexDeclaration;

    // Render Target 配置
    TStaticArray<FRHIRenderTargetDesc, MaxSimultaneousRenderTargets> RenderTargetFormats;
    EPixelFormat DepthStencilTargetFormat;
    uint16 NumSamples;  // MSAA

    // 图元拓扑
    EPrimitiveType PrimitiveType;

    // Hash 用于缓存查找
    uint32 GetKeyHash() const;
    bool operator==(const FGraphicsPipelineStateInitializer& Other) const;
};
```

---

## 3. PSO 缓存机制

### 3.1 运行时内存缓存

```
SetGraphicsPipelineState(Initializer)
    │
    ├── Hash(Initializer) → 查询内存 HashMap
    │
    ├── 命中 → 返回已创建的 FGraphicsPipelineState*
    │
    └── 未命中 → 创建新 PSO
            │
            ├── 调用底层 API:
            │   D3D12: ID3D12Device::CreateGraphicsPipelineState()
            │   Vulkan: vkCreateGraphicsPipelines()
            │   Metal: MTLDevice.makeRenderPipelineState()
            │
            ├── 缓存到 HashMap
            │
            └── 返回 FGraphicsPipelineState*
```

### 3.2 磁盘缓存（Pipeline File Cache）

```cpp
// Engine/Source/Runtime/RHI/Public/PipelineFileCache.h
class FPipelineFileCacheManager
{
public:
    // 保存 PSO 缓存到文件
    static bool SavePipelineFileCache(const FString& FileName);

    // 从文件加载 PSO 缓存
    static bool LoadPipelineFileCache(const FString& FileName);

    // 记录运行时创建的 PSO
    static void RegisterNewPipelineState(
        const FGraphicsPipelineStateInitializer& Initializer);
};
```

磁盘缓存流程：

```
首次运行:
    PSO 创建 → 记录 Initializer → 保存到 RecordedPSO.upipelinecache

后续运行:
    启动时加载 .upipelinecache
        ↓
    预创建所有记录的 PSO
        ↓
    运行时命中率极高，几乎无卡顿
```

---

## 4. PSO Precaching（预缓存）

UE5 引入了 PSO Precaching 系统，在渲染之前异步预编译 PSO：

### 4.1 Precache 优先级

```cpp
// Engine/Source/Runtime/RHI/Public/PipelineStateCache.h
enum class EPSOPrecachePriority : uint8
{
    Low = 0,        // 低优先级（可能延迟加载的内容）
    Medium,         // 中等优先级（标准内容）
    High,           // 高优先级（玩家附近的内容）
    Highest,        // 最高优先级（即将渲染的内容）
    Num,
    NotSet = Num,
};
```

### 4.2 Precache 请求与结果

```cpp
struct FPSOPrecacheRequestParams
{
    EPSOPrecachePriority PrecachePriority;
    EPSOPrecacheInMemoryMode InMemoryMode;  // Cached / Uncached
    FString ResourceName;
    bool bForcePrecache;
};

enum class EPSOPrecacheResult
{
    Unknown,       // 无预缓存信息
    Active,        // 正在预缓存中
    Complete,      // 预缓存完成
    Missed,        // 预缓存未命中，需要在绘制时编译
    TooLate,       // 预缓存请求仍在编译，但已需要使用
    NotSupported,  // 不支持预缓存
    Untracked,     // 未被追踪
};
```

### 4.3 Precache 工作流

```
材质/Mesh 加载时:
    │
    ├── Mesh Pass Processor 收集所需 PSO 描述
    │
    ├── 提交 PSO Precache 请求
    │       PSOPrecacheRequest(Initializer, Priority)
    │
    ├── 后台线程异步编译 PSO
    │
    └── 渲染时查询 Precache 状态:
            ├── Complete → 直接使用
            ├── Active → 等待或使用 Fallback PSO
            └── Missed → 同步编译（可能卡顿）
```

---

## 5. PSO 运行时统计

```cpp
struct FPSORuntimeCreationStats
{
    // 渲染器请求创建的 PSO 总数
    uint32 TotalPSOCreations;

    // 创建耗时超过阈值的 PSO 数量
    uint32 ComputePSOHitches;
    uint32 GraphicsPSOHitches;
};
```

可以通过控制台命令监控：

```
stat PSO                    // 显示 PSO 统计
r.PSOPrecache.Validation=1  // 开启 Precache 验证
r.PSOPrecache.Enabled=1     // 开启 PSO 预缓存
```

---

## 6. 启动时 PSO 预热

### 6.1 预热流程

```
引擎启动
    │
    ├── 加载 .upipelinecache 文件
    │       包含上次运行记录的 PSO 描述
    │
    ├── 启动 PSO 预热任务
    │       在后台线程批量创建 PSO
    │
    ├── 显示加载进度（Loading Screen）
    │       "Compiling Shaders..." 进度条
    │
    └── 预热完成 → 进入游戏
            所有常用 PSO 已就绪
```

### 6.2 预热策略配置

```ini
; DefaultEngine.ini
[/Script/Engine.RendererSettings]
; 启用 PSO 预缓存
r.PSOPrecache.Enabled=1

; PSO 缓存文件路径
r.ShaderPipelineCache.SaveBoundPSOLog=1
r.ShaderPipelineCache.BatchSize=50    ; 每批预编译 PSO 数量
r.ShaderPipelineCache.PreCompileTime=10.0  ; 预编译时间预算(秒)
```

---

## 7. Compute Pipeline State

除了图形 PSO，Compute Shader 也有对应的 Pipeline State：

```cpp
class FComputePipelineState
{
    FRHIComputeShader* ComputeShader;
    // Compute PSO 相比 Graphics PSO 简单得多
    // 只需要 Compute Shader + 绑定信息
};
```

---

## 8. Ray Tracing Pipeline State

Ray Tracing 管线的 PSO 更加复杂：

```cpp
struct FRayTracingPipelineStateInitializer
{
    // 多个 Shader（RayGen、Miss、HitGroup、Callable）
    TArray<FRHIRayTracingShader*> RayGenShaders;
    TArray<FRHIRayTracingShader*> MissShaders;
    TArray<FRHIRayTracingShader*> HitGroupShaders;

    // 最大递归深度
    uint32 MaxRecursionDepth;

    // 最大 Payload 大小
    uint32 MaxPayloadSizeInBytes;
};

enum class ERayTracingPipelineCacheFlags : uint8
{
    Default = 0,         // 阻塞创建
    NonBlocking = 1 << 0, // 非阻塞，返回 nullptr 则使用 Fallback
};
```

---

## 9. PSO 缓存架构总览

```
                    PSO 缓存架构
    ┌──────────────────────────────────────┐
    │           运行时内存缓存              │
    │    HashMap<Hash, PipelineState*>     │
    └──────────┬───────────────────────────┘
               │ 未命中
    ┌──────────▼───────────────────────────┐
    │          PSO Precache 系统            │
    │    后台线程异步预编译                  │
    │    优先级队列管理                      │
    └──────────┬───────────────────────────┘
               │ 未预缓存
    ┌──────────▼───────────────────────────┐
    │         Pipeline File Cache          │
    │    .upipelinecache 磁盘持久化        │
    │    启动时批量预热                     │
    └──────────┬───────────────────────────┘
               │ 首次运行
    ┌──────────▼───────────────────────────┐
    │      同步创建 (可能造成卡顿)          │
    │    记录到缓存供后续使用               │
    └──────────────────────────────────────┘
```

---

## 10. 小结

PSO 缓存是 UE5 避免运行时卡顿的关键机制。通过多级缓存策略（内存缓存 → 预缓存系统 → 磁盘持久化 → 启动预热），引擎将 PSO 创建的高昂开销分摊到后台线程和启动阶段。EPSOPrecachePriority 优先级系统确保即将渲染的内容优先获得 PSO，而统计和验证工具帮助开发者识别和解决 PSO 缺失导致的性能问题。
