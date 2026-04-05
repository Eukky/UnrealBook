# 第10.6节 Chaos Cloth（布料模拟）

## 源码路径
```
Engine/Source/Runtime/ClothingSystemRuntimeCommon/Public/  - 布料系统通用接口
Engine/Source/Runtime/ClothingSystemRuntimeInterface/Public/ - 布料系统接口层
Engine/Source/Runtime/Experimental/ChaosCloth/             - Chaos 布料实现 (如存在)
Engine/Source/Runtime/ClothingSystemRuntimeCommon/Public/ClothingSimulation.h
Engine/Source/Runtime/ClothingSystemRuntimeCommon/Public/ClothConfig.h
Engine/Source/Runtime/ClothingSystemRuntimeCommon/Public/ClothingAsset.h
```

## 概述

UE5 的布料模拟系统从 NvCloth (NVIDIA) 迁移到了 Chaos Cloth，与 Chaos 物理引擎深度集成。布料模拟基于 Position-Based Dynamics (PBD) 约束求解，支持距离约束、弯曲约束、自碰撞等，可以与骨骼动画无缝融合。

## 1. 布料系统架构

```
+================================================================+
|                    Chaos Cloth 架构                              |
+================================================================+
|                                                                  |
|  资产层:                                                         |
|  +----------------------------+                                  |
|  | UClothingAssetCommon       |  ← 布料资产基类                  |
|  |  └─ UClothingAsset         |  ← Chaos 布料资产                |
|  |      ├─ ClothLODData[]     |  ← 每级 LOD 的布料数据           |
|  |      └─ ClothConfig        |  ← 布料模拟配置                  |
|  +----------------------------+                                  |
|                                                                  |
|  组件层:                                                         |
|  +----------------------------+                                  |
|  | USkeletalMeshComponent     |                                  |
|  |  └─ ClothingSimulation     |  ← 布料模拟实例                  |
|  +----------------------------+                                  |
|                                                                  |
|  模拟层:                                                         |
|  +----------------------------+                                  |
|  | FClothingSimulationSolver  |  ← PBD 约束求解器                |
|  |  ├─ 距离约束               |                                  |
|  |  ├─ 弯曲约束               |                                  |
|  |  ├─ 自碰撞检测             |                                  |
|  |  └─ 碰撞体交互             |                                  |
|  +----------------------------+                                  |
+================================================================+
```

## 2. UClothingAsset —— 布料资产

```cpp
// Engine/Source/Runtime/ClothingSystemRuntimeCommon/Public/ClothingAsset.h
UCLASS()
class UClothingAsset : public UClothingAssetCommon
{
    // ===== 物理网格数据 =====
    UPROPERTY()
    TArray<FClothLODData> LODData;
    // 每级 LOD 包含:
    //   - PhysicalMeshData: 模拟用的物理网格
    //   - RenderMeshData: 对应的渲染网格映射

    // ===== 布料配置 =====
    UPROPERTY()
    UClothConfigBase* ClothConfig;
    // Chaos 布料使用 UChaosClothConfig

    // ===== 骨骼绑定 =====
    // 布料网格的每个顶点都绑定到一个或多个骨骼
    // 通过 SkinWeight 控制骨骼驱动的权重
};
```

### FClothLODData —— 每级 LOD 的布料数据

```cpp
USTRUCT()
struct FClothLODData
{
    // 物理网格（用于模拟）
    UPROPERTY()
    FClothPhysicalMeshData PhysicalMeshData;

    // 碰撞数据
    UPROPERTY()
    FClothCollisionData CollisionData;

    // 绑定数据（物理网格 → 渲染网格的映射）
    // SkinningKinematicDriver 负责从骨骼动画驱动布料
};
```

## 3. FClothPhysicalMeshData —— 物理网格

```cpp
// Engine/Source/Runtime/ClothingSystemRuntimeCommon/Public/ClothPhysicalMeshData.h
USTRUCT()
struct FClothPhysicalMeshData
{
    // 顶点位置（Rest Pose 下）
    UPROPERTY()
    TArray<FVector3f> Vertices;

    // 法线
    UPROPERTY()
    TArray<FVector3f> Normals;

    // 三角形索引
    UPROPERTY()
    TArray<uint32> Indices;

    // ===== 权重图 =====
    // MaxDistance: 顶点允许偏离骨骼位置的最大距离
    // 0 = 完全固定(跟随骨骼), >0 = 可自由移动
    UPROPERTY()
    TArray<FPointWeightMap> WeightMaps;

    // 逆质量（0 = 固定点, >0 = 可运动）
    UPROPERTY()
    TArray<float> InverseMasses;
};
```

