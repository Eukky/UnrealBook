# 第3.4节 委托系统

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Delegates/Delegate.h`
> - `Engine/Source/Runtime/Core/Public/Delegates/DelegateSignatureImpl.inl`
> - `Engine/Source/Runtime/Core/Public/Delegates/DelegateInstancesImpl.h`
> - `Engine/Source/Runtime/Core/Public/Delegates/MulticastDelegateBase.h`
> - `Engine/Source/Runtime/Core/Public/UObject/ScriptDelegates.h`

## 3.4.1 概述

UE5 的委托系统是引擎中最重要的回调机制之一。它支持将函数调用绑定到任意对象的成员函数、静态函数、Lambda 表达式等，并提供类型安全的调用接口。

```
UE5 委托类型体系
+----------------------------+
| 单播委托 (Unicast)          |
|   TDelegate<Sig>           |  只能绑定一个函数
+----------------------------+
| 多播委托 (Multicast)        |
|   TMulticastDelegate<Sig>  |  可绑定多个函数，逐一调用
+----------------------------+
| 动态委托 (Dynamic)          |
|   支持序列化/蓝图集成        |  通过 FName 查找 UFUNCTION
+----------------------------+
| 动态多播委托                 |
|   可在蓝图中绑定事件         |  常用于 BlueprintAssignable
+----------------------------+
```

## 3.4.2 DECLARE_DELEGATE 宏系列

### 声明宏一览

```cpp
// === 单播委托 ===
DECLARE_DELEGATE(FMyDelegate);                           // void()
DECLARE_DELEGATE_OneParam(FMyDelegate, int32);           // void(int32)
DECLARE_DELEGATE_TwoParams(FMyDelegate, int32, float);   // void(int32, float)
DECLARE_DELEGATE_RetVal(bool, FMyDelegate);              // bool()
DECLARE_DELEGATE_RetVal_OneParam(bool, FMyDelegate, int32); // bool(int32)

// === 多播委托（无返回值）===
DECLARE_MULTICAST_DELEGATE(FMyMulticastDelegate);
DECLARE_MULTICAST_DELEGATE_OneParam(FMyMCD, int32);

// === 动态单播委托 ===
DECLARE_DYNAMIC_DELEGATE(FMyDynDelegate);
DECLARE_DYNAMIC_DELEGATE_OneParam(FMyDynDelegate, int32, Value);

// === 动态多播委托 ===
DECLARE_DYNAMIC_MULTICAST_DELEGATE(FMyDynMCDelegate);
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FMyDynMCDelegate, int32, Value);

// 现代 C++ 风格（UE5 推荐）
using FOnDamageDealt = TDelegate<void(float Damage, AActor* Source)>;
using FOnDamageDealtMulti = TMulticastDelegate<void(float Damage, AActor* Source)>;
```

## 3.4.3 TDelegate 内部实现

### 类层级

```
TDelegate<RetVal(Params...), UserPolicy>
  |
  +-- TDelegateBase<UserPolicy>
        |
        +-- FDelegateHandle Handle          // 唯一标识符
        +-- IDelegateInstance* Instance     // 多态的委托实例
```

### 存储机制

```cpp
// TDelegateBase 内部使用内联存储避免堆分配
class TDelegateBase
{
    // 内联缓冲区：足够存放大多数委托实例
    // 避免为每个委托绑定都进行堆分配
    TAlignedBytes<DelegateInstanceInterfaceSize> DelegateInstanceStorage;
    int32 DelegateSize;
};

// 内存布局:
// +------------------------------------------+
// | DelegateInstanceStorage (内联)             |
// |   +-- vfptr (虚函数表指针)                 |
// |   +-- 绑定目标 (对象指针/函数指针等)        |
// |   +-- Payload 数据 (额外参数)              |
// +------------------------------------------+
```

## 3.4.4 绑定方式详解

### BindRaw：绑定原始 C++ 对象

```cpp
class FMyClass
{
public:
    void OnEvent(int32 Value) { /* ... */ }
};

TDelegate<void(int32)> MyDelegate;
FMyClass* RawObj = new FMyClass();

