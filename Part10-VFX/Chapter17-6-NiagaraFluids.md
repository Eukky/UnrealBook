# 第17.6节 Niagara Fluids（流体模拟）

> **源码路径**：
> - `Engine/Plugins/FX/NiagaraFluids/` — NiagaraFluids 插件
> - `Engine/Plugins/FX/NiagaraFluids/Shaders/NiagaraFluids.ush`
> - `Engine/Plugins/FX/NiagaraFluids/Shaders/NiagaraFFT.ush`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraDataInterfaceGrid3DCollection.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraDataInterfaceGrid2DCollection.h`

## 17.6.1 概述

Niagara Fluids 是 UE5 提供的基于 Niagara 框架的实时流体模拟系统。它利用 Grid3D Data Interface 和 GPU Compute Shader 实现 Navier-Stokes 方程的数值求解，可以模拟烟雾、火焰、液体等流体效果。

```
┌──────────────────────────────────────────────────────┐
│              Niagara Fluids 架构                       │
│                                                       │
│  UNiagaraSystem                                       │
│  └── UNiagaraEmitter (GPU Sim)                        │
│      ├── Grid3DCollection DI (速度场)                  │
│      ├── Grid3DCollection DI (密度场)                  │
│      ├── Grid3DCollection DI (温度场)                  │
│      │                                                │
│      ├── Simulation Stages (GPU Compute):              │
│      │   ├── Stage 0: Advection (对流)                 │
│      │   ├── Stage 1: AddForces (添加外力)             │
│      │   ├── Stage 2: Pressure Projection (压力投影)   │
│      │   │   ├── Divergence 计算                       │
│      │   │   ├── Jacobi 迭代 / FFT 求解              │
│      │   │   └── Gradient Subtraction                  │
│      │   ├── Stage 3: Vorticity Confinement (涡度)     │
│      │   └── Stage 4: Dissipation (耗散)               │
│      │                                                │
│      └── Volume Renderer → 3D 纹理输出 → 体积渲染     │
│                                                       │
└──────────────────────────────────────────────────────┘
```

## 17.6.2 Grid3D Data Interface

`UNiagaraDataInterfaceGrid3DCollection` 是流体模拟的核心数据结构，提供 3D 体素网格的读写能力：

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraDataInterfaceGrid3DCollection.h
UCLASS(EditInlineNew, MinimalAPI)
class UNiagaraDataInterfaceGrid3DCollection : public UNiagaraDataInterfaceRWBase
{
    GENERATED_BODY()

public:
    // 网格分辨率
    UPROPERTY(EditAnywhere, Category = "Grid")
    FIntVector NumCells;  // 如 (64, 64, 64)

    // 世界空间大小
    UPROPERTY(EditAnywhere, Category = "Grid")
    FVector WorldBBoxSize;  // 如 (500, 500, 500)

    // 是否在非迭代阶段前清除
    UPROPERTY(EditAnywhere, Category = "Grid")
    bool ClearBeforeNonIterationStage;
};
```

### 运行时数据结构

```cpp
struct FGrid3DCollectionRWInstanceData_GameThread
{
    FIntVector NumCells;       // 网格分辨率
    FIntVector NumTiles;       // Tile 数量（用于 Atlas 纹理）
    int32 TotalNumAttributes;  // 总属性通道数
    FVector CellSize;          // 单元格世界空间大小
    FVector WorldBBoxSize;     // 包围盒大小
    TOptional<EPixelFormat> PixelFormat;
    bool UseRGBATexture;       // 是否使用 RGBA 纹理
};

struct FGrid3DCollectionRWInstanceData_RenderThread
{
    // GPU 纹理 Buffer (Ping-Pong)
    TArray<TUniquePtr<FGrid3DBuffer>, TInlineAllocator<2>> Buffers;
    // Buffers[0] = 当前帧数据
    // Buffers[1] = 上一帧数据（用于双缓冲）

    int32 CurrentBuffer;  // 当前活跃 Buffer 索引
};
```

### GPU 纹理布局

