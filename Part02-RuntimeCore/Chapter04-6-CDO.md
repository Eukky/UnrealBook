# 第4.6节 CDO（Class Default Object）机制

> **源码路径**：`Engine/Source/Runtime/CoreUObject/Private/UObject/Obj.cpp`
> **辅助文件**：`Class.h`、`UObjectGlobals.h`

## 4.6.1 概述

**CDO (Class Default Object)** 是 UE5 类型系统的核心概念之一。每个 `UClass` 都拥有唯一一个 CDO 实例，它存储该类所有 `UPROPERTY` 的默认值。CDO 是对象序列化、蓝图编辑、属性重置等功能的基础。

```
UClass (AMyCharacter 的类信息)
  │
  └── ClassDefaultObject ──→ AMyCharacter_CDO
                              Health = 100       (默认值)
                              Speed = 600.0f     (默认值)
                              Name = "Default"   (默认值)

AMyCharacter 实例 1:
  Health = 75         ← 与CDO不同，需要序列化
  Speed = 600.0f      ← 与CDO相同，可以跳过
  Name = "Hero"       ← 与CDO不同，需要序列化
```

## 4.6.2 CDO 的作用

1. **存储类默认值**：构造函数中设置的初始值保存在CDO中
2. **差量序列化**：只序列化与CDO不同的属性值，大幅减少存储体积
3. **属性重置**：编辑器中"重置为默认值"功能比对CDO
4. **蓝图默认值**：蓝图的Default面板直接编辑CDO
5. **反射查询**：通过CDO获取属性的默认值

## 4.6.3 CDO 的创建时机

```
引擎启动 / 模块加载
  │
  ├── Z_Construct_UClass_XXX() 被调用
  │     注册 UClass 到全局类注册表
  │
  ├── UClass::CreateDefaultObject()
  │     │
  │     ├── 分配内存
  │     │   StaticAllocateObject(Class, Outer, NAME_None, RF_ClassDefaultObject)
  │     │
  │     ├── 调用构造函数
  │     │   (*ClassConstructor)(FObjectInitializer(...))
  │     │   此时构造函数中的赋值操作写入CDO
  │     │
  │     ├── 设置标志
  │     │   CDO->SetFlags(RF_ClassDefaultObject | RF_MarkAsNative)
  │     │
  │     └── 存储到 UClass
  │         Class->ClassDefaultObject = CDO
  │
  └── 后续 NewObject<T>() 调用时
        以CDO为模板创建新实例
```

## 4.6.4 GetDefaultObject 源码分析

```cpp
// Class.h
template<typename T>
T* GetDefault()
{
    return T::StaticClass()->GetDefaultObject<T>();
}

// UClass
template<typename T>
T* UClass::GetDefaultObject() const
{
    return static_cast<T*>(GetDefaultObject(true));
}

UObject* UClass::GetDefaultObject(bool bCreateIfNeeded) const
{
    if (ClassDefaultObject == nullptr && bCreateIfNeeded)
    {
        // 延迟创建CDO（首次访问时）
        const_cast<UClass*>(this)->CreateDefaultObject();
    }
    return ClassDefaultObject;
}
```

### 使用示例

```cpp
// 获取CDO并读取默认值
AMyCharacter* DefaultChar = GetDefault<AMyCharacter>();
float DefaultSpeed = DefaultChar->Speed;
int32 DefaultHealth = DefaultChar->Health;

// 判断某个属性是否与默认值相同
AMyCharacter* Instance = GetMyCharacter();
if (Instance->Health == DefaultChar->Health)
{
    // 属性未修改，序列化时可跳过
}
```

## 4.6.5 CDO 与序列化的关系：差量存储

UE5 的序列化采用差量策略——只保存与 CDO 不同的属性值：

```
序列化流程 (UObject::Serialize):
  │
  ├── 获取CDO: Default = GetClass()->GetDefaultObject()
  │
  ├── 遍历所有 UPROPERTY:
  │     for (FProperty* Prop : Properties)
  │     │
  │     ├── 比较当前值与CDO值:
  │     │   if (!Prop->Identical(ThisPtr, DefaultPtr))
  │     │   {
  │     │       // 值不同于默认值，需要保存
  │     │       SerializeTaggedProperty(Ar, Prop, ThisPtr);
  │     │   }
  │     │   // 值与默认值相同 → 跳过，不写入文件
  │     │
  │     └── (反序列化时，未出现的属性保持CDO默认值)
```

### 差量存储的优势

