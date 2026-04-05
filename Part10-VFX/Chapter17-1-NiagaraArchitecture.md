# 第17.1节 Niagara 架构：System, Emitter, Module, Script

> **源码路径**：
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraSystem.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraEmitter.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraScript.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraSystemInstance.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraCommon.h`

## 17.1.1 概述

Niagara 是 UE5 的下一代粒子/VFX 系统，采用完全模块化的架构设计。相比 Cascade，Niagara 提供了可编程的模块系统和更灵活的数据流管线。

```
┌──────────────────────────────────────────────────────┐
│                Niagara 层级架构                        │
│                                                       │
│  UNiagaraSystem (系统资产)                             │
│  ├── SystemSpawnScript                                │
│  ├── SystemUpdateScript                               │
│  ├── EmitterHandle[0] → UNiagaraEmitter              │
│  │   ├── EmitterSpawnScript                           │
│  │   ├── EmitterUpdateScript                          │
│  │   ├── ParticleSpawnScript                          │
│  │   ├── ParticleUpdateScript                         │
│  │   ├── EventHandlerScripts[]                        │
│  │   ├── SimulationStages[] (GPU Sim Stages)          │
│  │   └── RendererProperties[] (Sprite/Mesh/Ribbon)    │
│  ├── EmitterHandle[1] → UNiagaraEmitter              │
│  │   └── ...                                          │
│  └── ExposedParameters (User 命名空间参数)             │
│                                                       │
│  每个 Script 由多个 Module 组成:                       │
│  UNiagaraScript                                       │
│  ├── Module 0: Initialize Particle                    │
│  ├── Module 1: Add Velocity                           │
│  ├── Module 2: Gravity Force                          │
│  ├── Module 3: Solve Forces and Velocity              │
│  └── Module 4: Sphere Location                        │
│                                                       │
└──────────────────────────────────────────────────────┘
```

## 17.1.2 UNiagaraSystem — 系统资产

`UNiagaraSystem` 是 Niagara 效果的最顶层容器，对应编辑器中的一个 `.uasset`：

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraSystem.h
UCLASS()
class UNiagaraSystem : public UFXSystemAsset,
                        public INiagaraParameterDefinitionsSubscriber
{
    GENERATED_BODY()

public:
    //=== Emitter 管理 ===
    UPROPERTY()
    TArray<FNiagaraEmitterHandle> EmitterHandles;
    // 每个 Handle 引用一个 UNiagaraEmitter

    //=== System Script ===
    UPROPERTY()
    TObjectPtr<UNiagaraScript> SystemSpawnScript;
    // System 生成时执行一次

    UPROPERTY()
    TObjectPtr<UNiagaraScript> SystemUpdateScript;
    // 每帧执行

    //=== 用户参数 ===
    UPROPERTY()
    FNiagaraUserRedirectionParameterStore ExposedParameters;
    // User.* 命名空间的参数，可从蓝图/C++ 设置

    //=== 效果类型（性能管理） ===
    UPROPERTY(EditAnywhere, Category = "Performance")
    TObjectPtr<UNiagaraEffectType> EffectType;

    //=== 编译数据 ===
    UPROPERTY()
    TArray<FNiagaraEmitterCompiledData> EmitterCompiledData;
};
```

### FNiagaraEmitterHandle

```cpp
USTRUCT()
struct FNiagaraEmitterHandle
{
    UPROPERTY()
    FGuid Id;                              // 唯一标识

    UPROPERTY()
    FName IdName;                          // 名称

    UPROPERTY()
    bool bIsEnabled;                       // 是否启用

    UPROPERTY()
    TObjectPtr<UNiagaraEmitter> Instance;  // Emitter 实例
};
```

