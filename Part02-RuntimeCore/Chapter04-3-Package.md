# 第4.3节 UPackage 与资产序列化

> **源码路径**：`Engine/Source/Runtime/CoreUObject/Public/UObject/Package.h`
> **辅助文件**：`Linker.h`、`LinkerLoad.h`、`LinkerSave.h`、`PackageFileSummary.h`

## 4.3.1 概述

`UPackage` 是 Unreal Engine 中资产文件 (`.uasset`) 在内存中的对应物。每个 `.uasset` 文件加载后都对应一个 `UPackage` 对象，它是所有包内对象的最顶层 Outer。

```
磁盘文件                    内存对象
.uasset / .umap   ←→    UPackage
                           ├── UWorld (主对象)
                           ├── ULevel
                           ├── AActor_1
                           ├── AActor_2
                           └── UStaticMesh (子资产)
```

## 4.3.2 UPackage 类定义

```cpp
// Package.h
class UPackage : public UObject
{
public:
    /** 包的GUID，用于网络同步和版本比对 */
    FGuid Guid;

    /** 包标志 (PKG_PlayInEditor, PKG_ContainsMap 等) */
    uint32 PackageFlagsPrivate;

    /** 文件大小 */
    int64 FileSize;

    /** 该包关联的 Linker（序列化桥梁） */
    FLinkerLoad* LinkerLoad;

    /** 标记包为Dirty（需要保存） */
    bool bDirty;

    /** 加载该包时使用的文件版本 */
    FPackageFileVersion LinkerPackageVersion;

    // 关键方法
    void SetDirtyFlag(bool bNewDirty);
    bool IsDirty() const;
    FLinkerLoad* GetLinker() const;
    void FullyLoad();

    static UPackage* CreatePackage(const TCHAR* PackageName);
};
```

## 4.3.3 .uasset 文件结构

`.uasset` 是 UE5 的二进制资产文件格式，其内部结构如下：

```
+================================+  偏移 0
|     FPackageFileSummary        |  文件头摘要
|  (Magic, Version, Names, etc.) |
+================================+
|         Name Map               |  所有名称的字符串表
|  (FName序列化池)                |
+================================+
|        Import Map              |  外部依赖引用表
|  (引用其他Package的对象)        |
+================================+
|        Export Map               |  本包导出对象描述表
|  (本Package内的对象元信息)      |
+================================+
|     Depends Map (可选)          |  对象间依赖关系
+================================+
|     Soft Package References    |  软引用路径列表
+================================+
|     Searchable Names (可选)    |  可搜索名称表
+================================+
|     Asset Registry Data        |  资产注册表数据
+================================+
|     Object Data Payloads       |  对象的实际序列化数据
|  (按ExportMap顺序排列)          |
+================================+
|     Bulk Data (可选)           |  大块数据（纹理/音频等）
+================================+
```

## 4.3.4 FPackageFileSummary 文件头

```cpp
// PackageFileSummary.h
struct FPackageFileSummary
{
    /** 文件魔数: 0x9E2A83C1 */
    uint32 Tag;

    /** 文件版本 */
    FPackageFileVersion FileVersionUE;

    /** Licensee版本 */
    int32 FileVersionLicenseeUE;

    /** 自定义版本数组 */
    FCustomVersionContainer CustomVersionContainer;

    /** 文件头总大小 */
    int32 TotalHeaderSize;

    /** 包名称 */
    FString PackageName;

    /** 包标志 */
    uint32 PackageFlags;

    /** Name数量与偏移 */
    int32 NameCount;
    int32 NameOffset;

    /** Import数量与偏移 */
    int32 ImportCount;
    int32 ImportOffset;

    /** Export数量与偏移 */
    int32 ExportCount;
    int32 ExportOffset;

    /** 包的GUID */
    FGuid Guid;
};
```

## 4.3.5 Import Map 与 Export Map

### FObjectImport（导入表条目）

```cpp
struct FObjectImport
{
    /** 导入对象所在的包名 */
    FName ClassPackage;

    /** 导入对象的类名 */
    FName ClassName;

    /** 在ImportMap中的Outer索引 */
    FPackageIndex OuterIndex;

    /** 导入对象的名称 */
    FName ObjectName;

    /** 运行时解析后缓存的对象指针 */
    UObject* XObject;
};
```

### FObjectExport（导出表条目）

```cpp
struct FObjectExport
{
    /** 对象的类在ImportMap中的索引 */
    FPackageIndex ClassIndex;

    /** 对象的Outer在本Export或ImportMap中的索引 */
    FPackageIndex OuterIndex;

    /** 对象名称 */
    FName ObjectName;

    /** 对象标志 */
    EObjectFlags ObjectFlags;

    /** 序列化数据在文件中的偏移量 */
    int64 SerialOffset;

    /** 序列化数据的字节大小 */
    int64 SerialSize;

    /** 运行时创建后缓存的对象指针 */
    UObject* Object;
};
```

### 索引关系图

