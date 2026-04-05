# 第20.3节 资产引用：硬引用 vs 软引用

## 源码路径
```
Engine/Source/Runtime/CoreUObject/Public/UObject/SoftObjectPath.h
Engine/Source/Runtime/CoreUObject/Public/UObject/SoftObjectPtr.h
Engine/Source/Runtime/CoreUObject/Public/Templates/SubclassOf.h
Engine/Source/Runtime/CoreUObject/Public/UObject/ObjectPtr.h
```

## 概述

UE5 中资产之间的引用关系分为**硬引用**（Hard Reference）和**软引用**（Soft Reference）两种。硬引用会导致被引用资产自动加载到内存，软引用则只记录路径而不触发自动加载。合理使用两种引用对控制游戏启动时间、内存占用和加载性能至关重要。

## 1. 引用类型概览

```
引用类型分类：

  硬引用 (Hard Reference):
  ┌──────────────────────────────────────────┐
  │ 加载 A 时自动加载 B                        │
  │                                            │
  │ TObjectPtr<UObject>     直接对象指针        │
  │ UPROPERTY() 直接引用    属性直接指向资产     │
  │ TSubclassOf<T>          类引用              │
  │ 构造函数 ConstructorHelpers               │
  └──────────────────────────────────────────┘

  软引用 (Soft Reference):
  ┌──────────────────────────────────────────┐
  │ 仅记录路径，不自动加载                      │
  │                                            │
  │ FSoftObjectPath         路径字符串          │
  │ TSoftObjectPtr<T>       模板化软指针        │
  │ TSoftClassPtr<T>        软类引用            │
  │ FPrimaryAssetId         Primary Asset ID   │
  └──────────────────────────────────────────┘
```

## 2. 硬引用详解

```cpp
// ===== 硬引用方式 =====

// 1. TObjectPtr (UE5 推荐的直接指针)
UPROPERTY(EditAnywhere)
TObjectPtr<UStaticMesh> MyMesh;
// 加载此对象时，MyMesh 指向的 StaticMesh 也会被加载

// 2. 直接类指针
UPROPERTY(EditAnywhere)
UMaterialInterface* Material;
// 同上，Material 指向的资产被硬引用

// 3. TSubclassOf (类引用)
UPROPERTY(EditAnywhere)
TSubclassOf<AActor> ActorClass;
// 引用一个蓝图类，加载此对象时蓝图类也被加载
// 蓝图类引用的所有资产也被加载！

// 4. 构造函数硬引用
AMyActor::AMyActor()
{
    static ConstructorHelpers::FObjectFinder<UStaticMesh> MeshFinder(
        TEXT("/Game/Meshes/SM_Default"));
    if (MeshFinder.Succeeded())
    {
        DefaultMesh = MeshFinder.Object;
    }
    // CDO 创建时立即加载资产
    // 类被使用时所有 CDO 引用的资产都会加载
}
```

### 硬引用的传递性

```
硬引用链的传递加载：

  BP_Player ──硬引用──> SK_PlayerBody ──硬引用──> T_Body_4K
      │                                              │
      │                                         4096x4096 纹理
      │                                         32 MB 内存
      │
      └─ 硬引用 ──> BP_Weapon_Rifle
                        │
                        └─ 硬引用 ──> SM_Rifle
                        └─ 硬引用 ──> M_Rifle
                            └─ 硬引用 ──> T_Rifle_D (16 MB)
                            └─ 硬引用 ──> T_Rifle_N (16 MB)

  加载 BP_Player → 自动加载整条引用链
  总内存: 32 + 16 + 16 + ... = 可能上百 MB！

  问题: 蓝图 CDO 中的硬引用是内存膨胀的主要原因
```

## 3. 软引用详解

