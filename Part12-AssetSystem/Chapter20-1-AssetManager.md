# 第20.1节 UAssetManager 与 FAssetRegistry

## 源码路径
```
Engine/Source/Runtime/Engine/Classes/Engine/AssetManager.h
Engine/Source/Runtime/AssetRegistry/Public/AssetRegistry/IAssetRegistry.h
Engine/Source/Runtime/AssetRegistry/Public/AssetRegistry/AssetRegistryModule.h
Engine/Source/Runtime/CoreUObject/Public/UObject/SoftObjectPath.h
```

## 概述

UE5 的资产管理由两大核心系统支撑：`FAssetRegistry`（资产注册表）负责索引和查询引擎中所有资产的元数据；`UAssetManager`（资产管理器）在此基础上提供 Primary Asset / Secondary Asset 的概念，管理资产的加载、卸载和内存策略。两者共同构成了 UE5 资产管线的运行时基础。

## 1. 系统架构

```
+================================================================+
|                  资产管理系统架构                                 |
+================================================================+
|                                                                  |
|  应用层 (Gameplay):                                              |
|  ┌──────────────────────────────────────────────┐               |
|  │ UAssetManager (资产管理器)                     │               |
|  │ ├─ PrimaryAssetType → PrimaryAsset 映射       │               |
|  │ ├─ 资产加载策略/优先级                         │               |
|  │ └─ Bundle 管理                                │               |
|  └──────────────────────────────────────────────┘               |
|                         │                                        |
|  索引层:                 │ 依赖                                    |
|  ┌──────────────────────v───────────────────────┐               |
|  │ FAssetRegistry (资产注册表)                    │               |
|  │ ├─ FAssetData 索引 (路径→元数据)              │               |
|  │ ├─ 依赖关系图                                 │               |
|  │ ├─ Tag 搜索                                   │               |
|  │ └─ 扫描状态管理                               │               |
|  └──────────────────────────────────────────────┘               |
|                         │                                        |
|  存储层:                 │ 读取                                    |
|  ┌──────────────────────v───────────────────────┐               |
|  │ .uasset / .umap 文件                          │               |
|  │ ├─ FPackageFileSummary (文件头)               │               |
|  │ ├─ NameMap / ImportMap / ExportMap             │               |
|  │ └─ 序列化的 UObject 数据                      │               |
|  └──────────────────────────────────────────────┘               |
+================================================================+
```

## 2. FAssetRegistry —— 资产注册表

```cpp
// Engine/Source/Runtime/AssetRegistry/Public/AssetRegistry/IAssetRegistry.h
class IAssetRegistry
{
public:
    // ===== 资产查询 =====
    virtual bool GetAssetsByPath(FName PackagePath,
        TArray<FAssetData>& AssetDataList) const = 0;

    virtual bool GetAssetsByClass(FTopLevelAssetPath ClassPathName,
        TArray<FAssetData>& AssetDataList) const = 0;

    virtual bool GetAssetsByTagValues(
        const TMultiMap<FName, FString>& AssetTagsAndValues,
        TArray<FAssetData>& AssetDataList) const = 0;

    // ===== 过滤查询 =====
    virtual bool GetAssets(const FARFilter& Filter,
        TArray<FAssetData>& OutAssetData) const = 0;

    // ===== 依赖关系 =====
    virtual bool GetDependencies(const FAssetIdentifier& AssetIdentifier,
        TArray<FAssetIdentifier>& OutDependencies) const = 0;

    virtual bool GetReferencers(const FAssetIdentifier& AssetIdentifier,
        TArray<FAssetIdentifier>& OutReferencers) const = 0;

    // ===== 扫描控制 =====
    virtual void SearchAllAssets(bool bSynchronousSearch) = 0;
    virtual void ScanPathsSynchronous(
        const TArray<FString>& Paths,
        UE::AssetRegistry::EScanFlags Flags) = 0;

    // ===== 事件 =====
    virtual FAssetAddedEvent& OnAssetAdded() = 0;
    virtual FAssetRemovedEvent& OnAssetRemoved() = 0;
    virtual FAssetRenamedEvent& OnAssetRenamed() = 0;
};
```

### FAssetData —— 资产元数据

