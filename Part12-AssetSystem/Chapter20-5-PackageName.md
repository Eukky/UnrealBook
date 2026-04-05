# 第20.5节 FPackageName 路径解析

## 源码路径
```
Engine/Source/Runtime/CoreUObject/Public/Misc/PackageName.h
Engine/Source/Runtime/CoreUObject/Private/Misc/PackageName.cpp
Engine/Source/Runtime/CoreUObject/Public/UObject/SoftObjectPath.h
```

## 概述

UE5 中的资产通过路径名称来标识和引用。`FPackageName` 工具类提供了一系列静态方法，用于在不同路径格式之间进行转换——长包名（Long Package Name）、短包名（Short Package Name）、文件系统路径（File Path）和对象路径（Object Path）之间的相互转换。路径系统还涉及挂载点（Mount Point）机制，将虚拟路径映射到物理磁盘路径。

## 1. 路径格式分类

```
UE5 中的路径格式：

  长包名 (Long Package Name):
    /Game/Maps/Level_01
    /Engine/BasicShapes/Cube
    /Script/Engine.StaticMesh

  短包名 (Short Package Name):
    Level_01
    Cube

  文件路径 (File Path):
    ../../../MyProject/Content/Maps/Level_01.umap
    C:/Users/.../Content/Maps/Level_01.umap

  对象路径 (Object Path):
    /Game/Maps/Level_01.Level_01:PersistentLevel.StaticMeshActor_0
    包名.资产名:子对象路径

  软对象路径 (Soft Object Path):
    /Game/Meshes/SM_Chair.SM_Chair
    包名.资产名 (TopLevelAsset)
```

### 路径格式关系图

```
  文件系统路径                     长包名
  ../Content/Maps/L01.umap  ←→  /Game/Maps/L01
       │                              │
       │   FPackageName 转换            │
       v                              v
  绝对路径                        对象路径
  C:/.../Content/Maps/L01.umap   /Game/Maps/L01.L01:SubObj
                                       │
                                       v
                                  软对象路径
                                  /Game/Maps/L01.L01
```

## 2. FPackageName 核心方法

```cpp
// Engine/Source/Runtime/CoreUObject/Public/Misc/PackageName.h
class FPackageName
{
public:
    // ===== 长包名 ↔ 文件路径 =====

    // 长包名 → 文件路径
    static bool TryConvertLongPackageNameToFilename(
        const FString& InLongPackageName,
        FString& OutFilename,
        const FString& InExtension = TEXT(""));
    // "/Game/Maps/L01" → "../Content/Maps/L01.umap"

    // 文件路径 → 长包名
    static bool TryConvertFilenameToLongPackageName(
        const FString& InFilename,
        FString& OutPackageName);
    // "../Content/Maps/L01.umap" → "/Game/Maps/L01"

    // ===== 短包名 ↔ 长包名 =====

    // 短包名搜索
    static bool SearchForPackageOnDisk(
        const FString& PackageName,
        FString* OutLongPackageName = nullptr,
        FString* OutFilename = nullptr);
    // "L01" → "/Game/Maps/L01"

    // ===== 路径分解 =====

    // 获取包的短名
    static FString GetShortName(const FString& LongName);
    // "/Game/Maps/L01" → "L01"

    // 获取包的路径部分
    static FString GetLongPackagePath(const FString& LongName);
    // "/Game/Maps/L01" → "/Game/Maps"

    // 获取扩展名
    static FString GetAssetPackageExtension();  // ".uasset"
    static FString GetMapPackageExtension();    // ".umap"

    // ===== 路径验证 =====
    static bool IsValidLongPackageName(const FString& InLongPackageName);
    static bool IsValidObjectPath(const FString& InObjectPath);
};
```

## 3. 挂载点 (Mount Point) 系统

