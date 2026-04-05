# 第17.4节 GPU 模拟与 GPU 粒子

> **源码路径**：
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraGpuComputeDispatchInterface.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraSystemGpuComputeProxy.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraComputeExecutionContext.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraGPUInstanceCountManager.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraGpuReadbackManager.h`

## 17.4.1 概述

Niagara 支持将粒子模拟从 CPU 转移到 GPU，利用 Compute Shader 并行处理百万级粒子。GPU 模拟在 `UNiagaraEmitter` 中通过 `SimTarget = GPUComputeSim` 启用。

```
┌──────────────────────────────────────────────────┐
│          CPU vs GPU 模拟对比                       │
├──────────────────────────────────────────────────┤
│                                                   │
│  CPU 模拟 (VectorVM)          GPU 模拟 (Compute) │
│  ├── 10K~100K 粒子            ├── 100K~10M 粒子  │
│  ├── 灵活 (任意 DI)           ├── 受限 (GPU DI)   │
│  ├── 调试方便                 ├── 调试困难         │
│  ├── 延迟低 (同帧)            ├── 延迟1帧 (异步)  │
│  └── CPU 占用                 └── GPU 占用        │
│                                                   │
│  GPU 模拟流程:                                     │
│  GameThread → Proxy → RenderThread → Compute Shader│
│                                                   │
└──────────────────────────────────────────────────┘
```

## 17.4.2 FNiagaraGpuComputeDispatchInterface

GPU 计算调度的公共接口：

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraGpuComputeDispatchInterface.h
class FNiagaraGpuComputeDispatchInterface : public FFXSystemInterface
{
public:
    static FNiagaraGpuComputeDispatchInterface* Get(UWorld* World);
    static FNiagaraGpuComputeDispatchInterface* Get(FSceneInterface* Scene);

    // Shader 平台 & Feature Level
    EShaderPlatform GetShaderPlatform() const;
    ERHIFeatureLevel::Type GetFeatureLevel() const;

    // GPU 计算代理管理
    virtual void AddGpuComputeProxy(
        FNiagaraSystemGpuComputeProxy* ComputeProxy) = 0;
    virtual void RemoveGpuComputeProxy(
        FNiagaraSystemGpuComputeProxy* ComputeProxy) = 0;

    // GPU 排序
    virtual bool AddSortedGPUSimulation(
        FRHICommandListBase& RHICmdList,
        FNiagaraGPUSortInfo& SortInfo) = 0;

    // GPU 实例计数管理
    FNiagaraGPUInstanceCountManager& GetGPUInstanceCounterManager();

    // GPU 数据回读
    FNiagaraGpuReadbackManager* GetGpuReadbackManager() const;

    // 空 UAV 池（用于未绑定的资源槽）
    FNiagaraEmptyUAVPoolScopedAccess GetEmptyUAVPool() const;

    // 事件
    FOnPreInitViewsEvent& GetOnPreInitViewsEvent();
    FOnPostPreRenderEvent& GetOnPostPreRenderEvent();
};
```

## 17.4.3 GPU 数据布局

GPU 粒子数据使用 SoA 布局存储在 GPU Buffer 中：

```
GPU Buffer Layout (SoA):
┌──────────────────────────────────────────────┐
│  Float Buffer (FRWBuffer)                     │
│                                               │
│  Component 0: Position.X                      │
│  [P0.x, P1.x, P2.x, P3.x, ...]  (N floats) │
│                                               │
│  Component 1: Position.Y                      │
│  [P0.y, P1.y, P2.y, P3.y, ...]  (N floats) │
│                                               │
│  Component 2: Position.Z                      │
│  [P0.z, P1.z, P2.z, P3.z, ...]  (N floats) │
│                                               │
│  Component 3: Velocity.X                      │
│  [V0.x, V1.x, V2.x, V3.x, ...]  (N floats) │
│                                               │
│  ...更多属性...                                │
│                                               │
│  Half Buffer (FRWBuffer) — 半精度属性          │
│  [Color.R(half), Color.G(half), ...]          │
│                                               │
│  Int Buffer (FRWBuffer) — 整数属性             │
│  [ID, UniqueID, ...]                          │
│                                               │
└──────────────────────────────────────────────┘

每个属性占用连续的 N 个元素 (N = MaxParticleCount)
Compute Shader 通过 ParticleIndex + ComponentOffset 访问
```

## 17.4.4 Compute Shader 调度

```
GPU 模拟 Tick 流程:
═══════════════════════════════════════════════

1. 游戏线程准备 (FNiagaraSystemInstance::Tick)
   ├── 计算 Spawn 数量
   ├── 更新 System/Emitter 参数
   └── 构建 FNiagaraGPUSystemTick

2. 渲染线程调度 (FNiagaraGpuComputeDispatch)
   ├── PreInitViews 阶段:
   │   ├── 收集所有 GPU 系统的 Tick 数据
   │   └── 分配/调整 GPU Buffer
   │
   ├── PostInitViews 阶段:
   │   └── For each Emitter:
   │       ├── Spawn Phase:
   │       │   └── Dispatch Compute Shader
   │       │       ThreadGroups = ceil(SpawnCount / 64)
   │       │       执行 ParticleSpawnScript
   │       │
   │       ├── Update Phase:
   │       │   └── Dispatch Compute Shader
   │       │       ThreadGroups = ceil(AliveCount / 64)
   │       │       执行 ParticleUpdateScript
   │       │
   │       └── Simulation Stages (如有):
   │           └── For each Stage:
   │               Dispatch Compute Shader
   │               可自定义 Dispatch 维度
   │
   └── 同步 GPU 实例计数

3. 渲染阶段:
   └── FNiagaraRenderer 直接使用 GPU Buffer
       → 无需 GPU→CPU 回读
```

