# 第7.3节 FRDGBuilder：Render Dependency Graph

> **源码路径**：`Engine/Source/Runtime/RenderCore/Public/RenderGraphBuilder.h`、`RenderGraphResources.h`、`RenderGraphPass.h`
> **核心类**：`FRDGBuilder`、`FRDGTexture`、`FRDGBuffer`、`FRDGPass`

---

## 1. RDG 概述

Render Dependency Graph（RDG）是 UE5 渲染管线的核心框架。它采用声明式编程模型：开发者声明 Pass 及其资源依赖，RDG 自动推断执行顺序、资源生命周期和 Barrier 转换。

```
传统模式 (手动管理):
    BeginRenderPass(RT_A)
    Draw(...)
    EndRenderPass()
    Transition(RT_A, SRV)    ← 手动 Barrier
    BeginRenderPass(RT_B)
    BindSRV(RT_A)
    Draw(...)

RDG 模式 (声明式):
    AddPass("PassA", WriteRT_A, [](){ Draw(...); })
    AddPass("PassB", ReadRT_A + WriteRT_B, [](){ Draw(...); })
    Execute()  ← RDG 自动插入 Barrier、管理生命周期
```

---

## 2. FRDGBuilder 核心接口

```cpp
// Engine/Source/Runtime/RenderCore/Public/RenderGraphBuilder.h
class FRDGBuilder : public FRDGScopeState
{
public:
    FRDGBuilder(FRHICommandListImmediate& RHICmdList,
                FRDGEventName Name = {},
                ERDGBuilderFlags Flags = ERDGBuilderFlags::None);
    ~FRDGBuilder();

    // ========== 资源创建 ==========

    // 创建 RDG 纹理
    FRDGTextureRef CreateTexture(const FRDGTextureDesc& Desc,
                                 const TCHAR* Name,
                                 ERDGTextureFlags Flags = ERDGTextureFlags::None);

    // 创建 RDG 缓冲区
    FRDGBufferRef CreateBuffer(const FRDGBufferDesc& Desc,
                               const TCHAR* Name,
                               ERDGBufferFlags Flags = ERDGBufferFlags::None);

    // 创建 View (SRV / UAV)
    FRDGTextureSRVRef CreateSRV(const FRDGTextureSRVDesc& Desc);
    FRDGBufferSRVRef  CreateSRV(const FRDGBufferSRVDesc& Desc);
    FRDGTextureUAVRef CreateUAV(const FRDGTextureUAVDesc& Desc);
    FRDGBufferUAVRef  CreateUAV(const FRDGBufferUAVDesc& Desc);

    // 注册外部资源
    FRDGTextureRef RegisterExternalTexture(
        const TRefCountPtr<IPooledRenderTarget>& ExternalTexture);
    FRDGBufferRef RegisterExternalBuffer(
        const TRefCountPtr<FRDGPooledBuffer>& ExternalBuffer);

    // ========== Pass 添加 ==========

    template <typename ParameterStructType, typename ExecuteLambdaType>
    FRDGPassRef AddPass(
        FRDGEventName&& Name,
        const ParameterStructType* ParameterStruct,
        ERDGPassFlags Flags,
        ExecuteLambdaType&& ExecuteLambda);

    // ========== 执行 ==========
    void Execute();

    // ========== Uniform Buffer ==========
    template <typename ParameterStructType>
    TRDGUniformBufferRef<ParameterStructType> CreateUniformBuffer(
        const ParameterStructType* ParameterStruct);
};
```

---

## 3. AddPass — 声明渲染 Pass

### 基本用法

```cpp
// 声明 Pass 参数结构
BEGIN_SHADER_PARAMETER_STRUCT(FMyPassParameters, )
    SHADER_PARAMETER_RDG_TEXTURE_SRV(Texture2D, InputTexture)
    SHADER_PARAMETER_RDG_TEXTURE_UAV(RWTexture2D, OutputTexture)
    SHADER_PARAMETER(FVector4f, MyConstant)
END_SHADER_PARAMETER_STRUCT()

// 添加 Pass
FMyPassParameters* PassParams = GraphBuilder.AllocParameters<FMyPassParameters>();
PassParams->InputTexture = GraphBuilder.CreateSRV(SomeTexture);
PassParams->OutputTexture = GraphBuilder.CreateUAV(OutputTexture);
PassParams->MyConstant = FVector4f(1, 0, 0, 1);

GraphBuilder.AddPass(
    RDG_EVENT_NAME("MyComputePass"),
    PassParams,
    ERDGPassFlags::Compute,
    [PassParams, ComputeShader](FRHIComputeCommandList& RHICmdList)
    {
        // 在此 Lambda 中执行实际渲染命令
        SetComputePipelineState(RHICmdList, ComputeShader);
        SetShaderParameters(RHICmdList, ComputeShader, *PassParams);
        RHICmdList.DispatchComputeShader(GroupX, GroupY, GroupZ);
    }
);
```

### ERDGPassFlags

