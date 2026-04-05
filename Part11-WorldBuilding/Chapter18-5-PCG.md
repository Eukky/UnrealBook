# 第18.5节 程序化内容生成 (PCG)

## 源码路径
```
Engine/Plugins/PCG/Source/PCG/Public/          - PCG 插件核心
Engine/Plugins/PCG/Source/PCG/Public/PCGGraph.h
Engine/Plugins/PCG/Source/PCG/Public/PCGContext.h
Engine/Plugins/PCG/Source/PCG/Public/PCGData.h
Engine/Plugins/PCG/Source/PCG/Public/PCGElement.h
Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h
```

## 概述

PCG (Procedural Content Generation) 是 UE5.2 引入的程序化内容生成框架。它提供了一个可视化的节点图系统（PCG Graph），通过数据流管线（点/线/面/体积数据）驱动内容生成。用户可以组合采样、过滤、变换等节点来程序化放置植被、道具、地形细节等，大幅提升大世界内容制作效率。

## 1. PCG 框架架构

```
+================================================================+
|                      PCG 框架架构                                |
+================================================================+
|                                                                  |
|  编辑器层:                                                       |
|  ┌──────────────────────────────────┐                           |
|  │ PCG Graph Editor                  │  ← 可视化节点编辑器      |
|  │ ├─ 节点连线                       │                           |
|  │ ├─ 实时预览                       │                           |
|  │ └─ 调试可视化                     │                           |
|  └──────────────────────────────────┘                           |
|                                                                  |
|  图 (Graph) 层:                                                  |
|  ┌──────────────────────────────────┐                           |
|  │ UPCGGraph                         │                           |
|  │ ├─ UPCGNode[] (节点数组)          │                           |
|  │ ├─ UPCGEdge[] (连接边)            │                           |
|  │ └─ UPCGSettings (节点设置)        │                           |
|  └──────────────────────────────────┘                           |
|                                                                  |
|  执行层:                                                         |
|  ┌──────────────────────────────────┐                           |
|  │ FPCGContext                        │  ← 执行上下文            |
|  │ ├─ 输入数据                       │                           |
|  │ ├─ 输出数据                       │                           |
|  │ └─ 种子/随机数状态               │                           |
|  └──────────────────────────────────┘                           |
|                                                                  |
|  数据层:                                                         |
|  ┌──────────────────────────────────┐                           |
|  │ UPCGData (数据基类)               │                           |
|  │ ├─ UPCGPointData     (点数据)     │                           |
|  │ ├─ UPCGSpatialData   (空间数据)   │                           |
|  │ ├─ UPCGSurfaceData   (表面数据)   │                           |
|  │ ├─ UPCGVolumeData    (体积数据)   │                           |
|  │ └─ UPCGPolyLineData  (线数据)     │                           |
|  └──────────────────────────────────┘                           |
+================================================================+
```

## 2. UPCGGraph —— PCG 图

```cpp
// Engine/Plugins/PCG/Source/PCG/Public/PCGGraph.h
UCLASS(BlueprintType)
class UPCGGraph : public UPCGGraphInterface
{
    // ===== 节点集合 =====
    UPROPERTY()
    TArray<TObjectPtr<UPCGNode>> Nodes;

    // ===== 输入/输出节点 =====
    UPROPERTY()
    TObjectPtr<UPCGNode> InputNode;   // 图的输入
    UPROPERTY()
    TObjectPtr<UPCGNode> OutputNode;  // 图的输出

    // ===== 子图支持 =====
    // PCG Graph 可以作为子图嵌套使用
    // 类似蓝图中的函数调用

    // ===== 执行 =====
    // Graph 被 PCGComponent 引用并执行
};
```

### PCG 图执行示例

```
典型 PCG 图：在地形上散布岩石

  [Landscape Input]  ← 获取地形数据
       │
       v
  [Surface Sampler]  ← 在表面上采样点
  (Density: 0.5/m²)
       │
       v
  [Filter by Slope]  ← 过滤坡度>30°的点
       │
       v
  [Filter by Height] ← 过滤海拔<100m的点
       │
       v
  [Random Transform] ← 随机缩放/旋转
  (Scale: 0.8-1.5)
  (Yaw: 0-360)
       │
       v
  [Static Mesh Spawner] ← 生成岩石 Mesh 实例
  (Mesh: SM_Rock_01)
       │
       v
  [Output]
```

## 3. PCG 数据类型

