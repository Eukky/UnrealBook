# 第4.4节 垃圾回收 (GC)

> **源码路径**：`Engine/Source/Runtime/CoreUObject/Private/UObject/GarbageCollection.cpp`
> **辅助文件**：`GCObject.h`、`GarbageCollectionVerification.h`、`UObjectArray.h`

## 4.4.1 概述

UE5 的垃圾回收 (Garbage Collection, GC) 采用 **标记-清除 (Mark-Sweep)** 算法，负责自动管理所有 `UObject` 派生类的生命周期。与 C# 或 Java 的 GC 不同，UE5 的 GC 是确定性的——它在游戏线程的特定时间点触发，且在回收期间会暂停其他操作。

## 4.4.2 GC 整体流程

```
CollectGarbage(GARBAGE_COLLECTION_KEEPFLAGS, true)
│
├── 阶段 1: 标记不可达 (MarkObjectsAsUnreachable)
│   遍历 GUObjectArray，将所有对象标记为 Unreachable
│   但排除 Root Set 中的对象
│
├── 阶段 2: 可达性分析 (PerformReachabilityAnalysis)
│   从 Root Set 开始，通过引用链追踪
│   清除可达对象的 Unreachable 标记
│
├── 阶段 3: 收集不可达对象
│   仍带有 Unreachable 标记的对象被加入待销毁列表
│
└── 阶段 4: 销毁 (DestroyGarbage)
    对每个不可达对象调用:
      BeginDestroy() → IsReadyForFinishDestroy() → FinishDestroy()
    最终从 GUObjectArray 中移除
```

## 4.4.3 Root Set（根集）

GC 的起点是 Root Set。以下对象属于根集，不会被回收：

```
Root Set 包含:
├── 带有 RF_RootSet 标志的对象
│   (通过 AddToRoot() 手动添加)
│
├── 全局 UObject 指针
│   (GEngine, GWorld 等)
│
├── 栈上的 UObject* 局部变量
│   (通过 FGCObject 注册的引用)
│
├── UPROPERTY() 标记的成员变量
│   (反射系统追踪的引用)
│
└── FGCObject 子类注册的引用
    (非UObject类持有UObject*引用时使用)
```

### 保持对象存活的方式

```cpp
// 方式1: UPROPERTY() 标记（最常用、最推荐）
UPROPERTY()
UMyObject* MyRef;  // GC 自动追踪

// 方式2: AddToRoot()（慎用，需手动 RemoveFromRoot）
MyObject->AddToRoot();

// 方式3: FGCObject（非UObject类持有UObject引用时）
class FMyManager : public FGCObject
{
    UObject* ManagedObject;

    virtual void AddReferencedObjects(FReferenceCollector& Collector) override
    {
        Collector.AddReferencedObject(ManagedObject);
    }
    virtual FString GetReferencerName() const override
    {
        return TEXT("FMyManager");
    }
};

// 方式4: TStrongObjectPtr（RAII风格）
TStrongObjectPtr<UMyObject> StrongRef(NewObject<UMyObject>());
```

## 4.4.4 标记阶段详解

### MarkObjectsAsUnreachable

```cpp
void MarkObjectsAsUnreachable(TArray<UObject*>& ObjectsToSerialize)
{
    // 遍历全局对象数组
    for (FRawObjectIterator It(false); It; ++It)
    {
        FUObjectItem* ObjectItem = *It;
        UObject* Object = ObjectItem->Object;

        // 设置 Unreachable 标志
        ObjectItem->SetFlags(EInternalObjectFlags::Unreachable);

        // Root Set 对象加入待追踪队列
        if (ObjectItem->IsRootSet())
        {
            ObjectItem->ClearFlags(EInternalObjectFlags::Unreachable);
            ObjectsToSerialize.Add(Object);
        }
    }
}
```

### PerformReachabilityAnalysis

