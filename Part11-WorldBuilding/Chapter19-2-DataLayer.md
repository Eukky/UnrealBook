# 第19.2节 Data Layer 与流送网格

## 源码路径
```
Engine/Source/Runtime/Engine/Public/WorldPartition/DataLayer/DataLayerInstance.h
Engine/Source/Runtime/Engine/Public/WorldPartition/DataLayer/DataLayerAsset.h
Engine/Source/Runtime/Engine/Public/WorldPartition/DataLayer/DataLayerSubsystem.h
Engine/Source/Runtime/Engine/Public/WorldPartition/DataLayer/DataLayerManager.h
Engine/Source/Runtime/Engine/Public/WorldPartition/DataLayer/DataLayerType.h
```

## 概述

Data Layer 是 UE5 World Partition 中用于逻辑分组和流送控制的机制。它允许将 Actor 按功能或游戏逻辑分组（如"白天场景"/"夜晚场景"、"任务A区域"/"任务B区域"），并在运行时动态控制这些分组的加载状态。Data Layer 替代了 UE4 中通过 Sub-Level 管理的场景状态切换。

## 1. Data Layer 架构

```
+================================================================+
|                    Data Layer 架构                               |
+================================================================+
|                                                                  |
|  资产层:                                                         |
|  ┌──────────────────┐                                           |
|  │ UDataLayerAsset   │ ← 持久化资产（在 Content Browser 中）    |
|  │ ├─ DebugColor     │                                           |
|  │ └─ DataLayerType  │                                           |
|  └──────────────────┘                                           |
|                                                                  |
|  实例层:                                                         |
|  ┌──────────────────────────┐                                   |
|  │ UDataLayerInstance         │ ← World 中的实例                 |
|  │ ├─ RuntimeState (运行时)   │                                   |
|  │ ├─ IsLoadedInEditor (编辑器)│                                  |
|  │ ├─ Parent (层级支持)        │                                  |
|  │ └─ 关联 DataLayerAsset    │                                   |
|  └──────────────────────────┘                                   |
|                                                                  |
|  管理层:                                                         |
|  ┌──────────────────────────┐                                   |
|  │ UDataLayerManager         │ ← 管理所有 DataLayer              |
|  │ UDataLayerSubsystem       │ ← 运行时流送控制                  |
|  │ AWorldDataLayers          │ ← 持有 DataLayerInstance 的 Actor |
|  └──────────────────────────┘                                   |
+================================================================+
```

## 2. UDataLayerAsset —— 数据层资产

```cpp
// Engine/Source/Runtime/Engine/Public/WorldPartition/DataLayer/DataLayerAsset.h
UCLASS(BlueprintType)
class UDataLayerAsset : public UObject
{
    // Data Layer 的持久化标识
    // 在 Content Browser 中创建和管理
    // 多个 World 可以引用同一个 DataLayerAsset

    UPROPERTY(EditAnywhere, Category = "Data Layer")
    EDataLayerType DataLayerType;
    // Runtime: 运行时可控（流送开关）
    // Editor:  仅编辑器可见（调试/标记用）

    UPROPERTY(EditAnywhere, Category = "Data Layer")
    FColor DebugColor;
    // 编辑器中的调试颜色
};
```

## 3. UDataLayerInstance —— 数据层实例

```cpp
// Engine/Source/Runtime/Engine/Public/WorldPartition/DataLayer/DataLayerInstance.h
UCLASS()
class UDataLayerInstance : public UObject
{
    // ===== 运行时状态 =====
    // 运行时状态三态
    EDataLayerRuntimeState InitialRuntimeState;
    // Unloaded / Loaded / Activated

    // ===== 编辑器可见性 =====
    bool bIsInitiallyVisible;
    bool bIsInitiallyLoadedInEditor;

    // ===== 层级关系 =====
    UPROPERTY()
    TObjectPtr<UDataLayerInstance> Parent;
    // Data Layer 可以形成层级树
    // 父层卸载时子层也必须卸载

    // ===== 关键方法 =====
    bool SetParent(UDataLayerInstance* InParent);
    void SetVisible(bool bIsVisible);
    void SetIsLoadedInEditor(bool bIsLoadedInEditor);
    void SetInitialRuntimeState(EDataLayerRuntimeState State);

    UWorld* GetOuterWorld() const;
    AWorldDataLayers* GetOuterWorldDataLayers() const;
};
```

