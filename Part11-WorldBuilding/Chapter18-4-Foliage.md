# 第18.4节 植被系统

## 源码路径
```
Engine/Source/Runtime/Landscape/Classes/LandscapeGrassType.h
Engine/Source/Runtime/Engine/Classes/Components/HierarchicalInstancedStaticMeshComponent.h
Engine/Source/Runtime/Foliage/Public/                          - 植被系统
Engine/Source/Runtime/Foliage/Public/FoliageType.h
Engine/Source/Runtime/Foliage/Public/InstancedFoliage.h
```

## 概述

UE5 的植被系统负责在大规模开放世界中高效渲染数百万棵树木、草丛、灌木等植被实例。核心技术是 **Hierarchical Instanced Static Mesh (HISM)**——一种层级化的实例渲染组件，结合 GPU 剔除和 LOD 管理，实现极高密度的植被渲染。同时 Landscape Grass 系统支持程序化草地生成。

## 1. 植被系统架构

```
+================================================================+
|                     植被系统架构                                 |
+================================================================+
|                                                                  |
|  编辑器层:                                                       |
|  ┌──────────────────┐    ┌───────────────────────┐              |
|  │ Foliage Tool     │    │ Landscape Grass Type  │              |
|  │ (手绘/过程化)    │    │ (程序化草地)           │              |
|  └────────┬─────────┘    └──────────┬────────────┘              |
|           │                          │                           |
|  数据层:   │                          │                           |
|  ┌────────v─────────┐    ┌──────────v────────────┐              |
|  │ UFoliageType     │    │ ULandscapeGrassType   │              |
|  │ (植被类型资产)    │    │ (草地类型资产)         │              |
|  └────────┬─────────┘    └──────────┬────────────┘              |
|           │                          │                           |
|  组件层:   v                          v                           |
|  ┌──────────────────────────────────────────────┐               |
|  │ UHierarchicalInstancedStaticMeshComponent     │               |
|  │ (HISM - 层级实例化静态网格)                    │               |
|  │  ├─ 实例数据 (Transform + CustomData)         │               |
|  │  ├─ 集群树 (Cluster Tree)                     │               |
|  │  └─ LOD / 距离裁剪                            │               |
|  └──────────────────────────────────────────────┘               |
+================================================================+
```

## 2. UFoliageType —— 植被类型配置

```cpp
// Engine/Source/Runtime/Foliage/Public/FoliageType.h
UCLASS(EditInlineNew, BlueprintType)
class UFoliageType : public UObject
{
    // ===== 网格设置 =====
    UPROPERTY(EditAnywhere, Category = Mesh)
    TObjectPtr<UStaticMesh> Mesh;  // 使用的静态网格

    // ===== 放置参数 =====
    UPROPERTY(EditAnywhere, Category = Placement)
    float Density;          // 每平方米的实例密度

    UPROPERTY(EditAnywhere, Category = Placement)
    float MinScale;         // 最小随机缩放
    UPROPERTY(EditAnywhere, Category = Placement)
    float MaxScale;         // 最大随机缩放

    UPROPERTY(EditAnywhere, Category = Placement)
    float AlignToNormal;    // 与地表法线对齐程度 [0-1]

    UPROPERTY(EditAnywhere, Category = Placement)
    float RandomYaw;        // 随机偏航角

    UPROPERTY(EditAnywhere, Category = Placement)
    float GroundSlopeAngle; // 允许放置的地面坡度

    // ===== LOD 设置 =====
    UPROPERTY(EditAnywhere, Category = InstanceSettings)
    FInt32Interval CullDistance;  // 裁剪距离范围

    // ===== 碰撞 =====
    UPROPERTY(EditAnywhere, Category = InstanceSettings)
    ECollisionEnabled::Type CollisionEnabled;

    // ===== Nanite =====
    // Nanite 网格自动使用 Nanite 渲染路径
};
```

## 3. HISM —— Hierarchical Instanced Static Mesh

```cpp
// UHierarchicalInstancedStaticMeshComponent 是植被渲染的核心
class UHierarchicalInstancedStaticMeshComponent
    : public UInstancedStaticMeshComponent
{
    // ===== 集群树 (Cluster Tree) =====
    // 将实例空间划分为层级化的包围盒树
    TArray<FClusterNode> ClusterTree;

    // 每个集群节点：
    struct FClusterNode
    {
        FVector3f BoundMin;      // 包围盒最小点
        int32 FirstChild;        // 第一个子节点索引
        FVector3f BoundMax;      // 包围盒最大点
        int32 LastChild;         // 最后一个子节点索引
        int32 FirstInstance;     // 第一个实例索引
        int32 LastInstance;      // 最后一个实例索引
    };

    // ===== GPU 剔除 =====
    // 使用层级包围盒进行高效的视锥体裁剪和遮挡剔除
    // 裁剪在 GPU 或 CPU 上进行

    // ===== 实例数据 =====
    TArray<FMatrix> InstanceTransforms;  // 实例变换
    TArray<float> InstanceCustomData;     // 自定义数据
};
```

