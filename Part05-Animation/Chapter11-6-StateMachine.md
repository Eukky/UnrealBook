# 第11.6节 状态机：FAnimNode_StateMachine

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimNode_StateMachine.h`
> - `Engine/Source/Runtime/Engine/Private/Animation/AnimNode_StateMachine.cpp`
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimStateMachineTypes.h`

## 1. 概述

`FAnimNode_StateMachine` 是 UE5 动画系统中驱动角色状态切换的核心节点。它管理状态（State）的激活、转换（Transition）的触发与混合，以及多状态间的动画过渡。每个状态本质上是一个独立的 AnimGraph 子图，状态机负责在这些子图之间进行切换和混合。

## 2. 核心数据结构

### 2.1 FAnimNode_StateMachine

```cpp
USTRUCT()
struct FAnimNode_StateMachine : public FAnimNode_Base
{
    // 在 UAnimBlueprintGeneratedClass 中的状态机索引
    UPROPERTY()
    int32 StateMachineIndexInClass;

    // 最大转换请求数
    UPROPERTY()
    int32 MaxTransitionsPerFrame;

    // 是否在重新进入时跳过第一次 Update
    UPROPERTY()
    bool bSkipFirstUpdateTransition;

    // ===== 运行时状态 =====

    // 当前活跃状态索引
    int32 CurrentState;

    // 各状态权重
    TArray<float> StateWeights;

    // 活跃转换栈（支持多转换同时进行）
    TArray<FAnimationActiveTransitionEntry> ActiveTransitionArray;

    // 已经过的时间（当前状态）
    float ElapsedTime;

    // 烘焙数据引用
    const FBakedAnimationStateMachine* PRIVATE_MachineDescription;
};
```

### 2.2 FBakedAnimationStateMachine

编译期烘焙的状态机描述数据：

```cpp
USTRUCT()
struct FBakedAnimationStateMachine
{
    UPROPERTY()
    FName MachineName;

    UPROPERTY()
    int32 InitialState;

    UPROPERTY()
    TArray<FBakedAnimationState> States;

    UPROPERTY()
    TArray<FAnimationTransitionBetweenStates> Transitions;
};
```

### 2.3 FBakedAnimationState

```cpp
USTRUCT()
struct FBakedAnimationState : public FAnimationStateBase
{
    // 该状态可用的出口转换
    UPROPERTY()
    TArray<FBakedStateExitTransition> Transitions;

    // 状态根节点在全局节点数组中的索引
    UPROPERTY()
    int32 StateRootNodeIndex;

    // 进入/离开/完全进入通知
    int32 StartNotify;
    int32 EndNotify;
    int32 FullyBlendedNotify;

    // 是否每次进入都重置
    UPROPERTY()
    bool bAlwaysResetOnEntry;
};
```

## 3. 状态机执行流程

### 3.1 Update 阶段

```
FAnimNode_StateMachine::Update_AnyThread(Context)
│
├─ [1] 检查转换条件
│   ├─ 遍历当前状态的 ExitTransitions
│   │   ├─ 执行转换规则（Transition Rule）
│   │   │   └─ 调用编译后的蓝图函数获取 bool 结果
│   │   │
│   │   ├─ 检查转换事件（Transition Events）
│   │   │   └─ 匹配 FTransitionEvent 队列
│   │   │
│   │   └─ 如果条件满足 → 触发转换
│   │
│   └─ FAnimationPotentialTransition → FAnimationActiveTransitionEntry
│
├─ [2] 更新活跃转换
│   ├─ 遍历 ActiveTransitionArray
│   │   ├─ 更新转换 Alpha（基于 Duration 和 BlendOption）
│   │   ├─ 如果转换完成 → 设置新状态为当前状态
│   │   └─ 更新自定义转换图（如果有）
│   │
│   └─ 清理已完成的转换
│
├─ [3] 更新当前状态
│   └─ 调用当前状态根节点的 Update
│
└─ [4] 更新转换中的源状态
    └─ 调用所有过渡中前一状态的 Update
```

### 3.2 Evaluate 阶段

```
FAnimNode_StateMachine::Evaluate_AnyThread(Output)
│
├─ 如果无活跃转换:
│   └─ 直接求值当前状态的 AnimGraph
│       └─ StateNodes[CurrentState]->Evaluate(Output)
│
├─ 如果有活跃转换:
│   ├─ 求值目标状态 → PoseA
│   ├─ 求值源状态 → PoseB
│   │
│   ├─ 根据转换类型混合:
│   │   ├─ StandardBlend:
│   │   │   └─ Blend(PoseA, PoseB, Alpha)
│   │   │
│   │   ├─ Inertialization:
│   │   │   └─ 请求惯性化混合（由上游节点处理）
│   │   │
│   │   └─ Custom:
│   │       └─ 执行自定义转换图
│   │
│   └─ 处理 Per-Bone Blend Profile
│       └─ 使用 BlendProfile 按骨骼设置不同混合权重
│
└─ 输出最终姿势
```

## 4. 转换类型

