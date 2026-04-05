# 第7.5节 Uniform Buffer 声明宏与自动绑定

> **源码路径**：`Engine/Source/Runtime/RenderCore/Public/ShaderParameterMacros.h`、`ShaderParameterStruct.h`、`ShaderParameterMetadata.h`
> **核心宏**：`BEGIN_SHADER_PARAMETER_STRUCT`、`SHADER_PARAMETER`、`SHADER_PARAMETER_RDG_TEXTURE`

---

## 1. 概述

UE5 通过一系列宏定义实现了 C++ 结构体与 Shader 参数（Uniform Buffer / Constant Buffer）的自动映射。开发者只需在 C++ 端声明参数结构，引擎会自动生成 Shader 端的对应声明、内存布局和绑定代码。

```
C++ 端声明:                          Shader 端自动生成:
┌───────────────────────┐            ┌───────────────────────┐
│ BEGIN_SHADER_PARAMETER │            │ cbuffer MyParams      │
│   float4 Color;       │  ─自动─▶  │ {                     │
│   Texture2D InputTex; │            │   float4 Color;       │
│ END_SHADER_PARAMETER  │            │ };                    │
└───────────────────────┘            │ Texture2D InputTex;   │
                                     └───────────────────────┘
```

---

## 2. BEGIN/END_SHADER_PARAMETER_STRUCT 宏

### 基本用法

```cpp
// 声明 Shader 参数结构
BEGIN_SHADER_PARAMETER_STRUCT(FMyShaderParameters, )
    // 标量/向量参数（打包到 Constant Buffer）
    SHADER_PARAMETER(FVector4f, TintColor)
    SHADER_PARAMETER(float, Intensity)
    SHADER_PARAMETER(FMatrix44f, ViewProjection)

    // 数组参数
    SHADER_PARAMETER_ARRAY(FVector4f, LightPositions, [4])

    // 纹理 SRV
    SHADER_PARAMETER_TEXTURE(Texture2D, SceneColorTexture)
    SHADER_PARAMETER_SAMPLER(SamplerState, SceneColorSampler)

    // RDG 资源（自动参与依赖跟踪）
    SHADER_PARAMETER_RDG_TEXTURE(FRDGTexture*, InputTexture)
    SHADER_PARAMETER_RDG_TEXTURE_SRV(FRDGTextureSRV*, InputSRV)
    SHADER_PARAMETER_RDG_TEXTURE_UAV(FRDGTextureUAV*, OutputUAV)
    SHADER_PARAMETER_RDG_BUFFER_SRV(FRDGBufferSRV*, DataBuffer)

    // 嵌套 Uniform Buffer 引用
    SHADER_PARAMETER_STRUCT_REF(FViewUniformShaderParameters, View)

    // Render Target 绑定
    RENDER_TARGET_BINDING_SLOTS()
END_SHADER_PARAMETER_STRUCT()
```

### 宏展开概要

`BEGIN_SHADER_PARAMETER_STRUCT` 展开后生成：

```cpp
struct FMyShaderParameters
{
    // 类型信息（静态元数据）
    struct FTypeInfo
    {
        static const FShaderParametersMetadata* GetStructMetadata();
    };

    // 对齐到 16 字节
    // ... 成员字段 ...

    // 静态元数据注册
    static FShaderParametersMetadata StaticStructMetadata;
};
```

---

## 3. SHADER_PARAMETER 宏族详解

### 标量与向量

```cpp
SHADER_PARAMETER(float, MyFloat)           // float
SHADER_PARAMETER(FVector2f, MyVec2)        // float2
SHADER_PARAMETER(FVector3f, MyVec3)        // float3
SHADER_PARAMETER(FVector4f, MyVec4)        // float4
SHADER_PARAMETER(FMatrix44f, MyMatrix)     // float4x4
SHADER_PARAMETER(int32, MyInt)             // int
SHADER_PARAMETER(uint32, MyUint)           // uint
```

