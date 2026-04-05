# 第29.2节 GC 优化

> **源码路径**：
> - `Engine/Source/Runtime/CoreUObject/Private/UObject/GarbageCollection.cpp`
> - `Engine/Source/Runtime/CoreUObject/Public/UObject/GarbageCollection.h`
> - `Engine/Source/Runtime/CoreUObject/Public/UObject/UObjectGlobals.h`

## 1. 概述

UE5 的垃圾回收（Garbage Collection, GC）是基于标记-清除（Mark-Sweep）算法的自动内存管理系统。对于大型项目，GC 暂停可能成为帧率稳定性的主要威胁。理解 GC 的工作原理和调优参数是实现稳定 60fps / 120fps 的关键。

## 2. GC 工作流程

```
GC 触发
│
├─ [1] 标记阶段 (Mark Phase)
│   ├─ 从 GC Root 开始遍历
│   │   ├─ 全局 UObject 注册表
│   │   ├─ 当前关卡引用的对象
│   │   ├─ 有 AddToRoot() 的对象
│   │   └─ UPROPERTY() 引用链
│   │
│   ├─ 递归标记所有可达对象为 "Reachable"
│   │
│   └─ 未被标记的对象 = "Unreachable" = 垃圾
│
├─ [2] 清除阶段 (Sweep/Purge Phase)
│   ├─ 遍历所有 "Unreachable" 对象
│   ├─ 调用 BeginDestroy()
│   ├─ 调用 FinishDestroy()
│   ├─ 释放内存
│   └─ 从全局 UObject 数组中移除
│
└─ [3] 更新引用 (Reference Update)
    └─ 更新可能指向已销毁对象的弱引用
```

## 3. GC 触发条件

```cpp
// 核心控制 CVar
gc.TimeBetweenPurgingPendingKillObjects
    // 两次 GC 之间的最小时间间隔（秒）
    // 默认: 60.0f (每 60 秒)
    // 减小 → 更频繁的 GC，每次清理量更少
    // 增大 → 更少的 GC，但每次暂停更长

gc.MaxObjectsNotConsideredByGC
    // 不参与 GC 计算的对象数量阈值
    // 低于此数量时跳过 GC
    // 默认: 0 (总是执行)

gc.NumRetriesBeforeForcingGC
    // 在强制 GC 前的重试次数
    // 默认: 10

// 手动触发 GC
GEngine->ForceGarbageCollection(true); // 强制完整 GC
CollectGarbage(GARBAGE_COLLECTION_KEEPFLAGS); // 标准 GC
```

## 4. 增量 GC (Incremental GC)

UE5 支持将 GC 工作分散到多帧执行，减少单帧暂停时间：

```
传统 GC (Stop-the-World):
Frame N: [────── GC 暂停 15ms ──────][Game 5ms]
                                        ↑ 帧时间超标

增量 GC:
Frame N  : [Game 14ms][GC 2ms]
Frame N+1: [Game 14ms][GC 2ms]
Frame N+2: [Game 14ms][GC 2ms]
Frame N+3: [Game 14ms][GC 2ms]
Frame N+4: [Game 14ms][GC 2ms]  ← GC 总耗时相同
Frame N+5: [Game 14ms][GC 2ms]     但每帧暂停仅 2ms
Frame N+6: [Game 14ms][GC 2ms]
Frame N+7: [Game 14ms][GC 1ms]  ← GC 完成
```

```cpp
// 增量 GC 相关 CVar
gc.IncrementalBeDestructionEnabled = 1
    // 启用增量销毁

gc.MaxObjectsDestroyedPerFrame = 50
    // 每帧最大销毁对象数

gc.TimeBetweenPurgingPendingKillObjects = 10.0
    // 配合增量 GC 可以减小此值
```

## 5. 簇引用 (Cluster Reference)

UE5 使用对象簇（Object Cluster）减少 GC 的遍历量：

```
传统引用遍历:
Object A → Object B → Object C → Object D
每个对象单独遍历 = 4 次遍历

簇引用:
┌─── Cluster ──────────────┐
│ Object A (Cluster Root)  │
│ ├─ Object B              │
│ ├─ Object C              │
│ └─ Object D              │
└──────────────────────────┘
只需遍历 Cluster Root = 1 次遍历
内部对象随 Root 一起标记

适合创建簇的场景:
├─ 静态网格体 + 其材质 + 纹理
├─ 蓝图实例 + 其组件
└─ 数据表 + 其行数据
```

```cpp
// 创建对象簇
void UObject::AddClusterObject(UObject* ClusterRootObject)
{
    // 将当前对象添加到簇中
    // GC 只需遍历簇根即可标记所有内部对象
}

// 控制 CVar
gc.CreateGCClusters = 1
gc.MinGCClusterSize = 5  // 最小簇大小
```

