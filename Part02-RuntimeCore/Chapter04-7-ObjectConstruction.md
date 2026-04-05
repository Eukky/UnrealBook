# 第4.7节 对象构造：NewObject、StaticConstructObject_Internal

> **源码路径**：`Engine/Source/Runtime/CoreUObject/Private/UObject/UObjectGlobals.cpp`
> **辅助文件**：`UObjectGlobals.h`、`Obj.cpp`

## 4.7.1 概述

UE5 中创建 `UObject` 实例不能使用 C++ 的 `new` 操作符，而必须通过引擎提供的工厂函数。最常用的是 `NewObject<T>()`，它是 `StaticConstructObject_Internal()` 的模板包装。

## 4.7.2 NewObject 模板函数

```cpp
// UObjectGlobals.h
template<class T>
T* NewObject(
    UObject* Outer = (UObject*)GetTransientPackage(),
    FName Name = NAME_None,
    EObjectFlags Flags = RF_NoFlags,
    UObject* Template = nullptr,
    bool bCopyTransientsFromClassDefaults = false,
    FObjectInstancingGraph* InInstanceGraph = nullptr
)
{
    // 编译期检查：T必须继承自UObject
    static_assert(std::is_base_of<UObject, T>::value, "T must derive from UObject");

    // 委托给内部实现
    return static_cast<T*>(StaticConstructObject_Internal(
        FStaticConstructObjectParameters(T::StaticClass())
        .WithOuter(Outer)
        .WithName(Name)
        .WithSetFlags(Flags)
        .WithTemplate(Template)
    ));
}
```

### 常见用法

```cpp
// 最简形式：创建到 Transient Package
UMyObject* Obj = NewObject<UMyObject>();

// 指定 Outer
UMyObject* Obj = NewObject<UMyObject>(this);  // this作为Outer

// 指定 Outer 和 Name
UMyObject* Obj = NewObject<UMyObject>(this, TEXT("MySubObject"));

// 指定标志
UMyObject* Obj = NewObject<UMyObject>(this, NAME_None, RF_Transient);

// 使用模板对象（从模板复制属性值）
UMyObject* Obj = NewObject<UMyObject>(this, NAME_None, RF_NoFlags, TemplateObj);

// 指定具体的蓝图类
UMyObject* Obj = NewObject<UMyObject>(this, BlueprintClass);
```

## 4.7.3 StaticConstructObject_Internal 完整流程

```cpp
UObject* StaticConstructObject_Internal(const FStaticConstructObjectParameters& Params)
{
    UClass*       InClass    = Params.Class;
    UObject*      InOuter    = Params.Outer;
    FName         InName     = Params.Name;
    EObjectFlags  InFlags    = Params.SetFlags;
    UObject*      InTemplate = Params.Template;
    // ...
}
```

### 流程分解

```
StaticConstructObject_Internal(Params)
│
├── 1. 参数验证
│     ├── InClass != nullptr
│     ├── !InClass->HasAnyClassFlags(CLASS_Abstract)  // 不能实例化抽象类
│     └── InOuter合法性检查
│
├── 2. 名称处理
│     ├── 如果 InName == NAME_None
│     │     生成唯一名称: MakeUniqueObjectName(Outer, Class)
│     └── 如果 InName 已存在于同一Outer下
│           重命名旧对象 或 报错
│
├── 3. 内存分配
│     StaticAllocateObject(InClass, InOuter, InName, InFlags)
│     │
│     ├── 计算所需内存大小
│     │   TotalSize = InClass->GetPropertiesSize() + InClass->GetMinAlignment()
│     │
│     ├── 从 FUObjectAllocator 分配内存
│     │   Result = (UObject*)FMemory::Malloc(TotalSize, Alignment)
│     │
│     ├── 初始化 UObjectBase 字段
│     │   Result->ClassPrivate  = InClass
│     │   Result->OuterPrivate  = InOuter
│     │   Result->NamePrivate   = InName
│     │   Result->ObjectFlags   = InFlags
│     │
│     └── 注册到 GUObjectArray
│         Result->InternalIndex = GUObjectArray.AllocateUObjectIndex(Result)
│
├── 4. 构造对象
│     FObjectInitializer ObjectInitializer(Result, InTemplate, ...);
│     │
│     ├── 调用类的构造函数
│     │   (*InClass->ClassConstructor)(ObjectInitializer)
│     │   // 这最终调用 T::T(const FObjectInitializer&)
│     │   // 或 T::T() (如果使用了默认构造)
│     │
│     └── ~FObjectInitializer() 析构时
│           完成子对象注册和属性初始化
│
├── 5. 从模板复制属性（如果提供了Template）
│     if (InTemplate && InTemplate != CDO)
│     {
│         UEngine::CopyPropertiesForUnrelatedObjects(InTemplate, Result);
│     }
│
└── 6. 返回构造好的对象
      return Result;
```

## 4.7.4 内存分配详解

```
StaticAllocateObject 分配的内存布局:

低地址 ────────────────────────────────────── 高地址
┌──────────┬───────────────┬──────────────────┐
│  对齐填充  │  UObjectBase  │  子类属性数据      │
│  (可选)   │  字段区域      │  (UPROPERTY等)    │
└──────────┴───────────────┴──────────────────┘
           ▲
           └── 返回的指针位置

大小计算:
  PropertiesSize = UClass::GetPropertiesSize()
  // 包含了从UObjectBase到最终子类的所有字段
  // 由UHT在编译时通过 sizeof(T) 确定
```

