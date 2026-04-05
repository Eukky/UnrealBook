# 第12.4节 环境查询系统 (EQS)

> **源码路径**：`Engine/Source/Runtime/AIModule/Classes/EnvironmentQuery/`
> **核心类**：`UEnvQuery`、`UEnvQueryGenerator`、`UEnvQueryTest`、`UEnvQueryManager`

---

## 1. EQS 概述

Environment Query System (EQS) 是 UE5 的空间推理系统。它允许 AI 在环境中搜索满足特定条件的最佳位置或 Actor，典型用途包括寻找掩体、巡逻点、攻击位置等。

```
EQS 查询流程:
    1. Generator 生成候选项 (Items)
    2. Test 对每个候选项评分/过滤
    3. 返回得分最高的候选项

    [Generator: Grid]      → 生成网格点
         │
    [Test: Distance]       → 按距离评分
         │
    [Test: Trace]          → 射线检测可达性
         │
    [Test: PathExist]      → 路径可达性
         │
    结果: 得分最高的位置
```

---

## 2. UEnvQuery 资产

```cpp
UCLASS(BlueprintType, MinimalAPI)
class UEnvQuery : public UDataAsset
{
    GENERATED_BODY()

public:
    // 查询选项列表（每个选项是 Generator + Tests 的组合）
    UPROPERTY()
    TArray<TObjectPtr<UEnvQueryOption>> Options;
};

UCLASS(MinimalAPI)
class UEnvQueryOption : public UObject
{
    // 生成器
    UPROPERTY()
    TObjectPtr<UEnvQueryGenerator> Generator;

    // 测试列表
    UPROPERTY()
    TArray<TObjectPtr<UEnvQueryTest>> Tests;
};
```

---

## 3. UEnvQueryGenerator — 候选项生成

```cpp
UCLASS(Abstract)
class UEnvQueryGenerator : public UEnvQueryNode
{
public:
    // 生成候选项
    virtual void GenerateItems(FEnvQueryInstance& QueryInstance) const = 0;

    // 候选项类型
    UPROPERTY()
    TSubclassOf<UEnvQueryItemType> ItemType;
    // UEnvQueryItemType_Point — 位置点
    // UEnvQueryItemType_Actor — Actor
};
```

### 内置 Generator

```
+------------------------------------+----------------------------------+
| Generator                          | 功能                              |
+------------------------------------+----------------------------------+
| UEnvQueryGenerator_OnCircle        | 在圆上生成等间距点               |
| UEnvQueryGenerator_SimpleGrid      | 在矩形网格上生成点               |
| UEnvQueryGenerator_PathingGrid     | 在可导航区域网格上生成点         |
| UEnvQueryGenerator_Donut           | 环形区域生成                     |
| UEnvQueryGenerator_CurrentLocation | 当前位置（单点）                 |
| UEnvQueryGenerator_ActorsOfClass   | 指定类的所有 Actor               |
| UEnvQueryGenerator_BlueprintBase   | Blueprint 自定义                 |
+------------------------------------+----------------------------------+
```

---

## 4. UEnvQueryTest — 评分与过滤

```cpp
UCLASS(Abstract)
class UEnvQueryTest : public UEnvQueryNode
{
public:
    // 运行测试
    virtual void RunTest(FEnvQueryInstance& QueryInstance) const = 0;

    // 测试用途：过滤 or 评分
    UPROPERTY(EditAnywhere)
    EEnvTestPurpose TestPurpose;
    // FilterOnly / ScoreOnly / FilterAndScore

    // 过滤类型
    UPROPERTY(EditAnywhere)
    EEnvTestFilterType FilterType;
    // Minimum / Maximum / Range / Match

    // 评分方程
    UPROPERTY(EditAnywhere)
    EEnvTestScoreEquation ScoringEquation;
    // Linear / Square / InverseLinear / Constant

    // 评分权重
    UPROPERTY(EditAnywhere)
    float ScoringFactor;
};
```

### 内置 Test

