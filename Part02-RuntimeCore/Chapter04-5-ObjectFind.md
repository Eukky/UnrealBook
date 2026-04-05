# 第4.5节 对象查找与路径解析

> **源码路径**：`Engine/Source/Runtime/CoreUObject/Private/UObject/UObjectGlobals.cpp`
> **辅助文件**：`SoftObjectPath.h`、`UObjectHash.h`

## 4.5.1 概述

UE5 中的每个 `UObject` 都可以通过其 **对象路径 (Object Path)** 唯一标识。引擎提供了一套完整的查找与解析机制，支持从简单的名称查找到跨包的路径解析。

## 4.5.2 对象路径格式

```
完整路径格式:
  /Game/Maps/MyLevel.MyLevel:PersistentLevel.PlayerStart_0

分解:
  /Game/Maps/MyLevel          → Package路径 (UPackage)
  .MyLevel                    → 包内顶层对象 (UWorld)
  :PersistentLevel            → 子对象分隔符 + ULevel
  .PlayerStart_0              → 再下一级子对象 (AActor)

更多示例:
  /Game/Meshes/SM_Chair.SM_Chair
  /Game/Blueprints/BP_Enemy.BP_Enemy_C
  /Script/Engine.StaticMesh
  /Engine/BasicShapes/Cube.Cube
```

### 路径结构 ASCII 图

```
Package Path          Asset Name    SubObject Path
     │                    │              │
     ▼                    ▼              ▼
/Game/Maps/MyLevel  .  MyLevel  :  PersistentLevel.Actor_0
                    ▲           ▲
              第一个"."分隔   ":"分隔子对象
              Package与Asset
```

## 4.5.3 核心查找函数

### StaticFindObject

```cpp
// UObjectGlobals.cpp
UObject* StaticFindObject(
    UClass* ObjectClass,        // 要查找的对象类型（可为nullptr表示任意类型）
    UObject* InObjectPackage,   // 搜索范围（Outer），ANY_PACKAGE表示全局搜索
    const TCHAR* OrigInName,    // 对象路径或名称
    bool ExactClass = false     // 是否精确匹配类型（不含子类）
);
```

用法示例：

```cpp
// 在指定包内查找
UStaticMesh* Mesh = Cast<UStaticMesh>(
    StaticFindObject(UStaticMesh::StaticClass(),
        ANY_PACKAGE,
        TEXT("SM_Chair"))
);

// 使用完整路径查找
UObject* Obj = StaticFindObject(nullptr, nullptr,
    TEXT("/Game/Meshes/SM_Chair.SM_Chair"));
```

### StaticFindObjectFast

```cpp
// 更快的查找：直接使用FName，跳过字符串解析
UObject* StaticFindObjectFast(
    UClass* ObjectClass,
    UObject* ObjectPackage,    // 必须指定Outer，不支持ANY_PACKAGE
    FName ObjectName,
    bool ExactClass = false,
    EObjectFlags ExcludeFlags = RF_NoFlags
);
```

### 两者的性能差异

```
StaticFindObject:
  路径字符串 → 解析 → FName查找 → 遍历Outer链 → 匹配
  适用于：已知完整路径字符串的场景

StaticFindObjectFast:
  FName → 哈希表直接查找 → 验证Outer → 匹配
  适用于：已知FName和Outer的场景，约快 2-5 倍
```

## 4.5.4 对象哈希表

UE5 维护了一个全局哈希表用于加速对象查找：

```cpp
// UObjectHash.cpp
struct FUObjectHashTables
{
    /** Name → ObjectItem 映射
        Key: (ObjectName, OuterIndex) 组合
        支持快速按名称+Outer查找 */
    TMap<FObjectKey, FHashBucket> ObjectHashMap;

    /** Outer → Children 映射
        用于快速查找某个对象的所有子对象 */
    TMap<int32, TArray<int32>> OuterMap;
};
```

### 查找算法流程

```
StaticFindObjectFast("MyActor", Level)
  │
  ├── 1. 计算 Hash = HashOf(FName("MyActor"), Level->InternalIndex)
  │
  ├── 2. 在 ObjectHashMap 中查找 Bucket
  │
  ├── 3. 遍历 Bucket 中的对象
  │     ├── 比较 FName 是否匹配
  │     ├── 比较 Outer 是否匹配
  │     ├── 比较 Class 是否匹配
  │     └── 检查 ExcludeFlags
  │
  └── 4. 返回第一个匹配的对象（或nullptr）
```

## 4.5.5 FSoftObjectPath 与 FSoftClassPath

### FSoftObjectPath

```cpp
// SoftObjectPath.h
struct FSoftObjectPath
{
    /** 资产路径名（如 "/Game/Meshes/SM_Chair.SM_Chair"） */
    FTopLevelAssetPath AssetPath;

    /** 子对象路径（":"后面的部分，可为空） */
    FString SubPathString;

    // 关键方法
    UObject* TryLoad() const;           // 同步加载
    UObject* ResolveObject() const;     // 仅查找已加载的对象
    FString ToString() const;           // 转为完整路径字符串
    bool IsValid() const;
    bool IsNull() const;
    void Reset();
};

// FTopLevelAssetPath (UE5.1+)
struct FTopLevelAssetPath
{
    FName PackageName;   // 如 "/Game/Meshes/SM_Chair"
    FName AssetName;     // 如 "SM_Chair"
};
```

