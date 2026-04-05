# 第10.2节 Chaos 物理引擎架构

## 源码路径
```
Engine/Source/Runtime/Experimental/Chaos/Public/   - Chaos 公共头文件
Engine/Source/Runtime/Experimental/Chaos/Private/  - Chaos 实现
Engine/Source/Runtime/Experimental/Chaos/Public/Chaos/Collision/  - 碰撞检测
Engine/Source/Runtime/Experimental/Chaos/Public/PhysicsProxy/     - 物理代理
```

## 概述

Chaos 是 Epic Games 自研的物理引擎，从 UE5 起成为默认物理后端。它基于 Position-Based Dynamics (PBD) 框架构建，采用统一的粒子系统（Particle System）架构来处理刚体、布料、破碎、流体等各类物理模拟。本节深入分析 Chaos 的模块结构、核心求解器和碰撞系统。

## 1. Chaos 模块总体架构

```
+================================================================+
|                     Chaos 物理引擎架构                           |
+================================================================+
|                                                                 |
|  +-----------------------+    +----------------------------+    |
|  | FPBDRigidsSolver      |    | Event Manager              |    |
|  | (主求解器)             |    | (碰撞/破碎/移除事件)        |    |
|  +-----------+-----------+    +----------------------------+    |
|              |                                                  |
|  +-----------v-----------+                                      |
|  | FPBDRigidsEvolutionGBF|    GBF = Game-thread Buffered        |
|  | (演化器/时间步进)      |                                      |
|  +--+--------+--------+--+                                      |
|     |        |        |                                         |
|  +--v--+  +--v--+  +--v-----------+                             |
|  |碰撞  |  |约束  |  |粒子管理      |                             |
|  |检测  |  |求解  |  |FPBDRigidSOAs|                             |
|  +-----+  +-----+  +--------------+                             |
|                                                                 |
|  +-----------------------------------------------------------+  |
|  |              Physics Proxy 层                              |  |
|  | FSingleParticlePhysicsProxy (单个刚体)                     |  |
|  | FGeometryCollectionPhysicsProxy (GeometryCollection破碎)   |  |
|  | FClusterUnionPhysicsProxy (集群联合体)                     |  |
|  +-----------------------------------------------------------+  |
+================================================================+
```

## 2. FPBDRigidsSolver —— 核心刚体求解器

`FPBDRigidsSolver` 是 Chaos 的核心类，管理整个物理模拟的生命周期。

```cpp
// Engine/Source/Runtime/Experimental/Chaos/Public/PBDRigidsSolver.h
namespace Chaos
{
    class FPBDRigidsSolver : public FPhysicsSolverBase
    {
    public:
        // 类型定义
        typedef FPBDRigidsSOAs FParticlesType;           // 粒子存储
        typedef FPBDRigidsEvolutionGBF FPBDRigidsEvolution; // 演化器

        // ===== 对象注册 API =====
        void RegisterObject(FSingleParticlePhysicsProxy* Proxy);
        void UnregisterObject(FSingleParticlePhysicsProxy* Proxy);
        void RegisterObject(FGeometryCollectionPhysicsProxy* Proxy);
        void RegisterObject(FClusterUnionPhysicsProxy* Proxy);

        // ===== 约束注册 =====
        void RegisterObject(FJointConstraint* GTConstraint);
        void RegisterObject(FSuspensionConstraint* GTConstraint);

        // ===== 模拟控制 =====
        void SetPositionIterations(int32 NumIterations);
        void SetVelocityIterations(int32 NumIterations);
        void SetProjectionIterations(int32 NumIterations);
        void SetCollisionCullDistance(FReal CullDistance);

        // ===== 事件生成控制 =====
        void SetGenerateCollisionData(bool bDoGenerate);
        void SetGenerateBreakingData(bool bDoGenerate);

        // ===== 模拟执行 =====
        void StartingSceneSimulation();
        void CompleteSceneSimulation();
        void UpdateGameThreadStructures();

    private:
        FPBDRigidsEvolution* MEvolution;      // 演化器
        FPBDRigidActiveParticlesBuffer* MDirtyParticlesBuffer;
        int32 CurrentFrame;
    };
}
```

## 3. 粒子系统架构 —— FPBDRigidsSOAs

Chaos 使用 Structure of Arrays (SOA) 模式存储粒子数据，这对 CPU 缓存和 SIMD 并行化非常友好：

