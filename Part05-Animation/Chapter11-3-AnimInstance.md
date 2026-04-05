# 第11.3节 UAnimInstance 与 AnimGraph

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimInstance.h`
> - `Engine/Source/Runtime/Engine/Private/Animation/AnimInstance.cpp`
> - `Engine/Source/Runtime/Engine/Public/Animation/AnimInstanceProxy.h`

## 1. 概述

`UAnimInstance` 是动画蓝图（Animation Blueprint）的运行时实例，负责驱动 AnimGraph 的更新与求值。每个 `USkeletalMeshComponent` 持有一个 `UAnimInstance`，构成了"数据驱动 → AnimGraph 求值 → 骨骼姿势输出"的完整流水线。

## 2. UAnimInstance 核心架构

```
USkeletalMeshComponent
  │
  ├─ AnimScriptInstance : UAnimInstance*     (主动画实例)
  ├─ PostProcessAnimInstance : UAnimInstance* (后处理实例)
  └─ LinkedInstances[] : UAnimInstance*      (链接子图实例)
         │
         └─ UAnimInstance
              ├─ FAnimInstanceProxy (实际执行代理)
              │   ├─ AnimGraph 节点数组
              │   ├─ 状态机数组
              │   └─ 混合/求值缓存
              │
              ├─ Montage 管理器
              ├─ Sync Group 管理
              └─ 通知队列 (NotifyQueue)
```

## 3. FAnimInstanceProxy —— 线程安全代理

为了支持并行求值，UE5 将 AnimGraph 的执行逻辑移入 `FAnimInstanceProxy`，该代理可以在 Worker Thread 上安全执行：

```cpp
struct FAnimInstanceProxy
{
    // AnimGraph 根节点
    FAnimNode_Base* RootNode;

    // 所有 AnimNode 的内存块（连续分配）
    TArray<FAnimNode_Base*> AnimNodeInstances;

    // 当前骨骼变换缓存
    FCompactPose Pose;
    FBlendedHeapCurve Curve;

    // Sync Groups —— 管理动画同步
    TArray<FAnimGroupInstance> SyncGroups;

    // Slot 节点权重映射
    TMap<FName, float> SlotWeightTracker;

    // 核心求值方法
    void UpdateAnimation(float DeltaSeconds);
    void EvaluateAnimation(FPoseContext& Output);
};
```

## 4. 动画更新流程详解

```
UAnimInstance::UpdateAnimation(DeltaSeconds)
│
├─ [1] PreUpdateAnimation(DeltaSeconds)
│       // 蓝图事件：更新前钩子
│
├─ [2] NativeUpdateAnimation(DeltaSeconds)
│       // C++ 虚函数：更新动画参数（速度、方向等）
│       // 子类覆写此函数设置 AnimGraph 输入变量
│
├─ [3] BlueprintUpdateAnimation(DeltaSeconds)
│       // 蓝图事件图表中的 Event Blueprint Update Animation
│       // 在此设置蓝图变量驱动 AnimGraph
│
├─ [4] NativeThreadSafeUpdateAnimation(DeltaSeconds)
│       // 线程安全的 C++ 更新（可在 Worker Thread 执行）
│
├─ [5] BlueprintThreadSafeUpdateAnimation(DeltaSeconds)
│       // 线程安全的蓝图更新
│
├─ [6] Proxy.UpdateAnimation_WithRoot()
│       // AnimGraph 节点树的 Update 遍历
│       ├─ RootNode->Update_AnyThread(Context)
│       │   ├─ 状态机节点 Update
│       │   ├─ BlendSpace 节点 Update
│       │   └─ 各 AnimNode 递归 Update
│       │
│       └─ UpdateMontageEvaluationData()
│           // 更新 Montage 数据
│
└─ [7] PostUpdateAnimation()
        // 蓝图事件：更新后钩子
