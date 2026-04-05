# 第9.4节 材质参数集合

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Materials/MaterialParameterCollection.h`
> **核心类**：`UMaterialParameterCollection`、`UMaterialParameterCollectionInstance`

---

## 1. 概述

`UMaterialParameterCollection` (MPC) 是 UE5 提供的全局材质参数容器。它允许定义一组可在任意材质中引用的参数，修改 MPC 中的值会同时影响所有引用它的材质，无需逐个修改材质实例。

```
典型用途:
    ├── 全局风参数 (风向、风速)
    ├── 全局时间/天气参数
    ├── 交互系统参数 (角色位置传入 Shader)
    └── 全局调色参数
```

---

## 2. UMaterialParameterCollection

```cpp
UCLASS(hidecategories=object, MinimalAPI, BlueprintType)
class UMaterialParameterCollection : public UObject
{
    GENERATED_BODY()

public:
    // 标量参数定义
    UPROPERTY(EditAnywhere)
    TArray<FCollectionScalarParameter> ScalarParameters;

    // 向量参数定义
    UPROPERTY(EditAnywhere)
    TArray<FCollectionVectorParameter> VectorParameters;

    // 全局唯一标识
    UPROPERTY()
    FGuid StateId;
};

struct FCollectionScalarParameter
{
    UPROPERTY(EditAnywhere)
    FName ParameterName;

    UPROPERTY(EditAnywhere)
    float DefaultValue;

    UPROPERTY()
    FGuid Id;
};

struct FCollectionVectorParameter
{
    UPROPERTY(EditAnywhere)
    FName ParameterName;

    UPROPERTY(EditAnywhere)
    FLinearColor DefaultValue;

    UPROPERTY()
    FGuid Id;
};
```

---

## 3. UMaterialParameterCollectionInstance

运行时，每个 World 持有 MPC 的实例副本，允许不同关卡拥有不同的参数值：

```cpp
UCLASS()
class UMaterialParameterCollectionInstance : public UObject
{
    GENERATED_BODY()

public:
    // 所属的 MPC 资产
    UPROPERTY()
    TObjectPtr<UMaterialParameterCollection> Collection;

    // 运行时参数值
    TArray<float> ScalarParameterValues;
    TArray<FLinearColor> VectorParameterValues;

    // 设置参数值
    bool SetScalarParameterValue(FName ParameterName, float Value);
    bool SetVectorParameterValue(FName ParameterName,
                                  const FLinearColor& Value);

    // 获取参数值
    bool GetScalarParameterValue(FName ParameterName,
                                  float& OutValue) const;
    bool GetVectorParameterValue(FName ParameterName,
                                  FLinearColor& OutValue) const;
};
```

---

## 4. 使用流程

### 4.1 创建 MPC 资产

```
Content Browser → 右键 → Materials & Textures → Material Parameter Collection

添加参数:
    ├── Scalar: "WindSpeed" = 1.0
    ├── Scalar: "WindPhase" = 0.0
    ├── Vector: "WindDirection" = (1, 0, 0, 0)
    └── Vector: "PlayerPosition" = (0, 0, 0, 0)
```

### 4.2 在材质中引用

```
材质编辑器:
    [CollectionParameter: WindSpeed] ──▶ [Multiply] ──▶ [World Position Offset]
    [CollectionParameter: WindDirection] ──┘
```

对应的 `UMaterialExpressionCollectionParameter` 节点引用 MPC 中的参数。

### 4.3 运行时更新参数

```cpp
// Blueprint 或 C++ 代码中
UWorld* World = GetWorld();
UMaterialParameterCollectionInstance* MPCInstance =
    World->GetParameterCollectionInstance(MyMPC);

// 更新参数 (线程安全)
MPCInstance->SetScalarParameterValue("WindSpeed", 2.5f);
MPCInstance->SetVectorParameterValue("PlayerPosition",
    FLinearColor(X, Y, Z, 0));
```

---

## 5. 与 Shader 的绑定机制

MPC 参数通过 Uniform Buffer 传递给 Shader：

```
MPC 数据流:
    SetScalarParameterValue("WindSpeed", 2.5)
        │
        ├── 更新 UMaterialParameterCollectionInstance 中的值
        │
        ├── 标记 Uniform Buffer 需要更新
        │
        ├── 渲染线程: 更新 FRHIUniformBuffer 内容
        │
        └── Shader 中读取:
                float Speed = MaterialCollection0.Params[ParamIndex];
```

### Uniform Buffer 布局

```
MaterialParameterCollection Uniform Buffer:
    ┌──────────────────────────────────┐
    │ float4 VectorParams[MaxVectors]  │  ← 向量参数打包
    │ float  ScalarParams[MaxScalars]  │  ← 标量参数打包
    └──────────────────────────────────┘
```

---

## 6. 参数限制与性能

```
+------------------+------+
| 限制              | 值   |
+------------------+------+
| 最大标量参数数    | 1024 |
| 最大向量参数数    | 1024 |
| 每个材质引用 MPC  | 2 个 |
+------------------+------+
```

### 性能特点

- **更新开销低**：修改 MPC 参数只需更新 Uniform Buffer，不触发 Shader 重编译
- **批量影响**：一次更新影响所有引用此 MPC 的材质
- **无额外 Draw Call**：参数通过全局 Uniform Buffer 传递，不增加绘制批次

---

## 7. 与其他参数机制的对比

```
+-------------------------+------------------+------------------+
| 机制                    | MPC              | Material Instance|
+-------------------------+------------------+------------------+
| 作用范围               | 全局(per-World)  | 单个实例         |
| 影响材质数             | 所有引用者       | 仅自身           |
| 更新方式               | 名称查找         | 直接设置         |
| 用途                   | 全局共享参数     | 每对象独立参数   |
| 内存开销               | 单个 UB          | 每实例一份       |
+-------------------------+------------------+------------------+
```

---

## 8. 最佳实践

1. **全局效果参数**使用 MPC（风、天气、全局时间偏移）
2. **每对象参数**使用 `UMaterialInstanceDynamic`（颜色、损伤程度）
3. 避免每帧创建/销毁 MPC Instance
4. 批量更新参数时，一次性设置所有值以减少同步开销
5. 参数名称使用有意义的命名，避免运行时拼写错误

---

## 9. 小结

`UMaterialParameterCollection` 提供了一种高效的全局材质参数广播机制。通过 Uniform Buffer 绑定，MPC 参数的更新无需重编译 Shader，且一次修改可影响所有引用材质。它特别适合全局环境效果（如风、天气）和需要从 Gameplay 传入 Shader 的交互参数。