### 数组

```cpp
SHADER_PARAMETER_ARRAY(FVector4f, MyArray, [8])  // float4 MyArray[8]
```

### 纹理与采样器

```cpp
// 传统绑定方式（直接 RHI 资源）
SHADER_PARAMETER_TEXTURE(Texture2D, MyTexture)
SHADER_PARAMETER_SAMPLER(SamplerState, MySampler)

// RDG 绑定方式（自动生命周期管理）
SHADER_PARAMETER_RDG_TEXTURE(FRDGTexture*, MyRDGTexture)
SHADER_PARAMETER_RDG_TEXTURE_SRV(FRDGTextureSRV*, MySRV)
SHADER_PARAMETER_RDG_TEXTURE_UAV(FRDGTextureUAV*, MyUAV)
```

### Buffer

```cpp
SHADER_PARAMETER_RDG_BUFFER_SRV(FRDGBufferSRV*, MyBuffer)
SHADER_PARAMETER_RDG_BUFFER_UAV(FRDGBufferUAV*, MyRWBuffer)
SHADER_PARAMETER_SRV(FRHIShaderResourceView*, LegacySRV)
SHADER_PARAMETER_UAV(FRHIUnorderedAccessView*, LegacyUAV)
```

### Uniform Buffer 引用

```cpp
// 引用全局 Uniform Buffer（如 View、Scene 等）
SHADER_PARAMETER_STRUCT_REF(FViewUniformShaderParameters, View)
SHADER_PARAMETER_STRUCT_INCLUDE(FOtherParams, OtherParams)
```

---

## 4. 内存布局规则

Shader 参数结构遵循严格的内存对齐规则以匹配 GPU Constant Buffer 布局：

```
+-------------------+--------+-----------+
| 类型              | 大小   | 对齐      |
+-------------------+--------+-----------+
| float             | 4B     | 4B        |
| float2            | 8B     | 8B        |
| float3            | 12B    | 16B       |
| float4            | 16B    | 16B       |
| float4x4          | 64B    | 16B       |
| int/uint          | 4B     | 4B        |
| 指针 (resource)   | 8B     | 8B        |
| 结构体整体        | ---    | 16B       |
+-------------------+--------+-----------+

// 编译时断言
#define SHADER_PARAMETER_STRUCT_ALIGNMENT 16
#define SHADER_PARAMETER_ARRAY_ELEMENT_ALIGNMENT 16
#define SHADER_PARAMETER_POINTER_ALIGNMENT sizeof(uint64)
```

---

## 5. 自动绑定机制

### SetShaderParameters

```cpp
// 自动将 C++ 结构体参数绑定到 Shader
template <typename ShaderType, typename ParameterStruct>
void SetShaderParameters(
    FRHIComputeCommandList& RHICmdList,
    const TShaderRef<ShaderType>& Shader,
    const ParameterStruct& Parameters);
```

绑定流程：

```
SetShaderParameters(RHICmdList, Shader, Params)
    │
    ├── 遍历 ParameterStruct 的元数据
    │
    ├── 对每个成员:
    │   ├── float/vector/matrix → 写入 Constant Buffer
    │   ├── Texture/SRV → 绑定到 SRV Slot
    │   ├── UAV → 绑定到 UAV Slot
    │   ├── Sampler → 绑定到 Sampler Slot
    │   └── UniformBuffer → 绑定到 UB Slot
    │
    └── 提交 Constant Buffer 到 GPU
```

### 元数据驱动

引擎在编译时通过宏生成 `FShaderParametersMetadata`，记录每个参数的：
- 名称（与 Shader 中的变量名匹配）
- 类型（标量、纹理、UAV 等）
- 偏移量（在结构体中的位置）
- 绑定 Slot

---

## 6. BEGIN_UNIFORM_BUFFER_STRUCT — 全局 Uniform Buffer

对于全局共享的参数集（如 View、Scene、Fog 等），使用专门的宏：

