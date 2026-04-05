# 第17.3节 参数与绑定系统

> **源码路径**：
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraParameterStore.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraParameterBinding.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraCommon.h`
> - `Engine/Plugins/FX/Niagara/Source/NiagaraCore/Public/NiagaraCore.h`

## 17.3.1 概述

Niagara 的参数系统是其模块化架构的数据基础。参数通过**命名空间**组织，通过**绑定**在不同层级之间传递数据。

```
┌──────────────────────────────────────────────────────┐
│              Niagara 参数命名空间                       │
├──────────────────────────────────────────────────────┤
│                                                       │
│  System.*                                             │
│  ├── System.Age          (系统已存活时间)              │
│  ├── System.DeltaTime    (帧间隔)                     │
│  └── System.ExecutionCount                            │
│                                                       │
│  Emitter.*                                            │
│  ├── Emitter.Age         (发射器已存活时间)            │
│  ├── Emitter.SpawnRate   (生成速率)                    │
│  └── Emitter.LoopCount                                │
│                                                       │
│  Particle.*                                           │
│  ├── Particle.Position   (粒子位置)                    │
│  ├── Particle.Velocity   (粒子速度)                    │
│  ├── Particle.Color      (粒子颜色)                    │
│  ├── Particle.Age        (粒子年龄)                    │
│  ├── Particle.Lifetime   (粒子寿命)                    │
│  ├── Particle.Mass       (粒子质量)                    │
│  └── Particle.Size       (粒子大小)                    │
│                                                       │
│  User.*                                               │
│  ├── User.Color          (用户暴露的颜色参数)          │
│  ├── User.SpawnRate      (用户暴露的生成率)            │
│  └── User.*              (可从蓝图/C++ 设置)          │
│                                                       │
│  Module.*                                             │
│  └── Module.* (Module 的本地参数，仅在 Module 内可见)  │
│                                                       │
│  Engine.*                                             │
│  ├── Engine.Owner.Position (组件位置)                  │
│  └── Engine.DeltaTime      (引擎帧间隔)               │
│                                                       │
│  Transient.*                                          │
│  └── Transient.* (临时中间值，不跨帧保留)              │
│                                                       │
└──────────────────────────────────────────────────────┘
```

## 17.3.2 FNiagaraVariable

`FNiagaraVariable` 是 Niagara 参数的基本表示：

```cpp
// 基础变量信息（无值）
USTRUCT()
struct FNiagaraVariableBase
{
    UPROPERTY()
    FName Name;        // 如 "Particle.Position"

    UPROPERTY()
    FNiagaraTypeDefinitionHandle TypeDefHandle;
    // 类型：Float, Vector3, Color, Quat, Matrix, DataInterface...
};

// 带值的变量
USTRUCT()
struct FNiagaraVariable : public FNiagaraVariableBase
{
    // 值存储（原始字节）
    TArray<uint8> VarData;

    // 类型化访问
    template<typename T>
    T GetValue() const;

    template<typename T>
    void SetValue(const T& Value);
};
```

### FNiagaraTypeDefinition

```cpp
struct FNiagaraTypeDefinition
{
    // 基本类型
    static const FNiagaraTypeDefinition& GetFloatDef();
    static const FNiagaraTypeDefinition& GetIntDef();
    static const FNiagaraTypeDefinition& GetBoolDef();
    static const FNiagaraTypeDefinition& GetVec2Def();
    static const FNiagaraTypeDefinition& GetVec3Def();
    static const FNiagaraTypeDefinition& GetVec4Def();
    static const FNiagaraTypeDefinition& GetColorDef();
    static const FNiagaraTypeDefinition& GetQuatDef();
    static const FNiagaraTypeDefinition& GetMatrix4Def();
    static const FNiagaraTypeDefinition& GetPositionDef(); // LWC Position

