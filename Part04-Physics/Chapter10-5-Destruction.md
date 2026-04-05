# 第10.5节 Chaos Destruction（破碎系统）

## 源码路径
```
Engine/Source/Runtime/Experimental/Chaos/Public/GeometryCollection/  - GeometryCollection 核心
Engine/Source/Runtime/Experimental/GeometryCollectionEngine/          - 引擎集成
Engine/Source/Runtime/Experimental/Chaos/Public/PhysicsProxy/        - 物理代理
Engine/Source/Runtime/PhysicsCore/Public/PhysicalMaterials/          - 材质强度
```

## 概述

Chaos Destruction 是 UE5 内置的实时破碎系统，取代了 UE4 时代的 APEX Destruction。它基于 `UGeometryCollection` 资产和层级化的破碎块（Fracture Hierarchy）实现，支持 Voronoi 破碎、预计算破碎层级、运行时动态激活以及与 Chaos 物理引擎的深度集成。

## 1. Destruction 系统架构

```
+================================================================+
|                   Chaos Destruction 架构                        |
+================================================================+
|                                                                 |
|  资产层:                                                        |
|  +---------------------------+                                  |
|  | UGeometryCollection       |  ← 破碎资产（编辑器生成）        |
|  | ├─ 破碎层级树             |                                  |
|  | ├─ 几何数据(顶点/面)      |                                  |
|  | └─ 材质/碰撞数据          |                                  |
|  +---------------------------+                                  |
|                                                                 |
|  组件层:                                                        |
|  +---------------------------+                                  |
|  | UGeometryCollectionComp   |  ← Actor 上的组件                |
|  | ├─ 渲染数据               |                                  |
|  | └─ PhysicsProxy 引用      |                                  |
|  +---------------------------+                                  |
|                                                                 |
|  物理层:                                                        |
|  +-------------------------------+                              |
|  | FGeometryCollectionPhysicsProxy|  ← Chaos 物理代理           |
|  | ├─ 集群化粒子管理              |                              |
|  | ├─ 破碎阈值判定                |                              |
|  | └─ 碎片激活/休眠               |                              |
|  +-------------------------------+                              |
|                                                                 |
|  求解器层:                                                      |
|  +---------------------------+                                  |
|  | FPBDRigidsSolver          |                                  |
|  | └─ FPBDRigidClustering   |  ← 集群系统（管理层级破碎）      |
|  +---------------------------+                                  |
+================================================================+
```

## 2. UGeometryCollection —— 破碎资产

```cpp
// GeometryCollection 资产存储破碎后的几何数据
class UGeometryCollection : public UObject
{
    // ===== 几何数据 =====
    // 使用 ManagedArrayCollection 存储结构化数据
    TSharedPtr<FGeometryCollection> GeometryCollection;
    // 包含:
    //   - 顶点位置、法线、UV
    //   - 三角形索引
    //   - 材质 ID
    //   - 骨骼变换 (每个碎片一个)

    // ===== 破碎层级 =====
    // 层级树结构：根节点 → 一级碎片 → 二级碎片 → ...
    // 存储在 ManagedArrayCollection 的 "Parent"/"Children" 属性中

    // ===== 碰撞数据 =====
    // 每个碎片的简化碰撞体（凸包或包围盒）

    // ===== 尺寸特定设置 =====
    TArray<FGeometryCollectionSizeSpecificData> SizeSpecificData;
    // 根据碎片大小选择不同的渲染/碰撞设置
};
```

## 3. 破碎层级（Fracture Hierarchy）

```
Voronoi 破碎层级示例：

Level 0 (完整物体):
  ┌─────────────┐
  │             │
  │    Root     │
  │             │
  └─────────────┘

Level 1 (一级破碎，4块):
  ┌──────┬──────┐
  │  A   │  B   │
  ├──────┼──────┤
  │  C   │  D   │
  └──────┴──────┘

Level 2 (二级破碎，每块再碎):
  ┌───┬───┬───┬───┐
  │A1 │A2 │B1 │B2 │
  ├───┼───┼───┼───┤
  │A3 │A4 │B3 │B4 │
  ├───┼───┼───┼───┤
  │C1 │C2 │D1 │D2 │
  ├───┼───┼───┼───┤
  │C3 │C4 │D3 │D4 │
  └───┴───┴───┴───┘

树结构:
  Root
  ├─ A
  │  ├─ A1
  │  ├─ A2
  │  ├─ A3
  │  └─ A4
  ├─ B
  │  ├─ B1
  │  └─ ...
  ├─ C
  └─ D
```

## 4. Voronoi 破碎算法

```
Voronoi 破碎流程（编辑器中执行）：

1. 生成种子点 (Seed Points)
   ┌─────────────┐
   │  .  .   .   │
   │    .  .     │
   │  .    .  .  │
   │    .  .     │
   └─────────────┘

2. 计算 Voronoi 单元 (Voronoi Tessellation)
   ┌──┬───┬──┬───┐
   │  │   │  │   │
   ├──┤   ├──┤   │
   │  ├───┤  ├───┤
   │  │   │  │   │
   └──┴───┴──┴───┘

3. 与原始 Mesh 求交 (Clip to Source Mesh)
   裁剪超出原始网格的部分

4. 生成碎片几何体
   每个 Voronoi 单元 → 一个碎片
   内部面自动生成 UV 和法线

5. 计算碰撞体
   每个碎片 → 凸包碰撞或简化碰撞
```

## 5. FGeometryCollectionPhysicsProxy