```
+----------------------------------+-------------------------------+
| Test                             | 功能                          |
+----------------------------------+-------------------------------+
| UEnvQueryTest_Distance           | 到 Context 的距离             |
| UEnvQueryTest_Trace              | 射线检测（视线可达性）        |
| UEnvQueryTest_PathfindingBatch   | 批量路径查找可达性            |
| UEnvQueryTest_Dot                | 方向点积（朝向检查）          |
| UEnvQueryTest_GameplayTags       | Gameplay Tag 匹配            |
| UEnvQueryTest_Overlap            | 碰撞重叠检测                 |
| UEnvQueryTest_Random             | 随机评分（打破平局）          |
+----------------------------------+-------------------------------+
```

---

## 5. EQS 执行流程

```
请求查询:
    UEnvQueryManager::RunQuery(QueryTemplate, Querier)
        │
        ├── 创建 FEnvQueryInstance
        │
        ├── Phase 1: Generate Items
        │       Generator->GenerateItems(Instance)
        │       → 产生 N 个候选 Item
        │
        ├── Phase 2: Run Tests (逐个 Test)
        │       for each Test:
        │           Test->RunTest(Instance)
        │           ├── FilterOnly → 移除不满足条件的 Item
        │           ├── ScoreOnly → 计算每个 Item 的分数
        │           └── FilterAndScore → 两者都做
        │
        ├── Phase 3: 归一化 + 加权求和
        │       FinalScore = Σ(NormalizedTestScore × Weight)
        │
        └── Phase 4: 排序返回
                Items 按 FinalScore 降序排列
                → 得分最高的 Item 为最佳结果
```

---

## 6. EQS Context

Context 定义了查询中的参考对象：

```cpp
UCLASS(Abstract)
class UEnvQueryContext : public UObject
{
public:
    virtual void ProvideContext(
        FEnvQueryInstance& QueryInstance,
        FEnvQueryContextData& ContextData) const = 0;
};
```

内置 Context：

```
UEnvQueryContext_Querier         ← 发起查询的 AI (通常是自身)
UEnvQueryContext_Item            ← 当前候选项
UEnvQueryContext_BlueprintBase   ← Blueprint 自定义
```

---

## 7. EQS 与行为树集成

```cpp
// 通过行为树 Task 执行 EQS 查询
UCLASS()
class UBTTask_RunEQSQuery : public UBTTask_BlackboardBase
{
    UPROPERTY(EditAnywhere)
    TObjectPtr<UEnvQuery> QueryTemplate;

    virtual EBTNodeResult::Type ExecuteTask(...) override
    {
        // 异步运行 EQS 查询
        QueryRequest.Execute();
        return EBTNodeResult::InProgress;
    }

    // 查询完成回调
    void OnQueryFinished(TSharedPtr<FEnvQueryResult> Result)
    {
        // 将最佳结果写入 Blackboard
        AActor* BestActor = Result->GetItemAsActor(0);
        Blackboard->SetValueAsObject(BBKey, BestActor);
        FinishLatentTask(Succeeded);
    }
};
```

典型行为树结构：

```
[Sequence]
    ├── [EQS: FindCoverPoint]    ← 查询最佳掩体位置
    │       写入 BB: "CoverLocation"
    ├── [MoveTo: CoverLocation]  ← 移动到该位置
    └── [Wait: 3s]               ← 躲避等待
```

---

## 8. 异步执行与分帧

EQS 查询可能涉及大量计算，支持分帧执行：

```
帧 1: Generate 1000 个 Item
帧 2: 运行 Test 1 (Distance) → 剩余 600
帧 3: 运行 Test 2 (Trace)    → 剩余 200
帧 4: 运行 Test 3 (Path)     → 剩余 50
帧 5: 评分排序 → 返回结果

每帧时间预算可配:
    ai.EQS.MaxAllowedTestingTime = 0.002  // 每帧 2ms
```

---

## 9. 小结

EQS 是 UE5 AI 的空间推理引擎，通过 Generator 生成候选项 + Test 评分过滤的管线模式，实现了灵活的环境查询。它与行为树紧密集成（通过 `UBTTask_RunEQSQuery`），查询结果通过 Blackboard 传递给后续节点。分帧异步执行确保了大规模查询不会造成帧率卡顿。
