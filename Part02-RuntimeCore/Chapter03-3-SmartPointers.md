# 第3.3节 智能指针：TSharedPtr、TWeakPtr、TUniquePtr

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Templates/SharedPointer.h`
> - `Engine/Source/Runtime/Core/Public/Templates/UniquePtr.h`
> - `Engine/Source/Runtime/Core/Public/Templates/SharedPointerInternals.h`

## 3.3.1 概述

UE5 实现了自己的智能指针体系，不使用 `std::shared_ptr` / `std::unique_ptr`。其设计特点：

1. **TSharedRef**：非空引用计数指针（C++ 标准库无对应物）
2. **TSharedPtr**：可空引用计数指针
3. **TWeakPtr**：弱引用观察者
4. **TUniquePtr**：独占所有权指针
5. **线程安全模式可选**（ESPMode）

**重要**：UObject 不使用智能指针，它有独立的垃圾回收系统。

## 3.3.2 引用控制器

所有共享指针共享一个**引用控制器**（Reference Controller），记录强引用和弱引用的计数：

```
TSharedPtr/TSharedRef 内存布局
+---------------------------+       +---------------------------+
| ObjectType* Object        | ----> | 被管理的对象 T             |
| SharedReferenceCount*     | --+   +---------------------------+
+---------------------------+   |
   sizeof = 16 bytes (64-bit)  |
                                |
                                v
                    +---------------------------+
                    | FReferenceControllerBase  |
                    |   int32 SharedRefCount    |  强引用计数
                    |   int32 WeakRefCount      |  弱引用计数
                    +---------------------------+
                       sizeof = 16 bytes

引用计数规则:
- TSharedPtr 构造/复制: SharedRefCount++
- TSharedPtr 析构:      SharedRefCount--
                        当 SharedRefCount == 0 时删除对象
- TWeakPtr 构造/复制:   WeakRefCount++
- TWeakPtr 析构:        WeakRefCount--
                        当 SharedRefCount == 0 && WeakRefCount == 0 时删除控制器
```

## 3.3.3 ESPMode：线程安全模式

```cpp
namespace ESPMode
{
    enum Type
    {
        NotThreadSafe = 0,   // 非线程安全 - 引用计数使用普通 int32
        ThreadSafe    = 1,   // 线程安全 - 引用计数使用原子操作
    };
}

// 默认模式（由引擎配置决定）
// 在大多数构建中，默认为 ESPMode::ThreadSafe
using FDefaultSPMode = ESPMode::ThreadSafe;

// 显式指定模式
TSharedPtr<FMyClass, ESPMode::ThreadSafe>    SafePtr;
TSharedPtr<FMyClass, ESPMode::NotThreadSafe> FastPtr;
```

### 线程安全实现差异

```cpp
// NotThreadSafe 模式
void AddSharedReference()
{
    ++SharedReferenceCount;  // 普通递增
}

// ThreadSafe 模式
void AddSharedReference()
{
    FPlatformAtomics::InterlockedIncrement(&SharedReferenceCount);  // 原子递增
}
```

## 3.3.4 TSharedRef：非空共享引用

TSharedRef 是 UE5 独有的设计，**保证永远非空**：

```cpp
// TSharedRef 不能为空，必须在构造时绑定对象
TSharedRef<FMyClass> Ref = MakeShared<FMyClass>(Args...);

// 编译错误：TSharedRef 没有默认构造函数
// TSharedRef<FMyClass> BadRef;  // Error!

// 编译错误：不能赋值 nullptr
// Ref = nullptr;  // Error!

// 可以重新赋值为另一个有效引用
Ref = MakeShared<FMyClass>(OtherArgs...);

// TSharedRef -> TSharedPtr 隐式转换
TSharedPtr<FMyClass> Ptr = Ref;  // OK，隐式转换