### FSoftClassPath

```cpp
struct FSoftClassPath : public FSoftObjectPath
{
    UClass* TryLoadClass() const;
    UClass* ResolveClass() const;
};
```

### TSoftObjectPtr 与 TSoftClassPtr

```cpp
// 软引用模板（不阻止GC回收，按需加载）
UPROPERTY(EditAnywhere)
TSoftObjectPtr<UStaticMesh> MeshAsset;

// 使用时
if (!MeshAsset.IsNull())
{
    UStaticMesh* LoadedMesh = MeshAsset.LoadSynchronous();
    // 或异步
    // MeshAsset.ToSoftObjectPath() 配合 FStreamableManager
}

// 蓝图类软引用
UPROPERTY(EditAnywhere)
TSoftClassPtr<AActor> EnemyClass;
```

## 4.5.6 FindObject vs LoadObject

```
┌─────────────────────────────────────────────────────┐
│                FindObject                            │
│  仅在已加载的对象中查找                               │
│  不触发磁盘加载                                      │
│  返回 nullptr 如果对象未加载                          │
│  适用于：确认对象已在内存中                            │
├─────────────────────────────────────────────────────┤
│                LoadObject                            │
│  先尝试 FindObject                                   │
│  如果未找到，触发同步加载                             │
│  从磁盘加载 .uasset 文件                             │
│  适用于：需要确保对象可用                              │
├─────────────────────────────────────────────────────┤
│             StaticLoadObject                         │
│  LoadObject 的底层实现                               │
│  支持更多参数控制                                    │
└─────────────────────────────────────────────────────┘
```

```cpp
// FindObject - 仅查找已加载对象
UTexture2D* Tex = FindObject<UTexture2D>(
    nullptr, TEXT("/Game/Textures/T_Default.T_Default"));
// Tex 可能为 nullptr（如果未加载）

// LoadObject - 查找或加载
UTexture2D* Tex = LoadObject<UTexture2D>(
    nullptr, TEXT("/Game/Textures/T_Default.T_Default"));
// Tex 几乎总是有效（除非路径错误或文件不存在）

// StaticLoadObject - 底层版本
UObject* Obj = StaticLoadObject(
    UStaticMesh::StaticClass(),
    nullptr,
    TEXT("/Game/Meshes/SM_Chair.SM_Chair"),
    nullptr,
    LOAD_None,
    nullptr
);
```

## 4.5.7 对象迭代器

```cpp
// 遍历所有特定类型的对象
for (TObjectIterator<UStaticMesh> It; It; ++It)
{
    UStaticMesh* Mesh = *It;
    UE_LOG(LogTemp, Log, TEXT("Mesh: %s"), *Mesh->GetPathName());
}

// 遍历指定Outer下的子对象
TArray<UObject*> Children;
GetObjectsWithOuter(MyPackage, Children, false /* bIncludeNestedObjects */);

// 遍历引用某对象的所有对象
TArray<FReferencerInformation> Referencers;
IsReferenced(MyObject, GARBAGE_COLLECTION_KEEPFLAGS, Referencers);
```

## 4.5.8 对象重命名与重定向

```cpp
// 重命名对象（改变Name和/或Outer）
MyObject->Rename(TEXT("NewName"), NewOuter, REN_DontCreateRedirector);

// 重命名标志
enum ERenameFlags
{
    REN_None             = 0,
    REN_Test             = 0x0001,  // 仅测试是否可重命名
    REN_DoNotDirty       = 0x0002,  // 不标记Package为Dirty
    REN_DontCreateRedirector = 0x0010,  // 不创建重定向器
    REN_ForceNoResetLoaders  = 0x1000,  // 不重置Linker
};
```

### UObjectRedirector

当资产被重命名或移动时，引擎创建 `UObjectRedirector` 以保持旧路径的兼容性：

```
旧路径: /Game/Old/MyMesh.MyMesh
  → UObjectRedirector → 指向 → /Game/New/MyMesh.MyMesh
```

## 4.5.9 ConstructorHelpers

在构造函数中加载资产的特殊辅助类：

```cpp
// 仅在构造函数中使用！
AMyActor::AMyActor()
{
    // 查找类引用
    static ConstructorHelpers::FClassFinder<APawn> PawnClassFinder(
        TEXT("/Game/Blueprints/BP_MyPawn"));
    if (PawnClassFinder.Succeeded())
    {
        DefaultPawnClass = PawnClassFinder.Class;
    }

    // 查找对象引用
    static ConstructorHelpers::FObjectFinder<UStaticMesh> MeshFinder(
        TEXT("/Game/Meshes/SM_Chair.SM_Chair"));
    if (MeshFinder.Succeeded())
    {
        MeshComponent->SetStaticMesh(MeshFinder.Object);
    }
}
```

**注意**：`ConstructorHelpers` 使用 `static` 变量缓存结果，仅在 CDO 构造时执行查找，后续实例化不会重复加载。

## 4.5.10 小结

对象查找系统基于路径+哈希表实现高效定位。`StaticFindObject` 适合字符串路径查找，`StaticFindObjectFast` 适合已知 FName 的快速查找。`FSoftObjectPath` 提供了延迟加载能力，`FindObject` 与 `LoadObject` 分别对应纯内存查找和按需加载两种策略。理解对象路径格式是使用这些API的前提。
