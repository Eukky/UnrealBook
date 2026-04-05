# 第12.2节 行为树

> **源码路径**：
> - `Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BehaviorTree.h`
> - `Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BTNode.h`
> - `Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BTTaskNode.h`
> - `Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BTDecorator.h`
> - `Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BTService.h`
> **核心类**：`UBehaviorTree`、`UBTNode`、`UBTTaskNode`、`UBTDecorator`、`UBTService`

---

## 1. 行为树概述

UE5 的行为树 (Behavior Tree, BT) 是一种层级化的 AI 决策结构，用于定义 AI 角色的行为逻辑。

```
                [Root]
                  │
            [Selector]              ← 选择器：依次尝试子节点
           /          \
    [Sequence]    [Sequence]        ← 序列器：依次执行子节点
     /      \       /      \
  [Task1] [Task2] [Task3] [Task4]   ← 任务：执行具体行为
```

---

## 2. UBehaviorTree 资产

```cpp
UCLASS(BlueprintType, MinimalAPI)
class UBehaviorTree : public UObject
{
    GENERATED_BODY()

public:
    // 根节点（始终是 Composite 节点）
    UPROPERTY()
    TObjectPtr<UBTCompositeNode> RootNode;

    // 关联的 Blackboard 数据定义
    UPROPERTY()
    TObjectPtr<UBlackboardData> BlackboardAsset;

    // 所有节点列表
    UPROPERTY()
    TArray<TObjectPtr<UBTDecorator>> RootDecorators;

    UPROPERTY()
    TArray<TObjectPtr<UBTService>> RootServices;
};
```

---

## 3. UBTNode — 节点基类

```cpp
// Engine/Source/Runtime/AIModule/Classes/BehaviorTree/BTNode.h
UCLASS(Abstract)
class UBTNode : public UObject, public IGameplayTaskOwnerInterface
{
    GENERATED_UCLASS_BODY()

public:
    // 初始化节点
    void InitializeNode(UBTCompositeNode* InParentNode,
                        uint16 InExecutionIndex,
                        uint16 InMemoryOffset,
                        uint8 InTreeDepth);

    // 每帧内存初始化
    virtual void InitializeMemory(UBehaviorTreeComponent& OwnerComp,
                                   uint8* NodeMemory,
                                   EBTMemoryInit::Type InitType) const;

    // 实例内存大小
    virtual uint16 GetInstanceMemorySize() const;

protected:
    // 父节点
    UPROPERTY()
    TObjectPtr<UBTCompositeNode> ParentNode;

    // 执行索引（唯一标识树中位置）
    uint16 ExecutionIndex;

    // 树深度
    uint8 TreeDepth;

    // 节点名称
    UPROPERTY(EditAnywhere)
    FString NodeName;
};
```

---

## 4. 节点类型层级

### 4.1 Composite 节点（组合节点）

```
UBTCompositeNode (基类)
    ├── UBTComposite_Selector  ← 选择器：从左到右尝试，第一个成功则成功
    ├── UBTComposite_Sequence  ← 序列器：从左到右执行，第一个失败则失败
    └── UBTComposite_SimpleParallel ← 简单并行：同时执行主任务和背景任务
```

### 4.2 Task 节点（任务节点）

```cpp
UCLASS(Abstract)
class UBTTaskNode : public UBTNode
{
public:
    // 执行任务（核心方法）
    virtual EBTNodeResult::Type ExecuteTask(
        UBehaviorTreeComponent& OwnerComp,
        uint8* NodeMemory);

    // 中止任务
    virtual EBTNodeResult::Type AbortTask(
        UBehaviorTreeComponent& OwnerComp,
        uint8* NodeMemory);

    // Tick（仅 InProgress 状态时调用）
    virtual void TickTask(UBehaviorTreeComponent& OwnerComp,
                          uint8* NodeMemory,
                          float DeltaSeconds);
};
```

常见内置 Task：

```
+------------------------------+--------------------------------+
| Task 类                       | 功能                           |
+------------------------------+--------------------------------+
| UBTTask_MoveTo               | 移动到目标位置/Actor           |
| UBTTask_RunBehavior          | 运行子行为树                   |
| UBTTask_RunEQSQuery          | 执行 EQS 查询                 |
| UBTTask_Wait                 | 等待指定时间                   |
| UBTTask_PlayAnimation        | 播放动画                       |
| UBTTask_MakeNoise            | 制造噪音（触发听觉感知）       |
| UBTTask_BlueprintBase        | Blueprint 可扩展基类           |
+------------------------------+--------------------------------+
```

### 4.3 Decorator 节点（装饰器/条件节点）

