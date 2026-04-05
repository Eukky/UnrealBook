# 第20.4节 异步资产加载

## 源码路径
```
Engine/Source/Runtime/Engine/Classes/Engine/StreamableManager.h
Engine/Source/Runtime/CoreUObject/Public/UObject/UObjectGlobals.h  - LoadObject
Engine/Source/Runtime/CoreUObject/Private/Serialization/AsyncLoading2.cpp
Engine/Source/Runtime/CoreUObject/Public/Serialization/AsyncLoading2.h
```

## 概述

UE5 提供了多层次的资产加载机制：从简单的同步 `LoadObject` 到复杂的异步加载管线 `FAsyncLoadingThread2`。在现代游戏中，异步加载是必须的——同步加载会导致帧率卡顿（hitching），而异步加载将 I/O 和反序列化分布在多帧/多线程上执行，保证游戏流畅运行。

## 1. 加载方式概览

```
UE5 资产加载方式层级：

  最底层 (直接):
  ┌──────────────────────────────────────────┐
  │ LoadObject<T>()        同步加载单个对象    │
  │ LoadPackage()          同步加载整个包       │
  │ StaticLoadObject()     同步加载(路径解析)   │
  └──────────────────────────────────────────┘

  中间层 (异步):
  ┌──────────────────────────────────────────┐
  │ FStreamableManager    异步加载管理器       │
  │ ├─ RequestAsyncLoad() 请求异步加载        │
  │ ├─ RequestSyncLoad()  同步加载(阻塞)      │
  │ └─ LoadSynchronous()  便捷同步方法        │
  └──────────────────────────────────────────┘

  最高层 (Primary Asset):
  ┌──────────────────────────────────────────┐
  │ UAssetManager                             │
  │ ├─ LoadPrimaryAsset()    加载主资产       │
  │ ├─ LoadPrimaryAssets()   批量加载主资产    │
  │ ├─ UnloadPrimaryAsset()  卸载主资产       │
  │ └─ 自动管理依赖链                         │
  └──────────────────────────────────────────┘

  底层引擎:
  ┌──────────────────────────────────────────┐
  │ FAsyncLoadingThread2  异步加载线程        │
  │ (EDL = Event Driven Loader)              │
  │ ├─ 多线程 I/O                            │
  │ ├─ 多线程反序列化                        │
  │ └─ 游戏线程回调                          │
  └──────────────────────────────────────────┘
```

## 2. 同步加载 —— LoadObject

```cpp
// 最简单的同步加载
template<class T>
T* LoadObject(UObject* Outer, const TCHAR* Name);

// 示例:
UStaticMesh* Mesh = LoadObject<UStaticMesh>(
    nullptr,
    TEXT("/Game/Meshes/SM_Chair"));

// 内部流程:
// 1. 查找已加载的对象 → 找到则直接返回
// 2. 查找 Package → 未加载则加载 Package
// 3. 解析 ImportMap → 递归加载依赖
// 4. 反序列化 ExportMap 中的对象
// 5. 调用 PostLoad()
// 6. 返回对象指针

// 问题: 整个过程在游戏线程上同步执行
// 大资产加载可能需要几十~几百毫秒
// 导致明显的帧率卡顿
```

## 3. FStreamableManager —— 异步加载管理器

```cpp
// Engine/Source/Runtime/Engine/Classes/Engine/StreamableManager.h
class FStreamableManager
{
public:
    // ===== 异步加载请求 =====
    TSharedPtr<FStreamableHandle> RequestAsyncLoad(
        const FSoftObjectPath& TargetToStream,
        FStreamableDelegate DelegateToCall,
        TAsyncLoadPriority Priority = FStreamableManager::DefaultAsyncLoadPriority);

    // 批量异步加载
    TSharedPtr<FStreamableHandle> RequestAsyncLoad(
        const TArray<FSoftObjectPath>& TargetsToStream,
        FStreamableDelegate DelegateToCall);

    // ===== 同步加载 (便捷方法) =====
    TSharedPtr<FStreamableHandle> RequestSyncLoad(
        const FSoftObjectPath& TargetToStream);

    UObject* LoadSynchronous(const FSoftObjectPath& Target);
};
```