```

## 5. AnimGraph 求值流程

```
UAnimInstance::EvaluateAnimation(FPoseContext& Output)
│
├─ Proxy.EvaluateAnimation_WithRoot(Output)
│   │
│   └─ RootNode->Evaluate_AnyThread(Output)
│       │
│       ├─ FAnimNode_StateMachine::Evaluate
│       │   ├─ 当前状态的 Evaluate
│       │   └─ 转换中: 混合前/后状态
│       │
│       ├─ FAnimNode_BlendSpacePlayer::Evaluate
│       │   └─ 三角形插值多个样本
│       │
│       ├─ FAnimNode_SequencePlayer::Evaluate
│       │   └─ 从 UAnimSequence 解压骨骼变换
│       │
│       └─ FAnimNode_LayeredBoneBlend::Evaluate
│           └─ Per-bone 混合多个输入姿势
│
├─ EvaluatePostProcessMeshInstance()
│   └─ PostProcessAnimInstance 求值
│
└─ Output → FCompactPose (最终骨骼姿势)
```

## 6. Montage 系统集成

`UAnimInstance` 管理所有活跃的 Montage 实例：

```cpp
class UAnimInstance
{
    // 活跃 Montage 实例列表
    TArray<FAnimMontageInstance*> MontageInstances;

    // Montage 播放 API
    float Montage_Play(UAnimMontage* MontageToPlay,
                       float InPlayRate = 1.f,
                       EMontagePlayReturnType ReturnType
                           = EMontagePlayReturnType::MontageLength,
                       float InTimeToStartMontageAt = 0.f,
                       bool bStopAllMontages = true);

    void Montage_Stop(float InBlendOutTime,
                      const UAnimMontage* Montage = nullptr);

    void Montage_JumpToSection(FName SectionName,
                               const UAnimMontage* Montage = nullptr);

    // Montage 回调委托
    FOnMontageStartedMCDelegate OnMontageStarted;
    FOnMontageEndedMCDelegate OnMontageEnded;
    FOnMontageBlendingOutStartedMCDelegate OnMontageBlendingOut;
};
```

## 7. Sync Group —— 动画同步

Sync Group 确保同一组内的动画资产按照统一的时间线播放（如走路/跑步混合时步伐同步）：

```
Sync Group "Locomotion"
┌──────────────────────────────────────┐
│  Leader: Run (权重最高)               │
│    Position: 0.45 (normalized)       │
│                                      │
│  Follower: Walk                      │
│    Position: 同步到 0.45             │
│                                      │
│  Follower: Jog                       │
│    Position: 同步到 0.45             │
└──────────────────────────────────────┘
```

## 8. Property Access 系统

UE5 使用 Property Access 系统替代传统的蓝图变量访问，在 AnimGraph 节点中直接绑定属性路径：

```cpp
// 编译时生成的属性访问器
struct FPropertyAccessLibrary
{
    // 访问路径数组
    TArray<FPropertyAccessPath> Paths;

    // 拷贝操作批处理
    TArray<FPropertyAccessCopyBatch> CopyBatches;
};

// 在 AnimGraph 求值前批量执行属性拷贝
// 比逐个蓝图节点求值快数倍
void FAnimBlueprintGeneratedClass::ExecutePropertyAccess(
    UAnimInstance* Instance, int32 BatchIndex);
```

## 9. Linked Anim Graph

UE5 支持将多个 AnimBP 链接在一起，实现模块化动画：

```
Main AnimBP
├─ FAnimNode_LinkedAnimGraph (上半身)
│   └─ UpperBody AnimBP Instance
│       └─ 独立的 AnimGraph
│
├─ FAnimNode_LinkedAnimGraph (下半身)
│   └─ LowerBody AnimBP Instance
│
└─ FAnimNode_LinkedAnimLayer (Overlay)
    └─ 可运行时替换的动画层
```

## 10. 关键回调时序

```
帧开始
│
├─ PreUpdateAnimation         (蓝图)
├─ NativeUpdateAnimation      (C++)
├─ BlueprintUpdateAnimation   (蓝图 Event Graph)
├─ [并行] AnimGraph Update
├─ [并行] AnimGraph Evaluate
├─ PostUpdateAnimation        (蓝图)
├─ AnimNotify 触发
└─ 骨骼变换应用到渲染
│
帧结束
```

## 11. 小结

`UAnimInstance` 是动画蓝图的运行时核心，通过 `FAnimInstanceProxy` 实现线程安全的 AnimGraph 求值。其设计要点：

1. **C++ / Blueprint 双轨更新** —— `NativeUpdateAnimation` + `BlueprintUpdateAnimation`
2. **并行友好** —— 通过 Proxy 模式将求值逻辑与 UObject 生命周期解耦
3. **Property Access 优化** —— 编译期生成批量属性拷贝代码，避免蓝图解释执行开销
4. **模块化** —— Linked Anim Graph / Anim Layer 支持动画逻辑的组件化复用