```
挂载点将虚拟路径前缀映射到磁盘目录：

  默认挂载点:
  ┌────────────────┬─────────────────────────────────┐
  │ 虚拟路径前缀    │ 磁盘路径                         │
  ├────────────────┼─────────────────────────────────┤
  │ /Game/         │ {ProjectDir}/Content/            │
  │ /Engine/       │ {EngineDir}/Content/             │
  │ /Script/       │ (不对应磁盘, 脚本包)             │
  │ /Temp/         │ 临时目录                         │
  │ /Memory/       │ (内存中, 不持久化)               │
  └────────────────┴─────────────────────────────────┘

  插件挂载点:
  ┌────────────────┬─────────────────────────────────┐
  │ /MyPlugin/     │ {PluginDir}/Content/             │
  │ /Paper2D/      │ {Engine}/Plugins/Paper2D/Content/│
  └────────────────┴─────────────────────────────────┘

  挂载点可以在运行时动态注册:
  FPackageName::RegisterMountPoint("/DLC01/",
      "C:/DLC/DLC01/Content/");
  之后 /DLC01/Maps/Level → C:/DLC/DLC01/Content/Maps/Level.umap
```

## 4. 路径转换示例

```
常见路径转换场景：

  场景 1: 蓝图中引用资产
    蓝图显示: /Game/Meshes/SM_Chair
    文件系统: C:/Project/Content/Meshes/SM_Chair.uasset
    对象路径: /Game/Meshes/SM_Chair.SM_Chair

  场景 2: 加载关卡
    长包名: /Game/Maps/Level_01
    文件: C:/Project/Content/Maps/Level_01.umap
    加载: UGameplayStatics::OpenLevel(World, "/Game/Maps/Level_01")

  场景 3: 引擎内置资产
    长包名: /Engine/BasicShapes/Cube
    文件: C:/UE5/Engine/Content/BasicShapes/Cube.uasset

  场景 4: 插件资产
    长包名: /PCG/DefaultAssets/PCG_DefaultGraph
    文件: C:/UE5/Engine/Plugins/PCG/Content/DefaultAssets/
          PCG_DefaultGraph.uasset
```

## 5. FSoftObjectPath —— 软对象路径

```cpp
// Engine/Source/Runtime/CoreUObject/Public/UObject/SoftObjectPath.h
struct FSoftObjectPath
{
    // 资产路径名
    FTopLevelAssetPath AssetPath;
    // 包含: PackageName + AssetName
    // 例如: "/Game/Meshes/SM_Chair.SM_Chair"

    // 子对象路径 (可选)
    FString SubPathString;
    // 例如: ":PersistentLevel.StaticMeshActor_0"

    // ===== 构造 =====
    FSoftObjectPath(const FString& Path);
    FSoftObjectPath(const UObject* Object);

    // ===== 解析 =====
    UObject* TryLoad() const;        // 尝试加载并返回
    UObject* ResolveObject() const;  // 仅在已加载时返回

    // ===== 路径操作 =====
    FString GetLongPackageName() const;   // 获取包名
    FString GetAssetName() const;         // 获取资产名
    FString ToString() const;             // 完整路径字符串
};
```

## 6. 路径规范化

```
路径规范化规则：

  1. 分隔符统一
     反斜杠 → 正斜杠
     "C:\\Project\\Content" → "C:/Project/Content"

  2. 大小写处理
     Windows: 路径不区分大小写
     Linux: 路径区分大小写
     FPackageName: 统一为小写存储（部分场景）

  3. 冗余路径消除
     "/Game/./Maps/../Maps/L01" → "/Game/Maps/L01"

  4. 尾部斜杠
     "/Game/Maps/" → "/Game/Maps" (移除尾部斜杠)

  5. 扩展名处理
     路径中不包含扩展名
     "/Game/Maps/L01" (不是 "/Game/Maps/L01.umap")
     扩展名在文件系统层面处理

  FPaths 工具类:
    FPaths::NormalizeFilename()
    FPaths::NormalizeDirectoryName()
    FPaths::MakeStandardFilename()
    FPaths::CollapseRelativeDirectories()
```