### Weight Map 的作用

```
Weight Map (权重图) 控制布料模拟行为：

  MaxDistance Map:
  ┌─────────────────────┐
  │ 0.0  0.0  0.0  0.0 │  ← 肩部：完全固定
  │ 0.1  0.2  0.2  0.1 │  ← 上臂：少量自由
  │ 0.5  0.7  0.7  0.5 │  ← 下摆：较大自由
  │ 1.0  1.0  1.0  1.0 │  ← 底部：最大自由
  └─────────────────────┘

  BackstopDistance Map:
  防止布料穿过身体的距离约束

  AnimDrive Map:
  控制骨骼动画对布料的驱动强度
```

## 4. ClothConfig —— 布料模拟参数

```cpp
// Chaos 布料配置参数（简化）
UCLASS()
class UChaosClothConfig : public UClothConfigCommon
{
    // ===== 质量与阻尼 =====
    UPROPERTY(EditAnywhere, Category = "Mass")
    float MassMode;          // 质量模式(均匀/密度)
    float UniformMass;       // 均匀质量
    float Density;           // 密度

    UPROPERTY(EditAnywhere, Category = "Damping")
    float DampingCoefficient;     // 阻尼系数
    float CollisionThickness;     // 碰撞厚度

    // ===== 约束参数 =====
    UPROPERTY(EditAnywhere, Category = "Stretch")
    float StretchStiffness;       // 拉伸刚度 [0-1]

    UPROPERTY(EditAnywhere, Category = "Bend")
    float BendingStiffness;       // 弯曲刚度 [0-1]

    UPROPERTY(EditAnywhere, Category = "Area")
    float AreaStiffness;          // 面积保持刚度

    // ===== 碰撞 =====
    UPROPERTY(EditAnywhere, Category = "Collision")
    bool bUseSelfCollisions;      // 是否启用自碰撞
    float SelfCollisionThickness; // 自碰撞厚度
    float FrictionCoefficient;    // 摩擦系数

    // ===== 外力 =====
    UPROPERTY(EditAnywhere, Category = "Forces")
    FVector GravityScale;         // 重力缩放
    float AirDragCoefficient;     // 空气阻力系数
    float AirLiftCoefficient;     // 空气升力系数
    FVector WindVelocity;         // 风速

    // ===== 动画驱动 =====
    float AnimDriveStiffness;     // 动画驱动刚度
    float AnimDriveDamping;       // 动画驱动阻尼
};
```

## 5. PBD 约束求解

```
Chaos Cloth PBD 求解流程（每帧）：

1. 从骨骼动画获取驱动位置
   AnimatedPosition[i] = BoneTransform * RestPosition[i]

2. 外力积分
   Velocity[i] += (Gravity + Wind + AirDrag) * dt
   PredictedPos[i] = Position[i] + Velocity[i] * dt

3. 约束投影迭代 (N 次)
   for (iter = 0; iter < NumIterations; ++iter)
   {
       // 距离约束 (Distance Constraint)
       // 保持相邻顶点间距离不变
       ApplyDistanceConstraints();

       // 弯曲约束 (Bending Constraint)
       // 保持相邻三角形的二面角
       ApplyBendingConstraints();

       // 碰撞约束 (Collision Constraint)
       // 防止穿透碰撞体
       ApplyCollisionConstraints();

       // 自碰撞 (Self Collision)
       // 防止布料穿过自身
       ApplySelfCollisionConstraints();

       // 动画驱动约束 (AnimDrive)
       // 将布料拉向骨骼动画位置
       ApplyAnimDriveConstraints();

       // MaxDistance 约束
       // 限制顶点偏离骨骼位置的最大距离
       ApplyMaxDistanceConstraints();
   }

4. 速度更新
   Velocity[i] = (PredictedPos[i] - Position[i]) / dt
   Position[i] = PredictedPos[i]
```

### 距离约束示意

```
距离约束 (Distance Constraint)：

  P1 ●────────● P2      RestLength = |P1_rest - P2_rest|
     d = |P1 - P2|      Error = d - RestLength

  修正：
  ΔP1 = -0.5 * Error * (P2 - P1) / d * w1/(w1+w2)
  ΔP2 = +0.5 * Error * (P2 - P1) / d * w2/(w1+w2)
  (w = inverse mass, 固定点的 w = 0)
```

## 6. 与骨骼动画的集成

