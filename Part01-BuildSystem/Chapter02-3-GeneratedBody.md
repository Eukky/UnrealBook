# 第2.3节 GENERATED_BODY() 宏展开分析

> **源码路径**: `Engine/Source/Runtime/CoreUObject/Public/UObject/ObjectMacros.h`
> **UHT 生成代码**: `Intermediate/Build/Win64/UnrealEditor/Inc/<Module>/*.generated.h`

---

## 1. GENERATED_BODY 宏概述

`GENERATED_BODY()` 是 UE5 的核心宏之一，每个 UCLASS / USTRUCT 声明中都必须包含。它在预处理阶段被展开为由 UHT 生成的类元数据声明代码。

```cpp
// 开发者在头文件中写：
UCLASS()
class MYGAME_API AMyActor : public AActor
{
    GENERATED_BODY()  // ← 这一行被展开为大量生成代码
public:
    // 用户代码 ...
};
```

---

## 2. GENERATED_BODY vs GENERATED_UCLASS_BODY

UE5 提供了两个版本的宏，差异如下：

| 特性 | `GENERATED_BODY()` | `GENERATED_UCLASS_BODY()` (旧版) |
|------|-------------------|----------------------------------|
| 构造函数访问级别 | 保持当前访问级别 | 强制设为 `public` |
| 拷贝构造/赋值 | 声明为 `delete` | 声明为 `delete` |
| 推荐使用 | UE 4.17+ | UE 4.17 之前 |
| 用户控制访问级别 | 是 | 否（宏内部切换到 public） |

```cpp
// 引擎源码中的宏定义简化版 (ObjectMacros.h)

// 旧版宏 - 会将后续成员设为 public
#define GENERATED_UCLASS_BODY() \
    GENERATED_BODY_LEGACY()     \
public:

// 新版宏 - 不改变访问级别
#define GENERATED_BODY() \
    GENERATED_BODY_IMPL()
```

**结论**：所有新代码应使用 `GENERATED_BODY()`，`GENERATED_UCLASS_BODY()` 仅用于向后兼容。

---

## 3. GENERATED_BODY() 展开后的实际代码

假设有以下用户代码：

```cpp
UCLASS(BlueprintType)
class MYGAME_API AMyActor : public AActor
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere)
    float Health;

    UFUNCTION(BlueprintCallable)
    void TakeDamage(float Amount);
};
```

`GENERATED_BODY()` 实际展开为（简化表示）：

```cpp
// ===== GENERATED_BODY() 展开内容 (简化) =====

// 1. 禁止拷贝
private:
    AMyActor& operator=(const AMyActor&) = delete;
    AMyActor(const AMyActor&) = delete;

// 2. 友元声明 - 允许 UHT 生成代码访问私有成员
    friend struct Z_Construct_UClass_AMyActor_Statics;

public:
    // 3. Super / ThisClass typedef
    typedef AActor Super;
    typedef AMyActor ThisClass;

    // 4. StaticClass() - 返回此类的 UClass 对象
    MYGAME_API static UClass* StaticClass();

    // 5. StaticPackage() - 返回此类所在的包名
    static const TCHAR* StaticPackage();

    // 6. StaticClassCastFlags() - 用于快速类型转换
    static EClassCastFlags StaticClassCastFlags();

    // 7. 私有的 StaticRegisterNatives 函数
    static void StaticRegisterNativesAMyActor();

    // 8. 构造函数声明
    //    根据 UHT 检测到的构造函数类型生成
    //    默认生成 FObjectInitializer 版本
    AMyActor(const FObjectInitializer& ObjectInitializer = FObjectInitializer::Get());

    // 9. DECLARE_SERIALIZER - 序列化支持
    DECLARE_SERIALIZER(AMyActor)

    // 10. 热重载 ID (用于 Hot Reload / Live Coding)
    DECLARE_VTABLE_PTR_HELPER_CTOR(MYGAME_API, AMyActor);
    DEFINE_VTABLE_PTR_HELPER_CTOR_CALLER(AMyActor);

    // 11. UFUNCTION 的 exec 声明
    DECLARE_FUNCTION(execTakeDamage);

// 恢复之前的访问级别
// (GENERATED_BODY 不改变访问级别，GENERATED_UCLASS_BODY 会设为 public)
```

