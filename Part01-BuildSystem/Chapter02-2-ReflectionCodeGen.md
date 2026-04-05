# 第2.2节 反射代码生成流程

> **源码路径**: `Engine/Source/Programs/Shared/EpicGames.UHT/Exporters/CodeGen/`
> **解析器**: `Engine/Source/Programs/Shared/EpicGames.UHT/Parsers/`
> **类型系统**: `Engine/Source/Programs/Shared/EpicGames.UHT/Types/`

---

## 1. UHT 处理的两大阶段

UHT 的工作分为两个主要阶段：**解析阶段**（Parsing）和**代码生成阶段**（Code Generation）。

```
┌────────────────────────────────────────────────────────────────┐
│                UHT 处理流水线                                    │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  阶段 1: 解析 (Parsing)                                        │
│  ┌────────────────────────────────────────┐                    │
│  │  .h 文件 ──> Tokenizer ──> Parser     │                    │
│  │                │                       │                    │
│  │                ▼                       │                    │
│  │  识别宏: UCLASS / USTRUCT / UENUM     │                    │
│  │          UPROPERTY / UFUNCTION        │                    │
│  │                │                       │                    │
│  │                ▼                       │                    │
│  │  构建 UHT 类型树:                      │                    │
│  │    UhtPackage                          │                    │
│  │    └── UhtHeaderFile                   │                    │
│  │        ├── UhtClass                    │                    │
│  │        │   ├── UhtProperty             │                    │
│  │        │   └── UhtFunction             │                    │
│  │        ├── UhtScriptStruct             │                    │
│  │        └── UhtEnum                     │                    │
│  └────────────────────────────────────────┘                    │
│                                                                │
│  阶段 2: 代码生成 (Code Generation)                            │
│  ┌────────────────────────────────────────┐                    │
│  │  UHT 类型树 ──> CodeGenerator         │                    │
│  │                    │                   │                    │
│  │                    ├── .generated.h    │                    │
│  │                    └── .gen.cpp        │                    │
│  └────────────────────────────────────────┘                    │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 2. 解析阶段详解

### 2.1 解析器体系

| 解析器文件 | 职责 |
|-----------|------|
| `UhtHeaderFileParser.cs` | 头文件级别的解析入口，管理 `#if`/`#endif` 预处理指令 |
| `UhtClassParser.cs` | 解析 `UCLASS()` 声明 |
| `UhtInterfaceClassParser.cs` | 解析 `UINTERFACE()` 声明 |
| `UhtScriptStructParser.cs` | 解析 `USTRUCT()` 声明 |
| `UhtEnumParser.cs` | 解析 `UENUM()` 声明 |
| `UhtFunctionParser.cs` | 解析 `UFUNCTION()` 声明 |
| `UhtPropertyParser.cs` | 解析 `UPROPERTY()` 声明，推断属性类型 |
| `UhtSpecifierParser.cs` | 解析宏括号内的 Specifier（如 `BlueprintType`） |

### 2.2 Tokenizer

UHT 使用自定义的 Tokenizer 将 C++ 源码文本分割为 Token 流：

```csharp
// Engine/Source/Programs/Shared/EpicGames.UHT/Tokenizer/
// Token 类型包括：标识符、关键字、数字字面量、字符串字面量、符号等

// 关键的预处理指令识别：
public enum UhtCompilerDirective
{
    None            = 0,
    CPPBlock        = 1 << 0,   // #if CPP
    NotCPPBlock     = 1 << 1,   // #if !CPP
    ZeroBlock       = 1 << 2,   // #if 0
    OneBlock        = 1 << 3,   // #if 1
    WithEditor      = 1 << 4,   // #if WITH_EDITOR
    WithEditorOnlyData = 1 << 5,// #if WITH_EDITORONLY_DATA
    WithHotReload   = 1 << 6,   // #if WITH_HOT_RELOAD
    WithEngine      = 1 << 7,   // #if WITH_ENGINE
    WithCoreUObject = 1 << 8,   // #if WITH_COREUOBJECT
    WithVerseVM     = 1 << 9,   // #if WITH_VERSE_VM
}
```

### 2.3 解析结果枚举

```csharp
// Engine/Source/Programs/Shared/EpicGames.UHT/Parsers/UhtHeaderFileParser.cs
public enum UhtParseResult
{
    Handled,    // 宏已被识别并处理
    Unhandled,  // 宏未被识别（继续尝试其他解析器）
    Invalid,    // 宏无效（报错）
}
```

### 2.4 头文件解析流程