// 绑定原始指针 - 调用者需保证对象生命周期
MyDelegate.BindRaw(RawObj, &FMyClass::OnEvent);

// 执行
MyDelegate.ExecuteIfBound(42);

// 警告：RawObj 被删除后调用会崩溃！
```

### BindUObject：绑定 UObject

```cpp
UCLASS()
class UMyObject : public UObject
{
    void OnDamage(float Amount);
};

TDelegate<void(float)> DamageDelegate;
UMyObject* Obj = NewObject<UMyObject>();

// 绑定 UObject - 自动检查对象有效性
DamageDelegate.BindUObject(Obj, &UMyObject::OnDamage);

// UObject 被 GC 回收后，IsBound() 返回 false
```

### BindSP：绑定 TSharedPtr 管理的对象

```cpp
class FMyService : public TSharedFromThis<FMyService>
{
public:
    void HandleRequest(FString Data);
};

TSharedPtr<FMyService> Service = MakeShared<FMyService>();
TDelegate<void(FString)> RequestDelegate;

// 绑定 - 委托持有弱引用，不阻止对象销毁
RequestDelegate.BindSP(Service.ToSharedRef(), &FMyService::HandleRequest);

// 当 Service 被释放后，委托自动失效
Service.Reset();
check(!RequestDelegate.IsBound());  // true - 已失效
```

### BindLambda：绑定 Lambda 表达式

```cpp
TDelegate<int32(FString)> ParseDelegate;

// 绑定 Lambda
ParseDelegate.BindLambda([](FString Input) -> int32 {
    return FCString::Atoi(*Input);
});

int32 Result = ParseDelegate.Execute(TEXT("42"));  // Result = 42
```

### BindStatic：绑定静态/全局函数

```cpp
static void GlobalHandler(int32 Code) { /* ... */ }

TDelegate<void(int32)> StaticDelegate;
StaticDelegate.BindStatic(&GlobalHandler);
```

### BindWeakLambda：弱引用 Lambda

```cpp
// Lambda 捕获的 UObject 可能被 GC
// BindWeakLambda 在 UObject 无效时自动跳过执行
UMyActor* Actor = GetActor();
MyDelegate.BindWeakLambda(Actor, [Actor](int32 Val) {
    Actor->HandleValue(Val);
});
```

### Payload（额外参数）

```cpp
// 绑定时附加额外参数
TDelegate<void()> NoArgDelegate;
NoArgDelegate.BindStatic(&FuncWithArgs, 42, TEXT("Hello"));
// 调用时自动传入 42 和 "Hello"

// 也支持成员函数
NoArgDelegate.BindRaw(Obj, &FMyClass::Method, ExtraParam1, ExtraParam2);
```

## 3.4.5 多播委托

多播委托允许绑定多个回调，通过 `Broadcast()` 逐一调用：

```cpp
TMulticastDelegate<void(float)> OnHealthChanged;

// 添加绑定（返回 FDelegateHandle 用于后续移除）
FDelegateHandle H1 = OnHealthChanged.AddRaw(ObjA, &FClassA::OnHealth);
FDelegateHandle H2 = OnHealthChanged.AddLambda([](float Val) { /* ... */ });
FDelegateHandle H3 = OnHealthChanged.AddUObject(ObjB, &UClassB::OnHealth);

// 广播 - 所有绑定的函数都会被调用
OnHealthChanged.Broadcast(0.75f);

// 移除特定绑定
OnHealthChanged.Remove(H1);

// 移除某对象的所有绑定
OnHealthChanged.RemoveAll(ObjA);

// 检查是否有绑定
if (OnHealthChanged.IsBound()) { /* ... */ }
```

### 多播委托的内部存储

```
TMulticastDelegate 内部:
+-------------------------------------------+
| TArray<TDelegateBase> InvocationList      |
|   [0] -> IDelegateInstance (BindRaw)      |
|   [1] -> IDelegateInstance (BindLambda)   |
|   [2] -> IDelegateInstance (BindUObject)  |
|   ...                                      |
+-------------------------------------------+

Broadcast() 执行流程:
for each Instance in InvocationList:
    if Instance.IsBound():
        Instance.Execute(Params...)
    else:
        标记为待清理
