# 第4.2节 反射系统：UClass、FProperty、UFunction

> **源码路径**：`Engine/Source/Runtime/CoreUObject/Public/UObject/Class.h`
> **辅助文件**：`UnrealType.h`、`Field.h`、`Script.h`

## 4.2.1 概述

反射 (Reflection) 是 UE5 对象系统的核心能力之一。它允许引擎在运行时查询类的结构信息——包括有哪些属性、什么类型、有哪些函数、参数签名是什么。反射系统支撑着以下功能：

- 编辑器属性面板自动生成
- 蓝图可视化脚本
- 序列化与反序列化
- 网络复制
- GC 引用追踪

## 4.2.2 反射类型层级总览

```
UField (已废弃，UE5逐步移除)
├── UStruct
│   ├── UClass              // C++类 / 蓝图类的元信息
│   ├── UScriptStruct       // USTRUCT() 结构体的元信息
│   └── UFunction           // UFUNCTION() 函数的元信息
│       └── UDelegateFunction
├── UEnum                   // UENUM() 枚举的元信息
└── UProperty (已废弃)      // UE4遗留，UE5中由FProperty替代

FField                       // UE5新基类（非UObject派生）
└── FProperty               // 属性描述（轻量级，不参与GC）
    ├── FBoolProperty
    ├── FIntProperty
    ├── FFloatProperty
    ├── FStrProperty
    ├── FNameProperty
    ├── FTextProperty
    ├── FObjectProperty
    ├── FClassProperty
    ├── FStructProperty
    ├── FArrayProperty
    ├── FMapProperty
    ├── FSetProperty
    ├── FSoftObjectProperty
    ├── FDelegateProperty
    ├── FMulticastDelegateProperty
    ├── FEnumProperty
    └── FInterfaceProperty
```

## 4.2.3 UStruct：结构化类型的公共基类

`UStruct` 是 `UClass`、`UScriptStruct`、`UFunction` 的公共基类：

```cpp
// Class.h
class UStruct : public UField
{
protected:
    /** 父结构体（对应C++继承关系） */
    UStruct*        SuperStruct;

    /** 属性链表头 (FProperty链) */
    FField*         ChildProperties;

    /** 子函数/子字段链表头 (UField链，逐步废弃) */
    UField*         Children;

    /** 该结构体实例所需的内存大小 */
    int32           PropertiesSize;

    /** 最小对齐要求 */
    int32           MinAlignment;

    /** 脚本字节码（仅UFunction使用） */
    TArray<uint8>   Script;

    /** 用于链接属性的辅助数据 */
    FProperty*      PropertyLink;

    /** 引用属性链（仅包含含UObject引用的属性，GC遍历用） */
    FProperty*      RefLink;

    /** 析构链（需要析构的属性） */
    FProperty*      DestructorLink;
};
```

### 关键链表结构

```
UStruct
  │
  ├── ChildProperties ──→ FProperty_A ──→ FProperty_B ──→ FProperty_C ──→ nullptr
  │                        (Next)          (Next)          (Next)
  │
  ├── PropertyLink ────→ 按偏移排序的属性链（含继承属性）
  │
  └── RefLink ─────────→ 仅包含UObject*引用的属性链（GC用）
```

## 4.2.4 UClass：类的完整描述

`UClass` 是最重要的反射类型，每个 `UCLASS()` 标记的C++类都对应一个 `UClass` 实例：

```cpp
class UClass : public UStruct
{
public:
    /** 类构造函数指针 */
    ClassConstructorType ClassConstructor;

    /** VTable辅助函数 */
    ClassVTableHelperCtorCallerType ClassVTableHelperCtorCaller;

    /** 类默认对象 (CDO) */
    UObject* ClassDefaultObject;

    /** 该类实现的接口列表 */
    TArray<FImplementedInterface> Interfaces;

    /** 类标志 (CLASS_Abstract, CLASS_Config 等) */
    EClassFlags ClassFlags;

    /** 类内部的EClassCastFlags（快速类型判断用） */
    EClassCastFlags ClassCastFlags;

    /** 配置文件名（UCLASS(Config=Game) 对应 "Game"） */
    FName ClassConfigName;

    /** 该类的 UFUNCTION 映射表 (FName → UFunction*) */
    TMap<FName, UFunction*> FuncMap;

    // 关键方法
    UObject* GetDefaultObject() const;
    bool IsChildOf(const UClass* SomeBase) const;
    UFunction* FindFunctionByName(FName Name) const;

    /** 通过类名获取UClass实例 */
    static UClass* FindCommonBase(const UClass* A, const UClass* B);
};
```

