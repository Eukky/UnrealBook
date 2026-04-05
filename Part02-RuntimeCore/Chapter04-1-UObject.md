# 第4.1节 UObject 基类全解析

> **源码路径**：`Engine/Source/Runtime/CoreUObject/Public/UObject/UObject.h`
> **辅助文件**：`UObjectBase.h`、`UObjectBaseUtility.h`、`UObjectGlobals.h`

## 4.1.1 概述

`UObject` 是 Unreal Engine 整个对象系统的根基类。引擎中几乎所有非POD类型——从 `AActor` 到 `UTexture` 再到 `UBlueprint`——都直接或间接继承自 `UObject`。它提供了以下核心能力：

- **反射 (Reflection)**：运行时类型信息查询
- **序列化 (Serialization)**：对象的存盘与加载
- **垃圾回收 (Garbage Collection)**：自动内存管理
- **编辑器集成**：属性面板、细节面板的自动生成
- **网络复制 (Replication)**：多人游戏中的对象同步

## 4.1.2 三层继承体系

`UObject` 并非单一的类，而是一个三层继承体系：

```
UObjectBase                    // 最底层：存储核心元数据
  └─ UObjectBaseUtility        // 中间层：提供便捷查询方法
       └─ UObject              // 最上层：完整功能接口
```

### 层级关系 ASCII 图

```
+--------------------------------------------------+
|                   UObject                         |
|  Serialize(), PostLoad(), BeginDestroy()          |
|  GetWorld(), IsA(), Rename()                      |
+--------------------------------------------------+
|               UObjectBaseUtility                  |
|  GetClass(), GetOuter(), GetFName()               |
|  IsA<T>(), GetOutermost(), GetPathName()          |
|  HasAnyFlags(), HasAllFlags()                     |
+--------------------------------------------------+
|                  UObjectBase                      |
|  ObjectFlags, ClassPrivate, OuterPrivate          |
|  NamePrivate, InternalIndex                       |
+--------------------------------------------------+
```

## 4.1.3 UObjectBase：核心数据成员

```cpp
// Engine/Source/Runtime/CoreUObject/Private/UObject/UObjectBase.cpp
class UObjectBase
{
private:
    /** 对象标志位，控制GC、序列化等行为 */
    EObjectFlags    ObjectFlags;

    /** 指向该对象所属的 UClass，运行时类型信息的核心 */
    UClass*         ClassPrivate;

    /** 外部对象（Outer），形成对象的归属层级链 */
    UObject*        OuterPrivate;

    /** 对象名称，FName 类型以实现高效比较与存储 */
    FName           NamePrivate;

    /** 在全局对象数组 GUObjectArray 中的索引 */
    int32           InternalIndex;
};
```

### 各字段详解

| 字段 | 类型 | 说明 |
|------|------|------|
| `ObjectFlags` | `EObjectFlags` | 32位标志位集合，控制对象行为 |
| `ClassPrivate` | `UClass*` | 指向对象的类信息，等价于Java的 `getClass()` |
| `OuterPrivate` | `UObject*` | 对象的所属者/容器，形成树形归属关系 |
| `NamePrivate` | `FName` | 对象在其Outer作用域内的唯一名称 |
| `InternalIndex` | `int32` | 全局对象数组中的索引，用于GC快速定位 |

## 4.1.4 EObjectFlags 对象标志

`EObjectFlags` 定义在 `ObjectMacros.h` 中，是一组位掩码：

```cpp
enum EObjectFlags
{
    RF_NoFlags                = 0x00000000,

    // 创建期标志
    RF_Public                 = 0x00000001,  // 在包外部可见
    RF_Standalone             = 0x00000002,  // 即使未被引用也不会被GC
    RF_MarkAsNative           = 0x00000004,  // C++原生类创建的对象
    RF_Transactional          = 0x00000008,  // 支持编辑器Undo/Redo
    RF_ClassDefaultObject     = 0x00000010,  // 类默认对象(CDO)
    RF_ArchetypeObject        = 0x00000020,  // 原型对象(模板)

    // 运行时标志
    RF_Transient              = 0x00004000,  // 不会被序列化保存
    RF_TagGarbageTemp         = 0x00010000,  // GC内部使用的临时标记

    // GC相关标志
    RF_NeedLoad               = 0x00200000,  // 需要加载
    RF_NeedPostLoad           = 0x01000000,  // 需要调用PostLoad
    RF_BeginDestroyed         = 0x02000000,  // BeginDestroy已调用
    RF_FinishDestroyed        = 0x04000000,  // FinishDestroy已调用
};
```

### 常用标志组合

```
RF_Public | RF_Standalone      → 独立资产对象（如 UTexture2D）
RF_Transient                   → 不保存的运行时临时对象
RF_ClassDefaultObject          → CDO标识
RF_ArchetypeObject             → 蓝图模板对象
```

## 4.1.5 UObjectBaseUtility：便捷方法层

`UObjectBaseUtility` 不增加新的数据成员，只提供对 `UObjectBase` 字段的便捷访问：