```
UhtHeaderFileParser.Parse(headerFile)
  │
  ├── 逐行扫描 Token 流
  │
  ├── 遇到 UCLASS(...) 标识:
  │    └── UhtClassParser.ParseClass()
  │         ├── 解析 Specifier 列表
  │         ├── 解析类名和父类
  │         ├── 查找 GENERATED_BODY()
  │         ├── 逐成员扫描:
  │         │    ├── UPROPERTY() → UhtPropertyParser
  │         │    └── UFUNCTION() → UhtFunctionParser
  │         └── 构建 UhtClass 对象
  │
  ├── 遇到 USTRUCT(...) 标识:
  │    └── UhtScriptStructParser.ParseStruct()
  │         └── 类似流程，构建 UhtScriptStruct
  │
  ├── 遇到 UENUM(...) 标识:
  │    └── UhtEnumParser.ParseEnum()
  │         └── 解析枚举值和 UMETA 标记
  │
  └── 遇到 #if WITH_EDITOR 等:
       └── 记录编译指令作用域
            (生成的代码需要相同的 #if 包裹)
```

---

## 3. 代码生成阶段详解

### 3.1 代码生成器体系

| 生成器文件 | 输出 | 职责 |
|-----------|------|------|
| `UhtCodeGenerator.cs` | - | 代码生成总控，管理 Singleton 名称 |
| `UhtHeaderCodeGeneratorHFile.cs` | `.generated.h` | 生成头文件中的宏展开代码 |
| `UhtHeaderCodeGeneratorCppFile.cs` | `.gen.cpp` | 生成反射注册的 C++ 实现 |
| `UhtPackageCodeGenerator.cs` | 包级别 `.gen.cpp` | 生成包级别的 Z_Construct 函数 |
| `UhtPackageCodeGeneratorHFile.cs` | 包级别 `.generated.h` | 包级别头文件 |
| `UhtPackageCodeGeneratorCppFile.cs` | 包级别 `.gen.cpp` | 包级别 CPP 文件 |
| `UhtStaticsEmitter.cs` | - | 静态数据表发射（属性偏移等） |
| `UhtMacroCreator.cs` | - | 生成类定义宏 |

### 3.2 Singleton 命名规则

UHT 为每个反射类型生成一个 "Singleton" 函数，用于在引擎启动时注册类型信息：

```csharp
// Engine/Source/Programs/Shared/EpicGames.UHT/Exporters/CodeGen/UhtCodeGenerator.cs
public enum UhtSingletonType
{
    Registered,    // 完全构造的对象 (Z_Construct_UClass_AMyActor)
    Unregistered,  // 部分构造的对象
    ConstInit,     // C++20 constinit 变量
    Statics,       // 包含初始化数据的静态结构体
}
```

对应的 C++ 函数命名模式：

```cpp
// 对于 UCLASS AMyActor，生成以下函数:
UClass* Z_Construct_UClass_AMyActor();         // Registered
UClass* Z_Construct_UClass_AMyActor_NoRegister(); // Unregistered

// 对于 USTRUCT FMyStruct:
UScriptStruct* Z_Construct_UScriptStruct_FMyStruct();

// 对于 UENUM EMyEnum:
UEnum* Z_Construct_UEnum_EMyEnum();

// 对于 UFUNCTION:
UFunction* Z_Construct_UFunction_AMyActor_TakeDamage();
```

---

## 4. .gen.cpp 中的反射注册代码

### 4.1 StaticRegisterNatives

```cpp
// MyActor.gen.cpp (UHT 自动生成)

// 注册 Native 函数表
void AMyActor::StaticRegisterNativesAMyActor()
{
    UClass* Class = AMyActor::StaticClass();
    static const FNameNativePtrPair Funcs[] = {
        { "TakeDamage", &AMyActor::execTakeDamage },
    };
    FNativeFunctionRegistrar::RegisterFunctions(Class, Funcs,
        UE_ARRAY_COUNT(Funcs));
}
```

### 4.2 Z_Construct_UClass 函数

```cpp
// MyActor.gen.cpp (UHT 自动生成)

UClass* Z_Construct_UClass_AMyActor()
{
    if (!Z_Registration_Info_UClass_AMyActor.InnerSingleton)
    {
        UECodeGen_Private::ConstructUClass(
            Z_Registration_Info_UClass_AMyActor.InnerSingleton,
            Z_Construct_UClass_AMyActor_Statics::ClassParams);
    }
    return Z_Registration_Info_UClass_AMyActor.InnerSingleton;
}

// 静态参数结构体
struct Z_Construct_UClass_AMyActor_Statics
{
    static const UECodeGen_Private::FFloatPropertyParams NewProp_Health;
    static const UECodeGen_Private::FObjectPropertyParams NewProp_RootComp;
    static const UECodeGen_Private::FPropertyParamsBase* const PropPointers[];
    static const UECodeGen_Private::FFunctionParams FuncParams[];
    static const UECodeGen_Private::FClassParams ClassParams;
};
```

### 4.3 属性描述参数

```cpp
// UHT 为每个 UPROPERTY 生成属性描述:
const UECodeGen_Private::FFloatPropertyParams
    Z_Construct_UClass_AMyActor_Statics::NewProp_Health = {
    "Health",                           // 属性名
    nullptr,                            // RepNotifyFunc
    (EPropertyFlags)0x0010000000000001, // PropertyFlags
    UECodeGen_Private::EPropertyGenFlags::Float,
    RF_Public|RF_Transient|RF_MarkAsNative,
    nullptr, nullptr,
    1,                                  // ArrayDim
    STRUCT_OFFSET(AMyActor, Health),    // 内存偏移
    0,
    METADATA_PARAMS(...)                // 元数据 (Category, ClampMin 等)
};
```

