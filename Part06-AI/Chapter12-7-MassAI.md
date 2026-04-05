# 第12.7节 MassAI 大规模 AI 框架

> **源码路径**：
> - `Engine/Source/Runtime/MassEntity/Public/`
> - `Engine/Plugins/Runtime/MassGameplay/`
> **核心类**：`FMassEntityManager`、`FMassArchetypeHandle`、`UMassProcessor`、`FMassFragment`

---

## 1. MassAI 概述

MassAI 是 UE5 引入的面向大规模 AI 的框架，基于 Data-Oriented Design (DOD) 和 Entity Component System (ECS) 架构。它能高效管理数千甚至数万个 AI Entity，远超传统行为树 + Actor 模式的规模上限。

```
传统 AI:                         MassAI:
┌──────────────────┐             ┌──────────────────────────────┐
│ AActor + Components│           │ Entity = ID + Fragments      │
│ UBehaviorTree    │             │ (纯数据，无 UObject 开销)    │
│ UBlackboard      │             │                              │
│ ~2KB 每个 AI     │             │ Fragment ≈ Component 的数据  │
│ 上限: ~100-200   │             │ ~200 Bytes 每个 Entity       │
└──────────────────┘             │ 上限: ~10,000+               │
                                 └──────────────────────────────┘
```

---

## 2. 核心概念

### 2.1 Entity (实体)

```
Entity = 一个轻量级 ID (FMassEntityHandle)
    - 不是 UObject
    - 不是 Actor
    - 只是索引 + 版本号
    - 开销极小
```

### 2.2 Fragment (片段 = 数据组件)

```cpp
// Fragment 是纯数据结构
USTRUCT()
struct FMassTransformFragment : public FMassFragment
{
    GENERATED_BODY()
    FTransform Transform;
};

USTRUCT()
struct FMassVelocityFragment : public FMassFragment
{
    GENERATED_BODY()
    FVector Velocity;
};

USTRUCT()
struct FMassHealthFragment : public FMassFragment
{
    GENERATED_BODY()
    float CurrentHealth;
    float MaxHealth;
};
```

### 2.3 Tag (标签)

```cpp
// Tag 是无数据的标记，用于分类
USTRUCT()
struct FMassIsAliveTag : public FMassTag
{
    GENERATED_BODY()
};

USTRUCT()
struct FMassIsCombatTag : public FMassTag
{
    GENERATED_BODY()
};
```

### 2.4 Archetype (原型)

```
Archetype = Fragment + Tag 的组合类型
    Archetype A: [Transform, Velocity, Health, IsAlive]
    Archetype B: [Transform, Velocity, Health, IsAlive, IsCombat]

相同 Archetype 的 Entity 数据连续存储在内存中
    → 极高的 Cache 命中率
```

---

## 3. FMassEntityManager

```cpp
class FMassEntityManager
{
public:
    // 创建 Entity
    FMassEntityHandle CreateEntity(
        const FMassArchetypeHandle& Archetype);

    // 批量创建
    void BatchCreateEntities(
        const FMassArchetypeHandle& Archetype,
        int32 Count,
        TArray<FMassEntityHandle>& OutEntities);

    // 销毁 Entity
    void DestroyEntity(FMassEntityHandle Entity);

    // 添加/移除 Fragment
    void AddFragmentToEntity(FMassEntityHandle Entity,
                              const UScriptStruct* FragmentType);
    void RemoveFragmentFromEntity(FMassEntityHandle Entity,
                                   const UScriptStruct* FragmentType);

    // 获取 Fragment 数据
    template<typename T>
    T& GetFragmentDataChecked(FMassEntityHandle Entity);
};
```

---

## 4. UMassProcessor — 处理器

Processor 是 MassAI 的逻辑执行单元，类似 ECS 中的 System：

```cpp
UCLASS(Abstract)
class UMassProcessor : public UObject
{
public:
    // 配置查询（指定操作的 Fragment 类型）
    virtual void ConfigureQueries() = 0;

    // 执行逻辑
    virtual void Execute(FMassEntityManager& EntityManager,
                         FMassExecutionContext& Context) = 0;

    // 执行阶段
    UPROPERTY(EditAnywhere)
    EMassProcessingPhase ProcessingPhase;

protected:
    // 查询：指定读写哪些 Fragment
    FMassEntityQuery EntityQuery;
};
```

### 使用示例