---

## 4. 各展开部分详解

### 4.1 Super 与 ThisClass

```cpp
typedef AActor Super;       // 用于在子类中通过 Super:: 调用父类方法
typedef AMyActor ThisClass; // 用于类型安全的自引用
```

这使得以下用法成为可能：

```cpp
void AMyActor::BeginPlay()
{
    Super::BeginPlay();  // 等价于 AActor::BeginPlay()
}
```

### 4.2 StaticClass()

```cpp
// UHT 在 .gen.cpp 中生成 StaticClass 的实现:
UClass* AMyActor::StaticClass()
{
    return GetPrivateStaticClass();
}

// GetPrivateStaticClass 由 IMPLEMENT_CLASS 宏生成，
// 最终调用 GetPrivateStaticClassBody() 模板函数:
// 这个函数在首次调用时创建 UClass 对象，后续直接返回缓存
```

`StaticClass()` 是 UE5 反射系统最核心的接口之一，几乎所有运行时类型操作都依赖它：

```cpp
// 使用示例
UClass* MyClass = AMyActor::StaticClass();
bool bIsActor = SomeObject->IsA(AMyActor::StaticClass());
AMyActor* Actor = NewObject<AMyActor>(World, AMyActor::StaticClass());
```

### 4.3 exec 函数（Thunk Functions）

对每个 `UFUNCTION`，UHT 生成一个 `exec` thunk 函数，用于蓝图虚拟机调用 C++ 函数：

```cpp
// DECLARE_FUNCTION 展开为:
void AMyActor::execTakeDamage(UObject* Context, FFrame& Stack, RESULT_DECL)
{
    // 从蓝图虚拟机栈中读取参数
    P_GET_PROPERTY(FFloatProperty, Amount);
    P_FINISH;  // 结束参数读取

    // 调用实际的 C++ 函数
    P_NATIVE_BEGIN;
    AMyActor* This = (AMyActor*)Context;
    This->TakeDamage(Amount);
    P_NATIVE_END;
}
```

### 4.4 构造函数类型

UHT 根据检测到的构造函数签名生成对应的声明：

```cpp
// UhtClassExportFlags 中检测到的构造函数类型:

// 1. 默认构造函数 (HasDefaultConstructor)
AMyActor();

// 2. ObjectInitializer 构造函数 (HasObjectInitializerConstructor)
//    这是最常见的形式
AMyActor(const FObjectInitializer& ObjectInitializer);

// 3. 自定义构造函数 (HasCustomConstructor)
//    开发者显式声明了构造函数，UHT 不再自动生成

// 4. VTableHelper 构造函数 (HasCustomVTableHelperConstructor)
//    用于热重载时的虚表修复
```

```csharp
// UHT 源码中的检测逻辑
// Engine/Source/Programs/Shared/EpicGames.UHT/Types/UhtClass.cs
[Flags]
public enum UhtClassExportFlags : int
{
    HasCustomConstructor             = 1 << 2,
    HasDefaultConstructor            = 1 << 3,
    HasObjectInitializerConstructor  = 1 << 4,
    HasCustomVTableHelperConstructor = 1 << 5,
    HasConstructor                   = 1 << 6,
}
```

---

## 5. USTRUCT 的 GENERATED_BODY

结构体的 `GENERATED_BODY()` 展开更简单：

```cpp
USTRUCT(BlueprintType)
struct FMyStruct
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    int32 Value;
};

// 展开为 (简化):
// 1. 友元声明
friend struct Z_Construct_UScriptStruct_FMyStruct_Statics;

// 2. StaticStruct()
static UScriptStruct* StaticStruct();

// 3. Super typedef (如果有父结构体)
typedef FMyParentStruct Super;  // 仅当继承自其他 USTRUCT 时

// 注意: USTRUCT 不生成 exec 函数、不生成构造函数声明
```

---

## 6. CustomThunk 函数

对于标记了 `CustomThunk` specifier 的 UFUNCTION，UHT **不会**自动生成 exec thunk：