CompactInvocationList()  // 清理失效的绑定
```

## 3.4.6 动态委托与蓝图集成

动态委托通过 **FName** 查找 **UFUNCTION**，支持序列化和蓝图绑定：

```cpp
// 声明 - 注意参数需要命名
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(
    FOnGameEvent,
    int32, EventId,
    FString, EventData
);

UCLASS()
class AMyActor : public AActor
{
    GENERATED_BODY()
public:
    // BlueprintAssignable 允许蓝图中绑定
    UPROPERTY(BlueprintAssignable, Category = "Events")
    FOnGameEvent OnGameEvent;

    // BlueprintCallable 允许蓝图触发
    UFUNCTION(BlueprintCallable)
    void TriggerEvent(int32 Id, FString Data)
    {
        OnGameEvent.Broadcast(Id, Data);
    }
};

// C++ 中绑定动态委托
MyActor->OnGameEvent.AddDynamic(this, &UMyClass::HandleGameEvent);
// 其中 HandleGameEvent 必须是 UFUNCTION
```

### 动态委托 vs 普通委托

| 特性 | 普通委托 | 动态委托 |
|------|---------|---------|
| 类型安全 | 编译时检查 | 运行时通过 FName 查找 |
| 性能 | 直接函数指针调用 | FName 查找 + 反射调用 |
| 序列化 | 不支持 | 支持 |
| 蓝图绑定 | 不支持 | 支持 |
| 绑定目标 | 任意函数 | 仅 UFUNCTION |
| Payload | 支持 | 不支持 |

### AddDynamic 宏展开

```cpp
// AddDynamic 实际上是一个宏
#define AddDynamic(UserObject, FuncName) \
    __Internal_AddDynamic(UserObject, FuncName, STATIC_FUNCTION_FNAME(TEXT(#FuncName)))

// 展开后通过 FName 查找 UFUNCTION
// 如果函数名不匹配 UFUNCTION，运行时会报错
```

## 3.4.7 FDelegateHandle

每次绑定都会生成唯一的 FDelegateHandle，用于标识和移除绑定：

```cpp
FDelegateHandle Handle = MyMulticastDelegate.AddLambda([](){ /* ... */ });

// 通过 Handle 移除
MyMulticastDelegate.Remove(Handle);

// 检查 Handle 是否有效
if (Handle.IsValid()) { /* ... */ }

// Handle 内部只是一个递增的 uint64 ID
```

## 3.4.8 委托与线程安全

```cpp
// 单播委托：非线程安全，需外部同步
// 多播委托：Broadcast() 期间可以安全地 Add/Remove
//          （内部通过锁机制保护 InvocationList）

// 在多线程场景中的最佳实践：
// 1. 在 GameThread 上 Broadcast
// 2. 绑定/解绑也在 GameThread 上执行
// 3. 如需跨线程，使用 AsyncTask 转发到 GameThread
```

## 3.4.9 实际使用模式

```cpp
// 事件通知模式
UCLASS()
class UHealthComponent : public UActorComponent
{
    GENERATED_BODY()
public:
    // 声明多播委托类型
    DECLARE_MULTICAST_DELEGATE_TwoParams(
        FOnHealthChanged, float /*NewHealth*/, float /*OldHealth*/);

    FOnHealthChanged OnHealthChanged;

    void SetHealth(float NewHealth)
    {
        float OldHealth = CurrentHealth;
        CurrentHealth = FMath::Clamp(NewHealth, 0.f, MaxHealth);
        OnHealthChanged.Broadcast(CurrentHealth, OldHealth);
    }
};

// 订阅者
void AMyHUD::BeginPlay()
{
    HealthComp->OnHealthChanged.AddUObject(this, &AMyHUD::UpdateHealthBar);
}
```

## 3.4.10 小结

UE5 的委托系统提供了灵活而高效的回调机制。普通委托用于 C++ 内部的高性能回调，动态委托用于蓝图集成和序列化需求。理解 BindRaw / BindUObject / BindSP / BindLambda 的生命周期语义，以及单播 / 多播 / 动态的区别，是编写健壮 UE5 代码的关键。
