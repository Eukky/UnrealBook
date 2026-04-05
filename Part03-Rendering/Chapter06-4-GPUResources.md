# 第6.4节 GPU 资源管理

> **源码路径**：`Engine/Source/Runtime/RHI/Public/RHIResources.h`、`RHIDefinitions.h`、`RHIFwd.h`
> **核心类**：`FRHIResource`、`FRHITexture`、`FRHIBuffer`、`FRHIShader`、`FRHIViewableResource`

---

## 1. 资源基类：FRHIResource

所有 GPU 资源的根基类，提供引用计数和生命周期管理：

```cpp
// Engine/Source/Runtime/RHI/Public/RHIResources.h
class FRHIResource
{
public:
    FRHIResource(ERHIResourceType InResourceType);

    // 引用计数（原子操作，线程安全）
    uint32 AddRef() const;
    uint32 Release() const;   // 计数归零时调用 MarkForDelete()
    uint32 GetRefCount() const;

    // 资源类型标识
    ERHIResourceType GetType() const;

    // 调试信息
    FName GetOwnerName() const;
    void SetOwnerName(FName InOwnerName);

protected:
    virtual ~FRHIResource();  // protected：只能通过引用计数释放

private:
    // 当引用计数归零时，加入延迟删除队列而非立即销毁
    void MarkForDelete() const;

    // 批量删除（由 RHI 线程在帧末执行）
    static void DeleteResources(TArray<FRHIResource*> const& Resources);
    static void GatherResourcesToDelete(TArray<FRHIResource*>& OutResources,
                                        bool bIncludeExtendedLifetimeResources);
};
```

### 延迟删除机制

```
帧 N:  资源 RefCount → 0
        |
        MarkForDelete() → 加入 PendingDeleteList
        |
帧 N+2: GPU 确认不再使用后
        |
        DeleteResources() → 调用析构函数
        |
        释放底层 API 资源（VkBuffer、ID3D12Resource 等）
```

---

## 2. 资源类型枚举

```cpp
enum class ERHIResourceType : uint8
{
    None,
    SamplerState,
    RasterizerState,
    DepthStencilState,
    BlendState,
    VertexDeclaration,
    VertexShader,
    MeshShader,
    AmplificationShader,
    PixelShader,
    GeometryShader,
    RayTracingShader,
    ComputeShader,
    WorkGraphShader,
    GraphicsPipelineState,
    ComputePipelineState,
    RayTracingPipelineState,
    Buffer,
    Texture,
    Viewport,
    UniformBuffer,
    ShaderResourceView,
    UnorderedAccessView,
    Fence,
    RenderQuery,
    // ...
};
```

---

## 3. FRHITexture — 纹理资源

```cpp
class FRHITexture : public FRHIViewableResource
{
public:
    // 纹理描述符
    FRHITextureDesc GetDesc() const;

    // 维度信息
    FIntVector GetSizeXYZ() const;
    uint32 GetNumMips() const;
    uint32 GetNumSamples() const;
    EPixelFormat GetFormat() const;

    // 纹理类型
    // Texture2D / Texture3D / TextureCube / Texture2DArray
    ETextureDimension GetDimension() const;

    // Clear Value
    FClearValueBinding GetClearBinding() const;
};
```

### 纹理创建

```cpp
// 通过 RHI 创建纹理
FRHITextureCreateDesc Desc =
    FRHITextureCreateDesc::Create2D(TEXT("MyTexture"))
    .SetExtent(1920, 1080)
    .SetFormat(PF_FloatRGBA)
    .SetNumMips(1)
    .SetFlags(TexCreate_RenderTargetable | TexCreate_ShaderResource)
    .SetClearValue(FClearValueBinding::Black);

FTextureRHIRef Texture = RHICreateTexture(Desc);
```

### 常见纹理标志 (ETextureCreateFlags)

```
+-----------------------------+----------------------------------+
| 标志                         | 用途                             |
+-----------------------------+----------------------------------+
| TexCreate_RenderTargetable  | 可作为 Render Target             |
| TexCreate_ShaderResource    | 可作为 Shader Resource (SRV)     |
| TexCreate_UAV               | 可创建 Unordered Access View     |
| TexCreate_DepthStencilTarget| 深度模板目标                      |
| TexCreate_SRGB              | sRGB 格式                        |
| TexCreate_Transient         | 临时资源，可 Alias 内存           |
| TexCreate_Memoryless        | 移动端 Tile Memory（不分配显存）  |
+-----------------------------+----------------------------------+
```

---

## 4. FRHIBuffer — 缓冲区资源

```cpp
class FRHIBuffer : public FRHIViewableResource
{
public:
    uint32 GetSize() const;
    uint32 GetStride() const;
    EBufferUsageFlags GetUsage() const;
};
```

### 缓冲区创建

```cpp
FRHIBufferCreateDesc BufferDesc;
BufferDesc.Size = NumVertices * sizeof(FMyVertex);
BufferDesc.Stride = sizeof(FMyVertex);
BufferDesc.Usage = BUF_VertexBuffer | BUF_ShaderResource | BUF_Static;

FBufferRHIRef VertexBuffer = RHICreateBuffer(BufferDesc);
```

### 缓冲区用途标志 (EBufferUsageFlags)