```
布料与骨骼动画的混合：

  Skeletal Mesh Component
       │
       ├─ 骨骼动画计算
       │   BoneTransforms = AnimInstance->Evaluate()
       │
       ├─ 布料驱动点更新
       │   for each fixed cloth vertex:
       │     AnimPosition = BoneTransform * RestPose
       │
       ├─ 布料模拟
       │   ClothSimulation->Simulate(DeltaTime)
       │
       └─ 混合输出
           for each vertex:
             FinalPos = lerp(AnimPosition, SimPosition, SimWeight)
           // SimWeight 来自 MaxDistance weight map
           // 0 = 完全跟随动画, 1 = 完全物理模拟
```

### 碰撞体交互

```
布料碰撞体类型：

  ┌─────────────────────────────────────────┐
  │  FClothCollisionData                     │
  │  ├─ Spheres[]    (球体碰撞体)            │
  │  ├─ SphereConnections[] (胶囊 = 两球连线)│
  │  ├─ Convexes[]   (凸包碰撞体)            │
  │  └─ Boxes[]      (盒体碰撞体)            │
  └─────────────────────────────────────────┘

  碰撞体从 Physics Asset 的骨骼碰撞体自动生成
  随骨骼动画实时变换

  示例：角色身体碰撞体
  头部: Sphere
  躯干: Box 或 Capsule (SphereConnection)
  手臂: Capsule
  腿部: Capsule
```

## 7. LOD 与性能优化

```
布料 LOD 策略：

  LOD 0 (近距离):
    完整物理网格模拟
    高分辨率约束
    启用自碰撞

  LOD 1 (中距离):
    简化物理网格
    减少约束数量
    关闭自碰撞

  LOD 2 (远距离):
    可能完全关闭布料模拟
    使用纯骨骼动画驱动

LOD 切换时的数据映射：
  高 LOD 顶点 → 低 LOD 顶点 (通过权重映射)
  保证切换时无明显跳变
```

## 8. 风力系统集成

```cpp
// 布料与风力系统的交互
// 风力通过 WindDirectionalSource 或 WindPointSource 提供

// 风力对布料的影响：
// 1. 空气阻力 (Drag)
//    F_drag = -0.5 * ρ * |v_rel|^2 * Cd * A * normalize(v_rel)
//    v_rel = ParticleVelocity - WindVelocity
//    Cd = AirDragCoefficient

// 2. 空气升力 (Lift)
//    F_lift = 0.5 * ρ * |v_rel|^2 * Cl * A * cross(normalize(v_rel), Normal)
//    Cl = AirLiftCoefficient

// 3. 风速场采样
//    WindVelocity = WindSource->GetWindVelocityAtLocation(ParticlePos)
```

## 9. 线程模型

```
布料模拟的线程分配：

  Game Thread:
    ├─ 骨骼动画评估
    ├─ 更新布料驱动点
    └─ 提交布料模拟任务

  Physics Thread (或 Worker Thread):
    ├─ 执行 PBD 约束求解
    ├─ 碰撞检测
    └─ 写回模拟结果

  Render Thread:
    └─ 使用布料模拟结果更新顶点缓冲

  同步机制：
    布料模拟完成后通过 ParallelFor/TaskGraph
    在渲染提交前完成数据同步
```

## 10. 调试与可视化

```
布料调试可视化选项：

  'p.ClothVisualization 1'
    ├─ 显示物理网格线框
    ├─ 显示碰撞体
    ├─ 显示约束连接线
    ├─ 颜色编码应力/应变
    └─ 显示风力方向和强度

  常见调试参数：
    p.ChaosCloth.UseQuasiStaticConstraints  // 使用准静态约束
    p.ChaosCloth.SolverFrequency            // 求解器频率(Hz)
    p.ChaosCloth.NumIterations              // 约束迭代次数
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `UClothingAsset` | 布料资产，包含物理网格和配置 |
| `UClothingAssetCommon` | 布料资产基类 |
| `UChaosClothConfig` | Chaos 布料参数配置 |
| `FClothLODData` | 每级 LOD 的布料数据 |
| `FClothPhysicalMeshData` | 物理模拟网格（顶点/法线/权重） |
| `FPointWeightMap` | 权重图（MaxDistance 等） |
| `FClothCollisionData` | 碰撞体数据（球体/胶囊/凸包） |
| `FClothingSimulationSolver` | PBD 约束求解器 |
| `USkeletalMeshComponent` | 宿主组件，驱动布料模拟 |