```
Import Map:                          Export Map:
[0] /Script/Engine.StaticMesh       [0] MyStaticMesh (Class=Import[0])
[1] /Script/Engine.Material         [1] MyMaterial   (Class=Import[1])
[2] /Game/Textures/T_Base           [2] SubObject    (Outer=Export[0])
```

## 4.3.6 FLinkerLoad：加载流程

`FLinkerLoad` 是连接磁盘文件与内存对象的桥梁：

```cpp
class FLinkerLoad : public FLinker
{
    /** 关联的包 */
    UPackage* LinkerRoot;

    /** 底层文件读取器 */
    FArchive* Loader;

    /** 文件摘要 */
    FPackageFileSummary Summary;

    /** Name映射表 */
    TArray<FName> NameMap;

    /** Import表 */
    TArray<FObjectImport> ImportMap;

    /** Export表 */
    TArray<FObjectExport> ExportMap;
};
```

### 加载流程时序

```
LoadPackage("MyAsset")
  │
  ├─ 1. CreateLinkerForPackage()
  │     创建 FLinkerLoad 实例
  │
  ├─ 2. FLinkerLoad::Tick()
  │     ├── ProcessPackageSummary()      // 读取文件头
  │     ├── ProcessNameMap()             // 构建名称表
  │     ├── ProcessImportMap()           // 构建导入表
  │     ├── ProcessExportMap()           // 构建导出表
  │     └── VerifyImportMap()            // 验证外部依赖
  │
  ├─ 3. CreateExport(Index)
  │     ├── 创建UObject实例（不填充数据）
  │     └── ExportMap[Index].Object = NewObject
  │
  ├─ 4. Preload(Object)
  │     ├── 定位到 SerialOffset
  │     ├── Object->Serialize(Ar)       // 反序列化属性数据
  │     └── 解析内部引用
  │
  └─ 5. PostLoad()
        遍历所有Export对象调用 PostLoad()
```

## 4.3.7 FLinkerSave：保存流程

```cpp
class FLinkerSave : public FLinker
{
    /** 输出文件归档 */
    FArchive* Saver;

    /** 收集到的名称表 */
    TArray<FName> NameMap;

    /** 收集到的Import/Export */
    TArray<FObjectImport> ImportMap;
    TArray<FObjectExport> ExportMap;
};
```

### 保存流程

```
SavePackage(Package, Asset)
  │
  ├─ 1. 收集阶段
  │     ├── 标记Tag遍历所有需要保存的对象
  │     ├── 收集所有引用的外部对象 → ImportMap
  │     ├── 收集所有内部对象 → ExportMap
  │     └── 收集所有名称 → NameMap
  │
  ├─ 2. 排序阶段
  │     ├── 按依赖关系排序Export
  │     └── 确保被引用者在引用者之前
  │
  ├─ 3. 写入阶段
  │     ├── 写入占位 Summary
  │     ├── 写入 NameMap
  │     ├── 写入 ImportMap
  │     ├── 写入 ExportMap
  │     ├── 对每个Export对象调用 Serialize(Ar)
  │     └── 回填 Summary 中的偏移量信息
  │
  └─ 4. 收尾
        更新 AssetRegistry 数据
```

## 4.3.8 包版本控制

UE5 使用多层版本号确保文件兼容性：

```cpp
// 主版本号
struct FPackageFileVersion
{
    int32 FileVersionUE4;  // UE4兼容版本
    int32 FileVersionUE5;  // UE5特有版本
};

// 自定义版本（每个系统可注册自己的版本号）
struct FCustomVersion
{
    FGuid Key;       // 系统唯一标识
    int32 Version;   // 当前版本号
};
```

版本号用于序列化兼容性判断：

```cpp
void UMyAsset::Serialize(FArchive& Ar)
{
    Super::Serialize(Ar);

    Ar << OldField;

    if (Ar.CustomVer(FMyCustomVersions::GUID) >= FMyCustomVersions::AddedNewField)
    {
        Ar << NewField;  // 仅在新版本中序列化
    }
}
```

## 4.3.9 异步加载

`UPackage` 支持异步加载以避免阻塞游戏线程：

```cpp
// 异步加载请求
FStreamableManager& StreamManager = UAssetManager::GetStreamableManager();
StreamManager.RequestAsyncLoad(
    FSoftObjectPath("/Game/Meshes/MyMesh.MyMesh"),
    FStreamableDelegate::CreateLambda([](){ /* 加载完成回调 */ })
);

// 或使用 LoadPackageAsync
LoadPackageAsync(
    "/Game/Maps/MyLevel",
    FLoadPackageAsyncDelegate::CreateLambda(
        [](const FName& PackageName, UPackage* LoadedPackage, EAsyncLoadingResult::Type Result)
        {
            // 处理加载结果
        }
    )
);
```

## 4.3.10 小结

`UPackage` 是资产管理的核心类型，`.uasset` 文件通过结构化的 Summary/NameMap/ImportMap/ExportMap 组织数据。`FLinkerLoad` 和 `FLinkerSave` 作为序列化桥梁处理加载与保存，多层版本号确保向后兼容。理解这些机制是深入资产管线、热更新、Pak打包等高级主题的基础。
