# 第21.5节 Gameplay Tag 系统

## 源码位置

```
Engine/Source/Runtime/GameplayTags/Public/GameplayTagContainer.h
Engine/Source/Runtime/GameplayTags/Private/GameplayTagContainer.cpp
Engine/Source/Runtime/GameplayTags/Public/GameplayTagsManager.h
Engine/Source/Runtime/GameplayTags/Private/GameplayTagsManager.cpp
```

## 概述

Gameplay Tag 系统是 UE5 中一个独立于 GAS 但被 GAS 深度依赖的子系统。它提供了层级化的标签（Hierarchical Tags），形如 `Ability.Skill.Fireball`，用于标记、查询和过滤游戏中的各种对象和状态。GAS 的能力激活条件、效果免疫、Cue 触发等都依赖 Tag 系统。

## FGameplayTag：单个标签

```cpp
USTRUCT(BlueprintType)
struct FGameplayTag
{
    GENERATED_USTRUCT_BODY()

    // 标签名，如 "Ability.Skill.Fireball"
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category=GameplayTags)
    FName TagName;

    // 是否有效
    bool IsValid() const { return TagName != NAME_None; }

    // 匹配检查
    bool MatchesTag(const FGameplayTag& TagToCheck) const;
    bool MatchesTagExact(const FGameplayTag& TagToCheck) const;
    bool MatchesAny(const FGameplayTagContainer& ContainerToCheck) const;
    bool MatchesAnyExact(const FGameplayTagContainer& ContainerToCheck) const;

    // 获取父标签
    FGameplayTag RequestDirectParent() const;

    // 获取标签深度
    int32 GetTagDepth() const;
};
```

## 标签层级（Hierarchical Tags）

Gameplay Tag 使用点号（`.`）分隔的层级命名：

```
                        [Root]
                       /      \
                 Ability      State
                /    \         /   \
           Skill   Passive  Dead  Stunned
           /   \
      Fireball  IceBlast

标签示例:
  Ability.Skill.Fireball
  Ability.Skill.IceBlast
  Ability.Passive
  State.Dead
  State.Stunned
```

### 层级匹配规则

```cpp
FGameplayTag FireballTag = FGameplayTag::RequestGameplayTag("Ability.Skill.Fireball");
FGameplayTag SkillTag    = FGameplayTag::RequestGameplayTag("Ability.Skill");
FGameplayTag AbilityTag  = FGameplayTag::RequestGameplayTag("Ability");
FGameplayTag IceTag      = FGameplayTag::RequestGameplayTag("Ability.Skill.IceBlast");

// MatchesTag: 检查是否匹配（包含父标签层级匹配）
FireballTag.MatchesTag(AbilityTag);    // true  (Fireball 是 Ability 的子标签)
FireballTag.MatchesTag(SkillTag);      // true  (Fireball 是 Skill 的子标签)
FireballTag.MatchesTag(FireballTag);   // true  (精确匹配)
AbilityTag.MatchesTag(FireballTag);    // false (父标签不匹配子标签)
FireballTag.MatchesTag(IceTag);        // false (兄弟标签不匹配)

// MatchesTagExact: 仅精确匹配
FireballTag.MatchesTagExact(FireballTag);  // true
FireballTag.MatchesTagExact(SkillTag);     // false
```

### 匹配规则总结

```
MatchesTag(Other):
  A.B.C.MatchesTag(A)     = true   (子标签匹配父标签)
  A.B.C.MatchesTag(A.B)   = true   (子标签匹配祖先标签)
  A.B.C.MatchesTag(A.B.C) = true   (精确匹配)
  A.MatchesTag(A.B.C)     = false  (父标签不匹配子标签)
  A.B.MatchesTag(A.C)     = false  (不同分支不匹配)

MatchesTagExact(Other):
  仅当 TagName 完全相同时返回 true
```

## FGameplayTagContainer：标签容器

