# 第11.1节 USkeletalMeshComponent 与骨骼动画驱动

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Components/SkeletalMeshComponent.h`
> - `Engine/Source/Runtime/Engine/Private/Components/SkeletalMeshComponent.cpp`
> - `Engine/Source/Runtime/Engine/Classes/Components/SkinnedMeshComponent.h`

## 1. 概述

`USkeletalMeshComponent` 是 UE5 骨骼动画系统的核心组件，负责将动画数据（Animation Data）驱动到骨骼网格（Skeletal Mesh）上，实现角色的实时动画表现。它继承自 `USkinnedMeshComponent`，后者管理蒙皮渲染，而 `USkeletalMeshComponent` 在其基础上增加了动画求值（Evaluation）、物理模拟（Physics）和布料模拟（Cloth Simulation）的能力。

## 2. 类继承关系

```
UActorComponent
  └─ USceneComponent
       └─ UPrimitiveComponent
            └─ UMeshComponent
                 └─ USkinnedMeshComponent          // 蒙皮渲染、LOD、Leader/Follower
                      └─ USkeletalMeshComponent     // 动画求值、物理、布料
```

## 3. 核心数据成员

```cpp
// SkeletalMeshComponent.h - 关键成员
class USkeletalMeshComponent : public USkinnedMeshComponent
{
    // 当前绑定的动画实例（AnimInstance / AnimBP 运行时）
    UPROPERTY(Transient)
    TObjectPtr<UAnimInstance> AnimScriptInstance;

    // 后处理动画实例（用于 IK、物理后处理等）
    UPROPERTY(Transient)
    TObjectPtr<UAnimInstance> PostProcessAnimInstance;

    // Linked AnimGraph 实例列表
    UPROPERTY(Transient)
    TArray<TObjectPtr<UAnimInstance>> LinkedInstances;

    // 动画求值上下文 —— 在并行求值时交换使用
    FAnimationEvaluationContext AnimEvaluationContext;
};
```

## 4. 动画求值上下文：FAnimationEvaluationContext

这是动画并行求值的关键结构，在 Game Thread 与 Worker Thread 之间交换数据：

```cpp
struct FAnimationEvaluationContext
{
    UAnimInstance* AnimInstance;
    UAnimInstance* PostProcessAnimInstance;
    USkeletalMesh* SkeletalMesh;

    // 骨骼变换数据（双缓冲）
    TArray<FTransform> ComponentSpaceTransforms;  // 组件空间
    TArray<FTransform> BoneSpaceTransforms;       // 骨骼本地空间
    TArray<FTransform> CachedComponentSpaceTransforms;
    TArray<FTransform> CachedBoneSpaceTransforms;

    FVector RootBoneTranslation;

    bool bDoInterpolation;     // 是否插值
    bool bDoEvaluation;        // 是否需要求值
    bool bDuplicateToCacheBones; // 是否写入缓存
    bool bForceRefPose;        // 强制参考姿势
};
```

## 5. TickComponent 动画更新流程

`USkeletalMeshComponent::TickComponent` 是每帧动画驱动的入口。整体流程如下：

```
TickComponent(DeltaTime)
│
├─ [1] TickAnimation(DeltaTime, bNeedsValidRootMotion)
│   ├─ AnimInstance->UpdateAnimation(DeltaTime, bNeedsValidRootMotion)
│   │   ├─ NativeUpdateAnimation(DeltaTime)     // C++ 更新
│   │   ├─ BlueprintUpdateAnimation(DeltaTime)   // 蓝图更新
│   │   └─ ParallelUpdateAnimation()             // 触发并行求值
│   │
│   └─ PostProcessAnimInstance->UpdateAnimation(DeltaTime)
│
├─ [2] RefreshBoneTransforms()
│   ├─ DispatchParallelEvaluationTasks()   // 派发到 Worker Thread
│   │   └─ PerformAnimationEvaluation()
│   │       ├─ EvaluateAnimation()         // AnimGraph 求值
│   │       └─ FinalizeAnimationUpdate()   // 后处理
│   │
│   └─ SwapEvaluationContextBuffers()      // 双缓冲交换
│
├─ [3] TickClothing(DeltaTime)              // 布料模拟
│
└─ [4] UpdateEndPhysics()                   // 物理后处理
```

## 6. FAnimTickRecord 与动画资产播放

`FAnimTickRecord` 记录了单个动画资产在当前帧的播放状态，是 AnimNode 与 AnimInstance 之间的桥梁：

```cpp
struct FAnimTickRecord
{
    UAnimationAsset* SourceAsset;     // 当前播放的动画资产
    float* TimeAccumulator;           // 时间累加器指针
    float PlayRateMultiplier;         // 播放速率
    float EffectiveBlendWeight;       // 有效混合权重
    float RootMotionWeightModifier;   // Root Motion 权重
    bool bLooping;                    // 是否循环