### 运行时状态三态

```
Data Layer 运行时状态：

  ┌──────────┐    SetState(Loaded)     ┌──────────┐
  │ Unloaded │ ─────────────────────> │  Loaded  │
  │ (未加载)  │ <───────────────────── │ (已加载)  │
  └──────────┘    SetState(Unloaded)   └──────────┘
                                            │
                                  SetState(Activated)
                                            │
                                            v
                                       ┌──────────┐
                                       │Activated │
                                       │(已激活)   │
                                       └──────────┘

  Unloaded:  Actor 未加载，不占用内存
  Loaded:    Actor 已加载但不可见（预加载状态）
  Activated: Actor 已加载且可见（完全活跃）

  状态转换是异步的（流送操作需要时间）
  可以通过回调监听状态变化
```

## 4. Data Layer 与 World Partition Cell 的关系

```
Data Layer 影响 Cell 加载决策：

  场景中的 Actor：
  ┌─────────┬───────────────┬──────────────┐
  │ Actor   │ Cell (位置)    │ Data Layer   │
  ├─────────┼───────────────┼──────────────┤
  │ Tree_01 │ Cell(2,3)     │ "Daytime"    │
  │ Tree_02 │ Cell(2,3)     │ "Daytime"    │
  │ Lamp_01 │ Cell(2,3)     │ "Nighttime"  │
  │ Rock_01 │ Cell(2,3)     │ (无/始终加载) │
  └─────────┴───────────────┴──────────────┘

  运行时：
  if "Daytime" = Activated && Cell(2,3) 在加载范围
    → 加载 Tree_01, Tree_02
  if "Nighttime" = Unloaded
    → 不加载 Lamp_01
  Rock_01 没有 DataLayer → 始终跟随 Cell 加载

  Cell 的最终加载决定 = 位置条件 AND DataLayer条件
```

## 5. UDataLayerSubsystem —— 运行时控制

```cpp
// Engine/Source/Runtime/Engine/Public/WorldPartition/DataLayer/DataLayerSubsystem.h
UCLASS()
class UDataLayerSubsystem : public UWorldSubsystem
{
    // ===== 运行时状态控制 =====
    UFUNCTION(BlueprintCallable)
    void SetDataLayerRuntimeState(
        const UDataLayerAsset* InDataLayerAsset,
        EDataLayerRuntimeState InState);

    UFUNCTION(BlueprintCallable)
    EDataLayerRuntimeState GetDataLayerRuntimeState(
        const UDataLayerAsset* InDataLayerAsset) const;

    // ===== 状态查询 =====
    EDataLayerRuntimeState GetDataLayerEffectiveRuntimeState(
        const UDataLayerInstance* InDataLayer) const;
    // 考虑父层状态的有效运行时状态

    // ===== 蓝图事件 =====
    // 可在蓝图中监听 Data Layer 状态变化
    FOnDataLayerRuntimeStateChanged OnDataLayerRuntimeStateChanged;
};
```

### 蓝图使用示例

```
蓝图中控制 Data Layer:

  Event: 玩家进入夜晚区域
  │
  ├─ SetDataLayerRuntimeState("Daytime", Unloaded)
  │   └─ 白天场景开始卸载
  │
  └─ SetDataLayerRuntimeState("Nighttime", Activated)
      └─ 夜晚场景开始加载并激活

  常见用途：
  1. 昼夜切换（不同的灯光/植被/NPC）
  2. 任务状态（任务前/任务中/任务后的场景变化）
  3. 赛季/天气（春夏秋冬不同的场景元素）
  4. 破坏状态（建筑完好/被破坏后）
```

## 6. Data Layer 层级