```
粒子数据布局 (SOA)：
+--------------------------------------------------+
|  FPBDRigidsSOAs (所有粒子的容器)                   |
|                                                    |
|  静态粒子 (Static)：                               |
|    Position[]:  [P0] [P1] [P2] [P3] ...           |
|    Rotation[]:  [R0] [R1] [R2] [R3] ...           |
|    Geometry[]:  [G0] [G1] [G2] [G3] ...           |
|                                                    |
|  运动学粒子 (Kinematic)：                           |
|    Position[]:  [P0] [P1] ...                      |
|    Velocity[]:  [V0] [V1] ...                      |
|    KinTarget[]: [T0] [T1] ...                      |
|                                                    |
|  动态粒子 (Dynamic)：                               |
|    Position[]:  [P0] [P1] [P2] ...                 |
|    Velocity[]:  [V0] [V1] [V2] ...                 |
|    Force[]:     [F0] [F1] [F2] ...                 |
|    Mass[]:      [M0] [M1] [M2] ...                 |
|    AngVel[]:    [W0] [W1] [W2] ...                 |
|    Inertia[]:   [I0] [I1] [I2] ...                 |
+--------------------------------------------------+
```

### 粒子类型层级

```cpp
// 粒子类型继承关系
FGeometryParticle          // 基础粒子（静态）
  └─ FKinematicGeometryParticle  // 运动学粒子
       └─ FPBDRigidParticle      // 刚体粒子（动态）
            └─ FPBDRigidClusteredParticle  // 可集群粒子（破碎用）
```

## 4. FPBDRigidsEvolutionGBF —— 演化器

演化器负责推进物理模拟的每一步，是 Solver 的核心工作引擎：

```cpp
// 演化器每帧执行的核心流程
void FPBDRigidsEvolutionGBF::AdvanceOneTimeStep(FReal Dt)
{
    // 1. 积分外力 (Integrate External Forces)
    //    对所有动态粒子施加重力和外部力
    IntegrateV(Dt);

    // 2. 宽相碰撞检测 (Broad Phase)
    //    使用 AABB 树快速排除不可能碰撞的物体对
    BroadPhase.FindAllIntersections();

    // 3. 窄相碰撞检测 (Narrow Phase)
    //    精确计算碰撞接触点
    NarrowPhase.GenerateCollisions();

    // 4. 约束求解 (Constraint Solving)
    //    迭代求解碰撞约束和用户约束
    for (int i = 0; i < NumPositionIterations; ++i)
    {
        CollisionConstraints.ApplyPositionConstraints(Dt);
        JointConstraints.ApplyPositionConstraints(Dt);
    }

    // 5. 速度更新与速度约束
    for (int i = 0; i < NumVelocityIterations; ++i)
    {
        CollisionConstraints.ApplyVelocityConstraints(Dt);
        JointConstraints.ApplyVelocityConstraints(Dt);
    }

    // 6. 位置积分 (Position Integration)
    IntegrateX(Dt);

    // 7. 更新加速结构
    UpdateSpatialAcceleration();
}
```

## 5. 碰撞检测系统

### 5.1 宽相检测 (Broad Phase)

```
宽相碰撞检测流程：
+------------------------------------------+
|  所有活跃粒子的 AABB                       |
|  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐          |
|  │A │  │B │  │C │  │D │  │E │  ...      |
|  └──┘  └──┘  └──┘  └──┘  └──┘          |
+------------------------------------------+
           │ AABB 树 / 网格加速              |
           v                                |
+------------------------------------------+
|  可能碰撞对 (Overlapping Pairs)            |
|  (A,B)  (B,C)  (C,D) ...                 |
+------------------------------------------+
```

Chaos 的宽相检测位于 `Chaos/Collision/BasicBroadPhase.h`：

```cpp
// 宽相检测器接口
class FBasicBroadPhase
{
public:
    // 查找所有可能的碰撞对
    void FindAllIntersections(
        FPBDRigidsSOAs& Particles,
        TArray<FBroadPhasePair>& OutPairs);

    // 使用 AABBTree 或空间网格加速
    // 支持增量更新（仅更新移动过的物体）
};
```

### 5.2 窄相检测 (Narrow Phase)

```cpp
// Engine/Source/Runtime/Experimental/Chaos/Public/Chaos/Collision/NarrowPhase.h
class FNarrowPhase
{
public:
    // 为每一对可能碰撞的物体生成精确的接触信息
    void GenerateCollisions(
        const FBroadPhasePair& Pair,
        FPBDCollisionConstraint& OutConstraint);

    // 支持的碰撞形状组合：
    // Sphere-Sphere, Sphere-Capsule, Sphere-Box
    // Capsule-Capsule, Box-Box
    // Convex-Convex (GJK/EPA)
    // Mesh-Convex (三角形碰撞)
};
```

### 5.3 中相检测 (Mid Phase)

```
碰撞检测三阶段流水线：

  Broad Phase ──> Mid Phase ──> Narrow Phase
  (AABB 过滤)    (子形状过滤)   (精确接触计算)

  N个物体 ─>    几十个候选对 ─>  具体接触点
  O(N log N)    O(K)            O(1) per pair
```

## 6. 约束系统 —— FPBDConstraintContainer