---

## 5. 反射数据注册到引擎的流程

```
┌─────────────────────────────────────────────────────────────┐
│              反射数据注册时序 (引擎启动时)                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 模块 DLL 加载                                          │
│     └── 静态初始化: FRegisterCompiledInInfo 注册表          │
│                                                             │
│  2. CoreUObject 模块初始化                                  │
│     └── ProcessNewlyLoadedUObjects()                        │
│                                                             │
│  3. 对每个注册项调用 Z_Construct_UClass_*()                 │
│     ├── 创建 UClass 对象                                    │
│     ├── 填充属性列表 (UProperty 链表)                       │
│     ├── 填充函数列表 (UFunction 链表)                       │
│     ├── 设置 ClassFlags                                     │
│     └── 注册到全局 UClass 表                                │
│                                                             │
│  4. 完成后所有反射信息可通过以下方式查询:                     │
│     ├── UClass::FindField()                                 │
│     ├── UObject::StaticClass()                              │
│     ├── FindObject<UClass>()                                │
│     └── TFieldIterator<FProperty>                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.1 自动注册宏

在 `.gen.cpp` 的末尾，UHT 生成静态注册结构：

```cpp
// MyActor.gen.cpp 底部
struct Z_CompiledInDeferFile_FID_MyActor_h_Statics
{
    static const FClassRegisterCompiledInInfo ClassInfo[];
};

const FClassRegisterCompiledInInfo
    Z_CompiledInDeferFile_FID_MyActor_h_Statics::ClassInfo[] = {
    { Z_Construct_UClass_AMyActor,
      AMyActor::StaticClass,
      TEXT("AMyActor"),
      &Z_Registration_Info_UClass_AMyActor,
      CONSTRUCT_RELOAD_VERSION_INFO(...) },
};

// 静态全局变量，在 DLL 加载时触发注册
static FRegisterCompiledInInfo
    Z_CompiledInDeferFile_FID_MyActor_h(
        TEXT("/Script/MyGame"),
        Z_CompiledInDeferFile_FID_MyActor_h_Statics::ClassInfo,
        UE_ARRAY_COUNT(...),
        nullptr, 0,   // ScriptStructInfo
        nullptr, 0);  // EnumInfo
```

---

## 6. 跨模块引用处理

当一个模块引用另一个模块定义的 UClass 时，UHT 生成特殊的跨模块链接代码：

```csharp
// Engine/Source/Programs/Shared/EpicGames.UHT/Exporters/CodeGen/UhtCodeGenerator.cs
public interface IUhtObjectLinker : IUhtSingletonNameProvider
{
    // 判断引用是否跨模块
    public bool IsCrossModuleRef(UhtObject obj);

    // 获取跨模块引用的模块索引
    public int GetModuleIndex(UhtModule otherModule);
}
```

跨模块引用使用编码指针（Encoded Pointer），在运行时通过 fixup 解析：

```cpp
// 同模块内引用: 直接指针
&Z_Construct_UClass_AMyActor

// 跨模块引用: 编码指针 (运行时 fixup)
UE_GCREF(ModuleIndex, ObjectIndex)
```

---

## 7. 关键源文件索引

| 文件路径 | 阶段 | 职责 |
|---------|------|------|
| `Parsers/UhtHeaderFileParser.cs` | 解析 | 头文件解析入口 |
| `Parsers/UhtClassParser.cs` | 解析 | UCLASS 解析 |
| `Parsers/UhtFunctionParser.cs` | 解析 | UFUNCTION 解析 |
| `Parsers/UhtPropertyParser.cs` | 解析 | UPROPERTY 解析，类型推断 |
| `Parsers/UhtSpecifierParser.cs` | 解析 | Specifier 解析 |
| `Types/UhtClass.cs` | 类型 | UhtClass 定义 |
| `Types/UhtFunction.cs` | 类型 | UhtFunction 定义 |
| `Types/UhtProperty.cs` | 类型 | UhtProperty 定义 |
| `Exporters/CodeGen/UhtCodeGenerator.cs` | 生成 | 代码生成总控 |
| `Exporters/CodeGen/UhtHeaderCodeGeneratorHFile.cs` | 生成 | .generated.h 输出 |
| `Exporters/CodeGen/UhtHeaderCodeGeneratorCppFile.cs` | 生成 | .gen.cpp 输出 |
| `Exporters/CodeGen/UhtPackageCodeGenerator.cs` | 生成 | 包级别代码生成 |
| `Exporters/CodeGen/UhtStaticsEmitter.cs` | 生成 | 静态数据表生成 |
| `Exporters/CodeGen/UhtMacroCreator.cs` | 生成 | 宏定义生成 |
| `Tables/` | 表格 | Specifier 和关键字查找表 |