```cpp
void PerformReachabilityAnalysis(TArray<UObject*>& ObjectsToSerialize)
{
    // 基于队列的广度优先遍历
    while (ObjectsToSerialize.Num() > 0)
    {
        UObject* CurrentObject = ObjectsToSerialize.Pop();

        // 通过反射遍历该对象的所有 UObject* 引用
        // 使用 RefLink 链（仅包含引用属性，性能优化）
        FSimpleReferenceProcessorBase Processor;
        CurrentObject->GetClass()->ProcessReferenceTokenStream(
            CurrentObject, Processor);

        // 对于每个引用到的对象:
        // 如果它仍标记为 Unreachable:
        //   1. 清除 Unreachable 标志
        //   2. 加入队列继续追踪
    }
}
```

### 引用追踪路径图

```
Root Set
  │
  ├── GEngine (UGameEngine)
  │     ├── GameInstance ──→ UMyGameInstance
  │     │                     └── SavedData ──→ UMySaveGame  ✓ 可达
  │     └── GameViewport ──→ UGameViewportClient
  │
  ├── GWorld (UWorld)
  │     ├── PersistentLevel ──→ ULevel
  │     │     ├── Actor_1 ──→ AMyActor
  │     │     │                 ├── MeshComp ──→ UStaticMeshComponent  ✓
  │     │     │                 └── Material ──→ UMaterialInstance     ✓
  │     │     └── Actor_2 (已 Destroy) ───→ ✗ 不在Level中,不可达
  │     │
  │     └── StreamingLevels ──→ ...
  │
  └── 未被任何根集对象引用的 UObject_X  ✗ 不可达 → 将被回收
```

## 4.4.5 GC 簇 (FGCCluster)

GC 簇是一种优化机制，将多个紧密关联的对象组成一个"簇"，GC 时作为整体处理：

```cpp
// GarbageCollectionVerification.h
struct FGCClusterContainer
{
    /** 所有簇 */
    TArray<FUObjectCluster> Clusters;

    /** 对象到簇的映射 */
    TMap<int32, int32> ObjectToClusterMap;
};

struct FUObjectCluster
{
    /** 簇中的对象索引数组 */
    TArray<int32> Objects;

    /** 簇引用的外部对象（Mutable Reference） */
    TArray<int32> MutableObjects;

    /** 引用计数 */
    int32 ReferenceCount;
};
```

### 簇的典型应用

```
UStaticMesh (簇根)
  ├── UStaticMeshComponent ──┐
  ├── FStaticMeshRenderData  ├── 同属一个 Cluster
  ├── UMaterial              │   整体标记可达/不可达
  └── UTexture2D ────────────┘

好处：
- 减少遍历次数，提升GC性能
- 一个簇约减少 N-1 次引用追踪（N=簇内对象数）
```

## 4.4.6 增量 GC

UE5 支持增量GC（将GC工作分摊到多帧），以避免单帧卡顿：

```cpp
// GarbageCollection.cpp
void IncrementalPurgeGarbage(bool bUseTimeLimit, float TimeLimit)
{
    // 每次调用销毁一部分不可达对象
    while (GObjPurgeIsRequired && (!bUseTimeLimit || TimeElapsed < TimeLimit))
    {
        UObject* Object = GUnreachableObjects.Pop();

        // 阶段1: BeginDestroy
        if (!Object->HasAnyFlags(RF_BeginDestroyed))
        {
            Object->BeginDestroy();
            Object->SetFlags(RF_BeginDestroyed);
        }

        // 阶段2: FinishDestroy（可能需要等待异步操作完成）
        if (Object->IsReadyForFinishDestroy())
        {
            Object->FinishDestroy();
            // 从全局数组中移除
            GUObjectArray.FreeUObjectIndex(Object);
        }
    }
}
```

### 增量GC时间线

