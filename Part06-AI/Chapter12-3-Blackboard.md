# 第12.3节 黑板 (Blackboard)

> **源码路径**：
> - `Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BlackboardComponent.h`
> - `Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BlackboardData.h`
> - `Engine/Source/Runtime/AIModule/Classes/BehaviorTree/Blackboard/BlackboardKeyType.h`
> **核心类**：`UBlackboardComponent`、`UBlackboardData`、`UBlackboardKeyType`

---

## 1. Blackboard 概述

Blackboard 是 AI 的"共享内存"，行为树中的各节点通过读写 Blackboard Key 进行数据通信。

```
行为树                       Blackboard
┌─────────────┐             ┌──────────────────┐
│ [Decorator]  │────读取───▶│ TargetActor: AActor*│
│ HasTarget?   │            │ PatrolPoint: Vector│
│              │            │ IsAlerted: Bool    │
│ [Task]       │────写入───▶│ LastKnownPos: Vec  │
│ MoveTo       │────读取───▶│ TargetActor        │
│              │            │ MoveSpeed: Float   │
│ [Service]    │────写入───▶│ DistToTarget: Float│
└─────────────┘             └──────────────────┘
```

---

## 2. UBlackboardData — 数据定义资产

```cpp
UCLASS(AutoExpandCategories=(Blackboard), MinimalAPI)
class UBlackboardData : public UDataAsset
{
    GENERATED_BODY()

public:
    // 父 Blackboard（支持继承）
    UPROPERTY(EditAnywhere)
    TObjectPtr<UBlackboardData> Parent;

    // Key 定义列表
    UPROPERTY(EditAnywhere)
    TArray<FBlackboardEntry> Keys;
};

struct FBlackboardEntry
{
    UPROPERTY(EditAnywhere)
    FName EntryName;

    // Key 类型（Object, Vector, Float, Bool, Enum, ...）
    UPROPERTY(EditAnywhere, Instanced)
    TObjectPtr<UBlackboardKeyType> KeyType;

    // 是否跨实例同步
    UPROPERTY(EditAnywhere)
    uint32 bInstanceSynced : 1;
};
```

---

## 3. UBlackboardKeyType — Key 类型

```
UBlackboardKeyType (基类)
    ├── UBlackboardKeyType_Bool     ← 布尔值
    ├── UBlackboardKeyType_Int      ← 整数
    ├── UBlackboardKeyType_Float    ← 浮点数
    ├── UBlackboardKeyType_String   ← 字符串
    ├── UBlackboardKeyType_Name     ← FName
    ├── UBlackboardKeyType_Vector   ← FVector
    ├── UBlackboardKeyType_Rotator  ← FRotator
    ├── UBlackboardKeyType_Object   ← UObject* (Actor, etc.)
    ├── UBlackboardKeyType_Class    ← UClass*
    ├── UBlackboardKeyType_Enum     ← 枚举值
    ├── UBlackboardKeyType_NativeEnum ← 原生 C++ 枚举
    └── UBlackboardKeyType_Struct   ← 自定义结构体
```

---

## 4. UBlackboardComponent — 运行时组件

```cpp
// Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BlackboardComponent.h
UCLASS(ClassGroup = AI, meta = (BlueprintSpawnableComponent))
class UBlackboardComponent : public UActorComponent
{
public:
    // 初始化 Blackboard
    bool InitializeBlackboard(UBlackboardData& NewAsset);

    // ========== 读取操作 ==========

    template<class TDataClass>
    typename TDataClass::FDataType GetValue(FBlackboard::FKey KeyID) const;

    UObject* GetValueAsObject(FBlackboard::FKey KeyID) const;
    FVector  GetValueAsVector(FBlackboard::FKey KeyID) const;
    float    GetValueAsFloat(FBlackboard::FKey KeyID) const;
    int32    GetValueAsInt(FBlackboard::FKey KeyID) const;
    bool     GetValueAsBool(FBlackboard::FKey KeyID) const;
    FString  GetValueAsString(FBlackboard::FKey KeyID) const;
    FName    GetValueAsName(FBlackboard::FKey KeyID) const;

    // ========== 写入操作 ==========

    void SetValueAsObject(FBlackboard::FKey KeyID, UObject* Value);
    void SetValueAsVector(FBlackboard::FKey KeyID, FVector Value);
    void SetValueAsFloat(FBlackboard::FKey KeyID, float Value);
    void SetValueAsInt(FBlackboard::FKey KeyID, int32 Value);
    void SetValueAsBool(FBlackboard::FKey KeyID, bool Value);
    void SetValueAsString(FBlackboard::FKey KeyID, const FString& Value);

    // ========== 观察者 ==========

    FDelegateHandle RegisterObserver(
        FBlackboard::FKey KeyID,
        const UObject* NotifyOwner,
        FOnBlackboardChangeNotification ObserverDelegate);

    void UnregisterObserver(FBlackboard::FKey KeyID,
                            FDelegateHandle ObserverHandle);

    // Key ID 查询
    FBlackboard::FKey GetKeyID(const FName& KeyName) const;
    FName GetKeyName(FBlackboard::FKey KeyID) const;

private:
    // 数据存储在字节数组中
    TArray<uint8> ValueMemory;

    // 关联的数据定义
    UPROPERTY()
    TObjectPtr<UBlackboardData> BlackboardAsset;

    // 观察者映射
    TMultiMap<FBlackboard::FKey, FOnBlackboardChangeNotification> Observers;
};
```