```cpp
// 物理代理：管理 GeometryCollection 在 Chaos 中的物理表示
class FGeometryCollectionPhysicsProxy : public IPhysicsProxyBase
{
    // ===== 粒子管理 =====
    // 每个碎片对应一个 Chaos 粒子
    // 初始时所有碎片组成一个集群(Cluster)

    // ===== 集群管理 =====
    // 使用 FPBDRigidClustering 管理集群层级
    // 集群 = 多个子粒子的联合体，作为单个刚体模拟

    // ===== 应变/破碎判定 =====
    void OnStrainExceedThreshold(int32 ClusterIndex);
    // 当集群内部应变超过阈值时触发破碎

    // ===== 碎片激活 =====
    void ActivateClusterChildren(int32 ParentIndex);
    // 将父集群拆分为子碎片，每个子碎片成为独立刚体
};
```

## 6. 集群系统 (Rigid Clustering)

```
集群生命周期：

初始状态：
  [Cluster_Root] ← 单个刚体，包含所有碎片
      │
  受到冲击力
      │
  计算内部应变 (Internal Strain)
      │
  应变 > DamageThreshold ?
      │
      ├─ 否 → 保持集群完整
      │
      └─ 是 → 破碎！
          │
          ├─ 释放子粒子
          │   [Child_A] [Child_B] [Child_C] [Child_D]
          │   每个成为独立的动态刚体
          │
          ├─ 施加初始速度（基于冲击位置和力）
          │
          └─ 如果子粒子本身也是集群
              → 可以递归破碎（层级破碎）
```

### 破碎阈值计算

```cpp
// 破碎阈值由多个因素决定：
struct FDamageThreshold
{
    float InternalStrain;         // 基础内部应变阈值
    float DamageThresholdMultiplier; // 来自 PhysicalMaterial 的修正
    bool bUseMaterialDamageModifier; // 是否使用材质修正
};

// 实际破碎判定：
// EffectiveStrain = ImpactForce / ContactArea
// Threshold = InternalStrain * MaterialDamageModifier
// if (EffectiveStrain > Threshold) → 触发破碎
```

## 7. 碎片状态管理

```
碎片状态机：

  ┌──────────┐    冲击力超阈值    ┌──────────┐
  │ Clustered │ ──────────────> │ Released  │
  │ (集群中)  │                  │ (已释放)  │
  └──────────┘                  └────┬─────┘
                                     │
                              静止一段时间后
                                     │
                                     v
                                ┌──────────┐
                                │ Sleeping  │
                                │ (休眠)    │
                                └────┬─────┘
                                     │
                                可选：超时移除
                                     │
                                     v
                                ┌──────────┐
                                │ Removed   │
                                │ (已移除)  │
                                └──────────┘
```

## 8. 性能优化策略

```
破碎系统的关键性能优化：

1. 层级破碎 (Hierarchical Fracture)
   不必一次产生所有碎片，逐层破碎
   Level 0 → Level 1 (少量大碎片) → Level 2 (大量小碎片)

2. 碎片休眠 (Sleeping)
   静止的碎片自动进入休眠状态
   不参与碰撞检测和约束求解

3. 尺寸特定渲染 (Size-Specific Rendering)
   FGeometryCollectionSizeSpecificData:
   - 大碎片: 使用完整 Mesh + 复杂碰撞
   - 中碎片: 简化 Mesh + 凸包碰撞
   - 小碎片: 最简 Mesh 或粒子替代

4. 碎片数量限制
   MaxSimulatedBodies: 限制同时模拟的碎片数
   超出时自动移除最小/最远的碎片

5. 碎片移除策略
   - 时间超时 (RemovalTimer)
   - 距离裁剪 (MaxDistance)
   - 物理休眠后移除
```

## 9. 与渲染系统的集成

```
GeometryCollection 渲染流程：

  UGeometryCollectionComponent
       │
       ├─ FGeometryCollectionSceneProxy (渲染代理)
       │   ├─ 使用 GPU Scene 实例化渲染
       │   ├─ 每个碎片一个 Instance
       │   └─ 变换矩阵从物理线程获取
       │
       └─ Nanite 集成 (UE5.1+)
           ├─ 大碎片使用 Nanite 渲染
           └─ 自动 LOD + 遮挡剔除
```

## 10. 编辑器工作流

```
Fracture Mode 编辑器工作流：

1. 导入 StaticMesh
   ┌───────────────────────┐
   │     原始 Mesh          │
   └───────────────────────┘

2. 转换为 GeometryCollection
   StaticMesh → GeometryCollection Actor

3. 选择破碎模式
   ├─ Uniform Voronoi    (均匀 Voronoi)
   ├─ Clustered Voronoi  (聚簇 Voronoi)
   ├─ Radial Voronoi     (径向 Voronoi)
   ├─ Planar             (平面切割)
   ├─ Slice              (切片)
   └─ Mesh               (用 Mesh 做切割工具)

4. 设置破碎参数
   - 碎片数量
   - 随机种子
   - 噪声/抖动
   - 最小碎片尺寸

5. 生成层级（可多次应用不同级别）
   Level 1: 大块破碎 (8 块)
   Level 2: 选中碎片再次破碎 (每块 → 4 块)

6. 设置物理属性
   - DamageThreshold
   - 质量分布
   - 碰撞设置
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `UGeometryCollection` | 破碎资产，存储层级化的几何碎片数据 |
| `UGeometryCollectionComponent` | Actor 组件，管理渲染和物理 |
| `FGeometryCollectionPhysicsProxy` | Chaos 物理代理，管理碎片粒子和集群 |
| `FPBDRigidClustering` | 集群管理器，处理层级破碎逻辑 |
| `FGeometryCollectionSceneProxy` | 渲染代理，GPU 实例化渲染 |
| `FManagedArrayCollection` | 破碎数据存储（SOA 模式） |
| `FPhysicalMaterialStrength` | 材质强度（影响破碎阈值） |
| `FPhysicalMaterialDamageModifier` | 破坏阈值修正器 |