```
Frame 1          Frame 2          Frame 3          Frame 4
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Game Tick │    │ Game Tick │    │ Game Tick │    │ Game Tick │
│          │    │          │    │          │    │          │
│ ┌──────┐ │    │ ┌──────┐ │    │ ┌──────┐ │    │          │
│ │Mark  │ │    │ │Sweep │ │    │ │Sweep │ │    │ GC完成   │
│ │+Trace│ │    │ │Part1 │ │    │ │Part2 │ │    │          │
│ └──────┘ │    │ └──────┘ │    │ └──────┘ │    │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
```

## 4.4.7 GC 参数调优

关键控制台变量：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `gc.TimeBetweenPurgingPendingKillObjects` | 60.0s | 两次GC的最小间隔 |
| `gc.MaxObjectsNotConsideredByGC` | 0 | 免检对象数阈值 |
| `gc.SizeOfPermanentObjectPool` | 0 | 永久对象池大小 |
| `gc.NumRetriesBeforeForcingGC` | 0 | 内存分配失败后强制GC的重试次数 |
| `gc.AllowParallelGC` | true | 是否允许并行GC |
| `gc.MaxObjectsInGame` | 2*1024*1024 | 游戏中最大对象数 |
| `gc.MaxObjectsInEditor` | 12*1024*1024 | 编辑器中最大对象数 |
| `gc.IncrementalBeginDestroyEnabled` | true | 是否启用增量销毁 |

```cpp
// 手动触发GC
CollectGarbage(GARBAGE_COLLECTION_KEEPFLAGS, true);

// 强制完全GC（不增量，用于关卡切换等关键时刻）
GEngine->ForceGarbageCollection(true);

// 仅标记为待销毁
MyObject->MarkAsGarbage();
// 或
MyObject->ConditionalBeginDestroy();
```

## 4.4.8 GC 与多线程

UE5 的 GC 在标记阶段可以利用多线程加速：

```
主线程:
  CollectGarbage()
    ├── 暂停所有游戏线程 (Lock)
    ├── MarkObjectsAsUnreachable() ─── 单线程
    ├── PerformReachabilityAnalysis() ─ 可多线程
    │     ├── Worker Thread 1: 处理对象 [0, N/4)
    │     ├── Worker Thread 2: 处理对象 [N/4, N/2)
    │     ├── Worker Thread 3: 处理对象 [N/2, 3N/4)
    │     └── Worker Thread 4: 处理对象 [3N/4, N)
    ├── 收集不可达对象列表 ─── 单线程
    └── 恢复所有游戏线程 (Unlock)

  IncrementalPurgeGarbage()
    └── 在后续帧中逐步销毁对象
```

## 4.4.9 常见 GC 问题与调试

### 悬垂引用 (Dangling Pointer)

```cpp
// 错误：裸指针不受GC追踪
UObject* RawPtr = NewObject<UMyObject>();
// ... GC发生后 RawPtr 可能已失效 ...
RawPtr->DoSomething();  // 崩溃！

// 正确：使用 UPROPERTY 或 TWeakObjectPtr
UPROPERTY()
UMyObject* SafePtr;

TWeakObjectPtr<UMyObject> WeakRef(RawPtr);
if (WeakRef.IsValid()) { WeakRef->DoSomething(); }
```

### GC 性能分析

```cpp
// 使用 stat 命令监控GC
// 控制台输入:
//   stat gc           → 显示GC统计
//   obj gc            → 触发一次GC并输出日志
//   obj list          → 列出所有对象
//   obj list Class=StaticMesh → 按类型筛选

// 代码中的计时
{
    SCOPE_CYCLE_COUNTER(STAT_GarbageCollectionTime);
    CollectGarbage(GARBAGE_COLLECTION_KEEPFLAGS);
}
```

## 4.4.10 小结

UE5 的标记-清除 GC 通过 Root Set 出发的可达性分析确定对象存活性，配合增量销毁和GC簇优化降低卡顿。开发者需通过 `UPROPERTY()`、`FGCObject`、`TStrongObjectPtr` 等机制正确管理引用关系，避免悬垂指针。合理调优 GC 参数对大型项目的运行时性能至关重要。