```
PCG 数据流类型层级：

  UPCGData (基类)
  ├─ UPCGSpatialData (空间数据基类)
  │   ├─ UPCGPointData         点集数据
  │   │   └─ TArray<FPCGPoint>
  │   ├─ UPCGSurfaceData       表面数据
  │   │   └─ 地形/Mesh 表面
  │   ├─ UPCGVolumeData        体积数据
  │   │   └─ 3D 体积区域
  │   ├─ UPCGPolyLineData      折线数据
  │   │   └─ Spline 路径
  │   └─ UPCGLandscapeData     地形数据
  │       └─ Landscape 采样接口
  ├─ UPCGParamData             参数数据
  │   └─ 键值对属性集
  └─ UPCGBaseTextureData       纹理数据
      └─ 2D 纹理/遮罩
```

### FPCGPoint —— 核心点数据

```cpp
// PCG 点是数据流的基本单元
USTRUCT(BlueprintType)
struct FPCGPoint
{
    // 变换（位置/旋转/缩放）
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FTransform Transform;

    // 密度 [0-1]
    // 用于概率性过滤和权重计算
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    float Density;

    // 包围盒
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FVector BoundsMin;
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FVector BoundsMax;

    // 颜色（可传递给材质）
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    FVector4 Color;

    // 种子（确定性随机数）
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    int32 Seed;

    // 自定义属性 (Metadata)
    // 通过 FPCGMetadataAttribute 系统扩展
};
```

## 4. FPCGContext —— 执行上下文

```cpp
// Engine/Plugins/PCG/Source/PCG/Public/PCGContext.h
struct FPCGContext
{
    // ===== 输入数据 =====
    FPCGDataCollection InputData;
    // 从上游节点接收的数据

    // ===== 输出数据 =====
    FPCGDataCollection OutputData;
    // 传递给下游节点的数据

    // ===== 种子 =====
    int32 Seed;
    // 确定性随机数种子

    // ===== 源组件 =====
    UPCGComponent* SourceComponent;
    // 执行此图的组件引用

    // ===== 异步执行状态 =====
    // PCG 支持异步/分帧执行
    bool bIsPaused;           // 是否暂停（等待异步数据）
    int32 AsyncState;         // 异步状态机

    // ===== 任务结果 =====
    TArray<FPCGTaskId> TaskDependencies;
};
```

## 5. PCG 节点系统

### 核心节点类型

```
PCG 内置节点分类：

  输入节点:
  ┌──────────────────────────────────────┐
  │ Get Landscape Data    获取地形数据    │
  │ Get Spline Data       获取样条数据    │
  │ Get Actor Data        获取Actor数据   │
  │ Get Volume Data       获取体积数据    │
  │ Load Data Asset       加载数据资产    │
  └──────────────────────────────────────┘

  采样节点:
  ┌──────────────────────────────────────┐
  │ Surface Sampler       表面均匀采样    │
  │ Volume Sampler        体积采样        │
  │ Grid Sampler          网格采样        │
  │ Poisson Disk Sampler  泊松盘采样      │
  └──────────────────────────────────────┘

  过滤节点:
  ┌──────────────────────────────────────┐
  │ Filter by Density     密度过滤        │
  │ Filter by Bounds      边界过滤        │
  │ Filter by Attribute   属性过滤        │
  │ Filter by Tag         标签过滤        │
  │ Self Pruning          自裁剪(去重叠)  │
  └──────────────────────────────────────┘

  变换节点:
  ┌──────────────────────────────────────┐
  │ Transform Points      变换点          │
  │ Density Remap         密度重映射      │
  │ Project on Surface    投影到表面      │
  │ Copy Attributes       复制属性        │
  └──────────────────────────────────────┘

  输出节点:
  ┌──────────────────────────────────────┐
  │ Static Mesh Spawner   生成静态网格    │
  │ Actor Spawner         生成Actor       │
  │ Attribute Output      属性输出        │
  └──────────────────────────────────────┘
```

### UPCGElement —— 节点执行逻辑

```cpp
// Engine/Plugins/PCG/Source/PCG/Public/PCGElement.h
class UPCGElement : public UObject
{
    // 节点执行入口
    virtual bool Execute(FPCGContext* Context) const;

    // 是否支持异步执行
    virtual bool CanExecuteOnlyOnMainThread() const;

    // 缓存策略
    virtual EPCGCacheMode GetCacheMode() const;
};

// 每种节点类型对应一个 Settings + Element
// UPCGSettings: 用户可配置的参数
// UPCGElement: 实际的执行逻辑
```

## 6. 执行模式

