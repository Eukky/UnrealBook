# 第9.2节 材质表达式节点图与编译流程

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Public/Materials/MaterialExpression.h`
> - `Engine/Source/Runtime/Engine/Private/Materials/HLSLMaterialTranslator.h`
> **核心类**：`UMaterialExpression`、`FHLSLMaterialTranslator`、`FMaterialCompiler`

---

## 1. 材质节点图概述

UE5 材质编辑器使用可视化节点图定义材质行为。每个节点对应一个 `UMaterialExpression` 子类，节点间的连接定义了数据流动：

```
[TextureSample]──Color──▶[Multiply]──▶[BaseColor]
                            ▲
[ScalarParameter]──────────┘

[TextureSample]──Normal──▶[Normal]

[ScalarParameter "Roughness"]──▶[Roughness]
```

---

## 2. UMaterialExpression 基类

```cpp
// Engine/Source/Runtime/Engine/Public/Materials/MaterialExpression.h
UCLASS(Abstract, hidecategories=Object, MinimalAPI)
class UMaterialExpression : public UObject
{
    GENERATED_BODY()

public:
    // 所属材质
    UPROPERTY()
    TObjectPtr<UMaterial> Material;

    // 节点在编辑器中的位置
    UPROPERTY()
    int32 MaterialExpressionEditorX;
    UPROPERTY()
    int32 MaterialExpressionEditorY;

    // 编译此表达式为 Shader 代码
    virtual int32 Compile(FMaterialCompiler* Compiler,
                          int32 OutputIndex) { return INDEX_NONE; }

    // 获取输入/输出
    virtual const TArray<FExpressionInput*> GetInputs();
    virtual FExpressionOutput& GetOutputs(int32 OutputIndex);

    // 描述信息
    virtual FText GetCaption() const;
    virtual FName GetParameterName() const;
};
```

### 输入输出连接

```cpp
// 表达式输入
struct FExpressionInput
{
    TObjectPtr<UMaterialExpression> Expression; // 连接的表达式
    int32 OutputIndex;                          // 连接的输出端口
    FName InputName;                            // 输入名称
    int32 Mask, MaskR, MaskG, MaskB, MaskA;    // 通道掩码
};

// 表达式输出
struct FExpressionOutput
{
    FName OutputName;
    int32 Mask, MaskR, MaskG, MaskB, MaskA;
};
```

---

## 3. 常见材质表达式节点

```
+-------------------------------+------------------------------+
| 节点类                         | 功能                         |
+-------------------------------+------------------------------+
| UMaterialExpressionAdd        | 两输入相加                   |
| UMaterialExpressionMultiply   | 两输入相乘                   |
| UMaterialExpressionTextureSample | 纹理采样                  |
| UMaterialExpressionScalarParameter | 标量参数（运行时可调） |
| UMaterialExpressionVectorParameter | 向量参数（运行时可调） |
| UMaterialExpressionTextureParameter | 纹理参数             |
| UMaterialExpressionStaticSwitch | 静态开关（编译时分支）     |
| UMaterialExpressionIf        | 条件分支                     |
| UMaterialExpressionFresnel   | 菲涅尔效果                   |
| UMaterialExpressionTime      | 时间值                       |
| UMaterialExpressionWorldPosition | 世界坐标                 |
| UMaterialExpressionNormalize | 归一化                       |
+-------------------------------+------------------------------+
```

---

## 4. FMaterialCompiler 接口

`FMaterialCompiler` 是材质表达式编译的抽象接口：

```cpp
class FMaterialCompiler
{
public:
    // 常量
    virtual int32 Constant(float X) = 0;
    virtual int32 Constant2(float X, float Y) = 0;
    virtual int32 Constant3(float X, float Y, float Z) = 0;
    virtual int32 Constant4(float X, float Y, float Z, float W) = 0;

    // 运算
    virtual int32 Add(int32 A, int32 B) = 0;
    virtual int32 Mul(int32 A, int32 B) = 0;
    virtual int32 Sub(int32 A, int32 B) = 0;
    virtual int32 Div(int32 A, int32 B) = 0;
    virtual int32 Dot(int32 A, int32 B) = 0;

    // 纹理采样
    virtual int32 TextureSample(int32 TextureIndex,
                                int32 CoordinateIndex,
                                EMaterialSamplerType SamplerType) = 0;

    // 参数
    virtual int32 ScalarParameter(FName Name, float DefaultValue) = 0;
    virtual int32 VectorParameter(FName Name, FLinearColor DefaultValue) = 0;