### 集群树结构

```
HISM 集群树（空间层级）：

  Level 0 (根节点):
  ┌─────────────────────────────────────────┐
  │               整个区域                    │
  └─────────────────────────────────────────┘

  Level 1:
  ┌──────────────────┬──────────────────────┐
  │     子区域 A      │      子区域 B        │
  └──────────────────┴──────────────────────┘

  Level 2:
  ┌────────┬─────────┬──────────┬───────────┐
  │  A0    │   A1    │   B0     │    B1     │
  │ 50inst │ 80inst  │  60inst  │  40inst   │
  └────────┴─────────┴──────────┴───────────┘

  裁剪过程：
  1. 测试根节点包围盒 → 在视锥体内？
  2. 递归测试子节点 → 完全在外则跳过整个子树
  3. 叶节点 → 逐实例距离/LOD 判断

  效率：O(log N) 代替 O(N) 的逐实例测试
```

## 4. Landscape Grass 系统

```cpp
// Engine/Source/Runtime/Landscape/Classes/LandscapeGrassType.h
UCLASS(MinimalAPI, BlueprintType)
class ULandscapeGrassType : public UObject
{
    // 草地品种列表
    UPROPERTY(EditAnywhere, Category = Grass)
    TArray<FGrassVariety> GrassVarieties;
};

USTRUCT(BlueprintType)
struct FGrassVariety
{
    // 使用的网格
    UPROPERTY(EditAnywhere, Category = Grass)
    TObjectPtr<UStaticMesh> GrassMesh;

    // 材质覆盖
    UPROPERTY(EditAnywhere, Category = Grass)
    TArray<TObjectPtr<UMaterialInterface>> OverrideMaterials;

    // 密度（每 10 平方米实例数）
    UPROPERTY(EditAnywhere, Category = Grass)
    FPerPlatformFloat GrassDensity;

    // 是否使用网格放置（更均匀）
    UPROPERTY(EditAnywhere, Category = Grass)
    bool bUseGrid;

    // 裁剪距离
    UPROPERTY(EditAnywhere, Category = Grass)
    FPerPlatformInt StartCullDistance;
    UPROPERTY(EditAnywhere, Category = Grass)
    FPerPlatformInt EndCullDistance;

    // 最小 LOD
    UPROPERTY(EditAnywhere, Category = Grass)
    int32 MinLOD;

    // 缩放设置
    UPROPERTY(EditAnywhere, Category = Grass)
    EGrassScaling Scaling;  // Uniform/Free/LockXY
    FFloatInterval ScaleX;
    FFloatInterval ScaleY;
    FFloatInterval ScaleZ;
};
```

### Landscape Grass 生成流程

```
程序化草地生成流程：

  1. 地形材质中使用 Grass Output 节点
     └─ 指定每个图层的 GrassType

  2. 运行时按需生成（流送触发）
     ├─ 按 Component 生成
     └─ 在后台线程构建

  3. 生成算法:
     for each Component:
       for each GrassVariety:
         // 采样权重图确定密度
         Weight = SampleWeightmap(UV);
         ActualDensity = GrassDensity * Weight;

         // 生成实例位置（网格或 Halton 序列）
         if (bUseGrid)
           Positions = JitteredGrid(ActualDensity);
         else
           Positions = HaltonSequence(ActualDensity);

         // 设置随机变换
         for each Position:
           Scale = Random(ScaleMin, ScaleMax);
           Yaw = Random(0, 360);
           Height = SampleHeightmap(Position);

         // 创建 HISM Component
         HISMComponent->AddInstances(Transforms);

  4. 流送管理:
     近处 Component → 生成草地
     远处 Component → 移除草地
     玩家移动时动态增减
```

## 5. 实例渲染管线

