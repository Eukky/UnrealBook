# 第19.3节 HLOD (Hierarchical Level of Detail)

## 源码路径
```
Engine/Source/Runtime/Engine/Public/WorldPartition/HLOD/HLODLayer.h
Engine/Source/Runtime/Engine/Public/WorldPartition/HLOD/HLODBuilder.h
Engine/Source/Runtime/Engine/Public/WorldPartition/HLOD/HLODActor.h
Engine/Source/Runtime/Engine/Public/WorldPartition/HLOD/HLODSubsystem.h
Engine/Source/Runtime/Engine/Public/WorldPartition/HLOD/HLODRuntimeSubsystem.h
```

## 概述

HLOD (Hierarchical Level of Detail) 是 UE5 World Partition 的重要组成部分，它在远距离时用简化的合并网格（或实例化网格）替代大量独立 Actor 的渲染，大幅降低远景的 Draw Call 和三角形数量。UE5 的 HLOD 系统完全自动化——基于 `UHLODLayer` 配置，在编辑器中自动生成 HLOD Actor，运行时由流送系统管理其显示与隐藏。

## 1. HLOD 系统架构

```
+================================================================+
|                       HLOD 架构                                  |
+================================================================+
|                                                                  |
|  配置层:                                                         |
|  ┌──────────────────────────┐                                   |
|  │ UHLODLayer                │  ← HLOD 层配置资产               |
|  │ ├─ LayerType (类型)       │                                   |
|  │ ├─ HLODBuilderClass      │                                   |
|  │ ├─ ParentLayer            │  ← 多级 HLOD                     |
|  │ └─ 合并/简化设置          │                                   |
|  └──────────────────────────┘                                   |
|                                                                  |
|  生成层 (编辑器):                                                |
|  ┌──────────────────────────┐                                   |
|  │ UHLODBuilder              │  ← HLOD 构建器                   |
|  │ ├─ 收集源 Actor           │                                   |
|  │ ├─ 合并/简化/实例化网格   │                                   |
|  │ └─ 生成 HLOD Actor        │                                   |
|  └──────────────────────────┘                                   |
|                                                                  |
|  运行时层:                                                       |
|  ┌──────────────────────────┐                                   |
|  │ AWorldPartitionHLOD       │  ← HLOD Actor (运行时)           |
|  │ ├─ 替代渲染组件           │                                   |
|  │ └─ 与源 Actor 互斥显示    │                                   |
|  ├──────────────────────────┤                                   |
|  │ UHLODSubsystem            │  ← 管理 HLOD 流送               |
|  └──────────────────────────┘                                   |
+================================================================+
```

## 2. UHLODLayer —— HLOD 层配置

```cpp
// Engine/Source/Runtime/Engine/Public/WorldPartition/HLOD/HLODLayer.h
UCLASS(Blueprintable)
class UHLODLayer : public UObject
{
    // ===== HLOD 类型 =====
    UPROPERTY(EditAnywhere)
    EHLODLayerType LayerType;

    // ===== 构建器 =====
    UPROPERTY(EditAnywhere)
    TSubclassOf<UHLODBuilder> HLODBuilderClass;

    UPROPERTY()
    TObjectPtr<UHLODBuilderSettings> HLODBuilderSettings;

    // ===== 多级 HLOD =====
    UPROPERTY(EditAnywhere)
    TObjectPtr<UHLODLayer> ParentLayer;
    // 可以链式定义多级 HLOD
    // Level 0 → Level 1 → Level 2

    // ===== HLOD Actor 类 =====
    UPROPERTY(EditAnywhere)
    TSubclassOf<AWorldPartitionHLOD> HLODActorClass;

    // ===== 修改器 =====
    UPROPERTY(EditAnywhere)
    TSubclassOf<UWorldPartitionHLODModifier> HLODModifierClass;
};
```

### HLOD 类型枚举

```cpp
enum class EHLODLayerType : uint8
{
    Instancing,        // 实例化 - 保持原始 Mesh，使用实例化渲染
    MeshMerge,         // 合并网格 - 将多个 Mesh 合并为一个
    MeshSimplify,      // 简化网格 - 合并后自动减面
    MeshApproximate,   // 近似网格 - 使用代理几何（最简化）
    Custom,            // 自定义构建器
    CustomHLODActor    // 自定义 HLOD Actor
};
```

