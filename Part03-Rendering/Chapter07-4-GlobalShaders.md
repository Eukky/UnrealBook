# 第7.4节 全局 Shader 类型与 Shader Permutation

> **源码路径**：`Engine/Source/Runtime/RenderCore/Public/GlobalShader.h`、`Shader.h`
> **核心类**：`FGlobalShader`、`FGlobalShaderType`、`FGlobalShaderPermutationParameters`

---

## 1. 全局 Shader 概述

全局 Shader（Global Shader）是不依赖材质或顶点工厂的独立 Shader。它们通常用于后处理、屏幕空间效果、工具类计算等通用渲染操作。

```
Shader 类型层级:
    FShader (基类)
        ├── FGlobalShader         ← 全局 Shader（本节）
        ├── FMaterialShader        ← 材质 Shader
        └── FMeshMaterialShader    ← 材质+网格 Shader
```

与材质 Shader 不同，全局 Shader 的实例是全局唯一的（每个 Shader Type + Permutation 只有一个实例），存储在全局 Shader Map 中。

---

## 2. FGlobalShader 基类

```cpp
// 全局 Shader 基类（概念示意）
class FGlobalShader : public FShader
{
    DECLARE_EXPORTED_SHADER_TYPE(FGlobalShader, Global, RENDERCORE_API);

public:
    FGlobalShader() {}
    FGlobalShader(const ShaderMetaType::CompiledShaderInitializerType& Initializer)
        : FShader(Initializer)
    {}

    // 静态方法：是否应该编译此 Shader
    static bool ShouldCompilePermutation(
        const FGlobalShaderPermutationParameters& Parameters)
    {
        return true;  // 默认所有平台都编译
    }

    // 静态方法：修改编译环境
    static void ModifyCompilationEnvironment(
        const FGlobalShaderPermutationParameters& Parameters,
        FShaderCompilerEnvironment& OutEnvironment)
    {
        // 添加宏定义等
    }
};
```

---

## 3. IMPLEMENT_GLOBAL_SHADER 宏

这是注册全局 Shader 的核心宏：

```cpp
// 注册一个全局 Shader
IMPLEMENT_GLOBAL_SHADER(FMyScreenPassVS, "/Engine/Private/ScreenPass.usf",
                        "MainVS", SF_Vertex);
IMPLEMENT_GLOBAL_SHADER(FMyScreenPassPS, "/Engine/Private/ScreenPass.usf",
                        "MainPS", SF_Pixel);
```

宏参数说明：

```
IMPLEMENT_GLOBAL_SHADER(
    ShaderClass,        // C++ 类名
    SourceFilename,     // .usf/.ush 文件路径
    FunctionName,       // 入口函数名
    ShaderFrequency     // SF_Vertex/SF_Pixel/SF_Compute 等
);
```

宏展开后注册 Shader Type 到全局类型表，使编译系统能自动发现和编译。

---

## 4. 完整的全局 Shader 定义示例

```cpp
// === MyGlobalShader.h ===

// 声明 Shader 参数
class FMyComputeShader : public FGlobalShader
{
    DECLARE_GLOBAL_SHADER(FMyComputeShader);
    SHADER_USE_PARAMETER_STRUCT(FMyComputeShader, FGlobalShader);

    BEGIN_SHADER_PARAMETER_STRUCT(FParameters, )
        SHADER_PARAMETER(FVector4f, TintColor)
        SHADER_PARAMETER(float, Intensity)
        SHADER_PARAMETER_RDG_TEXTURE_SRV(Texture2D, InputTexture)
        SHADER_PARAMETER_RDG_TEXTURE_UAV(RWTexture2D<float4>, OutputTexture)
    END_SHADER_PARAMETER_STRUCT()

    // 条件编译控制
    static bool ShouldCompilePermutation(
        const FGlobalShaderPermutationParameters& Parameters)
    {
        return IsFeatureLevelSupported(Parameters.Platform, ERHIFeatureLevel::SM5);
    }
};

// === MyGlobalShader.cpp ===
IMPLEMENT_GLOBAL_SHADER(FMyComputeShader,
    "/Engine/Private/MyComputeShader.usf",
    "MainCS",
    SF_Compute);
```

---

## 5. Shader Permutation（排列组合）

### 5.1 概念

同一个 Shader 源文件可以根据不同的宏定义组合编译出多个变体（Permutation）。这避免了运行时分支开销：