## 6. GC 性能分析

### 6.1 使用 stat gc

```
stat gc 显示内容:
┌─────────────────────────────────────┐
│ GC Time: 8.34 ms                    │ ← 本次 GC 总耗时
│ Mark Phase: 5.12 ms                 │ ← 标记阶段
│ Sweep Phase: 3.22 ms               │ ← 清除阶段
│ Objects Destroyed: 1234             │ ← 销毁对象数
│ Total UObjects: 45678               │ ← 总 UObject 数
│ GC Clusters: 890                    │ ← 簇数量
└─────────────────────────────────────┘
```

### 6.2 使用 Insights

```
在 Unreal Insights 中:
├─ Timing 视图中搜索 "GC" 或 "GarbageCollection"
├─ 可以看到每次 GC 的精确耗时
├─ 可以查看哪些对象被销毁
└─ 可以分析标记阶段的热点
```

## 7. GC 优化策略

### 7.1 减少 UObject 数量

```
策略:
├─ 使用 USTRUCT 替代不需要 GC 的 UCLASS
│   USTRUCT → 不参与 GC，手动管理
│   UCLASS  → 参与 GC，增加遍历开销
│
├─ 使用 Object Pool
│   重用对象而非频繁创建/销毁
│   减少 PendingKill 对象堆积
│
├─ 使用 FInstancedStruct 替代 UObject 子对象
│   数据容器不需要是 UObject
│
└─ 合理使用 Soft References
    TSoftObjectPtr 不会阻止 GC 回收
```

### 7.2 调优 GC 频率

```cpp
// 高频 GC（适合对象频繁创建/销毁的游戏）
gc.TimeBetweenPurgingPendingKillObjects = 10.0f
gc.MaxObjectsDestroyedPerFrame = 100

// 低频 GC（适合对象变化少的游戏）
gc.TimeBetweenPurgingPendingKillObjects = 120.0f
gc.MaxObjectsDestroyedPerFrame = 500

// 关卡切换时强制 GC
void OnLevelTransition()
{
    GEngine->ForceGarbageCollection(true);
    // 清理前一关卡的所有对象
}
```

### 7.3 减少遍历量

```
策略:
├─ 启用 Cluster GC
│   gc.CreateGCClusters = 1
│   将关联对象聚合到簇中
│
├─ 使用 AddToRoot() 谨慎
│   Root 对象始终被遍历
│   不再需要时调用 RemoveFromRoot()
│
├─ 减少 UPROPERTY() 引用深度
│   深层嵌套的引用链增加遍历时间
│
└─ 使用 FGCObject 管理非 UObject 引用
    确保 C++ 对象持有的 UObject 引用被正确追踪
```

## 8. GC 调试工具

```cpp
// 列出所有 UObject
obj list

// 统计 UObject 数量（按类分组）
obj list class=StaticMeshComponent

// 查看 GC 引用链（为什么对象没被回收）
obj refs name=MyObject

// 强制 GC
obj gc

// GC 验证（调试模式）
gc.VerifyGCAssumptions = 1  // 启用 GC 断言检查
```

## 9. PendingKill 与 MarkAsGarbage

```cpp
// UE5 中 PendingKill 已被弃用，替换为 MarkAsGarbage
// MarkAsGarbage() 标记对象为垃圾候选

// 旧方式 (UE4):
Actor->MarkPendingKill();  // 已弃用

// 新方式 (UE5):
Actor->MarkAsGarbage();    // 或使用 Destroy()

// 检查对象是否有效
IsValid(Object)            // 推荐方式
Object->IsValidLowLevel()  // 底层检查
```

## 10. 常见 GC 性能问题

| 问题 | 症状 | 解决方案 |
|------|------|---------|
| GC 暂停过长 | 帧时间周期性突增 | 增量 GC + 调优频率 |
| UObject 数量过多 | 标记阶段耗时长 | 使用 USTRUCT / Pool |
| 频繁创建销毁 | GC 频率过高 | 对象池复用 |
| 内存泄漏 | UObject 数持续增长 | 检查 Root 引用 / 循环引用 |
| 关卡切换卡顿 | 切换时长暂停 | 预加载 + 增量销毁 |

## 11. 小结

UE5 GC 优化的核心策略：

1. **减少对象数量** —— USTRUCT 替代不需要 GC 的 UCLASS
2. **簇引用** —— 聚合关联对象减少遍历量
3. **增量 GC** —— 分散清除工作到多帧
4. **对象池** —— 复用而非频繁创建/销毁
5. **调优参数** —— 根据游戏特性调整 GC 频率和每帧销毁上限