## 4.7.5 构造函数中的组件创建

`NewObject` 创建对象后，构造函数内通常会创建默认子组件：

```cpp
AMyCharacter::AMyCharacter()
{
    // CreateDefaultSubobject 只能在构造函数中调用
    // 它使用 FObjectInitializer 来注册子对象
    CapsuleComp = CreateDefaultSubobject<UCapsuleComponent>(TEXT("Capsule"));
    SetRootComponent(CapsuleComp);

    MeshComp = CreateDefaultSubobject<USkeletalMeshComponent>(TEXT("Mesh"));
    MeshComp->SetupAttachment(CapsuleComp);

    MovementComp = CreateDefaultSubobject<UCharacterMovementComponent>(TEXT("Movement"));
}
```

### CreateDefaultSubobject 的底层

```cpp
template<class TReturnType>
TReturnType* CreateDefaultSubobject(FName SubobjectName, bool bTransient = false)
{
    // 委托给 FObjectInitializer
    UObject* Ret = FObjectInitializer::Get().CreateDefaultSubobject(
        this, SubobjectName, TReturnType::StaticClass(),
        TReturnType::StaticClass(), /*bIsRequired=*/true,
        bTransient);
    return static_cast<TReturnType*>(Ret);
}
```

## 4.7.6 SpawnActor 与 NewObject 的关系

`SpawnActor` 是专门用于创建 `AActor` 的高层 API：

```
UWorld::SpawnActor<T>(Class, Transform, Params)
  │
  ├── NewObject<T>(Level, Class, Name, Flags)
  │     创建Actor对象（此时Actor尚未在世界中）
  │
  ├── Actor->PostSpawnInitialize(Transform, ...)
  │     ├── 设置位置和旋转
  │     ├── RegisterAllComponents()
  │     ├── PostActorCreated() / PostLoad()
  │     └── 根据配置调用 BeginPlay()
  │
  └── 返回 Actor 指针
```

### 为什么Actor不能直接用NewObject

```cpp
// ❌ 这样创建的Actor不会在World中注册
AActor* Actor = NewObject<AActor>(GetWorld());
// Actor没有Transform、没有注册组件、没有BeginPlay

// ✅ 必须使用SpawnActor
AActor* Actor = GetWorld()->SpawnActor<AMyActor>(SpawnLocation, SpawnRotation);
```

## 4.7.7 对象名称唯一性

同一 Outer 下不允许存在同名同类型对象：

```cpp
FName MakeUniqueObjectName(UObject* Outer, UClass* Class, FName BaseName)
{
    // 检查 BaseName 是否已存在
    if (StaticFindObjectFast(Class, Outer, BaseName))
    {
        // 已存在，追加数字后缀
        // BaseName_0, BaseName_1, BaseName_2, ...
        int32 Suffix = 0;
        FName TestName;
        do
        {
            TestName = FName(BaseName, ++Suffix);
        }
        while (StaticFindObjectFast(Class, Outer, TestName));

        return TestName;
    }
    return BaseName;
}
```

## 4.7.8 构造参数对象 FStaticConstructObjectParameters

UE5 使用参数对象模式来传递构造参数：

```cpp
struct FStaticConstructObjectParameters
{
    UClass*          Class;
    UObject*         Outer = nullptr;
    FName            Name = NAME_None;
    EObjectFlags     SetFlags = RF_NoFlags;
    EObjectFlags     ClearFlags = RF_NoFlags;
    UObject*         Template = nullptr;
    bool             bCopyTransientsFromClassDefaults = false;
    FObjectInstancingGraph* InstanceGraph = nullptr;
    UPackage*        ExternalPackage = nullptr;

    // Builder 模式方法
    FStaticConstructObjectParameters& WithOuter(UObject* InOuter);
    FStaticConstructObjectParameters& WithName(FName InName);
    FStaticConstructObjectParameters& WithSetFlags(EObjectFlags InFlags);
    FStaticConstructObjectParameters& WithTemplate(UObject* InTemplate);
};
```

## 4.7.9 对象创建的线程安全

```
NewObject / StaticConstructObject_Internal
  │
  ├── 内存分配：线程安全（FMemory::Malloc 内部有锁）
  │
  ├── GUObjectArray 注册：需要锁
  │   FUObjectArray::AllocateUObjectIndex 使用 FScopeLock
  │
  ├── 对象哈希表注册：需要锁
  │   HashObject() 使用 FObjectHashTableLock
  │
  └── 构造函数调用：用户代码，不保证线程安全

结论：NewObject 本身可以从非游戏线程调用，
但构造函数中的操作可能不是线程安全的。
一般建议在游戏线程中创建UObject。
```

## 4.7.10 小结

`NewObject<T>()` 是创建 UObject 实例的标准入口，底层通过 `StaticConstructObject_Internal` 完成内存分配、字段初始化、构造函数调用和全局注册。Actor 必须使用 `SpawnActor` 以确保正确的世界注册和生命周期管理。`CreateDefaultSubobject` 用于在构造函数中创建组件子对象，与 `FObjectInitializer` 紧密配合（详见4.8节）。
