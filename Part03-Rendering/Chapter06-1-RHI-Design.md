# 第6.1节 RHI 抽象层设计

> **源码路径**：`Engine/Source/Runtime/RHI/Public/DynamicRHI.h`、`RHIDefinitions.h`、`RHIFeatureLevel.h`、`RHIContext.h`
> **核心类**：`FDynamicRHI`、`IRHICommandContext`、`IRHIComputeContext`、`ERHIFeatureLevel`、`ERHIInterfaceType`

---

## 1. 设计目标与抽象原则

Unreal Engine 5 的 RHI（Render Hardware Interface）层的核心目标是**将渲染逻辑与底层图形 API 解耦**。上层 Renderer 只需要面向 RHI 接口编程，而无需关心底层是 D3D11、D3D12、Vulkan 还是 Metal。

```
+-------------------------------------------+
|          Renderer / RDG / Scene           |
+-------------------------------------------+
|               RHI 抽象层                   |
|   FDynamicRHI / FRHICommandList / ...     |
+-------------------------------------------+
|  D3D11RHI | D3D12RHI | VulkanRHI | Metal |
+-------------------------------------------+
|        OS / Driver / GPU Hardware         |
+-------------------------------------------+
```

抽象层设计遵循以下原则：

- **单一全局实例**：通过全局指针 `GDynamicRHI` 访问当前平台的 RHI 实现
- **虚函数分派**：`FDynamicRHI` 基类定义纯虚接口，各后端继承并实现
- **资源句柄化**：所有 GPU 资源（Texture、Buffer、Shader 等）以引用计数句柄（`TRefCountPtr<FRHIResource>`）管理
- **Feature Level 分级**：根据硬件能力划分功能级别，编译时和运行时均可查询

---

## 2. FDynamicRHI 核心接口

`FDynamicRHI` 是所有平台 RHI 后端的基类，定义在 `DynamicRHI.h` 中：

```cpp
// Engine/Source/Runtime/RHI/Public/DynamicRHI.h
class FDynamicRHI
{
public:
    virtual ~FDynamicRHI();

    // 生命周期
    virtual void Init() = 0;
    virtual void PostInit() {}
    virtual void Shutdown() = 0;

    // 标识
    virtual const TCHAR* GetName() = 0;
    virtual ERHIInterfaceType GetInterfaceType() const;

    // 状态对象创建
    virtual FSamplerStateRHIRef    RHICreateSamplerState(const FSamplerStateInitializerRHI&) = 0;
    virtual FRasterizerStateRHIRef RHICreateRasterizerState(const FRasterizerStateInitializerRHI&) = 0;
    virtual FDepthStencilStateRHIRef RHICreateDepthStencilState(const FDepthStencilStateInitializerRHI&) = 0;
    virtual FBlendStateRHIRef      RHICreateBlendState(const FBlendStateInitializerRHI&) = 0;

    // Shader 创建
    virtual FVertexShaderRHIRef  RHICreateVertexShader(const FRHICreateShaderDesc&) = 0;
    virtual FPixelShaderRHIRef   RHICreatePixelShader(const FRHICreateShaderDesc&) = 0;
    virtual FComputeShaderRHIRef RHICreateComputeShader(const FRHICreateShaderDesc&) = 0;
    virtual FMeshShaderRHIRef    RHICreateMeshShader(const FRHICreateShaderDesc&);
    virtual FGeometryShaderRHIRef RHICreateGeometryShader(const FRHICreateShaderDesc&) = 0;

    // GPU Fence
    virtual FGPUFenceRHIRef RHICreateGPUFence(const FName& Name) = 0;

    // 帧结束
    virtual void RHIEndFrame(const FRHIEndFrameArgs& Args) = 0;
    // ...更多接口
};
```

全局访问点：

```cpp
// 全局 RHI 实例指针
extern RHI_API FDynamicRHI* GDynamicRHI;
```

---

## 3. ERHIInterfaceType 枚举

每个后端通过 `GetInterfaceType()` 返回自己的类型标识：

```cpp
// Engine/Source/Runtime/RHI/Public/RHIDefinitions.h
enum class ERHIInterfaceType
{
    Hidden,
    Null,
    D3D11,
    D3D12,
    Vulkan,
    Metal,
    // ...
};
```

上层代码可以据此做平台特定优化分支：

```cpp
if (GDynamicRHI->GetInterfaceType() == ERHIInterfaceType::D3D12)
{
    // D3D12 特有的优化路径
}
```

---

## 4. ERHIFeatureLevel 功能级别

Feature Level 决定了引擎在当前硬件上可使用的渲染功能集：