```cpp
// 声明全局 Uniform Buffer
BEGIN_GLOBAL_SHADER_PARAMETER_STRUCT(FViewUniformShaderParameters, ENGINE_API)
    SHADER_PARAMETER(FMatrix44f, TranslatedWorldToClip)
    SHADER_PARAMETER(FMatrix44f, WorldToClip)
    SHADER_PARAMETER(FVector3f, WorldCameraOrigin)
    SHADER_PARAMETER(float, GameTime)
    SHADER_PARAMETER(FVector4f, ScreenPositionScaleBias)
    // ... 数十个参数 ...
END_GLOBAL_SHADER_PARAMETER_STRUCT()

// 实现（.cpp 文件中）
IMPLEMENT_GLOBAL_SHADER_PARAMETER_STRUCT(
    FViewUniformShaderParameters, "View");
//                                  ↑ Shader 中的 Uniform Buffer 名
```

### Shader 端使用

```hlsl
// 引擎自动生成的 Shader 头文件包含:
// cbuffer View { ... }

float3 CameraPos = View.WorldCameraOrigin;
float4 ClipPos = mul(float4(WorldPos, 1), View.TranslatedWorldToClip);
```

---

## 7. Render Target 绑定

```cpp
BEGIN_SHADER_PARAMETER_STRUCT(FMyPassParameters, )
    SHADER_PARAMETER_RDG_TEXTURE_SRV(Texture2D, InputTexture)
    // Render Target 输出声明
    RENDER_TARGET_BINDING_SLOTS()
END_SHADER_PARAMETER_STRUCT()

// 设置 Render Target
PassParams->RenderTargets[0] = FRenderTargetBinding(
    OutputTexture, ERenderTargetLoadAction::EClear);
PassParams->RenderTargets.DepthStencil = FDepthStencilBinding(
    DepthTexture, ERenderTargetLoadAction::ELoad,
    FExclusiveDepthStencil::DepthWrite_StencilNop);
```

---

## 8. 参数验证

引擎在调试模式下自动验证参数绑定：

```
验证项:
    ├── 所有 SRV/UAV 非 nullptr（除非标记为 Optional）
    ├── 纹理格式与 Shader 声明匹配
    ├── Uniform Buffer 布局一致
    └── RDG 资源在有效生命周期内
```

```cpp
// 条件验证：标记参数为可选
SHADER_PARAMETER_RDG_TEXTURE_SRV(Texture2D, OptionalTexture) // 可以为 nullptr
```

---

## 9. 宏展开层级关系

```
BEGIN_SHADER_PARAMETER_STRUCT
    │
    ├── 生成 struct 定义
    ├── 生成 FTypeInfo 嵌套类
    │
    SHADER_PARAMETER(Type, Name)
    │   ├── 声明成员变量
    │   └── 注册到元数据表
    │
    SHADER_PARAMETER_RDG_TEXTURE_SRV(...)
    │   ├── 声明 FRDGTextureSRV* 成员
    │   └── 标记为 RDG 追踪资源
    │
    RENDER_TARGET_BINDING_SLOTS()
    │   └── 声明 FRenderTargetBindingSlots RenderTargets
    │
    END_SHADER_PARAMETER_STRUCT
        ├── 闭合 struct
        └── 注册静态元数据 (FShaderParametersMetadata)
```

---

## 10. 小结

UE5 的 Shader 参数宏体系实现了 C++ 到 Shader 的零样板代码绑定。通过 `BEGIN/END_SHADER_PARAMETER_STRUCT` 和各种 `SHADER_PARAMETER_*` 宏，开发者只需声明参数结构，引擎自动处理内存布局、元数据生成、Slot 绑定和 RDG 资源追踪。全局 Uniform Buffer 机制（`BEGIN_GLOBAL_SHADER_PARAMETER_STRUCT`）进一步简化了 View、Scene 等共享参数的管理。这套声明式参数系统是 RDG 和现代渲染管线的基础设施。
