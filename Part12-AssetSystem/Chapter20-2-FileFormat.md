# 第20.2节 .uasset / .umap 文件格式

## 源码路径
```
Engine/Source/Runtime/CoreUObject/Public/UObject/PackageFileSummary.h
Engine/Source/Runtime/CoreUObject/Private/UObject/PackageFileSummary.cpp
Engine/Source/Runtime/CoreUObject/Public/UObject/Linker.h
Engine/Source/Runtime/CoreUObject/Private/UObject/LinkerLoad.cpp
```

## 概述

`.uasset`（资产包）和 `.umap`（地图包）是 UE5 中所有持久化内容的标准二进制容器格式。它们共享相同的 Package 文件格式，区别仅在于扩展名和包含的内容类型。每个文件由文件头（`FPackageFileSummary`）、名称表（NameMap）、导入表（ImportMap）、导出表（ExportMap）和序列化数据区组成。

## 1. Package 文件总体布局

```
.uasset / .umap 文件二进制布局：

  Offset 0:
  ┌──────────────────────────────────────────┐
  │         FPackageFileSummary               │
  │         (文件头 / 目录)                    │
  │         ~100-200 bytes                    │
  ├──────────────────────────────────────────┤
  │         Name Map (名称表)                 │
  │         字符串池: 所有引用的名称           │
  │         ["None","StaticMesh","Materials",│
  │          "SM_Chair","M_Wood",...]         │
  ├──────────────────────────────────────────┤
  │         Import Map (导入表)               │
  │         外部引用的 UObject 列表            │
  │         [/Engine/BasicShapes.Cube,        │
  │          /Game/Materials/M_Wood, ...]     │
  ├──────────────────────────────────────────┤
  │         Export Map (导出表)               │
  │         此包中定义的 UObject 列表          │
  │         [SM_Chair (StaticMesh),           │
  │          SM_Chair_LOD0 (StaticMeshLOD)]   │
  ├──────────────────────────────────────────┤
  │         Depends Map (可选)                │
  │         对象间依赖关系                     │
  ├──────────────────────────────────────────┤
  │         Soft Package References (可选)    │
  │         软引用路径列表                     │
  ├──────────────────────────────────────────┤
  │         Asset Registry Data (可选)        │
  │         嵌入的 FAssetData 标签            │
  ├──────────────────────────────────────────┤
  │         Bulk Data (大块数据)              │
  │         纹理 Mip、音频采样等              │
  │         (也可能在单独的 .ubulk 文件中)     │
  ├──────────────────────────────────────────┤
  │         Export Data (对象序列化数据)       │
  │         每个导出对象的二进制序列化数据      │
  │         按 ExportMap 中的偏移量定位        │
  └──────────────────────────────────────────┘
```

## 2. FPackageFileSummary —— 文件头

```cpp
// Engine/Source/Runtime/CoreUObject/Public/UObject/PackageFileSummary.h
struct FPackageFileSummary
{
    // ===== Magic Tag =====
    int32 Tag;  // PACKAGE_FILE_TAG = 0x9E2A83C1
    // 用于验证文件是否为有效的 UE Package

    // ===== 版本信息 =====
    FPackageFileVersion FileVersionUE;     // UE 文件版本
    int32 FileVersionLicenseeUE;           // 授权商版本
    FCustomVersionContainer CustomVersionContainer; // 自定义版本

    // ===== 包信息 =====
    uint32 PackageFlags;     // 包标志 (PKG_*)
    FString PackageName;     // 包名
    int32 TotalHeaderSize;   // 头部总大小

    // ===== 名称表 =====
    int32 NameCount;         // 名称数量
    int32 NameOffset;        // 名称表文件偏移

    // ===== 导入/导出表 =====
    int32 ImportCount;       // 导入数量
    int32 ImportOffset;      // 导入表偏移
    int32 ExportCount;       // 导出数量
    int32 ExportOffset;      // 导出表偏移

    // ===== 依赖 =====
    int32 DependsOffset;     // 依赖表偏移

    // ===== 软引用 =====
    int32 SoftPackageReferencesCount;
    int32 SoftPackageReferencesOffset;

    // ===== 资源注册数据 =====
    int32 AssetRegistryDataOffset;

    // ===== Bulk Data =====
    int64 BulkDataStartOffset; // 大块数据起始偏移

    // ===== GUID =====
    FGuid Guid;              // 包唯一标识

    // ===== 压缩/加密 =====
    TArray<FCompressedChunk> CompressedChunks; // 压缩块
};
```

