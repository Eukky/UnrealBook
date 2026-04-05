# 第21.3节 FGameplayEffect 与属性修改

## 源码位置

```
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffect.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/GameplayEffect.cpp
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffectTypes.h
Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffectAggregator.h
```

## 概述

`UGameplayEffect`（简称 GE）是 GAS 中用于修改属性、赋予 Tag、触发 GameplayCue 的核心数据资产。GE 本身是不可变的资产（CDO），运行时通过 `FGameplayEffectSpec`（Spec）实例化使用。自 UE5.3 起，GE 采用了模块化的 `UGameplayEffectComponent` 架构，取代了原有的单体式设计。

## GE 版本演进

```cpp
UENUM()
enum class EGameplayEffectVersion : uint8
{
    Monolithic,          // UE5.3 之前的单体式
    Modular53,           // UE5.3 引入的模块化
    AbilitiesComponent53 // 能力授予移入独立 Component
};
```

## Duration 类型

GE 的生命周期由 `EGameplayEffectDurationType` 决定：

```cpp
UENUM(BlueprintType)
enum class EGameplayEffectDurationType : uint8
{
    Instant,    // 即时执行，不进入 ActiveGameplayEffects 容器
    Infinite,   // 无限持续，直到被手动移除
    HasDuration // 有固定持续时间
};
```

### 三种 Duration 类型对比

```
+-------------+-------------------+---------------------+-----------------+
| 类型        | 进入 Active 容器  | 属性修改方式        | 典型用途        |
+-------------+-------------------+---------------------+-----------------+
| Instant     | 否                | 直接修改 BaseValue  | 伤害、治疗      |
| HasDuration | 是                | 修改 CurrentValue   | Buff、Debuff    |
|             |                   | (到期自动移除)      |                 |
| Infinite    | 是                | 修改 CurrentValue   | 被动效果、      |
|             |                   | (需手动移除)        | 装备属性加成    |
+-------------+-------------------+---------------------+-----------------+
```

## 修改器：FGameplayModifierInfo

每个 GE 可以包含多个修改器（Modifier），定义如何修改目标属性：

```cpp
USTRUCT(BlueprintType)
struct FGameplayModifierInfo
{
    GENERATED_USTRUCT_BODY()

    // 要修改的属性
    UPROPERTY(EditDefaultsOnly, Category=GameplayModifier)
    FGameplayAttribute Attribute;

    // 修改运算类型：加法、乘法、除法、覆盖
    UPROPERTY(EditDefaultsOnly, Category=GameplayModifier)
    TEnumAsByte<EGameplayModOp::Type> ModifierOp;

    // 数值计算方式
    UPROPERTY(EditDefaultsOnly, Category=GameplayModifier)
    FGameplayEffectModifierMagnitude ModifierMagnitude;
};
```

### 运算类型

```cpp
UENUM(BlueprintType)
namespace EGameplayModOp
{
    enum Type : int
    {
        Additive = 0,    // 加法：Attribute += Magnitude
        Multiplicitive,  // 乘法：Attribute *= Magnitude
        Division,        // 除法：Attribute /= Magnitude
        Override,        // 覆盖：Attribute = Magnitude
    };
}
```

### 修改器运算顺序（Aggregator Channel）

```
BaseValue
    |
    v
[Additive 叠加]     sum(all additive mods)
    |
    v
[Multiplicative 叠加] product(all multiplicative mods)
    |
    v
[Division 叠加]      divisor(all division mods)
    |
    v
[Override]           last override wins
    |
    v
CurrentValue (最终值)
```

## Magnitude 计算方式

```cpp
UENUM()
enum class EGameplayEffectMagnitudeCalculation : uint8
{
    ScalableFloat,            // 简单可缩放浮点数（支持曲线表）
    AttributeBased,           // 基于属性值计算
    CustomCalculationClass,   // 自定义计算类
    SetByCaller,              // 由调用者显式设置
};
```

### ScalableFloat

最常用的方式，可选绑定 CurveTable 按等级缩放：

```cpp
USTRUCT(BlueprintType)
struct FScalableFloat
{
    UPROPERTY(EditDefaultsOnly)
    float Value;                     // 基础值

    UPROPERTY(EditDefaultsOnly)
    FCurveTableRowHandle Curve;      // 可选的曲线表引用
};
```

### AttributeBased

根据另一个属性的值计算：

```cpp
USTRUCT()
struct FAttributeBasedFloat
{
    FGameplayEffectAttributeCaptureDefinition BackingAttribute;
    EAttributeBasedFloatCalculationType AttributeCalculationType;
    FGameplayTagContainer SourceTagFilter;
    FGameplayTagContainer TargetTagFilter;
};
```

### SetByCaller

运行时动态设置数值：

```cpp
// 应用 GE 时，通过 Tag 或 Name 设置数值
FGameplayEffectSpecHandle SpecHandle = ASC->MakeOutgoingSpec(DamageEffect, Level, Context);
SpecHandle.Data->SetSetByCallerMagnitude(DamageTag, 50.0f);
ASC->ApplyGameplayEffectSpecToSelf(*SpecHandle.Data.Get());
```

## FGameplayEffectSpec

GE 的运行时实例，包含所有运行时参数：

```cpp
USTRUCT(BlueprintType)
struct FGameplayEffectSpec
{
    // 引用的 GE CDO
    UPROPERTY()
    TObjectPtr<const UGameplayEffect> Def;

    // 所有已计算的修改器
    TArray<FGameplayEffectModifiedAttribute> ModifiedAttributes;

    // 捕获的属性值（快照）
    TArray<FGameplayEffectAttributeCaptureSpec> CapturedRelevantAttributes;

    // 效果等级
    float Level;

    // 持续时间
    FGameplayEffectModifierMagnitude Duration;

    // 周期
    float Period;

    // 效果上下文（施法者、目标等）
    FGameplayEffectContextHandle EffectContext;

    // SetByCaller 数值
    TMap<FGameplayTag, float> SetByCallerTagMagnitudes;
};
```