### HLOD 类型对比

```
┌─────────────────┬──────────┬──────────┬────────────┐
│ HLOD 类型        │ Draw Call│ 三角形数  │ 视觉质量    │
├─────────────────┼──────────┼──────────┼────────────┤
│ Instancing      │ 极低     │ 保持原始  │ 最高        │
│ MeshMerge       │ 极低     │ 合并后不变│ 高          │
│ MeshSimplify    │ 极低     │ 显著减少  │ 中等        │
│ MeshApproximate │ 极低     │ 最少     │ 低（远景用）│
│ Custom          │ 自定义   │ 自定义   │ 自定义      │
└─────────────────┴──────────┴──────────┴────────────┘
```

## 3. HLOD 生成流程

```
HLOD 生成流程（编辑器中执行）：

  1. 收集源 Actor
     World Partition 中所有设置了 HLOD Layer 的 Actor
     按所在 Cell 分组

  2. 按 Cell 构建 HLOD
     ┌──────────────────────────────────┐
     │ Cell (2,3) 的 Actor:             │
     │   Building_01 (3000 tris)        │
     │   Tree_01-05 (5x2000 tris)      │
     │   Rock_01-10 (10x500 tris)      │
     │   合计: 18000 tris, 16 Draw Calls│
     └──────────────┬───────────────────┘
                    │
                    v (MeshMerge)
     ┌──────────────────────────────────┐
     │ HLOD Actor for Cell (2,3):       │
     │   MergedMesh (8000 tris)         │
     │   1 Draw Call                    │
     └──────────────────────────────────┘

  3. 生成 HLOD Actor
     AWorldPartitionHLOD 存储合并后的网格/纹理
     保存为独立的 Actor 文件(OFPA)

  4. 多级 HLOD（如果配置了 ParentLayer）
     Level 0 HLOD (近距离替代)
          │
          v
     Level 1 HLOD (更远距离，更简化)
          │
          v
     Level 2 HLOD (最远距离，最简化)
```

## 4. UHLODBuilder —— HLOD 构建器

```cpp
// Engine/Source/Runtime/Engine/Public/WorldPartition/HLOD/HLODBuilder.h
UCLASS(Abstract)
class UHLODBuilder : public UObject
{
public:
    // 验证 HLOD 设置
    virtual bool ValidateHLODLayer(const UHLODLayer* HLODLayer) const;

    // 构建 HLOD
    // 输入: 源 Actor 列表
    // 输出: HLOD Actor 的组件列表
    virtual TArray<UActorComponent*> Build(
        const FHLODBuildContext& InBuildContext,
        const TArray<UActorComponent*>& InSourceComponents) const;

    // 内置 Builder:
    // UHLODBuilderInstancing   - 实例化
    // UHLODBuilderMeshMerge    - 网格合并
    // UHLODBuilderMeshSimplify - 网格简化
    // UHLODBuilderMeshApproximate - 网格近似
};
```

## 5. 运行时 HLOD 流送

```
HLOD 与源 Actor 的互斥显示：

  距离 < SourceActorRange:
    显示: 源 Actor (详细)
    隐藏: HLOD Actor

  SourceActorRange < 距离 < HLODRange:
    隐藏: 源 Actor (已卸载)
    显示: HLOD Actor (替代)

  距离 > HLODRange (多级 HLOD):
    隐藏: Level 0 HLOD
    显示: Level 1 HLOD (更简化)

  ┌────────┬────────────┬──────────────┬──────────────┐
  │距离    │  0-500m    │  500-2000m   │  2000m+      │
  ├────────┼────────────┼──────────────┼──────────────┤
  │显示    │源 Actor    │HLOD Level 0  │HLOD Level 1  │
  │        │(完整细节)  │(合并网格)    │(极简网格)    │
  │Draw Call│ 100+      │ 1-5          │ 1            │
  └────────┴────────────┴──────────────┴──────────────┘
```

## 6. HLOD 运行时子系统