```cpp
enum class ERDGPassFlags : uint16
{
    None           = 0,
    Raster         = 1 << 0,   // 光栅化 Pass
    Compute        = 1 << 1,   // Compute Pass
    AsyncCompute   = 1 << 2,   // Async Compute Pass
    Copy           = 1 << 3,   // 拷贝 Pass
    NeverCull      = 1 << 4,   // 永不裁剪
    NeverMerge     = 1 << 5,   // 永不合并
    NeverParallel  = 1 << 6,   // 永不并行执行
    // ...
};
```

---

## 4. 资源生命周期自动管理

RDG 根据 Pass 的参数结构自动推断资源的生命周期：

```
CreateTexture("TempRT")     ← 声明创建
    │
    ├── PassA: Write(TempRT) ← 首次写入 = 资源分配
    │
    ├── PassB: Read(TempRT)  ← 读取 = 生命周期延续
    │
    ├── PassC: Read(TempRT)  ← 最后一次引用
    │
    └── (无更多引用)          ← 资源可释放 / Alias

RDG 在 Execute() 时:
    1. 扫描所有 Pass 的参数
    2. 确定每个资源的 First Write 和 Last Read
    3. 仅在需要时分配底层 RHI 资源
    4. 在 Last Read 后将内存标记为可复用
```

---

## 5. Pass 依赖推断

RDG 通过分析资源的读写关系自动建立 Pass 间依赖：

```
PassA: Write(Texture1)
PassB: Read(Texture1), Write(Texture2)
PassC: Read(Texture2)
PassD: Read(Texture1)  // 与 PassB 并行安全

依赖图:
    PassA ──Write(T1)──▶ PassB ──Write(T2)──▶ PassC
      │                    │
      └──Read(T1)──────▶ PassD (可与 PassC 并行)
```

### 自动 Barrier 插入

```
PassA (Write Texture1 as RenderTarget)
    ↓
[自动插入 Transition: RenderTarget → ShaderResource]
    ↓
PassB (Read Texture1 as SRV)
```

---

## 6. Pass 裁剪（Culling）

未被最终输出引用的 Pass 会被自动裁剪：

```
PassA: Write(TempA)
PassB: Read(TempA), Write(TempB)
PassC: Read(TempB), Write(FinalOutput)    ← 需要
PassD: Write(DebugTexture)                ← 无人读取 → 裁剪!

裁剪后执行: PassA → PassB → PassC
PassD 被跳过，其资源也不会分配
```

可通过 `ERDGPassFlags::NeverCull` 阻止裁剪。

---

## 7. Async Compute 集成

```cpp
// 标记为 Async Compute Pass
GraphBuilder.AddPass(
    RDG_EVENT_NAME("AsyncSSAO"),
    PassParams,
    ERDGPassFlags::AsyncCompute,  // ← 在 Async Compute 队列执行
    [](FRHIComputeCommandList& RHICmdList)
    {
        // 此 Pass 在 Async Compute 管线上执行
        // 与 Graphics Pass 并行
    }
);
```

RDG 自动在 Graphics 和 AsyncCompute 管线之间插入必要的同步 Fence。

---

## 8. RDG 执行流程

```
GraphBuilder.Execute()
    │
    ├── 1. 编译阶段 (Compile)
    │       ├── 构建依赖图
    │       ├── 拓扑排序
    │       ├── Pass 裁剪
    │       ├── 资源生命周期分析
    │       └── Barrier 批处理
    │
    ├── 2. 资源分配阶段 (Allocate)
    │       ├── 从 Transient Allocator 分配
    │       ├── 内存 Aliasing
    │       └── 创建 RHI View (SRV/UAV)
    │
    ├── 3. 执行阶段 (Execute)
    │       ├── 按依赖顺序执行 Pass Lambda
    │       ├── 插入 Barrier
    │       └── 提交到 RHI CommandList
    │
    └── 4. 清理阶段 (Cleanup)
            ├── 释放 Transient 资源
            └── 将 Persistent 资源返回 Pool
```

---

## 9. Blackboard 机制

RDG 提供 Blackboard 用于在 Pass 间传递数据：

```cpp
// 注册数据到 Blackboard
struct FMyBlackboardData
{
    FRDGTextureRef GBufferA;
    FRDGTextureRef GBufferB;
};

GraphBuilder.Blackboard.Create<FMyBlackboardData>();

// 在后续 Pass 中读取
const FMyBlackboardData& Data = GraphBuilder.Blackboard.Get<FMyBlackboardData>();
```

---

## 10. 小结

FRDGBuilder 将 UE5 的渲染管线从命令式转变为声明式编程模型。开发者只需声明 Pass 的输入输出资源，RDG 自动完成依赖推断、Barrier 插入、资源生命周期管理和 Pass 裁剪。这不仅简化了渲染代码编写，还通过 Transient Aliasing 和 Async Compute 集成带来了显著的性能优化。RDG 是 UE5 渲染架构现代化的核心支柱。