## 堆叠规则

GE 支持堆叠（Stacking），用于控制同类型效果如何叠加：

```cpp
UENUM()
enum class EGameplayEffectStackingType : uint8
{
    None,                // 不堆叠，每次应用创建新实例
    AggregateBySource,   // 按来源聚合（同一来源叠加，不同来源独立）
    AggregateByTarget    // 按目标聚合（所有来源共享栈数）
};
```

### 堆叠配置

```cpp
// 在 UGameplayEffect 中
UPROPERTY(EditDefaultsOnly, Category=Stacking)
EGameplayEffectStackingType StackingType;

UPROPERTY(EditDefaultsOnly, Category=Stacking)
int32 StackLimitCount;                        // 最大栈数

UPROPERTY(EditDefaultsOnly, Category=Stacking)
EGameplayEffectStackingDurationPolicy StackDurationRefreshPolicy;  // 刷新/重置

UPROPERTY(EditDefaultsOnly, Category=Stacking)
EGameplayEffectStackingPeriodPolicy StackPeriodResetPolicy;
```

### 堆叠行为示意

```
AggregateByTarget (最大栈数 = 5):

来源A 应用 -> 栈数: 1
来源B 应用 -> 栈数: 2
来源A 应用 -> 栈数: 3  (同一 GE 类型)
来源C 应用 -> 栈数: 4
来源A 应用 -> 栈数: 5  (达到上限)
来源D 应用 -> 栈数: 5  (不再增加)

AggregateBySource (最大栈数 = 3):

来源A 应用 -> [A:1]
来源A 应用 -> [A:2]
来源B 应用 -> [A:2, B:1]  (B 独立计数)
来源A 应用 -> [A:3, B:1]  (A 达到上限)
```

## UGameplayEffectComponent（UE5.3+ 模块化架构）

```
UGameplayEffect
  └── GEComponents[] (TArray<UGameplayEffectComponent*>)
        ├── AssetTagsGameplayEffectComponent          // 资产 Tags
        ├── TargetTagsGameplayEffectComponent          // 目标 Tags 控制
        ├── TargetTagRequirementsGameplayEffectComponent // 目标 Tag 要求
        ├── BlockAbilityTagsGameplayEffectComponent    // 阻止能力 Tags
        ├── AdditionalEffectsGameplayEffectComponent   // 附加效果
        ├── ImmunityGameplayEffectComponent            // 免疫
        ├── RemoveOtherGameplayEffectComponent         // 移除其他效果
        ├── ChanceToApplyGameplayEffectComponent       // 应用概率
        └── CustomCanApplyGameplayEffectComponent      // 自定义应用条件
```

## ActiveGameplayEffect

当一个有持续时间的 GE 被应用后，它以 `FActiveGameplayEffect` 的形式存在于 `FActiveGameplayEffectsContainer` 中：

```cpp
USTRUCT()
struct FActiveGameplayEffect : public FFastArraySerializerItem
{
    FActiveGameplayEffectHandle Handle;      // 唯一句柄
    FGameplayEffectSpec Spec;                // 运行时 Spec
    FPredictionKey PredictionKey;            // 预测 Key
    float StartServerWorldTime;              // 服务器起始时间
    float StartWorldTime;                    // 本地起始时间
    float Duration;                          // 持续时间
    float Period;                            // 周期间隔
    bool bIsInhibited;                       // 是否被抑制
};
```

## 应用流程

```
ApplyGameplayEffectSpecToSelf(Spec)
  ├── CheckCanApplyGameplayEffect()         // 检查应用条件
  │     ├── Tag 要求检查
  │     ├── 免疫检查
  │     └── CustomCanApply 检查
  ├── [Instant] ExecuteActiveEffectsFrom()  // 即时执行
  │     └── 直接修改 BaseValue
  ├── [Duration/Infinite] AddActiveGameplayEffect()
  │     ├── 检查堆叠规则
  │     ├── 创建 FActiveGameplayEffect
  │     ├── 注册到 ActiveGameplayEffects
  │     ├── 应用修改器到 CurrentValue
  │     └── 触发 GameplayCue（如有配置）
  └── 广播 OnGameplayEffectApplied 委托
```

## 周期性效果（Periodic Effects）

Duration/Infinite 类型的 GE 可以配置周期性执行：

```cpp
UPROPERTY(EditDefaultsOnly, Category="Period")
float Period;  // 执行间隔（秒）

UPROPERTY(EditDefaultsOnly, Category="Period")
bool bExecutePeriodicEffectOnApplication;  // 应用时是否立即执行一次
```

周期效果的每次 Tick 会调用 `ExecutePeriodicEffect()`，相当于每次都执行一个 Instant 效果。

## 小结

`UGameplayEffect` 是 GAS 中数据驱动属性修改的核心机制：

1. **三种 Duration 类型**提供了从即时伤害到永久被动的完整覆盖
2. **Modifier 系统**通过加法/乘法/除法/覆盖四种运算和 Aggregator 通道实现精确的属性计算
3. **四种 Magnitude 计算方式**（ScalableFloat、AttributeBased、CustomCalculation、SetByCaller）适应从简单到复杂的各种需求
4. **堆叠规则**控制同类效果如何叠加
5. **UE5.3 模块化 Component**架构使 GE 功能可以按需组合，提升了可扩展性