```
PCG 执行模式：

  1. 编辑器即时执行 (Editor-Time)
     ├─ 编辑 Graph 后立即执行
     ├─ 结果实时预览
     └─ 生成的 Actor/实例保存到关卡

  2. 运行时执行 (Runtime)
     ├─ 游戏运行时按需执行
     ├─ 适合动态内容生成
     └─ 可结合流送触发

  3. 分帧执行 (Async/Phased)
     ├─ 大型 Graph 分多帧执行
     ├─ 不阻塞游戏线程
     └─ 通过 Context 状态机管理进度

  执行触发条件：
  ┌──────────────────────────────────┐
  │ UPCGComponent::Generate()        │
  │ ├─ 手动触发                      │
  │ ├─ 输入数据变化触发              │
  │ ├─ Actor 移动触发                │
  │ └─ World Partition 加载触发      │
  └──────────────────────────────────┘
```

## 7. UPCGComponent —— PCG 组件

```cpp
// Engine/Plugins/PCG/Source/PCG/Public/PCGComponent.h
UCLASS(BlueprintType)
class UPCGComponent : public UActorComponent
{
    // ===== 关联的 Graph =====
    UPROPERTY(EditAnywhere, Category = PCG)
    TObjectPtr<UPCGGraphInterface> Graph;

    // ===== 种子 =====
    UPROPERTY(EditAnywhere, Category = PCG)
    int32 Seed;

    // ===== 生成模式 =====
    UPROPERTY(EditAnywhere, Category = PCG)
    EPCGComponentGenerationTrigger GenerationTrigger;
    // GenerateOnLoad / GenerateOnDemand

    // ===== 管理的资源 =====
    // PCGComponent 跟踪自己生成的所有资源
    // 重新生成时先清理旧资源
    TArray<TObjectPtr<UPCGManagedResource>> ManagedResources;

    // ===== 核心方法 =====
    UFUNCTION(BlueprintCallable)
    void Generate();      // 执行生成

    UFUNCTION(BlueprintCallable)
    void CleanUp();       // 清理生成的内容
};
```

## 8. 数据流管线

```
PCG 数据流示意（完整管线）：

  Input (地形)
     │ UPCGLandscapeData
     v
  [Surface Sampler]
     │ UPCGPointData (10000 点)
     v
  [Density Noise]           添加噪声密度
     │ UPCGPointData (10000 点, 密度修改)
     v
  [Filter Density < 0.3]    移除低密度点
     │ UPCGPointData (3000 点)
     │
     ├────────────────────┐
     v                    v
  [Scale Large]       [Scale Small]
     │                    │
     v                    v
  [Mesh Spawner:      [Mesh Spawner:
   SM_Tree_Oak]        SM_Bush_01]
     │                    │
     v                    v
  [Output: 800树]     [Output: 2200灌木]
```

## 9. 确定性与种子

```
PCG 确定性保证：

  相同种子 + 相同输入 = 相同输出

  种子传播：
  GlobalSeed (PCGComponent)
       │
       ├─ Node Seed = Hash(GlobalSeed, NodeID)
       │
       └─ Point Seed = Hash(NodeSeed, PointIndex)

  每个点携带自己的 Seed:
    FPCGPoint::Seed → 后续随机操作的基础
    保证每次执行结果完全一致

  World Partition 集成：
    同一 Partition Cell 内的种子一致
    不同 Cell 的种子独立
    → 局部修改不影响其他区域
```

## 10. GPU 加速 (PCG Compute)

```
UE5.3+ PCG GPU Compute:

  传统 PCG (CPU):
    每个节点在 CPU 上逐点处理
    大数据集时性能受限

  PCG Compute (GPU):
    支持 Compute Shader 加速
    适合大规模并行操作（采样/过滤/变换）

    GPU 加速的节点：
    ├─ 密度采样
    ├─ 噪声生成
    ├─ 距离计算
    └─ 大规模点变换

  数据流：
  CPU PCG Data → GPU Buffer → Compute Dispatch
              → GPU Buffer → CPU PCG Data
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `UPCGGraph` | PCG 图（节点和连接的容器） |
| `UPCGNode` | PCG 节点（图中的一个操作） |
| `UPCGSettings` | 节点参数配置 |
| `UPCGElement` | 节点执行逻辑 |
| `FPCGContext` | 执行上下文（输入/输出/种子） |
| `UPCGData` | 数据基类 |
| `UPCGPointData` | 点集数据 |
| `FPCGPoint` | 单个点（Transform/Density/Seed） |
| `UPCGComponent` | PCG 组件（Actor 上的执行入口） |
| `UPCGManagedResource` | 管理的生成资源（用于清理） |