```
完整存储 (假设每个Actor有50个属性):
  50个属性 × 1000个Actor = 50,000 个属性值需要存储

差量存储 (假设平均只修改了5个属性):
  5个属性 × 1000个Actor = 5,000 个属性值需要存储
  → 存储量减少 90%！
```

## 4.6.6 CDO 继承链

CDO 遵循 C++ 的继承关系，子类CDO基于父类CDO构造：

```
AActor CDO
  ├── Health = 0
  ├── bCanEverTick = false
  └── (AActor构造函数设置的默认值)
       │
       ▼ 继承
ACharacter CDO
  ├── Health = 0              (继承自AActor)
  ├── bCanEverTick = true     (ACharacter构造函数修改)
  ├── MaxWalkSpeed = 600.0f   (ACharacter新增)
  └── JumpZVelocity = 420.0f  (ACharacter新增)
       │
       ▼ 继承
AMyCharacter CDO
  ├── Health = 100            (AMyCharacter构造函数修改)
  ├── bCanEverTick = true     (继承)
  ├── MaxWalkSpeed = 600.0f   (继承)
  └── JumpZVelocity = 500.0f  (AMyCharacter构造函数修改)
```

## 4.6.7 蓝图 CDO

蓝图类 (`UBlueprintGeneratedClass`) 同样拥有CDO：

```
C++ CDO (AMyCharacter)
  │
  ▼ 蓝图继承
Blueprint CDO (BP_MyCharacter_C)
  │  蓝图编辑器的"细节面板"直接修改此CDO
  │
  │  如果蓝图中设置 Health = 200:
  │  CDO->Health = 200  (覆盖C++ CDO的100)
  │
  ▼ 实例化
BP_MyCharacter 实例
  Health = 200  (从蓝图CDO继承)
```

### 蓝图CDO的特殊处理

```cpp
// 蓝图编译时重建CDO
void UBlueprintGeneratedClass::CreateClassDefaultObject()
{
    // 1. 先用父类CDO初始化
    Super::CreateDefaultObject();

    // 2. 应用蓝图中设置的默认值覆盖
    // 这些值存储在蓝图资产的序列化数据中
    CDO->Serialize(BlueprintArchive);

    // 3. 执行蓝图构造脚本 (Construction Script) - 仅编辑器
    if (GIsEditor)
    {
        CDO->ExecuteConstruction(...);
    }
}
```

## 4.6.8 CDO 与 Hot Reload

当 C++ 代码热重载 (Hot Reload) 或 Live Coding 生效时，CDO 需要重新构建：

```
Hot Reload 触发
  │
  ├── 保存旧CDO的属性值
  │
  ├── 销毁旧CDO
  │
  ├── 用新的构造函数创建新CDO
  │
  ├── 将保存的属性值迁移到新CDO
  │   （通过 FProperty 系统按名称匹配）
  │
  └── 刷新所有引用旧CDO的实例
```

## 4.6.9 CDO 的注意事项

```cpp
// ❌ 不要在运行时修改CDO（除非你确实知道在做什么）
GetDefault<AMyCharacter>()->Health = 999;
// 这会影响之后所有新创建的实例和序列化行为！

// ❌ CDO不应该持有运行时状态
AMyCharacter::AMyCharacter()
{
    // 不要在构造函数中做需要World的操作
    // CDO创建时 GetWorld() 返回 nullptr
    GetWorld()->SpawnActor(...);  // 崩溃！
}

// ✅ 构造函数中只做默认值设置
AMyCharacter::AMyCharacter()
{
    Health = 100;
    Speed = 600.0f;
    PrimaryActorTick.bCanEverTick = true;

    // 创建默认子对象（组件）是允许的
    MeshComp = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Mesh"));
}
```

## 4.6.10 属性重置到默认值

编辑器中右键属性→"Reset to Default"的底层实现：

```cpp
void ResetPropertyToDefault(UObject* Object, FProperty* Property)
{
    // 获取CDO
    UObject* Default = Object->GetClass()->GetDefaultObject();

    // 从CDO复制属性值到目标对象
    void* SrcPtr = Property->ContainerPtrToValuePtr<void>(Default);
    void* DstPtr = Property->ContainerPtrToValuePtr<void>(Object);
    Property->CopyCompleteValue(DstPtr, SrcPtr);
}
```

## 4.6.11 小结

CDO 是 UE5 类型系统中连接"类定义"与"实例数据"的桥梁。它通过存储默认值支持差量序列化（大幅减少存盘体积），通过蓝图CDO支持可视化默认值编辑，通过继承链实现默认值的层级覆盖。理解CDO机制是掌握UE5序列化、蓝图系统和组件创建的关键前提。
