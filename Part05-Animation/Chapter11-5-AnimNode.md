# 第11.5节 AnimNode 节点系统：FAnimNode_Base

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimNodeBase.h`
> - `Engine/Source/Runtime/Engine/Private/Animation/AnimNodeBase.cpp`
> - `Engine/Source/Runtime/Engine/Public/BonePose.h`

## 1. 概述

`FAnimNode_Base` 是 UE5 动画系统中所有 AnimGraph 节点的基类。它定义了节点生命周期的四个核心虚函数：`Initialize`、`CacheBones`、`Update` 和 `Evaluate`。每个节点是一个 USTRUCT（非 UObject），在 `UAnimBlueprintGeneratedClass` 中以连续内存分配，保证了极高的求值性能。

## 2. FAnimNode_Base 核心接口

```cpp
USTRUCT()
struct FAnimNode_Base
{
    GENERATED_USTRUCT_BODY()

    // ===== 生命周期函数 =====

    // 初始化节点（AnimInstance 创建时调用一次）
    virtual void Initialize_AnyThread(const FAnimationInitializeContext& Context);

    // 缓存骨骼索引（Skeleton 变更时调用）
    virtual void CacheBones_AnyThread(const FAnimationCacheBonesContext& Context);

    // 更新节点参数（每帧调用，设置权重/时间等）
    virtual void Update_AnyThread(const FAnimationUpdateContext& Context);

    // 求值并输出姿势（每帧调用，计算骨骼变换）
    virtual void Evaluate_AnyThread(FPoseContext& Output);

    // 组件空间求值（IK 等节点使用）
    virtual void EvaluateComponentSpace_AnyThread(
        FComponentSpacePoseContext& Output);

    // ===== 其他虚函数 =====

    // 收集调试数据
    virtual void GatherDebugData(FNodeDebugData& DebugData);

    // 节点是否需要初始更新
    virtual bool NeedsOnInitializeAnimInstance() const;

    // 在 AnimInstance 初始化时调用
    virtual void OnInitializeAnimInstance(
        const FAnimInstanceProxy* InProxy,
        const UAnimInstance* InAnimInstance);
};
```

## 3. 节点生命周期

```
AnimInstance 创建
│
├─ Initialize_AnyThread()     ← 一次性初始化
│   └─ 递归初始化子节点
│
├─ CacheBones_AnyThread()     ← 建立骨骼索引缓存
│   └─ 将 FBoneReference 解析为 FCompactPoseBoneIndex
│
│  ══════ 每帧循环 ══════
│
├─ Update_AnyThread()          ← 更新参数阶段
│   ├─ 处理 ExposedValueHandler（Property Access）
│   ├─ 更新权重、时间、播放速率
│   ├─ 注册 FAnimTickRecord
│   └─ 递归 Update 子节点
│
├─ Evaluate_AnyThread()        ← 求值阶段
│   ├─ 从子节点获取输入姿势
│   ├─ 执行本节点的变换逻辑
│   └─ 输出 FCompactPose
│
│  ══════ 每帧循环结束 ══════
│
└─ 析构（AnimInstance 销毁时）
```

## 4. Context 对象

四个生命周期函数各自使用不同的 Context 对象传递执行上下文：

```cpp
// 基础上下文
struct FAnimationBaseContext
{
    FAnimInstanceProxy* AnimInstanceProxy;
    FAnimationUpdateSharedContext* SharedContext;

    // 获取 AnimInstance
    UAnimInstance* GetAnimInstance() const;
};

// 初始化上下文
struct FAnimationInitializeContext : public FAnimationBaseContext
{
    // 无额外数据，仅传递 Proxy
};

// 缓存骨骼上下文
struct FAnimationCacheBonesContext : public FAnimationBaseContext
{
    // 无额外数据
};

// 更新上下文
struct FAnimationUpdateContext : public FAnimationBaseContext
{
    float CurrentWeight;    // 当前节点的混合权重
    float DeltaTime;        // 帧间隔时间
    float RootMotionWeightModifier; // Root Motion 权重
    int32 TraversalCounter; // 遍历计数器
};

// 姿势上下文（本地空间）
struct FPoseContext : public FAnimationBaseContext
{
    FCompactPose Pose;                       // 骨骼变换
    FBlendedHeapCurve Curve;                 // 动画曲线
    UE::Anim::FHeapAttributeContainer Attributes; // 自定义属性
};

// 组件空间姿势上下文
struct FComponentSpacePoseContext : public FAnimationBaseContext
{
    FCSPose<FCompactPose> Pose;  // 组件空间姿势
};
```

## 5. FCompactPose —— 紧凑骨骼姿势

`FCompactPose` 是动画求值的核心数据结构，只包含当前 LOD 所需的骨骼变换：

```cpp
struct FCompactPose
{
    // 骨骼变换数组（仅包含 RequiredBones 中的骨骼）
    TArray<FTransform> Bones;

    // 骨骼容器引用（定义了 CompactPose 到完整骨骼的映射）
    FBoneContainer BoneContainer;

    // 获取指定骨骼的变换
    FTransform& operator[](FCompactPoseBoneIndex BoneIndex);

    // 重置为参考姿势
    void ResetToRefPose();