```cpp
// 资产数据: 不需要加载资产本身就能获取的信息
struct FAssetData
{
    FName PackageName;    // 包名 (如 /Game/Meshes/SM_Chair)
    FName PackagePath;    // 包路径 (如 /Game/Meshes)
    FName AssetName;      // 资产名 (如 SM_Chair)
    FAssetRegistryExportPath AssetClassPath; // 资产类路径

    // Tag 值 (从 GetAssetRegistryTags 获取)
    FAssetDataTagMap TagsAndValues;
    // 例如: "NumVertices" → "12345"
    //       "NumMaterials" → "3"

    TArray<int32> ChunkIDs;  // 所属 Chunk（打包用）

    // 快速获取资产对象（如果已加载）
    UObject* GetAsset() const;

    // 异步加载
    FSoftObjectPath GetSoftObjectPath() const;
};
```

## 3. FAssetRegistry 扫描机制

```
资产注册表扫描流程：

  引擎启动
       │
       ├─ 1. 加载预计算的注册表缓存
       │   DevelopmentAssetRegistry.bin (编辑器)
       │   AssetRegistry.bin (打包后)
       │
       ├─ 2. 异步扫描文件系统
       │   扫描 Content/ 目录下所有 .uasset/.umap
       │   读取文件头获取 AssetData
       │   不需要加载完整资产
       │
       ├─ 3. 注册内存中已加载的资产
       │   已加载的 UObject 自动注册
       │
       └─ 4. 持续监控
           文件系统变化通知 → 增量更新
           ContentBrowser 实时刷新

  扫描性能：
    大项目(100K+资产): 首次扫描可能需要数分钟
    使用缓存: 启动时间降至秒级
    增量扫描: 仅扫描变化的文件
```

## 4. UAssetManager —— 资产管理器

```cpp
// Engine/Source/Runtime/Engine/Classes/Engine/AssetManager.h
UCLASS()
class UAssetManager : public UObject
{
    // ===== 单例访问 =====
    static UAssetManager& Get();

    // ===== Primary Asset 管理 =====
    virtual void ScanPrimaryAssetTypesFromConfig();
    virtual void ScanPrimaryAssetRulesFromConfig();

    // 获取 Primary Asset 的 ID
    FPrimaryAssetId GetPrimaryAssetIdForPath(
        const FSoftObjectPath& ObjectPath) const;

    // 加载 Primary Asset
    TSharedPtr<FStreamableHandle> LoadPrimaryAsset(
        const FPrimaryAssetId& AssetToLoad,
        const TArray<FName>& LoadBundles);

    // 卸载 Primary Asset
    void UnloadPrimaryAsset(const FPrimaryAssetId& AssetToUnload);

    // ===== Bundle 管理 =====
    // Bundle = 一组相关资产的集合
    // 例如: "UI" Bundle = UI 纹理 + 字体 + 声音

    // ===== Chunk 分配 =====
    // 控制资产打包到哪个 Chunk (下载包)
    virtual void GetPrimaryAssetIdList(FPrimaryAssetType PrimaryAssetType,
        TArray<FPrimaryAssetId>& OutPrimaryAssetIdList) const;
};
```

## 5. Primary Asset / Secondary Asset

```
Primary Asset 与 Secondary Asset 的区别：

  Primary Asset (主资产):
  ├─ 有明确的 PrimaryAssetId (Type:Name)
  ├─ 可以被 AssetManager 直接管理加载/卸载
  ├─ 例如: 关卡(Map)、角色蓝图、武器定义、任务数据
  └─ 通常对应游戏逻辑中的"内容单位"

  Secondary Asset (次级资产):
  ├─ 没有 PrimaryAssetId
  ├─ 通过 Primary Asset 的引用链间接加载
  ├─ 例如: 纹理、网格、材质、动画
  └─ 引擎自动管理，跟随 Primary Asset 的生命周期

  示例:
  ┌────────────────────────────────────┐
  │ Primary Asset: BP_Warrior         │
  │ (PrimaryAssetId: "Character:Warrior")│
  │                                    │
  │ 引用的 Secondary Assets:           │
  │   ├─ SM_Warrior_Body (Mesh)        │
  │   ├─ T_Warrior_Diffuse (Texture)   │
  │   ├─ M_Warrior_Skin (Material)     │
  │   ├─ Anim_Warrior_Idle (Animation) │
  │   └─ SFX_Warrior_Voice (Sound)     │
  └────────────────────────────────────┘
```

## 6. FPrimaryAssetId 系统