## 3. Name Map（名称表）

```
名称表：文件内所有字符串的池化存储

  NameMap[0] = "None"
  NameMap[1] = "StaticMesh"
  NameMap[2] = "StaticMeshComponent"
  NameMap[3] = "SM_Chair"
  NameMap[4] = "Materials"
  NameMap[5] = "M_Wood"
  NameMap[6] = "Vertices"
  ...

  文件中其他地方通过索引引用名称：
  Export[0].ObjectName = NameIndex(3)  → "SM_Chair"
  Export[0].ClassName  = NameIndex(1)  → "StaticMesh"

  优势：
  - 相同字符串只存储一次
  - 引用用 int32 索引（4字节 vs 变长字符串）
  - 加载时一次性构建 FName 表
```

## 4. Import Map（导入表）

```
导入表：此包引用的外部对象列表

  struct FObjectImport
  {
      FName ClassPackage;    // 类的包名
      FName ClassName;       // 类名
      int32 OuterIndex;      // 外部对象索引
      FName ObjectName;      // 对象名
  };

  示例 (SM_Chair.uasset 的导入表):
  ┌─────┬───────────────────────────────────────┐
  │ Idx │ Import                                 │
  ├─────┼───────────────────────────────────────┤
  │  0  │ /Script/Engine.StaticMesh (类定义)     │
  │  1  │ /Script/Engine.Material (类定义)       │
  │  2  │ /Game/Materials/M_Wood (材质资产)      │
  │  3  │ /Game/Textures/T_Wood_D (纹理)        │
  │  4  │ /Script/Engine.Texture2D (类定义)     │
  └─────┴───────────────────────────────────────┘

  导入的对象在加载时需要从其他 Package 中解析
  → 触发依赖 Package 的加载
```

## 5. Export Map（导出表）

```
导出表：此包定义的对象列表

  struct FObjectExport
  {
      int32 ClassIndex;         // 类（Import 或 Export 索引）
      int32 SuperIndex;         // 父类索引
      int32 OuterIndex;         // 外部对象索引
      FName ObjectName;         // 对象名
      uint32 ObjectFlags;       // 对象标志 (RF_*)
      int64 SerialSize;         // 序列化数据大小
      int64 SerialOffset;       // 序列化数据偏移
  };

  示例 (SM_Chair.uasset 的导出表):
  ┌─────┬──────────────────┬──────────┬──────────┐
  │ Idx │ ObjectName       │ Class    │ Size     │
  ├─────┼──────────────────┼──────────┼──────────┤
  │  0  │ SM_Chair         │StaticMesh│ 245760   │
  │  1  │ SM_Chair_LOD0    │BodySetup │ 8192     │
  │  2  │ SM_Chair_Nanite  │ NaniteRes│ 1048576  │
  └─────┴──────────────────┴──────────┴──────────┘

  加载器根据 ExportMap 定位每个对象的数据：
  1. 读取 ExportMap[i].SerialOffset
  2. Seek 到该偏移
  3. 读取 ExportMap[i].SerialSize 字节
  4. 反序列化为 UObject
```

## 6. 对象序列化数据

```
单个导出对象的序列化数据格式：

  ┌──────────────────────────────────────────┐
  │  UObject 序列化数据                       │
  │                                          │
  │  [Property Tag]  属性名+类型标签          │
  │  [Property Data] 属性值                   │
  │  [Property Tag]  ...                     │
  │  [Property Data] ...                     │
  │  [None Tag]      属性结束标记             │
  │                                          │
  │  [Custom Serialize Data]                 │
  │  对象的 Serialize() 方法写入的数据        │
  │  (如网格顶点数据、纹理像素等)             │
  └──────────────────────────────────────────┘

  Property Tag 格式:
  ┌──────────┬──────────┬──────┐
  │ Name(FName)│Type(FName)│Size │
  │ "Position" │"FVector"  │ 12  │
  └──────────┴──────────┴──────┘
  接下来 12 字节 = FVector 的 X,Y,Z 值
```