    // UStruct 包装
    UScriptStruct* Struct;
    UClass* Class;       // 用于 Data Interface 类型
};
```

## 17.3.3 FNiagaraParameterStore

`FNiagaraParameterStore` 是参数存储容器，管理一组命名参数的值：

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraParameterStore.h
USTRUCT()
struct FNiagaraParameterStore
{
    GENERATED_BODY()

    //=== 参数数据 ===
    UPROPERTY()
    TArray<FNiagaraVariableWithOffset> SortedParameterOffsets;
    // 参数名 → 数据偏移的有序映射

    UPROPERTY()
    TArray<uint8> ParameterData;
    // 所有参数值的原始字节存储

    //=== Data Interface 引用 ===
    UPROPERTY()
    TArray<TObjectPtr<UNiagaraDataInterface>> DataInterfaces;

    //=== UObject 引用 ===
    UPROPERTY()
    TArray<TObjectPtr<UObject>> UObjects;

    //=== 参数绑定 ===
    // 从其他 ParameterStore 绑定参数
    void Bind(FNiagaraParameterStoreBinding& Binding,
              const FNiagaraParameterStore* SourceStore);

    //=== 参数读写 ===
    template<typename T>
    void SetParameterValue(const T& Value, const FNiagaraVariable& Param);

    template<typename T>
    T GetParameterValue(const FNiagaraVariable& Param) const;

    void SetDataInterface(UNiagaraDataInterface* DI, int32 Index);

    //=== 变化通知 ===
    void MarkDirty();
    bool IsDirty() const;
};
```

### 内存布局

```
ParameterData (连续字节数组):
┌──────────┬──────────┬──────────┬──────────────┐
│ Float(4B) │ Vec3(12B)│ Color(16)│ Int(4B)      │
│ Offset: 0 │ Offset:4 │ Offset:16│ Offset:32    │
└──────────┴──────────┴──────────┴──────────────┘

SortedParameterOffsets:
[{Name:"Emitter.Age",     Offset:0,  Size:4  }]
[{Name:"Particle.Position",Offset:4,  Size:12 }]
[{Name:"Particle.Color",  Offset:16, Size:16 }]
[{Name:"Particle.ID",     Offset:32, Size:4  }]
```

## 17.3.4 参数绑定（Binding）

绑定定义了参数如何在不同 ParameterStore 之间传递：

```cpp
struct FNiagaraParameterStoreBinding
{
    // 参数数据绑定
    struct FParameterBinding
    {
        uint16 SrcOffset;    // 源 Store 中的字节偏移
        uint16 DestOffset;   // 目标 Store 中的字节偏移
        uint16 Size;         // 数据大小
    };
    TArray<FParameterBinding> ParameterBindings;

    // Data Interface 绑定
    struct FInterfaceBinding
    {
        uint16 SrcOffset;    // 源 DI 数组索引
        uint16 DestOffset;   // 目标 DI 数组索引
    };
    TArray<FInterfaceBinding> InterfaceBindings;

    // UObject 绑定
    struct FUObjectBinding
    {
        uint16 SrcOffset;
        uint16 DestOffset;
    };
    TArray<FUObjectBinding> UObjectBindings;

    // 执行绑定：将源 Store 的值拷贝到目标 Store
    void Apply(const FNiagaraParameterStore& SourceStore,
               FNiagaraParameterStore& DestStore) const;
};
```

### 绑定层级流

```
┌─────────────────────────────────────────────────┐
│          参数绑定数据流                            │
│                                                  │
│  Engine ParameterStore (Engine.*)                │
│    │ 绑定                                        │
│    v                                             │
│  System ParameterStore (System.*)                │
│    │ 绑定                                        │
│    v                                             │
│  User ParameterStore (User.*)                    │
│    │ 绑定                                        │
│    v                                             │
│  Emitter ParameterStore (Emitter.*)              │
│    │ 绑定                                        │
│    v                                             │
│  Particle DataSet (Particle.*)                   │
│    → 作为 SoA 存储在 FNiagaraDataSet 中           │
│                                                  │
│  绑定在 Tick 开始时执行:                           │
│  System ← Engine                                 │
│  Emitter ← System + User                         │
│  Script 执行时读写 Particle 数据                   │
└─────────────────────────────────────────────────┘
```