### UClass 的创建时机

```
引擎启动
  │
  ├── 静态初始化阶段
  │     IMPLEMENT_CLASS 宏注册 C++ 类的 UClass
  │     Z_Construct_UClass_XXX() 函数被调用
  │
  ├── CoreUObject 模块加载
  │     ProcessNewlyLoadedUObjects() 处理注册队列
  │     UClass::CreateDefaultObject() 创建 CDO
  │
  └── 蓝图加载
        FLinkerLoad 反序列化 UBlueprintGeneratedClass
```

## 4.2.5 FProperty：属性描述（UE5新体系）

UE5 中 `FProperty` 替代了 UE4 的 `UProperty`。关键区别：**FProperty 不继承自 UObject**，因此不参与GC，内存开销更小。

```cpp
// Field.h / UnrealType.h
class FProperty : public FField
{
protected:
    /** 属性在结构体中的字节偏移量 */
    int32   Offset_Internal;

    /** 属性大小（字节） */
    int32   ElementSize;

    /** 属性标志 (CPF_Edit, CPF_BlueprintVisible 等) */
    EPropertyFlags PropertyFlags;

    /** 属性的 ArrayDim（静态数组维度，通常为1） */
    int32   ArrayDim;

    /** 用于网络复制的 RepIndex */
    uint16  RepIndex;

public:
    // 关键方法
    void* ContainerPtrToValuePtr(void* Container, int32 Index = 0) const;
    void CopyCompleteValue(void* Dest, const void* Src) const;
    bool Identical(const void* A, const void* B, uint32 PortFlags = 0) const;
    void SerializeItem(FArchive& Ar, void* Value) const;
    void ExportText(FString& ValueStr, const void* Data, ...) const;
    void ImportText(const TCHAR* Buffer, void* Data, ...) const;
};
```

### 偏移量与内存布局

```cpp
// 对于以下类:
UCLASS()
class AMyActor : public AActor
{
    UPROPERTY()
    int32 Health;        // Offset = AActor::Size + 0

    UPROPERTY()
    float Speed;         // Offset = AActor::Size + 4

    UPROPERTY()
    FString Name;        // Offset = AActor::Size + 8
};

// 运行时通过 FProperty 访问属性值:
FProperty* HealthProp = AMyActor::StaticClass()->FindPropertyByName("Health");
int32* HealthPtr = HealthProp->ContainerPtrToValuePtr<int32>(MyActorInstance);
*HealthPtr = 100;  // 等价于 MyActorInstance->Health = 100;
```

## 4.2.6 常见 FProperty 子类

| FProperty 子类 | 对应 C++ 类型 | 说明 |
|----------------|---------------|------|
| `FBoolProperty` | `bool` | 使用位域存储，特殊处理 |
| `FIntProperty` | `int32` | 32位有符号整数 |
| `FInt64Property` | `int64` | 64位有符号整数 |
| `FFloatProperty` | `float` | 单精度浮点 |
| `FDoubleProperty` | `double` | 双精度浮点 |
| `FStrProperty` | `FString` | 动态字符串 |
| `FNameProperty` | `FName` | 名称（哈希表存储） |
| `FTextProperty` | `FText` | 可本地化文本 |
| `FObjectProperty` | `UObject*` | 强引用（GC追踪） |
| `FSoftObjectProperty` | `FSoftObjectPtr` | 软引用（路径存储） |
| `FWeakObjectProperty` | `TWeakObjectPtr` | 弱引用 |
| `FClassProperty` | `TSubclassOf<>` | 类引用 |
| `FStructProperty` | 自定义USTRUCT | 内嵌结构体 |
| `FArrayProperty` | `TArray<>` | 动态数组 |
| `FMapProperty` | `TMap<>` | 哈希映射 |
| `FSetProperty` | `TSet<>` | 哈希集合 |
| `FDelegateProperty` | `FScriptDelegate` | 单播委托 |
| `FMulticastDelegateProperty` | `FMulticastScriptDelegate` | 多播委托 |
| `FEnumProperty` | `UENUM()` | 枚举属性 |
| `FInterfaceProperty` | `TScriptInterface<>` | 接口引用 |

## 4.2.7 UFunction：函数描述

