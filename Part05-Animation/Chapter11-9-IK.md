# 第11.9节 IK 系统

> **源码路径**：
> - `Engine/Source/Runtime/AnimGraphRuntime/Public/BoneControllers/AnimNode_TwoBoneIK.h`
> - `Engine/Source/Runtime/AnimGraphRuntime/Public/BoneControllers/AnimNode_Fabrik.h`
> - `Engine/Source/Runtime/AnimGraphRuntime/Public/BoneControllers/AnimNode_CCDIK.h`
> - `Engine/Source/Runtime/AnimGraphRuntime/Public/BoneControllers/AnimNode_LegIK.h`
> - `Engine/Source/Runtime/AnimGraphRuntime/Public/BoneControllers/AnimNode_SkeletalControlBase.h`

## 1. 概述

逆向运动学（Inverse Kinematics, IK）是 UE5 动画系统的重要组成部分，用于在运行时调整骨骼姿势以满足空间约束。例如：角色的脚贴合地面、手抓住门把手、视线追踪目标等。UE5 提供了多种内置 IK 求解器，从简单的 Two-Bone IK 到复杂的 Full Body IK。

## 2. FAnimNode_SkeletalControlBase —— 骨骼控制基类

所有 IK 节点都继承自 `FAnimNode_SkeletalControlBase`，它在本地空间姿势的基础上进行组件空间的骨骼修改：

```cpp
USTRUCT()
struct FAnimNode_SkeletalControlBase : public FAnimNode_Base
{
    // 输入姿势
    UPROPERTY()
    FComponentSpacePoseLink ComponentPose;

    // 控制节点的混合权重
    UPROPERTY()
    float Alpha;

    // 核心虚函数
    virtual void EvaluateSkeletalControl_AnyThread(
        FComponentSpacePoseContext& Output,
        TArray<FBoneTransform>& OutBoneTransforms) = 0;

    virtual bool IsValidToEvaluate(
        const USkeleton* Skeleton,
        const FBoneContainer& RequiredBones) = 0;
};
```

### 求值流程

```
FAnimNode_SkeletalControlBase::EvaluateComponentSpace_AnyThread()
│
├─ [1] ComponentPose.EvaluateComponentSpace(Output)
│       // 获取输入的组件空间姿势
│
├─ [2] EvaluateSkeletalControl_AnyThread(Output, BoneTransforms)
│       // 子类实现：计算需要修改的骨骼变换
│       // BoneTransforms[] = { BoneIndex, NewTransform }
│
├─ [3] 按 Alpha 混合
│       // 将修改后的变换按权重混入输入姿势
│       for (auto& BT : BoneTransforms)
│           Output.Pose[BT.BoneIndex] =
│               Lerp(Original, BT.Transform, Alpha);
│
└─ [4] 输出修改后的组件空间姿势
```

## 3. Two-Bone IK

最常用的 IK 求解器，适用于两节骨骼链（如手臂、腿部）：

```cpp
USTRUCT()
struct FAnimNode_TwoBoneIK : public FAnimNode_SkeletalControlBase
{
    UPROPERTY()
    FBoneReference IKBone;         // 末端骨骼（如 Hand）

    UPROPERTY()
    FVector EffectorLocation;      // 目标位置

    UPROPERTY()
    FVector JointTargetLocation;   // 关节目标位置（极点）

    UPROPERTY()
    bool bAllowStretching;         // 是否允许拉伸

    UPROPERTY()
    double StartStretchRatio;      // 开始拉伸的距离比例
    UPROPERTY()
    double MaxStretchScale;        // 最大拉伸比例
};
```

### Two-Bone IK 算法

```
          Joint (Elbow/Knee)
          /         \
     UpperArm      LowerArm
        /               \
    Root              Effector → Target
   (Shoulder)        (Hand/Foot)

算法步骤:
1. 计算 Root → Target 距离 D
2. 如果 D > UpperLen + LowerLen → 拉伸或不可达
3. 使用余弦定理计算 Joint 角度:
   cos(θ) = (UpperLen² + LowerLen² - D²) / (2 * UpperLen * LowerLen)
4. 使用 JointTarget 确定关节弯曲平面
5. 旋转 UpperBone 和 LowerBone 使末端到达 Target
```

## 4. FABRIK 算法

Forward And Backward Reaching Inverse Kinematics，适用于任意长度的骨骼链：

```cpp
USTRUCT()
struct FAnimNode_Fabrik : public FAnimNode_SkeletalControlBase
{
    UPROPERTY()
    FTransform EffectorTransform;  // 目标变换

    UPROPERTY()
    FBoneReference TipBone;        // 链的末端骨骼

    UPROPERTY()
    FBoneReference RootBone;       // 链的根骨骼

    UPROPERTY()
    float Precision;               // 精度阈值

    UPROPERTY()
    int32 MaxIterations;           // 最大迭代次数
};
```

### FABRIK 算法步骤

```
初始状态:
  Root ──── B1 ──── B2 ──── B3 ──── Tip
                                      ↓
                                   Target (目标)

Forward Reaching (从末端到根):
  1. 将 Tip 移动到 Target
  2. 将 B3 沿 B3→Tip 方向移动，保持骨骼长度
  3. 将 B2 沿 B2→B3 方向移动，保持骨骼长度
  4. 依次向根部传播

Backward Reaching (从根到末端):
  1. 将 Root 恢复到原始位置
  2. 将 B1 沿 Root→B1 方向移动，保持骨骼长度
  3. 将 B2 沿 B1→B2 方向移动，保持骨骼长度
  4. 依次向末端传播

重复迭代直到:
  - Tip 与 Target 的距离 < Precision
  - 或达到 MaxIterations
```