## 7. .ubulk 文件

```
Bulk Data 分离存储：

  大型数据（如高分辨率纹理 Mip、音频）
  可以存储在单独的 .ubulk 文件中

  SM_Chair.uasset  ← 元数据 + 低 Mip
  SM_Chair.ubulk   ← 高分辨率 Mip 数据

  优势：
  - 引擎可以只加载 .uasset (获取元数据)
  - 大块数据按需流送加载
  - 减少初始加载时间

  Bulk Data 标志：
  BULKDATA_PayloadAtEndOfFile    在文件末尾
  BULKDATA_PayloadInSeperateFile 在 .ubulk 文件中
  BULKDATA_SerializeCompressed   已压缩
```

## 8. Package 加载流程

```
Package 加载 (FLinkerLoad) 流程：

  LoadPackage("/Game/Meshes/SM_Chair")
       │
       ├─ 1. 打开文件, 读取 FPackageFileSummary
       │   验证 Tag == PACKAGE_FILE_TAG
       │   检查版本兼容性
       │
       ├─ 2. 读取 NameMap
       │   构建本地 FName 映射
       │
       ├─ 3. 读取 ImportMap
       │   记录需要的外部引用
       │
       ├─ 4. 读取 ExportMap
       │   知道包含哪些对象
       │
       ├─ 5. 解析 Import (递归加载依赖)
       │   for each Import:
       │     LoadPackage(Import.PackageName)
       │     FindObject(Import.ObjectName)
       │
       ├─ 6. 创建 Export 对象
       │   for each Export:
       │     UObject* Obj = NewObject(Export.Class)
       │     Seek(Export.SerialOffset)
       │     Obj->Serialize(Ar)  // 反序列化
       │
       └─ 7. PostLoad
           for each Export:
             Obj->PostLoad()  // 后处理
```

## 9. 版本兼容性

```
文件版本管理：

  FPackageFileVersion:
    UE 核心版本号（引擎大版本跟踪）

  FCustomVersionContainer:
    自定义版本（每个系统独立版本号）
    例如:
      "FAnimPhysObjectVersion" = 15
      "FNaniteObjectVersion" = 3
      "FChaosPhysicsObjectVersion" = 8

  版本化序列化:
  void UMyObject::Serialize(FArchive& Ar)
  {
      Ar.UsingCustomVersion(FMyCustomVersion::GUID);

      int32 Version = Ar.CustomVer(FMyCustomVersion::GUID);

      if (Version >= FMyCustomVersion::AddedNewProperty)
      {
          Ar << NewProperty;
      }

      // 旧版本文件跳过新属性
      // 新版本文件包含新属性
  }
```

## 10. IoStore 格式 (UE5 打包)

```
IoStore (.utoc / .ucas)：UE5 的打包容器格式

  编辑器模式: 使用传统 .uasset 文件
  打包模式:   使用 IoStore 格式

  .utoc (Table of Contents):
  ┌──────────────────────────┐
  │ 所有包的目录信息          │
  │ PackageName → Offset     │
  │ 快速查找                 │
  └──────────────────────────┘

  .ucas (Container Archive):
  ┌──────────────────────────┐
  │ 连续的包数据              │
  │ [Package1][Package2]...  │
  │ 优化顺序读取              │
  └──────────────────────────┘

  优势:
  - 减少文件系统开销（几千个文件 → 几个大文件）
  - 顺序读取优化（SSD/HDD 友好）
  - 支持压缩（Oodle 压缩）
  - 支持加密
```

## 关键类总结

| 类/结构体 | 职责 |
|-----------|------|
| `FPackageFileSummary` | 包文件头（目录信息） |
| `FObjectImport` | 导入条目（外部引用） |
| `FObjectExport` | 导出条目（包内对象） |
| `FGenerationInfo` | 版本代信息 |
| `FLinkerLoad` | 包加载器（解析+反序列化） |
| `FLinkerSave` | 包保存器（序列化+写入） |
| `FCustomVersionContainer` | 自定义版本容器 |