```cpp
// Primary Asset 标识
struct FPrimaryAssetId
{
    FPrimaryAssetType PrimaryAssetType;  // 类型 (如 "Map", "Item")
    FName PrimaryAssetName;              // 名称 (如 "Level_01")

    // 字符串表示: "Map:Level_01"
    FString ToString() const;
};

// 配置示例 (DefaultGame.ini):
// [/Script/Engine.AssetManagerSettings]
// +PrimaryAssetTypesToScan=(
//   PrimaryAssetType="Map",
//   AssetBaseClass=/Script/Engine.World,
//   bHasBlueprintClasses=false,
//   Directories=((Path="/Game/Maps"))
// )
// +PrimaryAssetTypesToScan=(
//   PrimaryAssetType="Item",
//   AssetBaseClass=/Script/MyGame.ItemDefinition,
//   Directories=((Path="/Game/Items"))
// )
```

## 7. Asset Bundle

```
Asset Bundle 机制:

  Bundle 是一组标记的引用集合
  Primary Asset 可以定义多个 Bundle
  加载 Primary Asset 时可以选择加载哪些 Bundle

  示例:
  ┌──────────────────────────────────────┐
  │ Primary Asset: BP_Warrior            │
  │                                      │
  │ Bundle "Default":                    │
  │   └─ SM_Warrior_Body (必需的网格)     │
  │                                      │
  │ Bundle "UI":                         │
  │   └─ T_Warrior_Icon (UI 图标)        │
  │                                      │
  │ Bundle "HighRes":                    │
  │   └─ T_Warrior_4K (高分辨率纹理)     │
  └──────────────────────────────────────┘

  加载时:
  LoadPrimaryAsset("Character:Warrior", {"Default"})
  → 只加载 Body Mesh

  LoadPrimaryAsset("Character:Warrior", {"Default", "UI"})
  → 加载 Body Mesh + UI Icon
```

## 8. 资产注册表的依赖追踪

```
依赖关系图：

  Package A ──references──> Package B ──references──> Package C

  GetDependencies(A) → [B]
  GetReferencers(B)  → [A]
  GetDependencies(B) → [C]

  依赖类型:
  ├─ Hard: 加载 A 时必须加载 B
  ├─ Soft: A 引用 B 但不强制加载
  ├─ SearchableName: 基于名称的弱引用
  └─ Manage: Primary Asset 管理关系

  用途:
  1. Cook 时确定需要打包的资产
  2. 内存分析（谁引用了这个大纹理？）
  3. 引用清理（找到未使用的资产）
  4. 打包分析（Chunk 大小优化）
```

## 9. 编辑器中的资产注册表

```
Content Browser 与 Asset Registry 的关系：

  Content Browser
       │ 使用
       v
  FAssetRegistry
  ├─ 列出目录下所有资产 → GetAssetsByPath()
  ├─ 搜索框过滤           → GetAssets(Filter)
  ├─ 类型过滤             → GetAssetsByClass()
  ├─ Tag 搜索             → GetAssetsByTagValues()
  └─ 缩略图               → FAssetData::GetThumbnail()

  Reference Viewer:
  ├─ 查看资产引用关系图
  ├─ GetDependencies() / GetReferencers()
  └─ 分析引用链深度

  Size Map:
  ├─ 可视化资产大小分布
  └─ 基于 FAssetData 中的 DiskSize 数据
```

## 10. 自定义 AssetManager

```cpp
// 项目可以继承 UAssetManager 定制行为
UCLASS()
class UMyGameAssetManager : public UAssetManager
{
    virtual void StartInitialLoading() override
    {
        Super::StartInitialLoading();
        // 自定义初始加载逻辑
        // 例如: 预加载核心资产包
    }

    virtual FPrimaryAssetId GetPrimaryAssetIdForObject(
        UObject* Object) override
    {
        // 自定义 PrimaryAssetId 映射逻辑
    }
};

// 在 DefaultEngine.ini 中配置:
// [/Script/Engine.Engine]
// AssetManagerClassName=/Script/MyGame.MyGameAssetManager
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `IAssetRegistry` | 资产注册表接口（查询/依赖/事件） |
| `FAssetData` | 资产元数据（路径/类/Tag） |
| `FARFilter` | 资产查询过滤器 |
| `UAssetManager` | 资产管理器（Primary Asset/Bundle） |
| `FPrimaryAssetId` | Primary Asset 标识（Type:Name） |
| `FPrimaryAssetType` | Primary Asset 类型 |
| `FStreamableHandle` | 异步加载句柄 |
| `FAssetIdentifier` | 资产标识符（依赖追踪用） |