    // 混合操作
    void NormalizeRotations();
};
```

```
完整骨骼 (65 根)          CompactPose (LOD1, 40 根)
┌─────────────────┐      ┌──────────────────┐
│ 0: Root         │ ──>  │ 0: Root          │
│ 1: Pelvis       │ ──>  │ 1: Pelvis        │
│ 2: Spine_01     │ ──>  │ 2: Spine_01      │
│ ...             │      │ ...              │
│ 50: FingerL_01  │ ──X  │ (LOD1 不需要)     │
│ ...             │      │                  │
│ 64: FingerR_04  │ ──X  │ (LOD1 不需要)     │
└─────────────────┘      └──────────────────┘
```

## 6. FCSPose —— 组件空间姿势

```cpp
template<typename PoseType>
struct FCSPose
{
    PoseType Pose;

    // 按需计算组件空间变换（懒求值）
    TArray<uint8> ComponentSpaceFlags;  // 标记哪些骨骼已转换

    // 获取指定骨骼的组件空间变换
    FTransform GetComponentSpaceTransform(FCompactPoseBoneIndex BoneIndex);

    // 设置组件空间变换（会标记脏）
    void SetComponentSpaceTransform(FCompactPoseBoneIndex BoneIndex,
                                    const FTransform& Transform);

    // 从本地空间转换到组件空间
    void CalculateComponentSpaceTransform(FCompactPoseBoneIndex BoneIndex);
};
```

## 7. 常用 AnimNode 继承体系

```
FAnimNode_Base
├─ FAnimNode_AssetPlayerBase         // 资产播放基类
│   ├─ FAnimNode_SequencePlayer      // 序列播放
│   └─ FAnimNode_SequenceEvaluator   // 序列求值（指定帧）
│
├─ FAnimNode_BlendListBase           // 混合列表基类
│   ├─ FAnimNode_BlendListByBool
│   ├─ FAnimNode_BlendListByInt
│   └─ FAnimNode_BlendListByEnum
│
├─ FAnimNode_BlendSpacePlayer        // BlendSpace 播放
├─ FAnimNode_StateMachine            // 状态机
├─ FAnimNode_Slot                    // Montage 插槽
├─ FAnimNode_LayeredBoneBlend        // 分层骨骼混合
├─ FAnimNode_TwoWayBlend             // 双向混合
├─ FAnimNode_SaveCachedPose          // 缓存姿势
├─ FAnimNode_UseCachedPose           // 使用缓存姿势
├─ FAnimNode_Inertialization          // 惯性化混合
│
├─ FAnimNode_SkeletalControlBase     // 骨骼控制基类
│   ├─ FAnimNode_TwoBoneIK          // Two-Bone IK
│   ├─ FAnimNode_Fabrik             // FABRIK IK
│   ├─ FAnimNode_LookAt             // 注视
│   ├─ FAnimNode_ModifyBone         // 修改骨骼
│   ├─ FAnimNode_AnimDynamics       // 动态模拟
│   └─ FAnimNode_SpringBone         // 弹簧骨骼
│
├─ FAnimNode_Root                    // 图的根输出
├─ FAnimNode_LinkedAnimGraph         // 链接子图
├─ FAnimNode_LinkedAnimLayer         // 链接动画层
└─ FAnimNode_CustomProperty          // 自定义属性节点
```

## 8. 姿势混合操作

AnimGraph 中常见的姿势混合通过 `FAnimationRuntime` 的静态方法实现：

```cpp
struct FAnimationRuntime
{
    // 两个姿势按权重混合
    static void BlendTwoPosesTogether(
        const FCompactPose& SourcePose1,
        const FCompactPose& SourcePose2,
        float BlendWeight,
        FCompactPose& ResultPose);

    // 多姿势按权重混合
    static void BlendPosesTogether(
        TArrayView<const FCompactPose> SourcePoses,
        TArrayView<const float> SourceWeights,
        FCompactPose& ResultPose);

    // Per-bone 分层混合
    static void BlendPosesPerBoneFilter(
        const FCompactPose& BasePose,
        const TArray<FCompactPose>& BlendPoses,
        const TArray<FPerBoneBlendWeight>& BoneBlendWeights,
        FCompactPose& ResultPose);

    // Additive 叠加
    static void AccumulateAdditivePose(
        FCompactPose& BasePose,
        const FCompactPose& AdditivePose,
        float BlendWeight);
};
```

## 9. 节点实现示例

```cpp
// FAnimNode_SequencePlayer 的 Evaluate 实现概要
void FAnimNode_SequencePlayer::Evaluate_AnyThread(FPoseContext& Output)
{
    if (Sequence)
    {
        // 从 UAnimSequence 中提取指定时间的姿势
        FAnimExtractContext ExtractionContext(InternalTimeAccumulator,
                                              bLoopAnimation);
        Sequence->GetAnimationPose(Output.Pose,
                                    Output.Curve,
                                    ExtractionContext);
    }
    else
    {
        Output.ResetToRefPose();
    }
}
```

## 10. 小结

`FAnimNode_Base` 节点系统的设计体现了 UE5 动画架构的核心原则：

1. **USTRUCT 而非 UObject** —— 避免 GC 扫描和虚函数表开销
2. **连续内存分配** —— 所有节点在 GeneratedClass 中连续存储
3. **_AnyThread 后缀** —— 所有求值函数保证线程安全
4. **CompactPose** —— 仅包含当前 LOD 需要的骨骼，减少计算量
5. **懒求值** —— FCSPose 的组件空间变换按需计算