### 使用示例

```cpp
// 异步加载示例
void AMyActor::LoadWeaponAsync()
{
    FStreamableManager& Manager =
        UAssetManager::Get().GetStreamableManager();

    // 请求异步加载
    StreamableHandle = Manager.RequestAsyncLoad(
        WeaponMeshPath,  // TSoftObjectPtr 的路径
        FStreamableDelegate::CreateUObject(
            this, &AMyActor::OnWeaponLoaded));
}

void AMyActor::OnWeaponLoaded()
{
    // 回调在游戏线程上调用
    UStaticMesh* Mesh = Cast<UStaticMesh>(
        StreamableHandle->GetLoadedAsset());

    if (Mesh)
    {
        WeaponComponent->SetStaticMesh(Mesh);
    }
}

// 取消加载
void AMyActor::CancelLoad()
{
    if (StreamableHandle.IsValid())
    {
        StreamableHandle->CancelHandle();
        StreamableHandle.Reset();
    }
}
```

## 4. FStreamableHandle —— 加载句柄

```cpp
// 异步加载句柄
class FStreamableHandle
{
public:
    // ===== 状态查询 =====
    bool HasLoadCompleted() const;  // 是否加载完成
    bool WasCanceled() const;       // 是否被取消
    bool IsActive() const;          // 是否活跃

    // ===== 获取结果 =====
    UObject* GetLoadedAsset() const;              // 单个资产
    void GetLoadedAssets(TArray<UObject*>& Out);   // 多个资产

    // ===== 生命周期管理 =====
    void CancelHandle();      // 取消加载
    void ReleaseHandle();     // 释放句柄(允许 GC 回收)

    // ===== 等待 =====
    void WaitUntilComplete();  // 阻塞等待完成

    // ===== 关联 =====
    // 句柄持有对加载资产的强引用
    // 只要句柄存在，资产不会被 GC
    // 释放句柄后，如果没有其他引用，资产可被 GC
};
```

## 5. FAsyncLoadingThread2 —— 异步加载线程

```
异步加载管线架构 (EDL - Event Driven Loader):

  Game Thread            Async Loading Thread(s)      I/O Thread
  ─────────────         ──────────────────────       ───────────
  RequestAsyncLoad() ──> 排队请求
                         │
                         ├─ 解析包名/路径
                         │
                         ├─ 提交 I/O 请求 ──────────> 读取文件
                         │                             │
                         │  <───────── I/O 完成回调 ───┘
                         │
                         ├─ 解析 Summary/NameMap
                         ├─ 解析 ImportMap
                         ├─ 解析 ExportMap
                         │
                         ├─ 创建 UObject (NewObject)
                         │  (在游戏线程或异步线程)
                         │
                         ├─ 反序列化属性数据
                         │  (在异步线程)
                         │
  <──── PostLoad() ─────┤  (必须在游戏线程)
  <──── 回调通知  ──────┘
```

### 关键阶段

```
异步加载的关键阶段：

  Phase 1: I/O (异步)
    ├─ 打开文件
    ├─ 读取 PackageSummary
    ├─ 读取 NameMap + ImportMap + ExportMap
    └─ 时间: 取决于 I/O 速度

  Phase 2: Create (需要游戏线程同步)
    ├─ 创建 UObject 实例 (NewObject)
    ├─ 分配到正确的 Outer
    └─ 时间: 通常很快

  Phase 3: Serialize (异步)
    ├─ 反序列化 UPROPERTY 数据
    ├─ 反序列化自定义 Serialize() 数据
    └─ 时间: 取决于数据量

  Phase 4: PostLoad (游戏线程)
    ├─ 调用 UObject::PostLoad()
    ├─ 资源初始化（如创建 GPU 资源）
    └─ 时间: 取决于 PostLoad 复杂度

  Phase 5: Completion
    ├─ 触发回调
    └─ 更新引用
```

## 6. 加载优先级