## 17.4.5 FNiagaraGPUSystemTick

```cpp
struct FNiagaraGPUSystemTick
{
    // 系统代理
    FNiagaraSystemGpuComputeProxy* SystemGpuComputeProxy;

    // 每个 Emitter 的计算数据
    struct FEmitterData
    {
        FNiagaraComputeExecutionContext* Context;
        int32 ParticleCountFence;      // 实例计数
        bool bStartNewOverlapGroup;
    };
    TArray<FEmitterData> EmitterData;

    // 参数数据（拷贝到 GPU）
    uint8* ParameterData;

    // DI Proxy
    TArray<FNiagaraDataInterfaceProxy*> DIProxies;

    // 帧信息
    float DeltaSeconds;
    int32 TotalDispatches;
};
```

## 17.4.6 CPU 与 GPU 数据传输

### CPU → GPU (参数上传)

```
┌─────────────────────────────────────────────┐
│  CPU → GPU 数据传输                          │
│                                              │
│  每帧:                                       │
│  ├── System/Emitter 参数                     │
│  │   → Constant Buffer 上传                  │
│  │   → 通常几百字节                           │
│  │                                           │
│  ├── Data Interface 数据                     │
│  │   → SRV / UAV / Texture 绑定             │
│  │   → 取决于 DI 类型                        │
│  │                                           │
│  └── Spawn 信息                              │
│      → SpawnCount, RandomSeed 等             │
│      → 通过 Constant Buffer                  │
│                                              │
│  注意: 粒子数据始终在 GPU 端                  │
│  → 不需要每帧上传粒子数据                     │
└─────────────────────────────────────────────┘
```

### GPU → CPU (回读)

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraGpuReadbackManager.h
class FNiagaraGpuReadbackManager
{
public:
    // 异步回读 GPU 数据到 CPU
    void EnqueueReadback(
        FRHICommandList& RHICmdList,
        FRHIBuffer* Buffer,
        uint32 Offset,
        uint32 Size,
        FReadbackCallback Callback);
    // 回读完成后在游戏线程调用 Callback

    // 处理已完成的回读
    void ProcessCompleteReadbacks();
};
```

GPU → CPU 回读的典型场景：
- 粒子碰撞检测结果
- GPU 粒子数据导出
- GPU 实例计数（用于渲染 DrawIndirect）

## 17.4.7 GPU 实例计数

```cpp
// FNiagaraGPUInstanceCountManager
// 管理 GPU 端的粒子活跃计数
class FNiagaraGPUInstanceCountManager
{
    // GPU Buffer: 每个 Emitter 一个 uint32 计数
    FRWBuffer CountBuffer;

    // 分配/释放计数槽位
    uint32 AcquireEntry();
    void ReleaseEntry(uint32 Entry);

    // 获取计数 Buffer (用于 DrawIndirect)
    FRHIShaderResourceView* GetInstanceCountBufferSRV() const;
};
```

```
GPU DrawIndirect 工作流:
1. Compute Shader 更新粒子 → 写入活跃计数
2. 渲染时使用 DrawIndirect:
   → DrawInstancedIndirect(VertexBuffer, CountBuffer, Offset)
   → GPU 自动读取计数，无需 CPU 参与
   → 零 CPU 开销的粒子渲染
```

## 17.4.8 Simulation Stages

GPU Emitter 支持自定义 Simulation Stage：

```
标准阶段:
├── Spawn → ParticleSpawnScript
└── Update → ParticleUpdateScript

自定义 Simulation Stage:
├── 可配置执行次数（迭代）
├── 可自定义 Dispatch 维度
│   → Per Particle (默认)
│   → Per Grid Cell (用于 Grid 模拟)
│   → Custom (任意维度)
├── 可选条件执行
└── 可读写 Grid DI / RenderTarget DI

用途:
→ 流体模拟中的多次迭代求解
→ Grid 数据的初始化/清除
→ 粒子间交互（N-body）
→ 后处理阶段
```

## 17.4.9 GPU 模拟限制

| 限制 | 说明 |
|------|------|
| Data Interface | 并非所有 DI 都支持 GPU（需要实现 HLSL 接口） |
| 延迟 | GPU 模拟结果延迟 1 帧可用 |
| 调试 | 无法用 C++ 断点调试 Compute Shader |
| 精度 | 默认使用 float（非 double），位置精度受限 |
| 排序 | GPU 排序需要额外 Dispatch |
| 事件 | GPU→CPU 事件需要回读，有延迟 |

## 17.4.10 小结

| 组件 | 职责 |
|------|------|
| `FNiagaraGpuComputeDispatchInterface` | GPU 计算调度管理器 |
| `FNiagaraSystemGpuComputeProxy` | System 在渲染线程的代理 |
| `FNiagaraComputeExecutionContext` | 单个 Emitter 的 GPU 执行上下文 |
| `FNiagaraGPUInstanceCountManager` | GPU 粒子计数管理（DrawIndirect） |
| `FNiagaraGpuReadbackManager` | GPU→CPU 异步数据回读 |
| Simulation Stage | 自定义 GPU 计算阶段 |
| SoA Buffer | GPU 粒子数据的 Structure-of-Arrays 布局 |