## 5. CCD IK (Cyclic Coordinate Descent)

```cpp
USTRUCT()
struct FAnimNode_CCDIK : public FAnimNode_SkeletalControlBase
{
    UPROPERTY()
    FVector EffectorLocation;

    UPROPERTY()
    FBoneReference TipBone;
    UPROPERTY()
    FBoneReference RootBone;

    UPROPERTY()
    float Precision;
    UPROPERTY()
    int32 MaxIterations;

    // 每个关节的旋转限制
    UPROPERTY()
    bool bEnableRotationLimit;
    UPROPERTY()
    TArray<float> RotationLimitPerJoints;
};
```

### CCD IK 算法

```
For 每次迭代:
  For 每个关节 (从 Tip 的父骨骼到 Root):
    1. 计算 当前关节 → Tip 的向量 V1
    2. 计算 当前关节 → Target 的向量 V2
    3. 计算 V1 到 V2 的旋转
    4. 应用旋转到当前关节（受限于 RotationLimit）
    5. 更新下游骨骼的位置
```

## 6. Leg IK

专门为腿部 IK 优化的节点，处理脚部贴地：

```cpp
USTRUCT()
struct FAnimNode_LegIK : public FAnimNode_SkeletalControlBase
{
    // 腿部定义列表
    UPROPERTY()
    TArray<FAnimLegIKDefinition> LegsDefinition;

    // 每条腿的定义
    struct FAnimLegIKDefinition
    {
        FBoneReference IKFootBone;       // 脚骨骼
        FBoneReference FKFootBone;       // FK 脚骨骼
        int32 NumBonesInLimb;            // 腿中的骨骼数
        float FootBoneForwardAxis;       // 脚的前方轴
        bool bEnableRotationLimit;       // 启用旋转限制
    };
};
```

### Foot IK 工作流程

```
[1] 射线检测地面
    从骨盆向下发射射线 → 获取地面高度和法线

[2] 计算脚部目标位置
    FootTarget = GroundHit.Location + FootOffset

[3] 调整骨盆高度
    PelvisOffset = min(LeftLegDelta, RightLegDelta)

[4] 应用 Two-Bone IK
    对每条腿求解 IK，使脚到达 FootTarget

[5] 旋转脚掌
    根据地面法线旋转脚掌骨骼

        骨盆 (调整高度)
       / \
      /   \
   左腿    右腿
    |       |
   左膝    右膝
    |       |
   左脚    右脚
    ↓       ↓
  地面    地面（不同高度）
```

## 7. Full Body IK (FBIK)

UE5 通过 Control Rig 插件提供了 Full Body IK 求解器：

```
Full Body IK 特点:
1. 同时求解全身所有骨骼
2. 支持多个末端效应器（Effector）
3. 基于 Jacobian 矩阵或质量-弹簧模型
4. 支持骨骼约束（角度限制、位移限制）

         Head Effector
              |
         ┌─ Spine ─┐
         |         |
    L.Hand      R.Hand
    Effector    Effector
         |         |
         ┌─ Pelvis─┐
         |         |
    L.Foot      R.Foot
    Effector    Effector
```

## 8. IK 节点在 AnimGraph 中的位置

```
AnimGraph 求值顺序:
│
├─ 状态机/BlendSpace → 基础姿势（本地空间）
│
├─ 转换到组件空间
│
├─ IK 节点链:
│   ├─ Leg IK (脚部贴地)
│   ├─ Spine IK (脊柱调整)
│   ├─ Hand IK (手部放置)
│   └─ LookAt (头部追踪)
│
├─ 转回本地空间
│
└─ 输出最终姿势
```

## 9. 约束系统

```cpp
USTRUCT()
struct FAnimNode_Constraint : public FAnimNode_SkeletalControlBase
{
    UPROPERTY()
    FBoneReference BoneToModify;

    UPROPERTY()
    TArray<FConstraintData> ConstraintSetup;

    // 约束类型
    // - Parent Constraint (跟随父变换)
    // - Aim Constraint (朝向目标)
    // - Position/Rotation/Scale Constraint
};
```

## 10. 性能优化建议

| 策略 | 说明 |
|------|------|
| **LOD 控制** | 低 LOD 时禁用 IK 节点（通过 Alpha = 0） |
| **降低迭代次数** | FABRIK/CCD 的 MaxIterations 在远处可减少 |
| **简化射线检测** | Foot IK 的射线检测使用简化碰撞 |
| **缓存结果** | 使用 CachedPose 避免重复求值 |
| **Significance** | 不重要的角色完全跳过 IK |

## 11. 小结

UE5 的 IK 系统提供了从简单到复杂的多层级求解方案：

1. **Two-Bone IK** —— 解析解，速度最快，适合四肢
2. **FABRIK** —— 迭代求解，适合任意长度骨骼链
3. **CCD IK** —— 带旋转限制的迭代求解
4. **Leg IK** —— 脚部贴地专用，集成射线检测
5. **Full Body IK** —— 全身联动求解，通过 Control Rig 实现

所有 IK 节点都运行在组件空间（Component Space），通过 `FAnimNode_SkeletalControlBase` 的 Alpha 混合机制与原始姿势融合。