```cpp
USTRUCT(BlueprintType)
struct FGameplayTagContainer
{
    GENERATED_USTRUCT_BODY()

    // 容器中的标签数组
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category=GameplayTags)
    TArray<FGameplayTag> GameplayTags;

    // --- 查询操作 ---

    // 是否包含指定标签（层级匹配）
    bool HasTag(const FGameplayTag& TagToCheck) const;
    // 是否包含指定标签（精确匹配）
    bool HasTagExact(const FGameplayTag& TagToCheck) const;

    // 是否包含容器中的任一标签
    bool HasAny(const FGameplayTagContainer& ContainerToCheck) const;
    bool HasAnyExact(const FGameplayTagContainer& ContainerToCheck) const;

    // 是否包含容器中的所有标签
    bool HasAll(const FGameplayTagContainer& ContainerToCheck) const;
    bool HasAllExact(const FGameplayTagContainer& ContainerToCheck) const;

    // --- 修改操作 ---
    void AddTag(const FGameplayTag& TagToAdd);
    void AddTagFast(const FGameplayTag& TagToAdd);  // 不检查重复
    bool RemoveTag(const FGameplayTag& TagToRemove);
    void RemoveTags(const FGameplayTagContainer& TagsToRemove);

    int32 Num() const;
    bool IsEmpty() const;
};
```

### 容器查询示例

```
Container: [Ability.Skill, State.Buff.Speed, Item.Weapon.Sword]

HasTag(Ability)            = true   (层级匹配 Ability.Skill)
HasTag(Ability.Skill)      = true   (精确存在)
HasTag(Ability.Passive)    = false  (不同分支)
HasTagExact(Ability)       = false  (容器中没有精确的 "Ability")
HasAny([State.Buff, Item]) = true   (State.Buff 匹配 State.Buff.Speed)
HasAll([Ability, State])   = true   (两者都通过层级匹配存在)
```

## FGameplayTagCountContainer：带引用计数的标签容器

ASC 内部使用带计数的标签容器来跟踪 Tag 状态：

```cpp
struct FGameplayTagCountContainer
{
    // 显式添加的标签及其计数
    TMap<FGameplayTag, int32> ExplicitTagCountMap;

    // 包含隐式父标签的计数
    TMap<FGameplayTag, int32> GameplayTagCountMap;

    // Tag 变化时的回调
    FGameplayTagCountChangedDelegate OnAnyTagChanged;

    void UpdateTagCount(const FGameplayTag& Tag, int32 CountDelta);
    bool HasMatchingGameplayTag(FGameplayTag TagToCheck) const;
    int32 GetTagCount(FGameplayTag TagToCheck) const;
};
```

### 引用计数机制

```
添加 State.Buff.Speed:
  ExplicitTagCountMap: { State.Buff.Speed: 1 }
  GameplayTagCountMap: { State: 1, State.Buff: 1, State.Buff.Speed: 1 }

再次添加 State.Buff.Speed:
  ExplicitTagCountMap: { State.Buff.Speed: 2 }
  GameplayTagCountMap: { State: 2, State.Buff: 2, State.Buff.Speed: 2 }

添加 State.Buff.Armor:
  ExplicitTagCountMap: { State.Buff.Speed: 2, State.Buff.Armor: 1 }
  GameplayTagCountMap: { State: 3, State.Buff: 3, State.Buff.Speed: 2, State.Buff.Armor: 1 }

移除一次 State.Buff.Speed:
  ExplicitTagCountMap: { State.Buff.Speed: 1, State.Buff.Armor: 1 }
  GameplayTagCountMap: { State: 2, State.Buff: 2, State.Buff.Speed: 1, State.Buff.Armor: 1 }
```

## UGameplayTagsManager：标签管理器

单例管理器，负责标签的注册、查询和验证：

```cpp
class UGameplayTagsManager : public UObject
{
    // 请求（获取或创建）一个标签
    static FGameplayTag RequestGameplayTag(FName TagName, bool ErrorIfNotFound = true);

    // 从字符串请求标签容器
    static FGameplayTagContainer RequestGameplayTagContainer(
        const TArray<FString>& TagStrings);

    // 检查标签是否已注册
    bool IsValidGameplayTag(const FGameplayTag& Tag) const;

    // 获取标签的所有子标签
    void RequestAllChildTags(const FGameplayTag& GameplayTag,
                              FGameplayTagContainer& TagContainer) const;

    // 标签树的根节点
    TSharedPtr<FGameplayTagNode> GameplayRootTag;
};
```