```
Data Layer 层级支持：

  Root
  ├─ "World_Base"          (始终加载)
  │   ├─ "Terrain"         (地形)
  │   └─ "Structures"      (建筑)
  │
  ├─ "Season_Spring"       (春季)
  │   ├─ "Spring_Foliage"  (春季植被)
  │   └─ "Spring_Effects"  (春季效果)
  │
  └─ "Season_Winter"       (冬季)
      ├─ "Winter_Snow"     (积雪)
      └─ "Winter_Effects"  (冬季效果)

  层级规则：
  - 父层 Unloaded → 子层强制 Unloaded
  - 父层 Loaded → 子层可以是 Loaded 或 Activated
  - 子层不能比父层更"活跃"
```

## 7. Editor Data Layer vs Runtime Data Layer

```
两种 Data Layer 类型：

  Editor Data Layer (编辑器数据层):
  ├─ 仅在编辑器中有效
  ├─ 用于组织和过滤 Actor
  ├─ 运行时不影响流送
  ├─ 例如: "Debug_Markers", "Editor_Helpers"
  └─ DataLayerType = Editor

  Runtime Data Layer (运行时数据层):
  ├─ 编辑器和运行时都有效
  ├─ 控制运行时流送行为
  ├─ 可通过蓝图/C++ 动态切换状态
  ├─ 例如: "Quest_Phase1", "Nighttime"
  └─ DataLayerType = Runtime
```

## 8. External Data Layer

```cpp
// UE5.3+ 引入的 External Data Layer
// 支持外部内容包（DLC/UGC）注入 Data Layer

UCLASS()
class UExternalDataLayerAsset : public UDataLayerAsset
{
    // External Data Layer 允许:
    // 1. DLC 添加新的 Actor 到已有世界
    // 2. Mod 添加自定义内容
    // 3. 不修改基础世界数据

    // 注入策略
    UPROPERTY()
    EExternalDataLayerInjectionPolicy InjectionPolicy;
};
```

## 9. 流送网格详细配置

```
Runtime Spatial Hash 配置：

  流送网格参数：
  ┌──────────────────────────────────────────┐
  │ GridName:        "MainGrid"               │
  │ CellSize:        25600 (256m)             │
  │ LoadingRange:    76800 (768m, 3个Cell)     │
  │ BlockOnSlowStreaming: true                │
  │ Priority:        0 (数字越小优先级越高)     │
  └──────────────────────────────────────────┘

  多网格配置（UE5.4+）：
  Grid 0: "NearGrid"  - CellSize=128m, Range=384m
           用于小型交互物体

  Grid 1: "MainGrid"  - CellSize=512m, Range=2048m
           用于建筑/大型结构

  Grid 2: "FarGrid"   - CellSize=2048m, Range=8192m
           用于地标/远景

  Actor 通过 RuntimeGrid 属性指定所属网格
```

## 10. 调试与监控

```
Data Layer 调试工具：

  控制台命令：
  wp.Runtime.ToggleDrawRuntimeHash2D  显示流送网格
  wp.Runtime.ToggleDrawDataLayers     显示 Data Layer 状态

  编辑器中：
  ├─ Data Layers 面板
  │   显示所有 Data Layer 及其状态
  │   可以切换编辑器中的可见性
  │
  ├─ World Partition Minimap
  │   颜色标注不同 Data Layer 的 Actor
  │
  └─ Outliner 过滤
      按 Data Layer 过滤 Actor 列表

  运行时监控：
  stat WorldPartition  显示流送统计
  ├─ 已加载 Cell 数
  ├─ 加载中 Cell 数
  ├─ 内存使用
  └─ 流送性能评级
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `UDataLayerAsset` | Data Layer 资产（类型/颜色） |
| `UDataLayerInstance` | Data Layer 实例（运行时状态/层级） |
| `UDataLayerInstanceWithAsset` | 关联资产的 Data Layer 实例 |
| `UDataLayerManager` | Data Layer 管理器 |
| `UDataLayerSubsystem` | 运行时流送控制子系统 |
| `AWorldDataLayers` | 持有 DataLayerInstance 的 Actor |
| `EDataLayerRuntimeState` | 运行时状态枚举（Unloaded/Loaded/Activated） |
| `UExternalDataLayerAsset` | 外部 Data Layer（DLC/Mod 注入） |