```
Grid3D 数据以 3D Texture 形式存储在 GPU:
┌──────────────────────────────────────────┐
│  Resolution: NumCells.X * NumCells.Y     │
│  Slices: NumCells.Z                      │
│  Format: R32Float 或 RGBA32Float         │
│                                          │
│  多属性打包 (Atlas 方式):                 │
│  ┌──────┬──────┬──────┬──────┐          │
│  │ Vel.X│ Vel.Y│ Vel.Z│Density│          │
│  │      │      │      │       │          │
│  │ Tile0│ Tile1│ Tile2│ Tile3 │          │
│  └──────┴──────┴──────┴──────┘          │
│  → 多个属性排列在 Tile Atlas 中           │
│  → 单个 3D 纹理包含所有数据               │
└──────────────────────────────────────────┘
```

## 17.6.3 Navier-Stokes 求解

流体运动遵循 Navier-Stokes 方程。Niagara Fluids 使用**分步法**（Splitting Method）求解：

```
Navier-Stokes 方程 (不可压缩流体):
∂u/∂t + (u·∇)u = -1/ρ ∇p + ν∇²u + f
∇·u = 0  (不可压缩约束)

分步求解:
═══════════════════════════════════════

Step 1: Advection (对流)
  u* = u - Δt (u·∇)u
  → Semi-Lagrangian 回溯法
  → 对每个网格点，沿速度反向追踪
  → 在源位置做三线性插值

Step 2: Add External Forces (外力)
  u** = u* + Δt·f
  → 重力、浮力、用户自定义力
  → 浮力: f_buoy = -α·density + β·(T - T_ambient)

Step 3: Diffusion (扩散, 可选)
  u*** = u** + ν·Δt·∇²u**
  → 隐式求解避免不稳定性
  → Jacobi 迭代

Step 4: Pressure Projection (压力投影)
  a. 计算 Divergence:
     div = ∇·u***
  b. 求解 Poisson 方程:
     ∇²p = div / Δt
     → Jacobi 迭代 (多次)
     → 或 FFT 快速求解
  c. 速度修正:
     u_new = u*** - Δt·∇p
     → 保证 ∇·u_new = 0 (无散度)

Step 5: Vorticity Confinement (涡度约束, 可选)
  → 补偿数值耗散导致的细节损失
  → 在涡旋方向添加力以保持涡度

Step 6: Dissipation (耗散)
  density *= (1 - dissipation_rate * Δt)
  temperature *= (1 - cooling_rate * Δt)
```

## 17.6.4 GPU Compute 实现

在 Niagara 中，每个求解步骤对应一个 GPU Simulation Stage：

```
UNiagaraEmitter (SimTarget = GPU)
├── SimulationStage 0: "Clear Grid"
│   Dispatch: NumCells.X × NumCells.Y × NumCells.Z
│   → 清除或初始化 Grid 数据
│
├── SimulationStage 1: "Source Injection"
│   → 向 Grid 注入密度/温度/速度源
│   → 可基于粒子位置或碰撞体
│
├── SimulationStage 2: "Advection"
│   Dispatch: Per Grid Cell
│   → Semi-Lagrangian 对流
│   → 读取 Velocity Grid，更新 Density/Temperature Grid
│
├── SimulationStage 3: "Apply Forces"
│   → 添加重力、浮力等外力到 Velocity Grid
│
├── SimulationStage 4-N: "Pressure Solve" (多次迭代)
│   ├── Compute Divergence
│   ├── Jacobi Iteration (重复 20-40 次)
│   └── Gradient Subtraction
│
├── SimulationStage N+1: "Vorticity Confinement"
│   → 计算涡度，添加约束力
│
└── SimulationStage N+2: "Output to 3D Texture"
    → 将 Grid 数据写入 UTextureRenderTargetVolume
    → 供体积渲染材质采样
```

## 17.6.5 NiagaraFluids 插件 Shader

```
Engine/Plugins/FX/NiagaraFluids/Shaders/
├── NiagaraFluids.ush    — 流体模拟核心函数
│   ├── SemiLagrangianAdvect()    — Semi-Lagrangian 对流
│   ├── ComputeDivergence()       — 散度计算
│   ├── JacobiIteration()         — Jacobi 迭代求解
│   ├── SubtractGradient()        — 梯度减法
│   ├── VorticityConfinement()    — 涡度约束
│   └── ApplyBuoyancy()           — 浮力计算
│
└── NiagaraFFT.ush       — FFT 加速求解
    ├── FFT_Forward()     — 前向 FFT
    ├── FFT_Inverse()     — 逆 FFT
    └── PoissonSolveFFT() — FFT 法求解 Poisson 方程
```

