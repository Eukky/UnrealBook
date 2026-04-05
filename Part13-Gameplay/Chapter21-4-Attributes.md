# 第21.4节 FGameplayAttribute / UAttributeSet

## 源码位置

```
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AttributeSet.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AttributeSet.cpp
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffectTypes.h
```

## 概述

GAS 的属性系统由两个核心类型组成：`FGameplayAttribute` 作为属性的引用句柄，`UAttributeSet` 作为属性的容器和逻辑处理器。属性系统提供了 BaseValue/CurrentValue 双层值模型、属性变化钩子函数，以及与 GameplayEffect 的深度集成。

## FGameplayAttributeData：属性值存储

```cpp
// AttributeSet.h
USTRUCT(BlueprintType)
struct FGameplayAttributeData
{
    GENERATED_BODY()

    FGameplayAttributeData() : BaseValue(0.f), CurrentValue(0.f) {}
    FGameplayAttributeData(float DefaultValue) : BaseValue(DefaultValue), CurrentValue(DefaultValue) {}

    float GetCurrentValue() const;
    virtual void SetCurrentValue(float NewValue);
    float GetBaseValue() const;
    virtual void SetBaseValue(float NewValue);

protected:
    UPROPERTY(BlueprintReadOnly, Category = "Attribute")
    float BaseValue;      // 基础值：仅由 Instant GE 永久修改

    UPROPERTY(BlueprintReadOnly, Category = "Attribute")
    float CurrentValue;   // 当前值：BaseValue + 所有活跃 Duration/Infinite GE 修改器的叠加
};
```

### BaseValue 与 CurrentValue 的关系

```
BaseValue = 100 (原始属性值)

  + Duration GE: +20 (Additive)
  * Duration GE: x1.5 (Multiplicative)
  ──────────────────────────────────
CurrentValue = (100 + 20) * 1.5 = 180

当 Duration GE 过期后:
CurrentValue = 100 (回到 BaseValue)

Instant GE 应用 -30 伤害:
BaseValue = 70
CurrentValue = 70 (Duration GE 已过期的情况下)
```

## FGameplayAttribute：属性引用

`FGameplayAttribute` 是一个轻量级的引用结构，用于在 GE 和代码中指定要操作的目标属性：

```cpp
USTRUCT(BlueprintType)
struct FGameplayAttribute
{
    GENERATED_USTRUCT_BODY()

    FGameplayAttribute() : Attribute(nullptr), AttributeOwner(nullptr) {}
    FGameplayAttribute(FProperty* NewProperty);

    bool IsValid() const { return Attribute.Get() != nullptr; }

    void SetUProperty(FProperty* NewProperty);
    FProperty* GetUProperty() const { return Attribute.Get(); }

    // 返回持有此属性的 AttributeSet 类
    UClass* GetAttributeSetClass() const;

    // 获取/设置属性的数值
    float GetNumericValue(const UAttributeSet* AttributeSet) const;
    float GetNumericValueChecked(const UAttributeSet* AttributeSet) const;
    void SetNumericValueChecked(float NewValue, UAttributeSet* AttributeSet) const;

private:
    UPROPERTY(EditAnywhere, Category = "GameplayAttribute")
    TFieldPath<FProperty> Attribute;       // 属性的反射引用

    UPROPERTY()
    TObjectPtr<UStruct> AttributeOwner;    // 所属结构体类型

    FString AttributeName;                 // 缓存的属性名
};
```

### 宏辅助声明

GAS 提供了便利宏来声明和访问属性：

```cpp
// ATTRIBUTE_ACCESSORS 宏展开
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)

// 展开结果:
// static FGameplayAttribute GetPropertyNameAttribute();
// float GetPropertyName() const;
// void SetPropertyName(float NewVal);
// void InitPropertyName(float NewVal);
```

## UAttributeSet：属性容器

```cpp
UCLASS(DefaultToInstanced, Blueprintable)
class UAttributeSet : public UObject
{
    GENERATED_UCLASS_BODY()

    // --- 属性变化钩子 ---

    // 属性即将被修改前调用（仅 CurrentValue 变化时触发）
    virtual void PreAttributeChange(const FGameplayAttribute& Attribute, float& NewValue);

    // 属性修改完成后调用
    virtual void PostAttributeChange(const FGameplayAttribute& Attribute,
                                      float OldValue, float NewValue);

    // GE 执行后调用（仅 Instant GE 修改 BaseValue 时触发）
    virtual void PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data);

    // GE 执行前调用
    virtual bool PreGameplayEffectExecute(const FGameplayEffectModCallbackData& Data);

    // --- 属性初始化 ---
    virtual void InitFromMetaDataTable(const UDataTable* DataTable);
};
```

### 自定义 AttributeSet 示例

```cpp
UCLASS()
class UMyAttributeSet : public UAttributeSet
{
    GENERATED_BODY()

public:
    // 生命值
    UPROPERTY(BlueprintReadOnly, ReplicatedUsing=OnRep_Health, Category="Attributes")
    FGameplayAttributeData Health;
    ATTRIBUTE_ACCESSORS(UMyAttributeSet, Health)

    // 最大生命值
    UPROPERTY(BlueprintReadOnly, ReplicatedUsing=OnRep_MaxHealth, Category="Attributes")
    FGameplayAttributeData MaxHealth;
    ATTRIBUTE_ACCESSORS(UMyAttributeSet, MaxHealth)

    // 攻击力
    UPROPERTY(BlueprintReadOnly, ReplicatedUsing=OnRep_AttackPower, Category="Attributes")
    FGameplayAttributeData AttackPower;
    ATTRIBUTE_ACCESSORS(UMyAttributeSet, AttackPower)

    // 伤害（Meta Attribute，不复制）
    UPROPERTY(BlueprintReadOnly, Category="Attributes")
    FGameplayAttributeData Damage;
    ATTRIBUTE_ACCESSORS(UMyAttributeSet, Damage)
};
```