---

## 5. 观察者模式 (Observer Pattern)

Blackboard 的核心设计模式，当 Key 值变化时通知所有注册的观察者：

```cpp
// 注册观察者
FDelegateHandle Handle = Blackboard->RegisterObserver(
    TargetKeyID,
    this,
    FOnBlackboardChangeNotification::CreateUObject(
        this, &UMyDecorator::OnBlackboardKeyValueChange));

// 观察者回调
void UMyDecorator::OnBlackboardKeyValueChange(
    const UBlackboardComponent& BlackboardComp,
    FBlackboard::FKey ChangedKeyID)
{
    // Key 值发生变化
    // 行为树 Decorator 可以据此触发 Abort
}
```

### 观察者触发流程

```
SetValueAsObject(KeyID, NewActor)
    │
    ├── 更新 ValueMemory 中的数据
    │
    ├── 查找 KeyID 的所有 Observer
    │
    └── 逐一调用 Observer 回调
            │
            ├── Decorator::OnBlackboardKeyValueChange()
            │       └── 重新评估条件 → 可能触发 Abort
            │
            ├── Service::OnBlackboardKeyValueChange()
            │       └── 更新状态
            │
            └── 外部代码的回调
```

---

## 6. Blackboard 与行为树的集成

### Decorator 条件检查

```cpp
// UBTDecorator_Blackboard: 检查 Blackboard Key 值
class UBTDecorator_Blackboard : public UBTDecorator
{
    UPROPERTY(EditAnywhere)
    FBlackboardKeySelector BlackboardKey;

    // 条件运算符
    UPROPERTY(EditAnywhere)
    EBasicKeyOperation BasicOperation;  // Set/NotSet

    // 数值比较运算符
    UPROPERTY(EditAnywhere)
    EArithmeticKeyOperation ArithmeticOperation;
    // EqualTo/NotEqualTo/LessThan/GreaterThan/...

    virtual bool CalculateRawConditionValue(...) const override
    {
        // 检查 Blackboard Key 是否满足条件
    }
};
```

### Task 读写

```cpp
// 在 Task 中使用 Blackboard
EBTNodeResult::Type UMyTask::ExecuteTask(
    UBehaviorTreeComponent& OwnerComp,
    uint8* NodeMemory)
{
    UBlackboardComponent* BB = OwnerComp.GetBlackboardComponent();

    // 读取目标
    AActor* Target = Cast<AActor>(
        BB->GetValueAsObject(TargetKey.GetSelectedKeyID()));

    if (Target)
    {
        // 写入位置
        BB->SetValueAsVector(
            TargetLocationKey.GetSelectedKeyID(),
            Target->GetActorLocation());

        return EBTNodeResult::Succeeded;
    }

    return EBTNodeResult::Failed;
}
```

---

## 7. FBlackboardKeySelector

行为树节点通过此结构引用 Blackboard Key：

```cpp
struct FBlackboardKeySelector
{
    // 选中的 Key 名称
    UPROPERTY(EditAnywhere)
    FName SelectedKeyName;

    // 允许的 Key 类型过滤
    UPROPERTY(EditAnywhere)
    TArray<TSubclassOf<UBlackboardKeyType>> AllowedTypes;

    // 运行时缓存的 Key ID
    FBlackboard::FKey GetSelectedKeyID() const;

    // 在编辑器中显示 Key 选择下拉菜单
};
```

---

## 8. 数据继承

```
UBlackboardData (Base)
    ├── Key: "SelfActor" (Object)
    ├── Key: "MoveSpeed" (Float)
    │
    └── UBlackboardData (Derived)
            ├── 继承: SelfActor, MoveSpeed
            ├── Key: "TargetActor" (Object)
            └── Key: "AlertLevel" (Int)
```

---

## 9. 小结

Blackboard 是 UE5 AI 系统的数据中枢，采用键值对存储和观察者模式实现行为树节点间的松耦合通信。`UBlackboardData` 定义数据结构，`UBlackboardComponent` 提供运行时读写和观察者注册，`FBlackboardKeySelector` 在编辑器中提供类型安全的 Key 引用。观察者模式使得 Decorator 能够在 Key 值变化时实时重新评估条件，实现响应式的行为切换。