## 17.6.6 体素化 (Voxelization)

将场景几何体或粒子转换为 Grid 数据的过程：

```
粒子 → Grid (Splatting):
┌──────────────────────────────────────┐
│  For each particle:                   │
│  1. 计算粒子在 Grid 中的位置          │
│  2. 使用 Trilinear Splatting:        │
│     将粒子值分配到周围 8 个体素       │
│     权重 = 三线性插值权重             │
│                                       │
│  ┌───┬───┐                            │
│  │w₀₀│w₁₀│                            │
│  ├───┼───┤ ← 粒子 P 在 4 个体素中    │
│  │w₀₁│w₁₁│   (2D 示意, 3D 为 8 个)  │
│  └───┴───┘                            │
│  w_ij = 双/三线性插值权重             │
└──────────────────────────────────────┘

碰撞体 → Grid (Solid Voxelization):
┌──────────────────────────────────────┐
│  对 Grid 中每个体素:                  │
│  1. 判断是否在碰撞体内部              │
│  2. 计算到碰撞体表面的 SDF 值         │
│  3. 在边界设置速度约束:               │
│     → 固体边界: u = u_solid           │
│     → 自由表面: p = 0                 │
└──────────────────────────────────────┘
```

## 17.6.7 3D 纹理输出与体积渲染

流体模拟的最终结果通过 3D 纹理传递给体积渲染材质：

```
Grid3D DI → UTextureRenderTargetVolume → 材质采样
                                           │
                                           v
                                    Volume Renderer
                                    ├── Ray Marching
                                    │   For each pixel:
                                    │   ├── 射线从摄像机出发
                                    │   ├── 步进穿过体积
                                    │   ├── 每步采样密度/温度
                                    │   ├── 累积颜色/透明度
                                    │   └── Beer-Lambert 衰减
                                    │
                                    └── Volumetric Fog
                                        → 集成到 UE5 体积雾系统
                                        → 自动参与光照计算
```

### 材质中使用

```
Material:
├── 采样 3D Texture: Texture Sample (Volume)
│   → 输入: World Position → UV 坐标转换
│   → 输出: Density (R), Temperature (G), Velocity (RGB)
│
├── 密度 → 不透明度映射
│   → Ramp: 低密度透明, 高密度不透明
│
├── 温度 → 颜色映射
│   → Color Ramp: 冷(蓝) → 暖(黄) → 热(红/白)
│
└── 自发光
    → Temperature * EmissiveStrength
    → 模拟火焰发光
```

## 17.6.8 2D 流体 (Grid2D)

Niagara 也支持 2D 流体模拟，使用 `UNiagaraDataInterfaceGrid2DCollection`：

```
2D 流体用途:
├── 水面波纹模拟
├── 2D 烟雾/墨水效果
├── 高度场流体 (Shallow Water Equations)
└── 2D 游戏中的流体效果

Grid2DCollection:
├── 分辨率: NumCells.X × NumCells.Y
├── 存储为 2D RenderTarget
└── 算法类似 3D，但更高效
```

## 17.6.9 性能考量

| 参数 | 影响 | 建议 |
|------|------|------|
| Grid 分辨率 | 指数级影响性能 | 64^3 ~ 128^3 实时可行 |
| Jacobi 迭代次数 | 线性影响 | 20-40 次平衡精度/性能 |
| Advection 方法 | Semi-Lagrangian 最快 | MacCormack 更精确但更慢 |
| FFT 求解 | 更快的压力求解 | 需要规则网格 |
| 多分辨率 | 降低计算量 | 远处用低分辨率 |
| 时间步长 | 大步长可能不稳定 | 受 CFL 条件约束 |

## 17.6.10 小结

| 组件 | 职责 |
|------|------|
| `NiagaraFluids` 插件 | 流体模拟 Shader 库和预制模块 |
| `Grid3DCollection` DI | 3D 体素网格读写接口 |
| Simulation Stages | GPU Compute Shader 执行各求解步骤 |
| Navier-Stokes 分步法 | 对流→外力→压力投影→涡度约束 |
| Jacobi / FFT | Poisson 方程求解器 |
| Volume Renderer | 将 3D 纹理渲染为体积效果 |
| `Grid2DCollection` DI | 2D 流体模拟支持 |
