# 第9.1节 UMaterial / UMaterialInstance / UMaterialInterface 层级

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Public/Materials/Material.h`
> - `Engine/Source/Runtime/Engine/Public/Materials/MaterialInterface.h`
> - `Engine/Source/Runtime/Engine/Classes/Materials/MaterialInstance.h`
> **核心类**：`UMaterialInterface`、`UMaterial`、`UMaterialInstance`、`UMaterialInstanceDynamic`

---

## 1. 材质类层级

```
UMaterialInterface (抽象基类)
    │
    ├── UMaterial (主材质，包含完整节点图)
    │       └── 编译为 Shader 代码
    │
    └── UMaterialInstance (实例化，参数覆盖)
            │
            ├── UMaterialInstanceConstant (编辑器/资产实例)
            │
            └── UMaterialInstanceDynamic (运行时动态实例)
                    └── 通过 SetScalarParameter/SetVectorParameter 动态修改
```

---

## 2. UMaterialInterface — 材质基接口

所有材质类型的公共接口，Renderer 只需面向此接口编程：

```cpp
// Engine/Source/Runtime/Engine/Public/Materials/MaterialInterface.h
UCLASS(Abstract)
class UMaterialInterface : public UObject
{
    GENERATED_BODY()

public:
    // 获取用于渲染的材质（可能需要回退）
    virtual UMaterial* GetMaterial() = 0;
    virtual const UMaterial* GetMaterial() const = 0;

    // 获取材质实例（如果是实例的话）
    virtual UMaterialInstance* GetMaterialInstance();

    // 渲染相关
    virtual FMaterialResource* GetMaterialResource(
        ERHIFeatureLevel::Type FeatureLevel) = 0;

    // Shading Model
    virtual FMaterialShadingModelField GetShadingModels() const;

    // 材质域
    virtual EMaterialDomain GetMaterialDomain() const;

    // Blend Mode
    virtual EBlendMode GetBlendMode() const;

    // 参数查询
    virtual bool GetScalarParameterValue(
        const FHashedMaterialParameterInfo& Info,
        float& OutValue) const;
    virtual bool GetVectorParameterValue(
        const FHashedMaterialParameterInfo& Info,
        FLinearColor& OutValue) const;
    virtual bool GetTextureParameterValue(
        const FHashedMaterialParameterInfo& Info,
        UTexture*& OutValue) const;
};
```

---

## 3. UMaterial — 主材质

`UMaterial` 是材质系统的核心，包含完整的材质表达式节点图和编译逻辑：

```cpp
// Engine/Source/Runtime/Engine/Public/Materials/Material.h
UCLASS(hidecategories=Object, MinimalAPI, BlueprintType)
class UMaterial : public UMaterialInterface
{
    GENERATED_BODY()

public:
    // 材质域 (Surface / DeferredDecal / PostProcess / ...)
    UPROPERTY(EditAnywhere)
    TEnumAsByte<EMaterialDomain> MaterialDomain;

    // Blend Mode
    UPROPERTY(EditAnywhere)
    TEnumAsByte<EBlendMode> BlendMode;

    // Shading Model
    UPROPERTY(EditAnywhere)
    TEnumAsByte<EMaterialShadingModel> ShadingModel;

    // 双面渲染
    UPROPERTY(EditAnywhere)
    uint8 TwoSided : 1;

    // 材质表达式节点
    UPROPERTY()
    TArray<TObjectPtr<UMaterialExpression>> Expressions;

    // 材质输入引脚
    FColorMaterialInput BaseColor;
    FScalarMaterialInput Metallic;
    FScalarMaterialInput Specular;
    FScalarMaterialInput Roughness;
    FVectorMaterialInput Normal;
    FColorMaterialInput EmissiveColor;
    FScalarMaterialInput Opacity;
    // ... 更多输入 ...

    // 编译
    void CacheResourceShadersForRendering();

private:
    // 材质资源（包含编译后的 Shader）
    TArray<FMaterialResource*> MaterialResources;
};
```

---

## 4. UMaterialInstance — 材质实例

材质实例允许在不重新编译 Shader 的情况下覆盖父材质的参数：

```cpp
UCLASS(Abstract, MinimalAPI)
class UMaterialInstance : public UMaterialInterface
{
    GENERATED_BODY()

public:
    // 父材质（可以是 UMaterial 或另一个 UMaterialInstance）
    UPROPERTY(EditAnywhere)
    TObjectPtr<UMaterialInterface> Parent;

    // 参数覆盖
    UPROPERTY(EditAnywhere)
    TArray<FScalarParameterValue> ScalarParameterValues;