## 17.1.3 UNiagaraEmitter — 发射器

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraEmitter.h
UCLASS()
class UNiagaraEmitter : public UObject, public INiagaraParameterDefinitionsSubscriber
{
    GENERATED_BODY()

public:
    //=== 模拟模式 ===
    UPROPERTY()
    ENiagaraSimTarget SimTarget;
    // CPUSim  → CPU 模拟
    // GPUComputeSim → GPU Compute Shader 模拟

    //=== Script ===
    // Emitter 阶段脚本
    UPROPERTY()
    TObjectPtr<UNiagaraScript> EmitterSpawnScriptProps;
    UPROPERTY()
    TObjectPtr<UNiagaraScript> EmitterUpdateScriptProps;

    // Particle 阶段脚本
    UPROPERTY()
    TObjectPtr<UNiagaraScript> SpawnScriptProps;
    UPROPERTY()
    TObjectPtr<UNiagaraScript> UpdateScriptProps;

    //=== 事件处理 ===
    UPROPERTY()
    TArray<FNiagaraEventScriptProperties> EventHandlerScriptProps;

    //=== GPU Simulation Stages ===
    UPROPERTY()
    TArray<TObjectPtr<UNiagaraSimulationStageBase>> SimulationStages;

    //=== 渲染器 ===
    UPROPERTY()
    TArray<TObjectPtr<UNiagaraRendererProperties>> RendererProperties;
    // UNiagaraSpriteRendererProperties
    // UNiagaraMeshRendererProperties
    // UNiagaraRibbonRendererProperties
    // UNiagaraLightRendererProperties
    // UNiagaraComponentRendererProperties

    //=== Bounds ===
    UPROPERTY()
    FBox FixedBounds;

    //=== 可扩展性（Scalability） ===
    UPROPERTY()
    FNiagaraPlatformSet Platforms;
};
```

## 17.1.4 UNiagaraScript — 脚本

`UNiagaraScript` 是 Niagara 的可执行单元，由多个 Module 通过 Node Graph 编译生成：

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraScript.h
UCLASS()
class UNiagaraScript : public UNiagaraScriptBase
{
    GENERATED_BODY()

public:
    //=== 脚本用途 ===
    UPROPERTY()
    ENiagaraScriptUsage Usage;
    // SystemSpawnScript, SystemUpdateScript
    // EmitterSpawnScript, EmitterUpdateScript
    // ParticleSpawnScript, ParticleUpdateScript
    // ParticleEventScript
    // ParticleSimulationStageScript

    //=== 编译产物 ===
    // VectorVM 字节码（CPU 模拟）
    TArray<uint8> ByteCode;

    // HLSL 源码（GPU 模拟）
    FString HlslOutput;

    //=== 参数 ===
    UPROPERTY()
    FNiagaraParameterStore RapidIterationParameters;
    // Module 的快速迭代参数（编辑器中调整不需要重编译）

    //=== Data Interface 信息 ===
    UPROPERTY()
    TArray<FNiagaraScriptDataInterfaceInfo> DataInterfaceInfo;
};
```

### ENiagaraScriptUsage

```
┌────────────────────────────────────────────────┐
│  脚本执行阶段                                    │
├────────────────────────────────────────────────┤
│                                                 │
│  System 级别:                                    │
│  ├── SystemSpawn   → System 创建时执行一次       │
│  └── SystemUpdate  → 每帧执行                    │
│                                                 │
│  Emitter 级别:                                   │
│  ├── EmitterSpawn  → Emitter 创建时执行一次      │
│  └── EmitterUpdate → 每帧执行                    │
│                                                 │
│  Particle 级别:                                  │
│  ├── ParticleSpawn  → 粒子生成时执行             │
│  ├── ParticleUpdate → 每帧对每个粒子执行         │
│  └── ParticleEvent  → 事件触发时执行             │
│                                                 │
│  SimulationStage:                                │
│  └── GPU 模拟阶段（自定义迭代）                    │
│                                                 │
└────────────────────────────────────────────────┘
```