```
ISM/HISM 渲染管线：

  CPU 侧:
  ┌──────────────────────────────────┐
  │ 集群树裁剪 (Cluster Culling)     │
  │ ├─ 视锥体裁剪                    │
  │ ├─ 距离裁剪                      │
  │ └─ 遮挡裁剪 (可选)               │
  └────────────┬─────────────────────┘
               │ 可见实例列表
               v
  GPU 侧:
  ┌──────────────────────────────────┐
  │ 实例缓冲 (Instance Buffer)       │
  │ ├─ Transform (3x4 矩阵)          │
  │ ├─ CustomData (颜色/健康值等)     │
  │ └─ LOD 选择                      │
  ├──────────────────────────────────┤
  │ Instanced Draw Call              │
  │ 一次 DrawIndexedInstanced()      │
  │ 渲染所有可见实例                  │
  └──────────────────────────────────┘

  Nanite 路径 (UE5):
  ┌──────────────────────────────────┐
  │ Nanite ISM 渲染                  │
  │ ├─ 自动 LOD（每实例独立）         │
  │ ├─ GPU 驱动的剔除                 │
  │ └─ 虚拟几何管线                   │
  └──────────────────────────────────┘
```

## 6. 植被 LOD 策略

```
植被 LOD 管理：

  传统 ISM:
  ┌────────────┬────────────┬────────────┬──────────┐
  │  距离范围   │  LOD Level │  三角形数   │ 渲染方式  │
  ├────────────┼────────────┼────────────┼──────────┤
  │ 0-50m      │  LOD 0     │  5000      │ 完整网格  │
  │ 50-200m    │  LOD 1     │  1000      │ 简化网格  │
  │ 200-500m   │  LOD 2     │  200       │ 最简网格  │
  │ 500m+      │  Cull      │  0         │ 不渲染    │
  └────────────┴────────────┴────────────┴──────────┘

  Nanite ISM (UE5):
  ┌────────────┬──────────────────────────┐
  │  任意距离   │  Nanite 自动选择细节级别  │
  │            │  每个实例独立 LOD         │
  │            │  无需手动配置             │
  └────────────┴──────────────────────────┘

  PerInstanceFadeAmount:
  材质中可以使用此节点实现远距离淡出
  StartCullDistance → EndCullDistance 之间渐隐
```

## 7. 植被碰撞

```
植被碰撞策略：

  大型植被 (树木):
    ├─ 使用简化碰撞 (简单胶囊/盒体)
    ├─ 可被交互破坏
    └─ 参与导航网格生成

  小型植被 (草/花):
    ├─ 通常不启用碰撞
    ├─ 使用材质动画模拟交互
    │   (如角色经过时草倒伏)
    └─ 不参与导航

  碰撞配置:
    UFoliageType::CollisionEnabled
    ├─ NoCollision: 无碰撞
    ├─ QueryOnly: 仅查询（Overlap 事件）
    └─ QueryAndPhysics: 完整物理碰撞
```

## 8. 植被与 World Partition

```
World Partition 下的植被管理：

  植被实例与 Actor 关联：
  ┌──────────────────────────────────────┐
  │ AInstancedFoliageActor               │
  │ ├─ 按 FoliageType 分组               │
  │ │   ├─ HISM Component (TreeType A)    │
  │ │   ├─ HISM Component (BushType B)    │
  │ │   └─ HISM Component (GrassType C)   │
  │ └─ World Partition 自动分区           │
  └──────────────────────────────────────┘

  每个 World Partition Cell 有自己的 FoliageActor
  Cell 加载时植被实例自动出现
  Cell 卸载时植被实例自动移除
```

## 9. 性能优化

```
植被性能关键优化点：

  1. 密度控制
     ├─ 使用 FPerPlatformFloat 按平台设置密度
     ├─ 使用 FPerQualityLevelFloat 按画质设置
     └─ 动态密度调整（基于帧率）

  2. 裁剪距离
     ├─ StartCullDistance: 开始淡出
     └─ EndCullDistance: 完全裁剪

  3. Draw Call 合并
     ├─ 相同 Mesh 的所有实例一次绘制
     └─ Nanite 进一步减少 Draw Call

  4. 内存优化
     ├─ 实例数据使用紧凑格式
     ├─ Landscape Grass 按需生成/释放
     └─ 远处实例不分配碰撞数据

  5. 异步构建
     ├─ 集群树在后台线程构建
     ├─ Grass 实例在后台线程生成
     └─ 不阻塞游戏线程
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `UFoliageType` | 植被类型配置（Mesh/密度/LOD/碰撞） |
| `ULandscapeGrassType` | 程序化草地类型 |
| `FGrassVariety` | 草地品种（Mesh/密度/裁剪距离） |
| `UHierarchicalInstancedStaticMeshComponent` | HISM 层级实例化渲染 |
| `UInstancedStaticMeshComponent` | ISM 基类 |
| `AInstancedFoliageActor` | 植被 Actor（持有 HISM 组件） |
| `FClusterNode` | HISM 集群树节点 |