```cpp
class UFunction : public UStruct
{
public:
    /** 函数标志 (FUNC_Native, FUNC_BlueprintCallable 等) */
    EFunctionFlags FunctionFlags;

    /** 参数总大小 */
    uint16 ParmsSize;

    /** 返回值在参数块中的偏移量 */
    uint16 ReturnValueOffset;

    /** RPC ID（用于网络复制） */
    uint16 RPCId;

    /** C++原生函数指针 */
    FNativeFuncPtr Func;

    // 关键方法
    bool HasAnyFunctionFlags(EFunctionFlags FlagsToCheck) const;
    FProperty* GetReturnProperty() const;
};
```

### UFunction 的参数属性

UFunction 的参数通过其 ChildProperties 链中的 FProperty 来描述：

```
UFunction "MyFunc"
  │
  ├── FProperty "Param1" (CPF_Parm)
  ├── FProperty "Param2" (CPF_Parm)
  └── FProperty "ReturnValue" (CPF_Parm | CPF_OutParm | CPF_ReturnParm)
```

## 4.2.8 反射数据的生成：UHT (Unreal Header Tool)

反射信息不是手动创建的，而是由 **Unreal Header Tool (UHT)** 在编译前自动生成：

```
MyClass.h                    UHT解析
  │  UCLASS()                  │
  │  UPROPERTY()               │
  │  UFUNCTION()               ▼
  │                    MyClass.generated.h
  │                    MyClass.gen.cpp
  │
  │  包含以下内容:
  │  ├── Z_Construct_UClass_AMyClass()
  │  ├── 属性注册代码（FProperty 创建）
  │  ├── 函数注册代码（UFunction 创建）
  │  └── IMPLEMENT_CLASS 宏展开
```

### 生成代码示例

```cpp
// MyClass.gen.cpp (UHT自动生成)
UClass* Z_Construct_UClass_AMyClass()
{
    static UClass* OuterClass = nullptr;
    if (!OuterClass)
    {
        // 注册父类
        Z_Construct_UClass_AActor();

        // 创建 UClass
        OuterClass = AMyClass::StaticClass();

        // 注册属性
        auto* HealthProp = new FIntProperty(OuterClass, "Health", RF_Public);
        HealthProp->SetPropertyFlags(CPF_BlueprintVisible);
        HealthProp->SetOffset_Internal(offsetof(AMyClass, Health));

        // 注册函数
        // ...

        // 链接
        OuterClass->StaticLink();
    }
    return OuterClass;
}
```

## 4.2.9 属性遍历实战

```cpp
// 遍历一个类的所有属性
void PrintClassProperties(UClass* Class)
{
    for (TFieldIterator<FProperty> It(Class); It; ++It)
    {
        FProperty* Prop = *It;
        UE_LOG(LogTemp, Log, TEXT("  Property: %s, Type: %s, Offset: %d, Size: %d"),
            *Prop->GetName(),
            *Prop->GetCPPType(),
            Prop->GetOffset_ReplaceWith_ContainerPtrToValuePtr(),
            Prop->GetSize());
    }
}

// 遍历一个类的所有函数
void PrintClassFunctions(UClass* Class)
{
    for (TFieldIterator<UFunction> It(Class); It; ++It)
    {
        UFunction* Func = *It;
        UE_LOG(LogTemp, Log, TEXT("  Function: %s, Flags: 0x%08X, ParmsSize: %d"),
            *Func->GetName(),
            (uint32)Func->FunctionFlags,
            Func->ParmsSize);
    }
}
```

## 4.2.10 StaticClass() 与 类型判断

每个 `UCLASS` 标记的类都拥有一个静态方法 `StaticClass()`，返回其对应的 `UClass*`：

```cpp
// 类型判断
if (MyObject->IsA<ACharacter>())
{
    ACharacter* Char = Cast<ACharacter>(MyObject);
}

// Cast<T> 的内部实现（简化）
template<typename To, typename From>
To* Cast(From* Obj)
{
    return Obj && Obj->IsA(To::StaticClass())
        ? static_cast<To*>(Obj)
        : nullptr;
}
```

## 4.2.11 小结

反射系统为 UE5 提供了"自描述"的能力。`UClass` 描述类型、`FProperty` 描述属性、`UFunction` 描述函数，三者共同构成完整的运行时类型信息。UHT 在编译前生成这些元数据的注册代码，使得 C++ 的编译期类型信息得以在运行时被查询和操作。