```cpp
// ===== 软引用方式 =====

// 1. FSoftObjectPath (基础路径)
UPROPERTY(EditAnywhere)
FSoftObjectPath MeshPath;
// 存储: "/Game/Meshes/SM_Chair.SM_Chair"
// 仅字符串，不触发加载

// 2. TSoftObjectPtr<T> (模板化软指针)
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UStaticMesh> SoftMeshRef;
// 类型安全的软引用

// 使用时需要显式加载:
UStaticMesh* Mesh = SoftMeshRef.LoadSynchronous(); // 同步加载
// 或
UStaticMesh* Mesh = SoftMeshRef.Get(); // 仅在已加载时返回

// 3. TSoftClassPtr<T> (软类引用)
UPROPERTY(EditAnywhere)
TSoftClassPtr<AActor> SoftActorClass;
// 不会在类加载时自动加载蓝图

// 使用:
UClass* Class = SoftActorClass.LoadSynchronous();
AActor* Actor = GetWorld()->SpawnActor(Class);

// 4. FPrimaryAssetId
UPROPERTY(EditAnywhere)
FPrimaryAssetId ItemId;
// 值: "Item:Sword_01"
// 通过 UAssetManager 加载
```

## 4. 引用追踪与内存影响

```
内存影响对比：

  场景：角色选择界面，20 个角色可选

  硬引用方案:
  ┌──────────────────────────────────────┐
  │ UCharacterSelectWidget               │
  │ ├─ TSubclassOf<ACharacter> Chars[20]│ ← 硬引用
  │                                      │
  │ 加载时: 20 个角色蓝图全部加载         │
  │ 每个蓝图引用: 网格+动画+材质+纹理    │
  │ 内存占用: ~2 GB                      │
  └──────────────────────────────────────┘

  软引用方案:
  ┌──────────────────────────────────────┐
  │ UCharacterSelectWidget               │
  │ ├─ TSoftClassPtr<ACharacter> Chars[20]│← 软引用
  │                                      │
  │ 加载时: 仅加载路径字符串              │
  │ 选中某角色时: 加载该角色的蓝图        │
  │ 内存占用: ~100 MB (当前选中角色)     │
  └──────────────────────────────────────┘

  内存节省: 约 95%
```

## 5. 引用查找工具

```
编辑器中的引用分析工具：

  Reference Viewer (引用查看器):
  ┌──────────────────────────────────┐
  │  右键资产 → Reference Viewer     │
  │                                  │
  │  SM_Chair ───> M_Wood            │
  │      │    └──> T_Wood_D          │
  │      └──> BodySetup              │
  │                                  │
  │  显示硬引用和软引用               │
  │  可查看引用链深度                 │
  └──────────────────────────────────┘

  Size Map (尺寸地图):
  ┌──────────────────────────────────┐
  │  可视化资产引用链的内存占用       │
  │                                  │
  │  [BP_Player: 200MB]              │
  │    [SK_Body: 50MB]               │
  │      [T_Body: 32MB]              │
  │    [BP_Weapon: 80MB]             │
  │      [SM_Rifle: 5MB]             │
  │      [T_Rifle_D: 16MB]           │
  └──────────────────────────────────┘

  Asset Audit (资产审计):
  列出所有引用信息，可导出为 CSV 分析
```

## 6. 最佳实践

```
引用策略最佳实践：

  使用硬引用:
  ├─ 核心游戏逻辑始终需要的资产
  ├─ 玩家角色的基础网格/动画
  ├─ 游戏启动必需的 UI 资源
  └─ 小型/轻量资产（图标、小纹理）

  使用软引用:
  ├─ 可选内容（不同武器/皮肤/关卡）
  ├─ 条件加载的资产（根据平台/设置）
  ├─ 大型资产集合（音乐库、过场动画）
  └─ 蓝图类引用（避免加载整个蓝图链）

  反模式:
  ✗ 在 CDO 中硬引用大量蓝图类
  ✗ 在常驻 Actor 中硬引用非必需资产
  ✗ 使用 ConstructorHelpers 加载可选内容
  ✗ 数据表中硬引用所有行的资产
```

## 7. 数据表与引用