```cpp
namespace ETransitionLogicType
{
    enum Type : int
    {
        TLT_StandardBlend,    // 标准混合：两个状态同时活跃
        TLT_Inertialization,  // 惯性化：仅一个状态活跃，
                              //   通过外推实现平滑过渡
        TLT_Custom            // 自定义：用户定义的过渡图
    };
}
```

## 5. 转换混合选项

```cpp
enum class EAlphaBlendOption : uint8
{
    Linear,                // 线性
    Cubic,                 // 三次方
    HermiteCubic,         // Hermite 三次方
    Sinusoidal,           // 正弦
    QuadraticInOut,       // 二次方 In-Out
    CubicInOut,           // 三次方 In-Out
    QuarticInOut,         // 四次方 In-Out
    QuinticInOut,         // 五次方 In-Out
    CircularIn,           // 圆形 In
    CircularOut,          // 圆形 Out
    CircularInOut,        // 圆形 In-Out
    ExpIn,                // 指数 In
    ExpOut,               // 指数 Out
    ExpInOut,             // 指数 In-Out
    Custom                // 自定义曲线
};
```

## 6. 活跃转换入口

```cpp
struct FAnimationActiveTransitionEntry
{
    float ElapsedTime;              // 已经过时间
    float Alpha;                    // 当前混合 Alpha
    float CrossfadeDuration;        // 交叉混合时长
    int32 NextState;                // 目标状态
    int32 PreviousState;            // 源状态
    FAlphaBlend Blend;              // 混合对象

    // Blend Profile 支持 per-bone 权重
    TObjectPtr<UBlendProfile> BlendProfile;

    // 自定义转换图
    FPoseLink CustomTransitionGraph;

    // 更新转换
    void Update(const FAnimationUpdateContext& Context,
                int32 CurrentStateIndex, bool& OutFinished);
};
```

## 7. 状态机状态流转示意

```
┌─────────┐    条件: Speed > 150   ┌─────────┐
│  Idle   │ ─────────────────────> │   Run   │
│         │ <───────────────────── │         │
└─────────┘    条件: Speed < 50    └─────────┘
    │                                   │
    │ 条件: IsInAir                     │ 条件: IsInAir
    ▼                                   ▼
┌─────────────────────────────────────────────┐
│                   Jump                       │
│  ┌──────┐   ┌──────────┐   ┌────────────┐  │
│  │JumpUp│──>│ JumpApex │──>│ JumpFall   │  │
│  └──────┘   └──────────┘   └────────────┘  │
└─────────────────────────────────────────────┘
    │ 条件: IsOnGround
    ▼
┌─────────┐
│  Land   │ ── (自动转换回 Idle/Run)
└─────────┘
```

## 8. Transition Event 系统

UE5 支持通过命名事件触发转换（替代布尔条件）：

```cpp
struct FTransitionEvent
{
    FName EventName;                           // 事件名称
    double TimeToLive;                         // 存活时间
    ETransitionRequestQueueMode QueueMode;     // Shared/Unique
    ETransitionRequestOverwriteMode OverwriteMode; // Append/Ignore/Overwrite
    TArray<int32> ConsumedTransitions;         // 已消费的转换

    bool HasExpired() const;
    bool ToBeConsumed() const;
};

// 使用示例（在 AnimBP 中）
AnimInstance->RequestTransitionEvent(
    TEXT("HitReact"),
    /*TimeToLive=*/ 0.5f,
    ETransitionRequestQueueMode::Shared,
    ETransitionRequestOverwriteMode::Append);
```

## 9. 嵌套状态机与 Conduit

状态机支持嵌套（Nested State Machine）和 Conduit（管道节点）：

```
Top-Level State Machine
├─ State: Locomotion (内嵌状态机)
│   ├─ Idle
│   ├─ Walk
│   └─ Run
│
├─ Conduit: CanAttack?          ← 无姿势输出，纯逻辑判断
│   ├─ → LightAttack
│   └─ → HeavyAttack
│
├─ State: LightAttack
└─ State: HeavyAttack
```

## 10. 性能考量

| 方面 | 策略 |
|-----|------|
| **转换数量** | `MaxTransitionsPerFrame` 限制每帧最大转换次数 |
| **条件求值** | 转换规则编译为 Fast Path，避免蓝图 VM 开销 |
| **Inertialization** | 相比 Standard Blend 减少一半的 Pose 求值 |
| **Blend Profile** | 仅在使用 Per-Bone 混合时才增加额外开销 |
| **状态权重** | 权重为 0 的状态不执行 Update/Evaluate |

## 11. 小结

`FAnimNode_StateMachine` 实现了动画状态管理的核心逻辑：

1. **烘焙驱动** —— 编译期将图形化状态机烘焙为 `FBakedAnimationStateMachine`
2. **多转换栈** —— 支持同时存在多个活跃转换（如快速状态切换）
3. **三种混合模式** —— Standard/Inertialization/Custom 满足不同需求
4. **事件驱动转换** —— Transition Event 提供了比布尔条件更灵活的触发方式