```cpp
// Engine/Source/Runtime/RHI/Public/RHIFeatureLevel.h
namespace ERHIFeatureLevel
{
    enum Type : int
    {
        ES2_REMOVED,    // 已移除
        ES3_1,          // OpenGL ES 3.1 / Metal / Vulkan 基础
        SM4_REMOVED,    // 已移除
        SM5,            // DX11 Shader Model 5
        SM6,            // DX12 Feature Level 12_2, SM 6.5
        Num
    };
};
```

Feature Level 的影响范围：

```
+------------------+------------------------------------------+
| Feature Level    | 支持的功能                                 |
+------------------+------------------------------------------+
| ES3_1            | 移动端基础，有限 Compute Shader            |
| SM5              | Compute Shader、UAV、间接绘制、Cubemap Array|
| SM6              | Ray Tracing 1.1、Mesh Shader、VRS、        |
|                  | Sampler Feedback、Bindless                 |
+------------------+------------------------------------------+
```

---

## 5. IRHICommandContext 与 IRHIComputeContext

RHI 命令的实际执行由 Context 接口完成。`IRHIComputeContext` 处理 Compute 管线命令，`IRHICommandContext` 继承它并扩展图形管线命令：

```
IRHIComputeContext
    |-- SetComputeShader()
    |-- DispatchComputeShader()
    |-- SetUAVParameter()
    |-- Transition()
    |
    +-- IRHICommandContext (extends)
            |-- SetGraphicsPipelineState()
            |-- DrawPrimitive()
            |-- DrawIndexedPrimitive()
            |-- SetViewport()
            |-- SetScissorRect()
            |-- BeginRenderPass()
            |-- EndRenderPass()
```

每个平台后端需要实现这两个 Context 接口。命令列表（`FRHICommandList`）内部会将录制的命令翻译为对 Context 的调用。

---

## 6. RHI 命令封装机制

RHI 层通过宏和模板类封装命令对象，命令录制时只是将命令入队到线性内存中，执行时才调用对应的 Context 方法：

```cpp
// 命令基类
struct FRHICommand
{
    // 每个命令实现 Execute 方法
    virtual void Execute(IRHICommandContext& Context) = 0;
};

// 宏简化命令定义（概念示意）
#define FRHICOMMAND_MACRO(CommandName)                \
struct CommandName : public FRHICommand               \
{                                                      \
    void Execute(IRHICommandContext& Ctx) override;    \
    // 参数成员...                                      \
};
```

这套机制的优点：
- **延迟执行**：命令可以在渲染线程录制，在 RHI 线程执行
- **批量提交**：减少 API 调用开销
- **序列化友好**：命令可以排序、合并、优化

---

## 7. RHI 模块加载流程

RHI 后端以模块形式动态加载：

```
引擎启动
  |
  +-- PlatformCreateDynamicRHI()
        |
        +-- 根据平台和命令行参数选择 RHI 模块
        |     -D3D12RHI (Windows 默认)
        |     -VulkanRHI (Linux / Android)
        |     -MetalRHI (macOS / iOS)
        |
        +-- LoadModule("D3D12RHI") -> IDynamicRHIModule
        |
        +-- IDynamicRHIModule::CreateRHI() -> FDynamicRHI*
        |
        +-- GDynamicRHI = 创建的实例
        |
        +-- GDynamicRHI->Init()
        |
        +-- GDynamicRHI->PostInit()
```

---

## 8. 线程安全标注

`DynamicRHI.h` 中每个方法都有 FlushType 注释，标明线程安全性：

| FlushType | 含义 |
|---|---|
| `Thread safe` | 可从任意线程调用 |
| `Wait RHI Thread` | 需要等待 RHI 线程完成 |
| `Render thread` | 只能在渲染线程调用 |

这些标注指导上层代码正确使用 RHI 接口，避免竞态条件。

---

## 9. 设计总结

```
              设计维度                     实现方式
    ┌──────────────────────┐   ┌─────────────────────────────┐
    │  API 无关性          │──▶│  FDynamicRHI 虚函数多态      │
    │  Feature Level 分级  │──▶│  ERHIFeatureLevel 枚举       │
    │  命令延迟执行        │──▶│  FRHICommand + CommandList   │
    │  资源生命周期管理    │──▶│  引用计数 TRefCountPtr       │
    │  平台动态加载        │──▶│  IDynamicRHIModule 模块机制  │
    │  线程安全            │──▶│  FlushType 标注 + 线程检查   │
    └──────────────────────┘   └─────────────────────────────┘
```

RHI 抽象层是 UE5 渲染架构的基石。它通过清晰的接口边界将平台差异隔离在后端模块中，使 Renderer、RDG、材质系统等上层模块可以专注于渲染算法逻辑，无需关心底层 API 的差异。