```cpp
UFUNCTION(BlueprintCallable, CustomThunk,
          meta=(CustomStructureParam="Value"))
void GenericFunction(const int32& Value);

// 开发者需要手动编写 thunk:
DECLARE_FUNCTION(execGenericFunction)
{
    // 从栈中手动读取泛型参数
    Stack.MostRecentPropertyAddress = nullptr;
    Stack.StepCompiledIn<FStructProperty>(nullptr);

    void* ValuePtr = Stack.MostRecentPropertyAddress;
    FStructProperty* ValueProp = CastField<FStructProperty>(
        Stack.MostRecentProperty);

    P_FINISH;
    // 自定义处理...
}
```

这常用于需要处理泛型类型的蓝图节点（如 `Set Members in Struct`）。

---

## 7. BlueprintImplementableEvent 和 BlueprintNativeEvent

### 7.1 BlueprintImplementableEvent

```cpp
// 用户头文件:
UFUNCTION(BlueprintImplementableEvent)
void OnDeath();

// UHT 不会在 .gen.cpp 中生成 exec 函数
// 而是生成一个事件调用桩函数:
void AMyActor::OnDeath()
{
    // 检查蓝图是否实现了此事件
    ProcessEvent(FindFunctionChecked(TEXT("OnDeath")), nullptr);
}
```

### 7.2 BlueprintNativeEvent

```cpp
// 用户头文件:
UFUNCTION(BlueprintNativeEvent)
float GetHealth();

// 用户需要提供 _Implementation 版本:
float AMyActor::GetHealth_Implementation()
{
    return Health;
}

// UHT 生成:
// 1. exec thunk 调用 ProcessEvent (允许蓝图覆盖)
// 2. 如果蓝图没有覆盖，回退到 _Implementation
```

---

## 8. Replicated 属性的额外生成

对于网络复制属性，UHT 会生成额外的 Replicate 支持代码：

```cpp
UPROPERTY(Replicated)
float Health;

// UHT 在 .gen.cpp 中额外生成:
void AMyActor::GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    DOREPLIFETIME(AMyActor, Health);
}
```

---

## 9. .generated.h 文件结构总览

```cpp
// MyActor.generated.h 的完整结构

// 1. 版权声明
// Copyright Epic Games, Inc. All Rights Reserved.

// 2. IWYU pragma
// IWYU pragma: private, include "MyActor.h"

// 3. 防重复包含守卫
#ifdef MYGAME_MyActor_generated_h
#error "MyActor.generated.h already included"
#endif
#define MYGAME_MyActor_generated_h

// 4. 必要的引擎 include
#include "UObject/ObjectMacros.h"
#include "UObject/ScriptMacros.h"

// 5. 前向声明
class USceneComponent;

// 6. 宏定义：为每个类/结构体定义唯一 ID 宏
//    这些宏被 GENERATED_BODY() 引用
#define FID_MyActor_h_12_GENERATED_BODY \
    friend struct Z_Construct_UClass_AMyActor_Statics; \
    static void StaticRegisterNativesAMyActor(); \
    ... // 完整的展开内容

// 7. 模板特化
template<> MYGAME_API UClass* StaticClass<AMyActor>();

// 8. 启用/禁用弃用警告
PRAGMA_ENABLE_DEPRECATION_WARNINGS
```

---

## 10. 宏展开总结图

```
┌─────────────────────────────────────────────────────────────┐
│  GENERATED_BODY() 宏展开层级                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  GENERATED_BODY()                                           │
│    │                                                        │
│    └── 展开为 .generated.h 中定义的 per-class 宏            │
│         │                                                   │
│         ├── typedef Super / ThisClass                        │
│         ├── 禁止拷贝 (= delete)                             │
│         ├── 友元声明 (允许 UHT 代码访问)                     │
│         ├── StaticClass() 声明                               │
│         ├── StaticPackage() 声明                             │
│         ├── 构造函数声明                                     │
│         ├── 序列化支持 (DECLARE_SERIALIZER)                  │
│         ├── VTable Helper (热重载支持)                       │
│         └── exec* Thunk 函数声明 (每个 UFUNCTION)            │
│                                                             │
│  对应 .gen.cpp 中生成:                                       │
│         ├── StaticClass() 实现                               │
│         ├── StaticRegisterNatives() 实现                     │
│         ├── Z_Construct_UClass_*() 实现                      │
│         ├── exec* Thunk 函数实现                             │
│         ├── 属性/函数元数据表                                │
│         └── FRegisterCompiledInInfo 静态注册                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```