```cpp
// Engine/Source/Runtime/Engine/Public/WorldPartition/HLOD/HLODRuntimeSubsystem.h
UCLASS()
class UWorldPartitionHLODRuntimeSubsystem : public UWorldSubsystem
{
    // 管理 HLOD Actor 的运行时行为

    // 根据流送源位置更新 HLOD 可见性
    void UpdateHLODVisibility(const TArray<FWorldPartitionStreamingSource>& Sources);

    // HLOD Actor 预热（Warmup）
    // 确保 HLOD 的材质/纹理在显示前已加载
    void WarmupHLODs();

    // 统计信息
    FHLODStats GetStats() const;
};
```

## 7. HLOD 与 Nanite 集成

```
Nanite HLOD (UE5 推荐方案)：

  当使用 Nanite 网格时，HLOD 的行为变化：

  传统 HLOD:
    近处: 完整 Mesh → 远处: 合并简化 Mesh
    需要明确的 LOD 切换

  Nanite + HLOD:
    近处: Nanite 自动管理 LOD
    HLOD 仍然有用：
    ├─ 减少 Nanite Instance 数量
    ├─ 在 Cell 卸载后提供替代渲染
    └─ 超远距离使用 Instancing HLOD

  最佳实践:
    Instancing HLOD + Nanite:
    HLOD 使用 Instancing 类型
    保持原始 Nanite Mesh
    仅减少 Actor/Component 数量
    Nanite 自动处理几何细节
```

## 8. HLOD 自定义构建器

```cpp
// 创建自定义 HLOD Builder
UCLASS()
class UMyCustomHLODBuilder : public UHLODBuilder
{
    virtual TArray<UActorComponent*> Build(
        const FHLODBuildContext& Context,
        const TArray<UActorComponent*>& SourceComponents) const override
    {
        // 自定义构建逻辑
        // 例如: Billboard 替代、Impostor 生成
        // 或特殊的合并策略

        // 返回用于 HLOD Actor 的组件
        return ResultComponents;
    }
};

// 使用场景：
// 1. Impostor（广告牌式替代）
// 2. 特殊材质合并（如地图标注）
// 3. 动态 HLOD（如可破坏建筑的 HLOD）
```

## 9. HLOD 构建优化

```
HLOD 构建性能考虑：

  构建时间优化:
  ├─ 增量构建: 仅重建修改过的 Cell 的 HLOD
  ├─ 并行构建: 多 Cell 同时构建
  └─ 缓存: 构建结果缓存在 DDC 中

  运行时优化:
  ├─ HLOD 纹理图集: 多个 Actor 的纹理合并为图集
  ├─ 材质合并: 减少材质变体
  ├─ LOD 选择: HLOD 自身也可以有 LOD
  └─ 遮挡: 被遮挡的 HLOD 不渲染

  磁盘空间:
  ├─ HLOD 网格/纹理需要额外存储
  ├─ 可配置纹理分辨率控制大小
  └─ MeshApproximate 类型最省空间

  HLOD Hash:
  ┌────────────────────────────────────┐
  │ 每个 HLOD Actor 有唯一 Hash       │
  │ Hash = f(源Actor内容, HLOD设置)    │
  │ Hash 不变 = 无需重建              │
  │ 用于增量构建和缓存验证             │
  └────────────────────────────────────┘
```

## 10. Destruction HLOD

```
可破坏 HLOD:

  问题：HLOD 显示时玩家发射远程武器摧毁目标
  需要 HLOD 也能响应破坏

  UDestructibleHLODComponent:
  ├─ HLOD Actor 上的特殊组件
  ├─ 接收破坏事件
  ├─ 从 HLOD 网格中移除被破坏的部分
  └─ 或触发 HLOD → 源 Actor 的切换

  流程:
  1. 远程破坏事件发生
  2. 检查目标是否在 HLOD 显示范围
  3. 通知 HLOD 更新
  4. HLOD 网格动态修改或触发加载源 Actor
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `UHLODLayer` | HLOD 层配置（类型/构建器/多级） |
| `EHLODLayerType` | HLOD 类型枚举 |
| `UHLODBuilder` | HLOD 构建器基类 |
| `AWorldPartitionHLOD` | HLOD Actor（运行时替代渲染） |
| `UHLODSubsystem` | HLOD 子系统（编辑器管理） |
| `UWorldPartitionHLODRuntimeSubsystem` | HLOD 运行时子系统（可见性管理） |
| `FHLODHashBuilder` | HLOD Hash 计算（增量构建） |
| `UDestructibleHLODComponent` | 可破坏 HLOD 组件 |