```
Shader 源码 (MyShader.usf)
    │
    ├── #if USE_NORMAL_MAP     ← Permutation 维度 1
    ├── #if QUALITY_LEVEL == 0 ← Permutation 维度 2
    │
    编译时展开:
    ├── Permutation 0: USE_NORMAL_MAP=0, QUALITY_LEVEL=0
    ├── Permutation 1: USE_NORMAL_MAP=1, QUALITY_LEVEL=0
    ├── Permutation 2: USE_NORMAL_MAP=0, QUALITY_LEVEL=1
    └── Permutation 3: USE_NORMAL_MAP=1, QUALITY_LEVEL=1
```

### 5.2 FShaderPermutationParameters

```cpp
struct FGlobalShaderPermutationParameters : public FShaderPermutationParameters
{
    const FName GlobalShaderName;
    EShaderPlatform Platform;
    int32 PermutationId;        // 排列组合 ID
    EShaderPermutationFlags Flags;
};
```

### 5.3 定义 Permutation 维度

```cpp
// 使用 FPermutationDomain 声明排列维度
class FMyShader : public FGlobalShader
{
public:
    // 声明布尔型排列维度
    class FUseNormalMapDim : SHADER_PERMUTATION_BOOL("USE_NORMAL_MAP");

    // 声明整数型排列维度
    class FQualityLevelDim : SHADER_PERMUTATION_RANGE_INT("QUALITY_LEVEL", 0, 3);

    // 声明枚举型排列维度
    class FShadingModelDim : SHADER_PERMUTATION_ENUM_CLASS("SHADING_MODEL",
                                                            EMyShadingModel);

    // 组合所有维度
    using FPermutationDomain = TShaderPermutationDomain<
        FUseNormalMapDim,
        FQualityLevelDim,
        FShadingModelDim
    >;

    static bool ShouldCompilePermutation(
        const FGlobalShaderPermutationParameters& Parameters)
    {
        FPermutationDomain PermDomain(Parameters.PermutationId);
        // 可以根据排列组合过滤不需要的变体
        if (PermDomain.Get<FQualityLevelDim>() > 1 &&
            !PermDomain.Get<FUseNormalMapDim>())
        {
            return false;  // 高质量但无法线贴图？不编译
        }
        return true;
    }
};
```

### 5.4 运行时选择 Permutation

```cpp
// 构建排列 ID
FMyShader::FPermutationDomain PermutationVector;
PermutationVector.Set<FMyShader::FUseNormalMapDim>(bHasNormalMap);
PermutationVector.Set<FMyShader::FQualityLevelDim>(QualityLevel);

// 获取对应 Shader 实例
TShaderMapRef<FMyShader> ComputeShader(
    GetGlobalShaderMap(FeatureLevel),
    PermutationVector);
```

---

## 6. 全局 Shader Map

```cpp
// 获取全局 Shader Map
FGlobalShaderMap* GlobalShaderMap = GetGlobalShaderMap(ERHIFeatureLevel::SM5);

// 从 Map 中获取 Shader 实例
TShaderMapRef<FMyComputeShader> Shader(GlobalShaderMap);
```

全局 Shader Map 结构：

```
FGlobalShaderMap
    ├── Section[Platform_A]
    │       ├── FMyShader (Permutation 0) → 编译后字节码
    │       ├── FMyShader (Permutation 1) → 编译后字节码
    │       └── ...
    ├── Section[Platform_B]
    └── ...
```

---

## 7. Permutation 数量控制

排列组合数量呈指数增长，需要谨慎控制：

```
维度 1: bool (2 选项)
维度 2: int range 0-3 (4 选项)
维度 3: enum 5 种
总排列数: 2 × 4 × 5 = 40 个变体

通过 ShouldCompilePermutation 过滤后可能只剩 15 个
```

最佳实践：
- 使用 `ShouldCompilePermutation()` 过滤无效组合
- 优先使用运行时分支（`if`）而非静态排列（`#if`）处理不影响性能的选项
- 将多个布尔维度合并为枚举维度

---

## 8. Shader Precache（预缓存）

```cpp
// Shader 可以声明预缓存行为
static EShaderPermutationPrecacheRequest ShouldPrecachePermutation(
    const FGlobalShaderPermutationParameters& Parameters)
{
    return EShaderPermutationPrecacheRequest::Default;
}
```

预缓存策略：
- `Default`：跟随全局设置
- `Always`：始终预缓存
- `Never`：从不预缓存
- `Optional`：可选预缓存

---

## 9. 小结

全局 Shader 是 UE5 中最基础的 Shader 类型，通过 `FGlobalShader` 基类和 `IMPLEMENT_GLOBAL_SHADER` 宏注册到引擎的 Shader 编译系统。Permutation 机制允许同一份 Shader 源码通过宏定义组合编译出多个优化变体，在运行时根据条件选择最佳版本。`TShaderPermutationDomain` 提供了类型安全的排列维度管理，而 `ShouldCompilePermutation()` 过滤器有效控制了排列数量爆炸。