```cpp
UCLASS()
class UMassMovementProcessor : public UMassProcessor
{
public:
    virtual void ConfigureQueries() override
    {
        EntityQuery.AddRequirement<FMassTransformFragment>(
            EMassFragmentAccess::ReadWrite);
        EntityQuery.AddRequirement<FMassVelocityFragment>(
            EMassFragmentAccess::ReadOnly);
        EntityQuery.AddTagRequirement<FMassIsAliveTag>(
            EMassFragmentPresence::All);
    }

    virtual void Execute(FMassEntityManager& EntityManager,
                         FMassExecutionContext& Context) override
    {
        EntityQuery.ForEachEntityChunk(EntityManager, Context,
            [](FMassExecutionContext& Context)
            {
                // 批量处理同一 Archetype 的所有 Entity
                auto Transforms = Context.GetMutableFragmentView<
                    FMassTransformFragment>();
                auto Velocities = Context.GetFragmentView<
                    FMassVelocityFragment>();
                float DeltaTime = Context.GetDeltaTimeSeconds();

                for (int32 i = 0; i < Context.GetNumEntities(); ++i)
                {
                    FVector NewPos = Transforms[i].Transform.GetLocation()
                                   + Velocities[i].Velocity * DeltaTime;
                    Transforms[i].Transform.SetLocation(NewPos);
                }
            });
    }
};
```

---

## 5. 内存布局：Archetype Chunk

```
Archetype A: [Transform, Velocity, Health]

内存布局 (Chunk):
┌──────────────────────────────────────────────────┐
│ Transform[0] Transform[1] Transform[2] ... [N]   │  ← 连续
├──────────────────────────────────────────────────┤
│ Velocity[0]  Velocity[1]  Velocity[2]  ... [N]   │  ← 连续
├──────────────────────────────────────────────────┤
│ Health[0]    Health[1]    Health[2]    ... [N]    │  ← 连续
└──────────────────────────────────────────────────┘

SoA (Structure of Arrays) 布局
    → CPU Cache Line 友好
    → SIMD 优化友好
    → 批量处理高效
```

---

## 6. 与传统行为树的区别

```
+--------------------+--------------------+--------------------+
| 特性               | 行为树             | MassAI             |
+--------------------+--------------------+--------------------+
| 数据模型           | OOP (UObject)      | DOD (SoA Fragment) |
| 每 AI 开销         | ~2-5 KB            | ~100-500 Bytes     |
| 可管理数量         | ~100-200           | ~10,000+           |
| 决策复杂度         | 高（深度树）       | 中（简单规则）     |
| 动态行为切换       | 容易               | 需要架构设计       |
| 适用场景           | Boss/伙伴/重要NPC  | 群众/士兵/野生动物 |
| 调试便利性         | 可视化调试器       | 需要专用工具       |
| 感知/Blackboard   | 内建支持           | 需自行实现         |
+--------------------+--------------------+--------------------+
```

---

## 7. MassAI 模块组成

```
Engine/Plugins/Runtime/MassGameplay/
    ├── MassEntity        ← 核心 Entity 管理
    ├── MassActors        ← Entity↔Actor 桥接
    ├── MassCommon        ← 通用 Fragment
    ├── MassMovement      ← 移动处理器
    ├── MassNavigation    ← 导航集成
    ├── MassRepresentation← LOD 表现
    ├── MassSpawner       ← 批量生成
    ├── MassSignals       ← 信号系统
    ├── MassSmartObjects   ← 智能对象交互
    └── MassLOD           ← LOD 管理
```

---

## 8. LOD 与表现管理

MassAI 使用分级表现系统：

```
距离/重要性                  表现级别
    近距离 (< 50m)          → High: 完整 Skeletal Mesh + 动画
    中距离 (50-200m)        → Medium: 简化 Mesh + 简化动画
    远距离 (200-500m)       → Low: ISM (Instanced Static Mesh)
    极远距离 (> 500m)       → None: 仅数据更新，无渲染

通过 MassRepresentation 自动管理 LOD 切换
```

---

## 9. 小结

MassAI 是 UE5 面向大规模 AI 的 Data-Oriented 框架。它以 Entity-Fragment-Tag 替代传统的 Actor-Component 模型，通过 SoA 内存布局和批量 Processor 执行实现了数量级的性能提升。适合需要管理大量简单行为 AI（如群众、军队、野生动物）的场景，与传统行为树形成互补。