```cpp
UCLASS(Abstract)
class UBTDecorator : public UBTAuxiliaryNode
{
public:
    // 检查条件是否满足
    virtual bool CalculateRawConditionValue(
        UBehaviorTreeComponent& OwnerComp,
        uint8* NodeMemory) const;

    // 条件变化时的处理模式
    UPROPERTY(EditAnywhere)
    EBTFlowAbortMode FlowAbortMode;
    // None / Self / LowerPriority / Both
};
```

常见 Decorator：

```
+------------------------------------+------------------------------+
| Decorator 类                        | 功能                         |
+------------------------------------+------------------------------+
| UBTDecorator_Blackboard            | 检查 Blackboard 键值         |
| UBTDecorator_IsAtLocation          | 检查是否在指定位置           |
| UBTDecorator_ConeCheck             | 锥形范围检查                 |
| UBTDecorator_Cooldown              | 冷却时间                     |
| UBTDecorator_ForceSuccess          | 强制返回成功                 |
| UBTDecorator_DoesPathExist         | 检查路径是否存在             |
| UBTDecorator_CheckGameplayTagsOnActor | Gameplay Tag 检查        |
+------------------------------------+------------------------------+
```

### 4.4 Service 节点（服务节点）

```cpp
UCLASS(Abstract)
class UBTService : public UBTAuxiliaryNode
{
public:
    // 定期 Tick
    virtual void TickNode(UBehaviorTreeComponent& OwnerComp,
                          uint8* NodeMemory,
                          float DeltaSeconds);

    // Tick 间隔
    UPROPERTY(EditAnywhere)
    float Interval;

    UPROPERTY(EditAnywhere)
    float RandomDeviation;
};
```

---

## 5. 节点执行状态

```cpp
namespace EBTNodeResult
{
    enum Type
    {
        Succeeded,    // 成功
        Failed,       // 失败
        Aborted,      // 被中止
        InProgress,   // 进行中（异步任务）
    };
}
```

状态流转：

```
ExecuteTask()
    │
    ├── return Succeeded  → 通知父节点，继续下一个
    ├── return Failed     → 通知父节点，尝试其他
    ├── return InProgress → 进入 Tick 模式
    │       │
    │       ├── TickTask() 每帧调用
    │       │
    │       └── FinishLatentTask(Succeeded/Failed)
    │               → 异步完成
    └── return Aborted   → 清理资源
```

---

## 6. 执行流程

```
UBehaviorTreeComponent::TickComponent()
    │
    ├── 处理 Service Tick
    │
    ├── 检查 Decorator 条件变化
    │   ├── 条件失败 + FlowAbort → 中止当前分支
    │   └── 重新选择执行路径
    │
    ├── 执行当前活跃 Task
    │   ├── InProgress → TickTask()
    │   └── Succeeded/Failed → 向上传播
    │
    └── 选择下一个 Task
        ├── Selector: 尝试下一个子节点
        └── Sequence: 继续下一个子节点
```

---

## 7. Selector 与 Sequence 行为对比

```
Selector (OR 逻辑):
    [Selector]
    ├── Task A: Failed   → 继续
    ├── Task B: Failed   → 继续
    └── Task C: Succeeded → Selector 返回 Succeeded

    所有失败 → Selector 返回 Failed

Sequence (AND 逻辑):
    [Sequence]
    ├── Task A: Succeeded → 继续
    ├── Task B: Succeeded → 继续
    └── Task C: Failed    → Sequence 返回 Failed

    所有成功 → Sequence 返回 Succeeded
```

---

## 8. Flow Abort Mode

Decorator 的 FlowAbortMode 控制条件变化时的行为：

```
None:          不中止任何节点
Self:          中止自身子树
LowerPriority: 中止右侧低优先级兄弟
Both:          中止自身 + 低优先级兄弟

示例 (Both):
    [Selector]
    ├── [Dec: HasTarget? (Both)] → [Attack]    ← 高优先级
    └── [Patrol]                               ← 低优先级

    正在 Patrol 时发现目标:
    1. Dec 条件变为 True
    2. 中止 Patrol (Lower Priority)
    3. 执行 Attack
```

---

## 9. 小结

UE5 行为树通过 Composite（组合）、Task（任务）、Decorator（条件）、Service（服务）四种节点类型构建层级化的 AI 决策逻辑。`EBTNodeResult` 的 Succeeded/Failed/InProgress 状态驱动树的遍历，FlowAbortMode 实现了响应式的条件中断。这套系统结合 Blackboard 数据存储和 EQS 环境查询，构成了 UE5 完整的 AI 行为框架。