    UPROPERTY(EditAnywhere)
    TArray<FVectorParameterValue> VectorParameterValues;

    UPROPERTY(EditAnywhere)
    TArray<FTextureParameterValue> TextureParameterValues;

    UPROPERTY(EditAnywhere)
    TArray<FStaticSwitchParameter> StaticParameters;  // 编译时常量
};
```

### 参数继承链

```
UMaterial (Parent)
    │ BaseColor = (1, 0, 0)  ← 默认红色
    │ Roughness = 0.5
    │
    ├── UMaterialInstanceConstant (MI_Wood)
    │   │ BaseColor = (0.6, 0.4, 0.2)  ← 覆盖为木色
    │   │ Roughness = (不覆盖, 继承 0.5)
    │   │
    │   └── UMaterialInstanceDynamic (运行时)
    │       Roughness = 0.8  ← 运行时动态修改
    │
    └── UMaterialInstanceConstant (MI_Metal)
        BaseColor = (0.8, 0.8, 0.8)
        Metallic = 1.0
```

---

## 5. UMaterialInstanceDynamic — 运行时动态实例

```cpp
// 创建动态材质实例
UMaterialInstanceDynamic* DynMat =
    UMaterialInstanceDynamic::Create(ParentMaterial, nullptr);

// 动态修改参数
DynMat->SetScalarParameterValue("Roughness", 0.8f);
DynMat->SetVectorParameterValue("TintColor",
    FLinearColor(1.0f, 0.5f, 0.0f));
DynMat->SetTextureParameterValue("DiffuseTexture", MyTexture);

// 应用到 Mesh Component
MeshComponent->SetMaterial(0, DynMat);
```

**注意**：每个 `UMaterialInstanceDynamic` 实例都可以有独立的参数值，但共享父材质的 Shader 编译结果。

---

## 6. Static Switch Parameter 与动态参数的区别

```
+----------------------+--------------------+--------------------+
| 特性                  | Static Parameter  | Dynamic Parameter  |
+----------------------+--------------------+--------------------+
| 修改时机             | 编辑器中/Cook前    | 运行时任意时刻     |
| 需要重编译 Shader    | 是                 | 否                 |
| 性能影响             | 无（编译时剔除）   | GPU读取常量Buffer  |
| 用途                 | 开关功能分支       | 调整颜色/数值/纹理 |
| 实现                 | #if 宏             | Uniform 变量       |
+----------------------+--------------------+--------------------+
```

---

## 7. FMaterialResource 与渲染桥接

`FMaterialResource` 是材质在渲染层的代表，包含编译后的 Shader Map：

```
UMaterial / UMaterialInstance
    │
    └── FMaterialResource (每个 Feature Level 一个)
            │
            ├── FMaterialShaderMap (编译后的 Shader 集合)
            │       ├── 各 Shader Type 的 Permutation
            │       └── 绑定信息
            │
            ├── 材质属性缓存
            │       ├── BlendMode
            │       ├── ShadingModel
            │       └── MaterialDomain
            │
            └── 渲染代理 (FMaterialRenderProxy)
                    └── 传递参数到渲染线程
```

---

## 8. 材质代理模式

与组件类似，材质使用代理模式在游戏线程和渲染线程间传递数据：

```
游戏线程:                        渲染线程:
UMaterialInterface               FMaterialRenderProxy
    │                                │
    │ GetRenderProxy()               │ 提供参数数据
    │ ───────────────────────────▶   │
    │                                │
    │ SetScalarParameter()           │ UpdateDeferredCachedUniformExpressions()
    │ ───────────────────────────▶   │
```

---

## 9. 层级设计优势

```
设计目标                    实现方式
┌────────────────────────┐  ┌──────────────────────────────┐
│ Shader 编译一次复用多次│──▶│ UMaterial 编译, Instance 覆盖 │
│ 运行时参数调整         │──▶│ UMaterialInstanceDynamic     │
│ 编辑器高效预览         │──▶│ UMaterialInstanceConstant    │
│ 参数继承/覆盖          │──▶│ Parent 链 + 参数数组         │
│ 渲染线程安全           │──▶│ FMaterialRenderProxy 代理    │
└────────────────────────┘  └──────────────────────────────┘
```

---

## 10. 小结

UE5 的材质系统通过 `UMaterialInterface` 基类统一了材质和材质实例的接口。`UMaterial` 承载完整的节点图和 Shader 编译逻辑，`UMaterialInstance` 通过参数覆盖实现低成本的材质变体，`UMaterialInstanceDynamic` 支持运行时动态修改。这种分层设计在保证灵活性的同时最小化了 Shader 编译次数和内存开销。