```
异步加载优先级系统：

  TAsyncLoadPriority (int32):
    数值越高优先级越高

  内置优先级:
  ┌─────────────────────────────────────────┐
  │ MAX_int32       最高优先级（阻塞式加载）  │
  │ 100             高优先级（即将使用）      │
  │ 50              默认优先级               │
  │ 0               低优先级（预加载）        │
  │ -100            最低优先级（空闲加载）     │
  └─────────────────────────────────────────┘

  优先级影响:
  - I/O 请求排序
  - 反序列化任务排序
  - PostLoad 执行顺序
```

## 7. 加载优化策略

```
异步加载性能优化：

  1. 预加载 (Preloading)
     在需要之前提前开始加载
     例如: 进入新区域前预加载下一区域资产

  2. 批量加载 (Batch Loading)
     使用 RequestAsyncLoad 的批量版本
     一次提交多个路径，引擎优化 I/O 调度

  3. 优先级管理
     即将使用 → 高优先级
     可能使用 → 低优先级
     后台填充 → 最低优先级

  4. 加载屏幕 (Loading Screen)
     场景转换时使用 Loading Screen
     期间可以阻塞式加载必需资产

  5. 减少依赖链深度
     A→B→C→D→E 深层引用链
     需要串行加载 5 个包
     优化: 减少引用层级，使用软引用打断链

  6. Pak 文件优化
     相关资产放在同一 Chunk
     顺序读取优于随机读取
```

## 8. 加载回调模式

```cpp
// 多种回调模式：

// 1. Delegate 回调
Manager.RequestAsyncLoad(Path,
    FStreamableDelegate::CreateUObject(this, &AMyActor::OnLoaded));

// 2. Lambda 回调
Manager.RequestAsyncLoad(Path,
    FStreamableDelegate::CreateLambda([this]()
    {
        // 加载完成
    }));

// 3. 轮询模式
TSharedPtr<FStreamableHandle> Handle = Manager.RequestAsyncLoad(Path);
// 每帧检查:
if (Handle->HasLoadCompleted())
{
    UObject* Asset = Handle->GetLoadedAsset();
}

// 4. Latent Action (蓝图异步节点)
// AsyncLoadAsset 蓝图节点内部使用 StreamableManager
// 配合 LatentAction 系统实现蓝图中的异步模式
```

## 9. GC 与资产生命周期

```
资产加载后的生命周期管理：

  FStreamableHandle 持有强引用:
  ┌──────────────────────────────────────┐
  │ Handle 存在 → 资产不会被 GC          │
  │ Handle 释放 → 资产可被 GC（如无其他引用）│
  └──────────────────────────────────────┘

  常见模式:
  1. 持有句柄直到不需要
     TSharedPtr<FStreamableHandle> CachedHandle;
     // 销毁时自动释放

  2. 加载后绑定到组件
     OnLoaded() { MeshComp->SetMesh(LoadedMesh); }
     Handle.Reset(); // 释放句柄
     // 组件持有对 Mesh 的硬引用，防止 GC

  3. Primary Asset 管理
     AssetManager 自动管理加载状态
     UnloadPrimaryAsset() 时释放引用
```

## 10. 调试加载问题

```
加载调试工具：

  日志:
    LogStreaming: 流送加载日志
    LogLinker: Package 加载详情
    LogUObjectGlobals: 对象创建/销毁

  控制台命令:
    obj list    列出已加载对象
    obj refs    查看对象引用
    gc.CollectGarbage  强制 GC

  Insights:
    Unreal Insights 中的 Asset Loading 通道
    可视化加载时序和耗时

  常见问题:
  ├─ Hitching: PostLoad 在游戏线程耗时过长
  │   → 优化 PostLoad，分帧处理
  │
  ├─ 加载缓慢: 依赖链过深
  │   → 使用 Reference Viewer 分析
  │   → 打断不必要的硬引用
  │
  └─ 内存泄漏: 句柄未释放
      → 确保 FStreamableHandle 正确生命周期管理
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `FStreamableManager` | 异步加载管理器（请求/取消/查询） |
| `FStreamableHandle` | 异步加载句柄（状态/结果/生命周期） |
| `FAsyncLoadingThread2` | 异步加载线程（I/O + 反序列化） |
| `FLinkerLoad` | Package 加载器（解析文件格式） |
| `FAsyncPackage2` | 异步加载中的 Package 表示 |
| `UAssetManager` | Primary Asset 级别的加载管理 |