## 核心钩子函数详解

### PreAttributeChange

```cpp
void UMyAttributeSet::PreAttributeChange(const FGameplayAttribute& Attribute, float& NewValue)
{
    Super::PreAttributeChange(Attribute, NewValue);

    // 在 CurrentValue 被修改前进行 Clamping
    // 注意: 这里修改的是 CurrentValue，不影响 BaseValue
    if (Attribute == GetMaxHealthAttribute())
    {
        NewValue = FMath::Max(NewValue, 1.0f);
    }
    if (Attribute == GetHealthAttribute())
    {
        NewValue = FMath::Clamp(NewValue, 0.0f, GetMaxHealth());
    }
}
```

### PostGameplayEffectExecute

```cpp
void UMyAttributeSet::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
{
    Super::PostGameplayEffectExecute(Data);

    // FGameplayEffectModCallbackData 包含:
    // - Data.EffectSpec:      触发此修改的 GE Spec
    // - Data.EvaluatedData:   计算后的修改数据
    // - Data.Target:          目标 ASC

    if (Data.EvaluatedData.Attribute == GetDamageAttribute())
    {
        // Damage 是一个 Meta Attribute
        float DamageValue = GetDamage();
        SetDamage(0.f);  // 清零 Meta Attribute

        // 将伤害应用到 Health
        float NewHealth = GetHealth() - DamageValue;
        SetHealth(FMath::Clamp(NewHealth, 0.0f, GetMaxHealth()));

        if (NewHealth <= 0.0f)
        {
            // 触发死亡逻辑...
        }
    }
}
```

### 钩子调用时序

```
GameplayEffect 被应用
  |
  v
[Duration/Infinite GE]              [Instant GE]
  |                                    |
  v                                    v
PreAttributeChange()               PreGameplayEffectExecute()
  |                                    |
  v                                    v
修改 CurrentValue                   修改 BaseValue
  |                                    |
  v                                    v
PostAttributeChange()              PostGameplayEffectExecute()
                                       |
                                       v
                                   PreAttributeChange() (因为 Base 变化导致 Current 也变)
                                       |
                                       v
                                   PostAttributeChange()
```

## Meta Attribute 模式

Meta Attribute 是一种设计模式，使用临时属性来传递计算值，不进行网络复制：

```
+-----------------+         +------------------+         +-----------------+
| Damage GE       |  --->   | Damage Attribute |  --->   | Health 减少     |
| (设置 Damage值) |         | (Meta,不复制)    |         | (在钩子中处理)  |
+-----------------+         +------------------+         +-----------------+
```

优势：
- 将伤害计算逻辑与属性修改逻辑解耦
- 可以在 `PostGameplayEffectExecute` 中集中处理护甲、格挡等计算
- Meta Attribute 不需要网络复制，节省带宽

## 属性的网络复制

使用 `DOREPLIFETIME_CONDITION_NOTIFY` 确保属性变化正确同步：

```cpp
void UMyAttributeSet::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    DOREPLIFETIME_CONDITION_NOTIFY(UMyAttributeSet, Health, COND_None, REPNOTIFY_Always);
    DOREPLIFETIME_CONDITION_NOTIFY(UMyAttributeSet, MaxHealth, COND_None, REPNOTIFY_Always);
    DOREPLIFETIME_CONDITION_NOTIFY(UMyAttributeSet, AttackPower, COND_None, REPNOTIFY_Always);
    // 注意: Damage 是 Meta Attribute，不复制
}

void UMyAttributeSet::OnRep_Health(const FGameplayAttributeData& OldHealth)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY(UMyAttributeSet, Health, OldHealth);
}
```

## Aggregator：属性聚合器

`FAggregator` 是属性值计算的核心引擎，管理所有作用于某个属性的修改器：

```
FAggregator (per Attribute)
  ├── BaseValue
  ├── Mods[Channel]
  │     ├── Additive[]      -> Mod1(+10), Mod2(+5)
  │     ├── Multiplicative[] -> Mod3(x1.2)
  │     ├── Division[]       -> (empty)
  │     └── Override[]       -> (empty)
  └── Evaluate() -> CurrentValue
```

计算公式：
```
CurrentValue = ((BaseValue + SumAdditive) * ProductMultiplicative) / ProductDivision
```
如果有 Override 修改器，则直接使用 Override 值。

## 属性初始化

### 通过 DataTable 初始化

```cpp
// 在 ASC 初始化时
void InitializeAttributes(UDataTable* AttributeDataTable)
{
    AbilitySystemComponent->InitStats(UMyAttributeSet::StaticClass(), AttributeDataTable);
}
```

### 通过 Instant GE 初始化

创建一个 Instant 类型的 GE，设置所有初始属性值，在游戏开始时应用。

## 小结

GAS 的属性系统提供了完善的属性管理框架：

1. **双层值模型**：`BaseValue`（永久值）与 `CurrentValue`（当前值）分离，使持续效果可以无损叠加和移除
2. **FGameplayAttribute**：轻量级属性引用，在编辑器中可视化选择属性
3. **UAttributeSet**：属性的容器，提供 `PreAttributeChange` / `PostGameplayEffectExecute` 等钩子
4. **Meta Attribute 模式**：通过临时属性传递计算中间值，实现伤害等复杂逻辑的解耦
5. **Aggregator 系统**：管理多个修改器的叠加计算，确保属性值精确
