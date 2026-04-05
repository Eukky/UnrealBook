# 第21章 Gameplay Ability System (GAS)

> **源码路径**：`Engine/Plugins/Runtime/GameplayAbilities/`

GAS 是 UE5 的技能与属性框架，提供 Ability 生命周期管理、GameplayEffect 属性修改、GameplayTag 条件判定和网络预测等核心功能。本章从 AbilitySystemComponent 出发，逐层分析 GAS 各子系统的设计与实现。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 21.1 | [Chapter21-1-AbilitySystemComponent.md](Chapter21-1-AbilitySystemComponent.md) | UAbilitySystemComponent |
| 21.2 | [Chapter21-2-GameplayAbility.md](Chapter21-2-GameplayAbility.md) | UGameplayAbility 生命周期 |
| 21.3 | [Chapter21-3-GameplayEffect.md](Chapter21-3-GameplayEffect.md) | FGameplayEffect 与属性修改 |
| 21.4 | [Chapter21-4-Attributes.md](Chapter21-4-Attributes.md) | FGameplayAttribute / UAttributeSet |
| 21.5 | [Chapter21-5-GameplayTags.md](Chapter21-5-GameplayTags.md) | Gameplay Tag 系统 |
| 21.6 | [Chapter21-6-GameplayCue.md](Chapter21-6-GameplayCue.md) | Gameplay Cue |
| 21.7 | [Chapter21-7-GAS-Prediction.md](Chapter21-7-GAS-Prediction.md) | 预测与网络同步 |