// TSharedPtr -> TSharedRef 需要 ToSharedRef()
TSharedPtr<FMyClass> Ptr2 = MakeShared<FMyClass>();
TSharedRef<FMyClass> Ref2 = Ptr2.ToSharedRef();  // 断言 Ptr2 非空
```

## 3.3.5 TSharedPtr：可空共享指针

```cpp
// 创建方式

// 1. MakeShared (推荐 - 单次分配对象+控制器)
TSharedPtr<FMyClass> Ptr = MakeShared<FMyClass>(Arg1, Arg2);

// 2. MakeShareable (两次分配 - 对象和控制器分开)
TSharedPtr<FMyClass> Ptr2 = MakeShareable(new FMyClass(Arg1, Arg2));

// 3. 从 TSharedRef 转换
TSharedPtr<FMyClass> Ptr3 = SomeSharedRef;

// 基本操作
if (Ptr.IsValid())          // 或 if (Ptr)
{
    Ptr->DoSomething();     // operator->
    FMyClass& Obj = *Ptr;   // operator*
}

Ptr.Reset();                // 释放引用
int32 Count = Ptr.GetSharedReferenceCount();  // 当前强引用数
```

### MakeShared vs MakeShareable

```
MakeShareable(new T(...)):
+------------------+     +-------------------+
| T 对象           |     | ReferenceController|
| (堆分配 #1)      |     | (堆分配 #2)        |
+------------------+     +-------------------+
两次分配，内存不连续

MakeShared<T>(...):
+----------------------------------------+
| ReferenceController | T 对象            |
| (单次堆分配)                            |
+----------------------------------------+
单次分配，内存连续，cache 更友好
```

## 3.3.6 TWeakPtr：弱引用

TWeakPtr 不影响对象的生命周期，仅用于**观察**对象是否仍然存活：

```cpp
TSharedPtr<FMyClass> SharedObj = MakeShared<FMyClass>();
TWeakPtr<FMyClass> WeakObj = SharedObj;

// 使用前必须 Pin() 升级为 TSharedPtr
if (TSharedPtr<FMyClass> Pinned = WeakObj.Pin())
{
    // 对象仍然存活，Pinned 保证其不被销毁
    Pinned->DoSomething();
}
else
{
    // 对象已被销毁
}

// IsValid() 检查（注意：非线程安全的瞬时检查）
if (WeakObj.IsValid()) { ... }
```

### 弱引用与循环引用

```
解决循环引用：
A ----TSharedPtr----> B
^                     |
|                     |
+---TWeakPtr----------+    B 用 TWeakPtr 引用 A，打破循环

class FNodeA
{
    TSharedPtr<FNodeB> ChildB;  // 强引用子节点
};

class FNodeB
{
    TWeakPtr<FNodeA> ParentA;   // 弱引用父节点
};
```

## 3.3.7 TUniquePtr：独占所有权

TUniquePtr 实现独占所有权语义，不可复制，只可移动：

```cpp
// 创建
TUniquePtr<FMyClass> Ptr = MakeUnique<FMyClass>(Arg1, Arg2);

// 使用
Ptr->DoSomething();
FMyClass& Ref = *Ptr;

// 移动语义
TUniquePtr<FMyClass> Ptr2 = MoveTemp(Ptr);  // Ptr 变为空

// 编译错误：不可复制
// TUniquePtr<FMyClass> Copy = Ptr2;  // Error!

// 释放所有权
FMyClass* Raw = Ptr2.Release();  // Ptr2 变为空，调用者负责 delete

// 重置
Ptr2.Reset();  // 删除对象并置空
Ptr2.Reset(new FMyClass());  // 删除旧对象，持有新对象
```

### 自定义删除器

```cpp
// 使用自定义删除器
struct FCustomDeleter
{
    void operator()(FMyClass* Ptr) const
    {
        // 自定义清理逻辑
        Ptr->Cleanup();
        delete Ptr;
    }
};

TUniquePtr<FMyClass, FCustomDeleter> Ptr(new FMyClass());
```

## 3.3.8 TSharedFromThis

类似于 `std::enable_shared_from_this`，允许对象获取自身的 TSharedRef：

```cpp
class FMyClass : public TSharedFromThis<FMyClass>
{
public:
    TSharedRef<FMyClass> GetSelf()
    {
        return AsShared();  // 返回 TSharedRef<FMyClass>
    }

    TWeakPtr<FMyClass> GetWeakSelf()
    {
        return AsWeak();    // 返回 TWeakPtr<FMyClass>
    }
};

// 使用
TSharedRef<FMyClass> Obj = MakeShared<FMyClass>();
TSharedRef<FMyClass> Same = Obj->GetSelf();  // 指向同一对象
```

## 3.3.9 类型转换

```cpp
// 静态向下转型
TSharedPtr<FBase> Base = MakeShared<FDerived>();
TSharedPtr<FDerived> Derived = StaticCastSharedPtr<FDerived>(Base);

// const 转换
TSharedPtr<const FMyClass> ConstPtr = Ptr;
TSharedPtr<FMyClass> MutablePtr = ConstCastSharedPtr<FMyClass>(ConstPtr);

// TSharedRef 版本
TSharedRef<FDerived> DerivedRef = StaticCastSharedRef<FDerived>(BaseRef);
TSharedRef<FMyClass> MutableRef = ConstCastSharedRef<FMyClass>(ConstRef);

// TWeakPtr 版本
TWeakPtr<FDerived> DerivedWeak = StaticCastWeakPtr<FDerived>(BaseWeak);
```

## 3.3.10 与 UObject 的关系

**UObject 系统不使用 TSharedPtr/TWeakPtr**，原因：

1. UObject 有自己的垃圾回收（GC）系统
2. UObject 使用 `TObjectPtr<T>` 和 `TWeakObjectPtr<T>`
3. 两套生命周期管理系统互不兼容

```
+---------------------------+    +---------------------------+
| 非 UObject 类型            |    | UObject 类型              |
| TSharedPtr / TSharedRef   |    | TObjectPtr<T>             |
| TWeakPtr                  |    | TWeakObjectPtr<T>         |
| TUniquePtr                |    | TStrongObjectPtr<T>       |
| 引用计数管理               |    | GC 可达性分析管理           |
+---------------------------+    +---------------------------+
```

```cpp
// 正确：非 UObject 类使用智能指针
TSharedPtr<FMyStruct> Ptr = MakeShared<FMyStruct>();

// 错误：不要对 UObject 使用 TSharedPtr
// TSharedPtr<UMyActor> Bad = MakeShared<UMyActor>();  // 危险！

// 正确：UObject 使用 UPROPERTY 宏标记
UPROPERTY()
UMyActor* Actor;

UPROPERTY()
TWeakObjectPtr<UMyActor> WeakActor;

UPROPERTY()
TObjectPtr<UMyActor> ObjPtr;
```

## 3.3.11 性能特征

| 操作 | TSharedPtr (ThreadSafe) | TSharedPtr (NotThreadSafe) | TUniquePtr |
|------|------------------------|---------------------------|------------|
| 构造 (MakeShared) | 1 次堆分配 + 原子操作 | 1 次堆分配 | 1 次堆分配 |
| 复制 | 原子递增 | 普通递增 | 不支持 |
| 销毁 | 原子递减 + 可能 delete | 普通递减 + 可能 delete | delete |
| 解引用 | 1 次指针间接寻址 | 同左 | 1 次指针间接寻址 |
| sizeof | 16 bytes | 16 bytes | 8 bytes |

## 3.3.12 小结

UE5 的智能指针系统提供了灵活的内存管理选项。TSharedRef 的非空保证、可选的线程安全模式、以及与 UObject GC 系统的清晰分界，都是其区别于标准库的独特设计。在实际开发中，应优先使用 MakeShared 以获得最佳性能，使用 TWeakPtr 打破循环引用，并牢记 UObject 必须使用引擎的 GC 系统而非智能指针。