## 7. 对象路径格式

```
对象路径的完整格式：

  /PackageName.AssetName:SubObject1.SubObject2

  分解:
  ┌─────────────────────────────────────────────────┐
  │ /Game/Maps/Level_01.Level_01:PersistentLevel    │
  │ ├─ Package: /Game/Maps/Level_01                 │
  │ ├─ Asset:   Level_01 (UWorld)                   │
  │ └─ SubPath: PersistentLevel (ULevel)            │
  ├─────────────────────────────────────────────────┤
  │ /Game/Meshes/SM_Chair.SM_Chair                  │
  │ ├─ Package: /Game/Meshes/SM_Chair               │
  │ └─ Asset:   SM_Chair (UStaticMesh)              │
  ├─────────────────────────────────────────────────┤
  │ /Script/Engine.StaticMesh                       │
  │ ├─ Package: /Script/Engine                      │
  │ └─ Asset:   StaticMesh (UClass)                 │
  └─────────────────────────────────────────────────┘

  分隔符含义:
  '/'  包路径分隔
  '.'  包名与资产名分隔
  ':'  资产名与子对象路径分隔
```

## 8. 包名查找机制

```
包查找优先级和缓存：

  1. 内存查找 (最快)
     已加载的 Package 直接通过 FName 哈希查找
     O(1) 时间

  2. Asset Registry 查找
     从注册表索引中搜索
     不需要文件系统访问

  3. 文件系统查找 (最慢)
     遍历挂载点对应的目录
     SearchForPackageOnDisk()

  缓存机制:
  ┌──────────────────────────────────┐
  │ FPackageName::InternalFilename   │
  │ ToLongPackageNameMap             │
  │                                  │
  │ 文件路径 ↔ 长包名 的双向缓存     │
  │ 避免重复的文件系统查找            │
  └──────────────────────────────────┘
```

## 9. 路径重定向 (Redirector)

```
资产重定向器 (UObjectRedirector):

  当资产被重命名或移动时:
  1. 原位置创建一个 Redirector 对象
  2. Redirector 指向新位置
  3. 旧路径的引用仍然有效

  /Game/OldPath/SM_Chair   →   /Game/NewPath/SM_Chair
       │                              │
       v                              │
  UObjectRedirector ──────────────────┘
  (存储在旧位置)

  解析流程:
  LoadObject("/Game/OldPath/SM_Chair")
    → 加载 Package
    → 发现是 Redirector
    → 跟随 Redirector 到新位置
    → 加载实际资产

  清理 Redirector:
  编辑器中: Fix Up Redirectors 操作
  批量处理: ResavePackages commandlet
```

## 10. 路径相关的常见问题

```
常见路径问题与解决方案：

  问题 1: 路径中有空格或特殊字符
    ✗ /Game/My Assets/SM Chair    ← 空格
    ✓ /Game/MyAssets/SM_Chair     ← 下划线

  问题 2: 路径大小写不一致
    Windows 上可能不报错但 Linux 上崩溃
    始终保持路径大小写一致

  问题 3: 长路径超过系统限制
    Windows MAX_PATH = 260 字符
    深层目录嵌套可能超限
    解决: 使用短目录名，减少嵌套层级

  问题 4: 打包后找不到资产
    开发时用短名能找到（SearchForPackageOnDisk）
    打包后必须用长包名
    始终使用长包名引用资产

  问题 5: 插件资产路径
    插件内资产: /PluginName/...
    如果插件禁用: 路径无效
    使用 FPackageName::DoesPackageExist() 检查
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `FPackageName` | 包名路径转换工具类 |
| `FSoftObjectPath` | 软对象路径（包名+资产名+子对象） |
| `FTopLevelAssetPath` | 顶级资产路径（包名+资产名） |
| `FPaths` | 文件系统路径工具 |
| `UObjectRedirector` | 资产重定向器 |
| `FPackagePath` | 包路径（IoStore 支持） |