    // 内建函数
    virtual int32 WorldPosition(EWorldPositionIncludedOffsets) = 0;
    virtual int32 CameraWorldPosition() = 0;
    virtual int32 VertexNormal() = 0;
};
```

每个方法返回一个 `int32` 代码索引（Code Chunk Index），编译器内部维护代码片段列表。

---

## 5. FHLSLMaterialTranslator — HLSL 代码生成

`FHLSLMaterialTranslator` 是 `FMaterialCompiler` 的具体实现，将节点图翻译为 HLSL 代码：

```cpp
// Engine/Source/Runtime/Engine/Private/Materials/HLSLMaterialTranslator.h
class FHLSLMaterialTranslator : public FMaterialCompiler
{
    // 代码片段存储
    TArray<FString> CodeChunks;

    // 实现 Compile 接口
    virtual int32 Add(int32 A, int32 B) override
    {
        // 生成: "(Code_A + Code_B)"
        FString Code = FString::Printf(TEXT("(%s + %s)"),
            *GetCodeChunk(A), *GetCodeChunk(B));
        return AddCodeChunk(Code);
    }

    virtual int32 TextureSample(...) override
    {
        // 生成: "Texture2DSample(Tex, Sampler, UV)"
        // ...
    }

    // 生成最终 HLSL
    FString GenerateFinalCode();
};
```

---

## 6. 编译流程

### 6.1 整体流程

```
UMaterial 保存/修改
    │
    ▼
UMaterial::CacheResourceShadersForRendering()
    │
    ▼
FMaterial::BeginCompileShaderMap()
    │
    ├── 创建 FHLSLMaterialTranslator
    │
    ├── 遍历材质输入引脚 (BaseColor, Normal, Roughness, ...)
    │       │
    │       └── 对每个引脚:
    │               InputExpression->Compile(Translator, OutputIndex)
    │                   │
    │                   ├── 递归编译连接的表达式树
    │                   │
    │                   └── 生成 HLSL 代码片段
    │
    ├── FHLSLMaterialTranslator::GenerateFinalCode()
    │       │
    │       ├── 组装材质函数:
    │       │   float3 GetMaterialBaseColor() { return ...; }
    │       │   float  GetMaterialRoughness() { return ...; }
    │       │   float3 GetMaterialNormal()    { return ...; }
    │       │
    │       └── 插入材质模板代码
    │
    ├── 生成完整 HLSL 文件
    │
    └── 提交到 Shader 编译系统
            │
            ├── 为每个 Shader Type × Vertex Factory × Permutation 编译
            │
            └── 结果存入 FMaterialShaderMap
```

### 6.2 递归编译示例

```
材质节点图:
    [Texture] ──▶ [Multiply] ──▶ [BaseColor]
                      ▲
    [Scalar: 0.8] ───┘

编译过程:
    Compile(BaseColor)
        → Compile(Multiply)
            → A = Compile(TextureSample) → "Tex.Sample(Sampler, UV)"
            → B = Compile(Scalar: 0.8)  → "Material.ScalarParam_0"
            → return "(A * B)"
        → "Tex.Sample(Sampler, UV) * Material.ScalarParam_0"

生成的 HLSL:
    float3 GetMaterialBaseColor()
    {
        float4 TexColor = Texture2DSample(Material_Texture2D_0,
                                          Material_Texture2D_0Sampler,
                                          GetTexCoord0());
        return TexColor.rgb * Material.ScalarParam_0;
    }
```

---

## 7. 材质模板系统

编译后的材质代码被插入到预定义的 Shader 模板中：

```
MaterialTemplate.usf (材质模板)
    │
    ├── #include "Common.ush"
    ├── #include "MaterialShared.ush"
    │
    ├── // 自动生成的材质函数
    ├── float3 GetMaterialBaseColor()   { ... }
    ├── float  GetMaterialMetallic()    { ... }
    ├── float  GetMaterialRoughness()   { ... }
    ├── float3 GetMaterialNormal()      { ... }
    ├── float3 GetMaterialEmissive()    { ... }
    ├── float  GetMaterialOpacity()     { ... }
    │
    └── // 主入口由 Shader Type 提供
        // BasePassPixelShader.usf 调用上述函数
```

---

## 8. Material IR (中间表示)

UE5 引入了 Material IR 作为材质编译的新中间表示：

```cpp
// Engine/Source/Runtime/Engine/Private/Materials/MaterialIRInternal.h
namespace MIR
{
    class FEmitter;      // IR 发射器
    struct FValue;       // IR 值节点

    // Material IR 提供了更优的优化机会:
    // - 常量折叠
    // - 死代码消除
    // - 公共子表达式提取
}
```

```
节点图 → Material IR → 优化 Pass → HLSL 生成
                ↑ 新路径
节点图 → FHLSLMaterialTranslator → HLSL 生成
                ↑ 传统路径
```

---

## 9. 小结

UE5 材质编译流程从可视化节点图出发，通过 `UMaterialExpression::Compile()` 递归遍历节点树，由 `FHLSLMaterialTranslator` 将每个节点转换为 HLSL 代码片段，最终组装为完整的材质函数集合。这些函数被插入 Shader 模板后提交到 Shader 编译管线。整个过程实现了可视化编辑与高效 GPU 代码之间的自动转换。