    // BlendSpace 参数
    FBlendFilter* BlendFilter;
    TArray<FBlendSampleData>* BlendSampleDataCache;
};
```

## 7. 并行动画求值架构

UE5 默认启用并行动画求值（Parallel Animation Evaluation），将 AnimGraph 的求值工作从 Game Thread 分离到 Worker Thread：

```
           Game Thread                     Worker Thread
    ┌──────────────────────┐         ┌─────────────────────────┐
    │  TickAnimation()     │         │                         │
    │  ├─ UpdateAnimation()│─ kick ─>│  ParallelAnimEvaluation │
    │  │  (更新参数/权重)   │         │  ├─ EvaluateAnimation() │
    │  │                   │         │  │  (AnimGraph 节点求值)  │
    │  │  ... 其他 Tick ... │         │  └─ 写入 BoneTransforms  │
    │  │                   │<─ sync ─│                         │
    │  └─ CompleteParallelEval      └─────────────────────────┘
    │     ├─ SwapBuffers() │
    │     └─ FinalizePose()│
    └──────────────────────┘
```

关键同步点：
- `DispatchParallelEvaluationTasks()` —— 派发求值任务
- `IsRunningParallelEvaluation()` —— 检查是否在并行中
- `CompleteParallelAnimationEvaluation()` —— 等待并同步结果

## 8. Root Motion 处理

Root Motion 从动画数据中提取根骨骼的位移/旋转，应用到 Character Movement：

```cpp
// 在 TickAnimation 中提取
FRootMotionMovementParams RootMotionParams;
AnimInstance->ExtractRootMotion(DeltaTime, RootMotionParams);

// 通过 ConsumeRootMotion() 传递给 CharacterMovementComponent
FTransform RootMotionDelta = ConsumeRootMotion().GetRootMotionTransform();
```

## 9. 骨骼变换缓存与插值

为减少动画求值开销，组件支持骨骼变换插值（Bone Transform Interpolation）：

```cpp
// 当 bDoInterpolation 为 true 时
// 在 CachedBoneSpaceTransforms 和 BoneSpaceTransforms 之间插值
void USkeletalMeshComponent::PerformAnimationProcessing(...)
{
    if (bDoInterpolation)
    {
        // Alpha 基于 VisibilityBasedAnimTickOption 计算
        float Alpha = AccumulatedDeltaSecs / CurrentAnimRate;
        InterpolateBoneTransforms(Alpha);
    }
}
```

## 10. 动画更新频率优化

`USkeletalMeshComponent` 提供了基于可见性的 Tick 频率控制：

```cpp
UENUM()
enum class EVisibilityBasedAnimTickOption : uint8
{
    AlwaysTickPoseAndRefreshBones,    // 始终更新
    AlwaysTickPose,                    // 始终 Tick 但按需刷新骨骼
    OnlyTickMontagesWhenNotRendered,   // 不可见时仅更新 Montage
    OnlyTickPoseWhenRendered           // 仅可见时 Tick
};
```

这与 `USignificanceManager` 配合使用，可以大幅降低远处/不可见角色的动画开销。

## 11. 关键 API 总结

| API | 说明 |
|-----|------|
| `SetAnimInstanceClass()` | 设置 AnimBP 类 |
| `GetAnimInstance()` | 获取主 AnimInstance |
| `PlayAnimation()` | 直接播放动画序列 |
| `SetAnimationMode()` | 切换动画蓝图/直接播放模式 |
| `SetLeaderPoseComponent()` | 设置 Leader Pose（多 Mesh 共享姿势） |
| `SnapshotPose()` | 快照当前姿势 |
| `GetBoneTransform()` | 获取指定骨骼的世界变换 |
| `ForceSlateComponentUpdate()` | 强制立即刷新骨骼 |

## 12. 小结

`USkeletalMeshComponent` 是动画系统与渲染系统之间的桥梁，其核心职责是：

1. **驱动动画更新** —— 通过 `TickAnimation` 触发 `UAnimInstance` 的更新/求值流水线
2. **管理并行求值** —— 利用双缓冲和 TaskGraph 实现 AnimGraph 的异步求值
3. **处理 Root Motion** —— 从动画中提取运动数据并传递给移动组件
4. **优化 Tick 频率** —— 基于可见性和 Significance 动态调整更新频率