## 17.1.5 FNiagaraSystemInstance — 运行时实例

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraSystemInstance.h
class FNiagaraSystemInstance
{
public:
    // 关联的 System 资产
    TWeakObjectPtr<UNiagaraSystem> System;

    // Emitter 运行时实例
    TArray<TSharedRef<FNiagaraEmitterInstance>> Emitters;

    // 参数存储（运行时参数值）
    FNiagaraParameterStore InstanceParameters;

    // 系统状态
    ENiagaraExecutionState RequestedExecutionState;
    //   Active, Inactive, InactiveClear, Complete, Disabled

    // Tick 方法
    void Tick(float DeltaSeconds);

    // 重置
    void Reset(EResetMode Mode);

    // GPU 计算代理
    TUniquePtr<FNiagaraSystemGpuComputeProxy> SystemGpuComputeProxy;
};
```

## 17.1.6 模块化设计

Niagara 的核心优势是**模块化**设计。Module 是可复用的功能单元：

```
Module 示例:
┌──────────────────────────────────────┐
│ Module: "Add Velocity"               │
│ 输入:                                 │
│   Particle.Velocity (读)             │
│   Module.Speed (参数)                │
│   Module.Direction (参数)            │
│ 输出:                                 │
│   Particle.Velocity (写)             │
│                                       │
│ 逻辑:                                 │
│   Velocity += Direction * Speed      │
└──────────────────────────────────────┘

Module 可以被拖入任何 Script 的 Module Stack:
┌── ParticleSpawnScript ──────────────┐
│  [Initialize Particle]              │
│  [Sphere Location]                  │
│  [Add Velocity]         ← 此 Module │
│  [Set Color]                        │
└─────────────────────────────────────┘
```

### 执行流程

```
FNiagaraSystemInstance::Tick()
    │
    ├── System Spawn/Update Script
    │   → 计算 System 级参数 (如 System.Age)
    │
    ├── For each Emitter:
    │   ├── Emitter Spawn/Update Script
    │   │   → 计算 SpawnRate, SpawnBurst 等
    │   │
    │   ├── Spawn N 个新粒子
    │   │   └── Particle Spawn Script (对新粒子执行)
    │   │       → Module Stack: [Init] [Location] [Velocity] [Color]
    │   │
    │   ├── Particle Update Script (对所有存活粒子执行)
    │   │   → Module Stack: [Gravity] [Drag] [SolveForcesAndVelocity]
    │   │
    │   ├── Event Scripts (如有事件触发)
    │   │
    │   └── GPU Simulation Stages (如有)
    │
    └── 收集渲染数据 → FNiagaraRenderer
```

## 17.1.7 VectorVM — CPU 执行引擎

Niagara 的 CPU 模拟使用 VectorVM（向量化虚拟机）：

```
┌─────────────────────────────────────────┐
│  VectorVM                                │
│  ├── SIMD 向量化执行 (4-wide float)      │
│  ├── 基于寄存器的字节码                   │
│  ├── 支持外部函数调用 (Data Interface)    │
│  └── 每个粒子一个 "线程"                  │
│                                          │
│  编译流程:                                │
│  Module Graph → HLSL → VectorVM Bytecode │
│                                          │
│  GPU 模拟则直接使用 HLSL Compute Shader   │
└─────────────────────────────────────────┘
```

## 17.1.8 小结

| 层级 | 资产类 | 运行时类 | 职责 |
|------|-------|---------|------|
| System | `UNiagaraSystem` | `FNiagaraSystemInstance` | 顶层容器，管理 Emitter |
| Emitter | `UNiagaraEmitter` | `FNiagaraEmitterInstance` | 粒子发射器配置 |
| Script | `UNiagaraScript` | VectorVM / Compute Shader | 可执行脚本（Module 编译产物） |
| Module | Node Graph 资产 | 编译为 Script 的一部分 | 可复用功能单元 |
| Renderer | `UNiagaraRendererProperties` | `FNiagaraRenderer` | 粒子渲染配置 |