```cpp
class UObjectBaseUtility : public UObjectBase
{
public:
    // 获取类信息
    UClass* GetClass() const { return ClassPrivate; }

    // 获取外部对象
    UObject* GetOuter() const { return OuterPrivate; }

    // 获取对象名（FName）
    FName GetFName() const { return NamePrivate; }

    // 获取对象名（FString）
    FString GetName() const { return NamePrivate.ToString(); }

    // 获取完整路径名，如 "/Game/Maps/MyLevel.MyLevel:PersistentLevel.MyActor"
    FString GetPathName(const UObject* StopOuter = nullptr) const;

    // 获取最外层包对象
    UPackage* GetOutermost() const;

    // 类型判断模板方法
    template<typename T>
    bool IsA() const { return IsA(T::StaticClass()); }
    bool IsA(const UClass* SomeBase) const;

    // 标志位查询
    bool HasAnyFlags(EObjectFlags FlagsToCheck) const;
    bool HasAllFlags(EObjectFlags FlagsToCheck) const;
    void SetFlags(EObjectFlags NewFlags);
    void ClearFlags(EObjectFlags FlagsToClear);
    EObjectFlags GetFlags() const;
};
```

## 4.1.6 UObject：完整功能接口

`UObject` 在继承链顶端，提供了核心虚函数：

```cpp
class UObject : public UObjectBaseUtility
{
public:
    // ============ 序列化 ============
    virtual void Serialize(FArchive& Ar);
    virtual void PostLoad();
    virtual void PreSave(FObjectPreSaveContext SaveContext);

    // ============ GC生命周期 ============
    virtual void BeginDestroy();
    virtual bool IsReadyForFinishDestroy();
    virtual void FinishDestroy();

    // ============ 编辑器 ============
    virtual void PostEditChangeProperty(FPropertyChangedEvent& Event);
    virtual void PostEditChangeChainProperty(FPropertyChangedChainEvent& Event);

    // ============ 世界上下文 ============
    virtual UWorld* GetWorld() const;

    // ============ 网络复制 ============
    virtual bool IsSupportedForNetworking() const;
    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutProps) const;

    // ============ 配置 ============
    void LoadConfig(UClass* ConfigClass = nullptr);
    void SaveConfig();
};
```

## 4.1.7 GetClass / GetOuter / GetName 的实际应用

### 对象路径的构成

```
/Game/Maps/TestMap.TestMap:PersistentLevel.PlayerStart_0
 ^^^^^^^^^^^^^^^^^^^^^    ^^^^^^^^^^      ^^^^^^^^^^^^^
       Package              Level            Actor

对象路径由 Outer 链构成:
  PlayerStart_0.GetOuter()  → PersistentLevel
  PersistentLevel.GetOuter() → TestMap (UWorld)
  TestMap.GetOuter()         → /Game/Maps/TestMap (UPackage)
```

### 代码示例：遍历Outer链

```cpp
void PrintOuterChain(UObject* Obj)
{
    UObject* Current = Obj;
    while (Current)
    {
        UE_LOG(LogTemp, Log, TEXT("  %s [Class: %s]"),
            *Current->GetName(),
            *Current->GetClass()->GetName());
        Current = Current->GetOuter();
    }
}
```

## 4.1.8 全局对象数组 GUObjectArray

所有 `UObject` 实例都注册在全局对象数组 `GUObjectArray` 中：

```cpp
// UObjectArray.h
class FUObjectArray
{
    /** 主对象数组，按 InternalIndex 索引 */
    TUObjectArray ObjObjects;

    /** 空闲索引列表，用于复用已销毁对象的槽位 */
    TArray<int32> ObjAvailableList;

    /** 对象数量统计 */
    TAtomic<int32> ObjCount;
};

// 全局实例
extern FUObjectArray GUObjectArray;
```

GC 遍历对象时不通过链表，而是直接遍历这个数组，因此索引查找效率极高。

## 4.1.9 UObject 的内存布局

```
+0x00  ┌─────────────────────┐
       │     VTable Ptr       │  虚函数表指针（8字节，x64）
+0x08  ├─────────────────────┤
       │   ObjectFlags        │  EObjectFlags (4字节)
+0x0C  ├─────────────────────┤
       │   InternalIndex      │  int32 (4字节)
+0x10  ├─────────────────────┤
       │   ClassPrivate       │  UClass* (8字节)
+0x18  ├─────────────────────┤
       │   NamePrivate        │  FName (8字节)
+0x20  ├─────────────────────┤
       │   OuterPrivate       │  UObject* (8字节)
+0x28  └─────────────────────┘
       │ ... 子类扩展字段 ... │
```

## 4.1.10 关键设计原则

1. **最小化基类大小**：`UObjectBase` 仅保留最核心的5个字段，约40字节
2. **分层职责**：底层存储数据，中层提供查询，顶层提供完整接口
3. **避免多重继承**：UObject 体系是单继承链，接口通过 `UInterface` 模拟
4. **名称全局唯一**：同一 Outer 下不允许存在同名对象
5. **Outer链形成树**：所有UObject形成一棵以UPackage为根的树结构

## 4.1.11 小结

`UObject` 三层体系是整个引擎的地基。理解 `ClassPrivate`（类型信息）、`OuterPrivate`（归属关系）、`NamePrivate`（标识）和 `ObjectFlags`（行为控制）这四个核心字段，是深入理解反射、序列化、GC 等后续章节的前提。