```
+-------------------------+-----------------------------------+
| 标志                     | 用途                              |
+-------------------------+-----------------------------------+
| BUF_VertexBuffer        | 顶点缓冲区                         |
| BUF_IndexBuffer         | 索引缓冲区                         |
| BUF_StructuredBuffer    | 结构化缓冲区                       |
| BUF_ByteAddressBuffer   | Raw (Byte Address) Buffer        |
| BUF_UnorderedAccess     | UAV 可写                          |
| BUF_ShaderResource      | SRV 可读                          |
| BUF_DrawIndirect        | 间接绘制参数                       |
| BUF_Static              | 静态数据，创建后不更新              |
| BUF_Dynamic             | 动态数据，每帧可更新               |
| BUF_Volatile            | 易变数据，帧内多次更新             |
+-------------------------+-----------------------------------+
```

---

## 5. Shader 资源

各 Shader 阶段对应不同的 RHI 资源类型：

```cpp
class FRHIShader : public FRHIResource { ... };

class FRHIVertexShader       : public FRHIShader { ... };
class FRHIPixelShader        : public FRHIShader { ... };
class FRHIGeometryShader     : public FRHIShader { ... };
class FRHIComputeShader      : public FRHIShader { ... };
class FRHIMeshShader         : public FRHIShader { ... };
class FRHIAmplificationShader: public FRHIShader { ... };
class FRHIRayTracingShader   : public FRHIShader { ... };
```

创建示例：

```cpp
FRHICreateShaderDesc ShaderDesc;
ShaderDesc.ShaderCode = CompiledBytecode;
ShaderDesc.ShaderPlatform = SP_PCD3D_SM5;

FVertexShaderRHIRef VS = GDynamicRHI->RHICreateVertexShader(ShaderDesc);
FPixelShaderRHIRef  PS = GDynamicRHI->RHICreatePixelShader(ShaderDesc);
```

---

## 6. Views — SRV 与 UAV

资源本身不能直接绑定到 Shader，需要通过 View 访问：

```
FRHIViewableResource
    ├── FRHITexture
    └── FRHIBuffer
         │
         ├── CreateSRV → FRHIShaderResourceView (只读)
         └── CreateUAV → FRHIUnorderedAccessView (读写)
```

```cpp
// 创建 Texture SRV
FRHITextureSRVCreateDesc SRVDesc(Texture);
SRVDesc.MipLevel = 0;
SRVDesc.NumMipLevels = 1;
FShaderResourceViewRHIRef SRV = RHICreateShaderResourceView(SRVDesc);

// 创建 Buffer UAV
FRHIBufferUAVCreateDesc UAVDesc(Buffer);
FUnorderedAccessViewRHIRef UAV = RHICreateUnorderedAccessView(UAVDesc);
```

---

## 7. Uniform Buffer

Uniform Buffer（常量缓冲区）用于向 Shader 传递结构化参数：

```cpp
// 创建 Uniform Buffer
FUniformBufferRHIRef UB = RHICreateUniformBuffer(
    &MyParams,                           // 数据指针
    MyParamsStructMetadata->GetLayoutPtr(), // 布局描述
    UniformBuffer_MultiFrame              // 使用模式
);
```

使用模式：

| 模式 | 说明 |
|------|------|
| `UniformBuffer_SingleDraw` | 单次绘制有效 |
| `UniformBuffer_SingleFrame` | 单帧有效 |
| `UniformBuffer_MultiFrame` | 跨帧持久 |

---

## 8. 资源生命周期管理

```
创建阶段:
    RHICreateTexture/Buffer/Shader → FRHIResource*
    TRefCountPtr<> 自动管理引用计数

使用阶段:
    绑定到 CommandList → AddRef
    CommandList 执行完毕 → Release

销毁阶段:
    RefCount → 0
        ↓
    MarkForDelete() → 加入延迟删除队列
        ↓
    帧末 GatherResourcesToDelete()
        ↓
    确认 GPU 不再引用 → DeleteResources()
        ↓
    调用平台 API 释放 (vkDestroyBuffer/ID3D12Resource::Release 等)
```

### 为什么需要延迟删除？

```
   游戏线程          渲染线程           GPU
   ─────────        ─────────         ─────
   帧 N: Release()
                     帧 N: 命令引用资源
                                       帧 N: 执行中，仍在读取
                     帧 N+1: 命令引用资源
                                       帧 N+1: 执行中
                                       帧 N+2: 完成
   ← 此时安全删除 ─────────────────────→
```

延迟删除确保 GPU 完成对资源的所有引用后才真正释放内存。

---

## 9. Transient Resource Allocator

对于临时存在的资源（如 Render Target），UE5 提供了 Transient Allocator 支持内存别名（Aliasing）：

```cpp
IRHITransientResourceAllocator* Allocator =
    GDynamicRHI->RHICreateTransientResourceAllocator();

// 创建临时纹理，可能与其他已释放纹理共享底层内存
FRHITransientTexture* TransientTex =
    Allocator->CreateTexture(Desc, TEXT("TempRT"));

// 使用完毕后释放，内存可被后续分配复用
Allocator->DeallocateMemory(TransientTex);
```

---

## 10. 小结

UE5 的 GPU 资源管理围绕 `FRHIResource` 基类构建，通过引用计数和延迟删除队列保证线程安全的生命周期管理。Texture、Buffer、Shader 等资源类型各有其创建描述符和使用标志，View（SRV/UAV）机制则提供了灵活的 Shader 绑定方式。Transient Allocator 进一步优化了临时资源的内存使用效率。