### 标签注册方式

1. **INI 配置文件**（`DefaultGameplayTags.ini`）
2. **DataTable**（GameplayTag DataTable Asset）
3. **C++ 原生声明**：

```cpp
// 在 .h 文件中
UE_DECLARE_GAMEPLAY_TAG_EXTERN(TAG_Ability_Skill_Fireball);

// 在 .cpp 文件中
UE_DEFINE_GAMEPLAY_TAG(TAG_Ability_Skill_Fireball, "Ability.Skill.Fireball");

// 使用 FNativeGameplayTag（UE5 推荐方式）
namespace MyTags
{
    UE_DEFINE_GAMEPLAY_TAG(Ability_Skill_Fireball, "Ability.Skill.Fireball");
}
```

## 标签在 GAS 中的应用

### 1. 能力 Tag 配置

```
UGameplayAbility::AbilityTags            描述此能力的标签
UGameplayAbility::CancelAbilitiesWithTag 激活此能力时取消带有这些标签的其他能力
UGameplayAbility::BlockAbilitiesWithTag  激活此能力时阻止这些标签的能力激活
UGameplayAbility::ActivationRequiredTags 需要 Owner 拥有的标签才能激活
UGameplayAbility::ActivationBlockedTags  Owner 拥有这些标签则不能激活
```

### 2. GameplayEffect Tag 控制

```
UGameplayEffect -> AssetTagsComponent       GE 自身的标签
UGameplayEffect -> TargetTagsComponent       应用后赋予/移除目标的标签
UGameplayEffect -> TargetTagRequirements     应用条件标签要求
UGameplayEffect -> BlockAbilityTags          阻止能力的标签
```

### 3. GameplayCue 触发

GameplayCue 通过匹配 `GameplayCue.XXX` 格式的标签来触发：

```
GameplayCue.Ability.Fireball.Impact    -> 火球命中特效
GameplayCue.State.Buff.Speed           -> 加速 Buff 视觉效果
```

## FGameplayTagQuery：标签查询表达式

用于构建复杂的标签匹配条件：

```cpp
USTRUCT(BlueprintType)
struct FGameplayTagQuery
{
    // 构建查询
    static FGameplayTagQuery MakeQuery_MatchAnyTags(const FGameplayTagContainer& Tags);
    static FGameplayTagQuery MakeQuery_MatchAllTags(const FGameplayTagContainer& Tags);
    static FGameplayTagQuery MakeQuery_MatchNoTags(const FGameplayTagContainer& Tags);

    // 执行查询
    bool Matches(const FGameplayTagContainer& Tags) const;
};
```

支持嵌套的 AND/OR/NOT 逻辑组合：

```
Query = ALL(
    ANY(State.Buff.Speed, State.Buff.Armor),
    NOT(State.Dead)
)

含义: 必须有 Speed 或 Armor buff 之一，且不能处于死亡状态
```

## 标签网络同步

在 ASC 中，标签通过 `FMinimalReplicationTagCountMap` 进行高效的网络复制：

```cpp
USTRUCT()
struct FMinimalReplicationTagCountMap
{
    // 仅复制标签名及其计数，不复制完整的层级关系
    UPROPERTY()
    TArray<FGameplayTag> Tags;

    UPROPERTY()
    TArray<int32> TagCounts;
};
```

## 小结

Gameplay Tag 系统是 GAS 的基础设施层：

1. **层级命名**：`A.B.C` 格式天然支持分类和继承关系
2. **灵活匹配**：`MatchesTag`（层级匹配）和 `MatchesTagExact`（精确匹配）覆盖不同需求
3. **引用计数**：`FGameplayTagCountContainer` 确保多个效果同时添加/移除同一标签时不会丢失
4. **查询表达式**：`FGameplayTagQuery` 支持 AND/OR/NOT 复合条件
5. **深度集成 GAS**：能力激活条件、效果应用条件、Cue 触发全部基于 Tag