## 17.3.5 User 参数 — 外部接口

`User.*` 命名空间的参数是 Niagara 系统暴露给外部的接口：

```cpp
// C++ 中设置 User 参数
UNiagaraComponent* NiagaraComp = ...;

// 设置 float 参数
NiagaraComp->SetVariableFloat(FName("User.SpawnRate"), 100.0f);

// 设置 Vector 参数
NiagaraComp->SetVariableVec3(FName("User.TargetPosition"),
                              FVector(100, 200, 0));

// 设置 LinearColor 参数
NiagaraComp->SetVariableLinearColor(FName("User.Color"),
                                     FLinearColor::Red);

// 设置 Object 参数 (如 StaticMesh)
NiagaraComp->SetVariableObject(FName("User.MeshSource"), MyMesh);

// 设置 Data Interface 参数
NiagaraComp->SetVariableDataInterface(FName("User.MeshDI"), MyMeshDI);
```

### 蓝图中设置

```
Set Niagara Variable (Float)
  Target: Niagara Component
  Variable Name: "User.SpawnRate"
  Value: 100.0

Set Niagara Variable (Linear Color)
  Target: Niagara Component
  Variable Name: "User.Color"
  Value: (1.0, 0.0, 0.0, 1.0)
```

## 17.3.6 FNiagaraParameterBinding

`FNiagaraParameterBinding` 用于在蓝图/资产中配置参数引用：

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraParameterBinding.h
USTRUCT()
struct FNiagaraParameterBinding
{
    GENERATED_BODY()

    // 绑定的参数
    UPROPERTY(EditAnywhere)
    FNiagaraVariableBase Parameter;

    // 是否有效
    bool IsValid() const;

    // 在 DataSet 中查找绑定的偏移
    int32 FindOffset(const FNiagaraDataSetCompiledData& Data) const;
};
```

## 17.3.7 RapidIterationParameters

Module 的"快速迭代参数"允许在编辑器中调整值而无需重新编译：

```
┌─────────────────────────────────────────────┐
│  RapidIterationParameters                    │
│                                              │
│  普通参数变化 → 需要重新编译 Script            │
│  → 编辑器中等待数秒                           │
│                                              │
│  RapidIteration 参数 → 直接写入 Store         │
│  → 即时生效，无需编译                          │
│                                              │
│  在 Module 中标记为 RapidIteration:           │
│  → 编辑器 Details 面板中的普通数值参数          │
│  → 存储在 Script 的 RapidIterationParams 中   │
│  → 运行时直接覆盖到 ParameterStore            │
└─────────────────────────────────────────────┘
```

## 17.3.8 FNiagaraDataSet — 粒子数据存储

Particle 级别的参数存储在 `FNiagaraDataSet` 中，采用 SoA（Structure of Arrays）布局：

```
AoS (结构数组) — 传统方式:
Particle[0] = {Pos, Vel, Color, Age}
Particle[1] = {Pos, Vel, Color, Age}
...

SoA (数组结构) — Niagara 方式:
Position[] = [Pos0, Pos1, Pos2, ...]
Velocity[] = [Vel0, Vel1, Vel2, ...]
Color[]    = [Col0, Col1, Col2, ...]
Age[]      = [Age0, Age1, Age2, ...]

SoA 优势:
- 更好的缓存命中率（同类型数据连续存储）
- 更适合 SIMD 向量化处理
- 更适合 GPU Compute Buffer 布局
```

## 17.3.9 小结

| 组件 | 职责 |
|------|------|
| `FNiagaraVariable` | 带类型的命名参数 |
| `FNiagaraParameterStore` | 参数值的容器存储 |
| `FNiagaraParameterStoreBinding` | Store 间的参数绑定 |
| 命名空间 | System/Emitter/Particle/User/Engine/Module/Transient |
| `User.*` 参数 | 外部可设置的暴露参数 |
| RapidIteration | 无需重编译的快速调整参数 |
| `FNiagaraDataSet` | Particle 数据的 SoA 存储 |