```
数据表 (DataTable) 的引用策略：

  硬引用数据表:
  ┌──────────────────────────────────┐
  │ USTRUCT()                        │
  │ struct FItemRow : FTableRowBase  │
  │ {                                │
  │   UStaticMesh* Mesh;  ← 硬引用   │
  │   UTexture2D* Icon;   ← 硬引用   │
  │ };                               │
  │                                  │
  │ 加载数据表 → 加载所有行的所有资产 │
  │ 100 行 * 2 资产/行 = 200 个资产  │
  └──────────────────────────────────┘

  软引用数据表 (推荐):
  ┌──────────────────────────────────┐
  │ USTRUCT()                        │
  │ struct FItemRow : FTableRowBase  │
  │ {                                │
  │   TSoftObjectPtr<UStaticMesh> Mesh; │ ← 软引用
  │   TSoftObjectPtr<UTexture2D> Icon;  │ ← 软引用
  │ };                                  │
  │                                     │
  │ 加载数据表 → 仅加载路径字符串        │
  │ 按需加载特定行的资产                 │
  └─────────────────────────────────────┘
```

## 8. 异步加载软引用

```cpp
// 软引用的异步加载模式

// 方式 1: TSoftObjectPtr::LoadSynchronous (阻塞)
UStaticMesh* Mesh = SoftMeshRef.LoadSynchronous();
// 简单但会阻塞游戏线程

// 方式 2: StreamableManager 异步加载
FStreamableManager& Streamable = UAssetManager::Get().GetStreamableManager();
Streamable.RequestAsyncLoad(
    SoftMeshRef.ToSoftObjectPath(),
    FStreamableDelegate::CreateUObject(
        this, &AMyActor::OnMeshLoaded));

void AMyActor::OnMeshLoaded()
{
    UStaticMesh* Mesh = SoftMeshRef.Get();
    MeshComponent->SetStaticMesh(Mesh);
}

// 方式 3: LoadPrimaryAsset (Primary Asset)
UAssetManager::Get().LoadPrimaryAsset(
    FPrimaryAssetId("Item:Sword_01"),
    {"Default"},
    FStreamableDelegate::CreateLambda([this]()
    {
        // 加载完成回调
    }));
```

## 9. Cook 时的引用分析

```
Cook 过程中的引用追踪：

  Cook 从 "根" 资产开始:
  根资产 = 地图文件 + 始终 Cook 的资产列表

  1. 从根资产出发，遍历所有硬引用
  2. 将引用的资产标记为需要 Cook
  3. 递归处理直到遍历完所有引用链
  4. 软引用不自动包含在 Cook 中

  软引用资产的 Cook:
  ├─ 需要在项目设置中配置
  │   PrimaryAssetTypesToScan → 自动扫描
  │   AdditionalAssetsToCook → 手动指定
  ├─ 或标记为 "AlwaysCook"
  └─ 或被 PrimaryAsset 管理 (AssetManager Rules)

  未被引用也未配置的资产 → 不会被 Cook
  → 运行时找不到该资产
```

## 10. TObjectPtr vs 裸指针

```cpp
// UE5 推荐使用 TObjectPtr 替代裸指针

// UE4 风格 (裸指针):
UPROPERTY()
UStaticMesh* MyMesh;

// UE5 风格 (TObjectPtr):
UPROPERTY()
TObjectPtr<UStaticMesh> MyMesh;

// TObjectPtr 的优势:
// 1. 访问追踪: 引擎可以追踪哪些对象被访问
// 2. 延迟解析: 支持按需解析对象引用
// 3. 更安全: 编辑器中提供更好的空引用检查
// 4. 性能: 编辑器中启用追踪，打包后与裸指针等价

// 使用注意:
// TObjectPtr 仍然是硬引用
// 编辑器中指向的资产会被自动加载
// 如果想避免自动加载，使用 TSoftObjectPtr
```

## 关键类总结

| 类/模板 | 引用类型 | 是否自动加载 |
|---------|---------|------------|
| `TObjectPtr<T>` | 硬引用 | 是 |
| `UPROPERTY() T*` | 硬引用 | 是 |
| `TSubclassOf<T>` | 硬引用(类) | 是 |
| `ConstructorHelpers` | 硬引用(CDO) | 是(构造时) |
| `TSoftObjectPtr<T>` | 软引用 | 否 |
| `TSoftClassPtr<T>` | 软引用(类) | 否 |
| `FSoftObjectPath` | 软引用(路径) | 否 |
| `FPrimaryAssetId` | 软引用(ID) | 否 |