```
Chaos 约束类型层级：
+---------------------------------------------+
| FPBDConstraintContainer (约束容器基类)        |
|  ├─ FPBDCollisionConstraints   (碰撞约束)    |
|  ├─ FPBDJointConstraints       (关节约束)    |
|  ├─ FPBDSuspensionConstraints  (悬挂约束)    |
|  ├─ FPBDPositionConstraints    (位置约束)    |
|  └─ FPBDRigidDynamicSpringConstraints (弹簧) |
+---------------------------------------------+
```

### 约束求解过程（PBD 方法）

```
PBD (Position-Based Dynamics) 求解核心思想：

1. 预测位置  x* = x + v * dt + f/m * dt^2
2. 生成约束  C(x*) = 碰撞穿透/关节偏离/...
3. 迭代修正  Δx = -λ * ∇C    (沿约束梯度方向修正)
4. 更新速度  v = (x_new - x_old) / dt

关键参数：
  - NumPositionIterations: 位置约束迭代次数（默认 8）
  - NumVelocityIterations: 速度约束迭代次数（默认 1）
  - NumProjectionIterations: 投影迭代次数
```

## 7. 多线程调度

```cpp
// Chaos 的多线程架构
namespace Chaos::Private
{
    class FTaskDispatcherSolver
    {
        // 将模拟分解为可并行的任务
        // 1. 宽相检测可并行（空间划分）
        // 2. 窄相检测可并行（每对独立计算）
        // 3. 约束求解使用岛屿(Island)并行化
    };
}

// 求解器支持的线程模式
enum class EThreadingMode
{
    SingleThread,     // 单线程（调试用）
    TaskGraph,        // 使用 UE TaskGraph
    DedicatedThread   // 专用物理线程
};
```

### 岛屿并行化 (Island Parallelism)

```
岛屿划分示意：

  Island 0        Island 1        Island 2
  ┌─────────┐    ┌─────────┐    ┌─────────┐
  │ A ── B  │    │ D ── E  │    │    G    │
  │ │    │  │    │    │    │    │   / \   │
  │ C    │  │    │    F    │    │  H   I  │
  └─────────┘    └─────────┘    └─────────┘

  各岛屿之间没有约束关系，可以完全并行求解
  Thread 0 → Island 0
  Thread 1 → Island 1
  Thread 2 → Island 2
```

## 8. Physics Proxy —— 游戏线程/物理线程桥接

```cpp
// Physics Proxy 的作用：在游戏线程(GT)和物理线程(PT)之间同步数据
class FSingleParticlePhysicsProxy : public IPhysicsProxyBase
{
    // 游戏线程粒子数据（GT 可读写）
    FGeometryParticle* GameThreadParticle;

    // 物理线程粒子句柄（PT 可读写）
    FGeometryParticleHandle* PhysicsThreadHandle;

    // GT → PT: 推送输入（力、速度目标等）
    void PushToPhysicsState(const FDirtyPropertiesManager& Manager);

    // PT → GT: 拉取结果（位置、旋转等）
    void PullFromPhysicsState();
};
```

### 双缓冲同步机制

```
Game Thread:    [Write GT Buffer] ──push──> [Read PT Buffer]
                                                   │
Physics Thread:                            [Simulate]
                                                   │
                [Read GT Buffer]  <──pull── [Write PT Buffer]

EMultiBufferMode:
  - DoubleBuffer: 两个缓冲区交替使用
  - TripleBuffer: 三缓冲减少等待
```

## 9. 确定性模拟支持

```cpp
// Solver 支持确定性模式
bool FPBDRigidsSolver::IsDetemerministic() const;
void FPBDRigidsSolver::SetIsDeterministic(bool bDeterministic);

// 确定性模式要求：
// 1. 固定时间步长
// 2. 确定性的浮点运算顺序
// 3. 稳定的粒子排序
// 适用于网络同步和回放系统 (Rewind/Resim)
```

## 关键类总结

| 类 | 文件 | 职责 |
|---|------|------|
| `FPBDRigidsSolver` | PBDRigidsSolver.h | 核心求解器，管理整个物理模拟 |
| `FPBDRigidsEvolutionGBF` | PBDRigidsEvolutionGBF.h | 演化器，执行每帧物理步进 |
| `FPBDRigidsSOAs` | PBDRigidParticles.h | SOA 粒子数据存储 |
| `FBasicBroadPhase` | Collision/BasicBroadPhase.h | 宽相碰撞检测 |
| `FNarrowPhase` | Collision/NarrowPhase.h | 窄相碰撞检测 |
| `FPBDCollisionConstraints` | PBDCollisionConstraints.h | 碰撞约束容器 |
| `FPBDJointConstraints` | PBDJointConstraints.h | 关节约束 |
| `FSingleParticlePhysicsProxy` | PhysicsProxy/ | 单粒子物理代理（GT/PT 桥接） |
| `FTaskDispatcherSolver` | Private/ | 多线程任务调度 |
