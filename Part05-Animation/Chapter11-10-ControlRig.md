# 第11.10节 Control Rig

> **源码路径**：
> - `Engine/Plugins/Animation/ControlRig/Source/ControlRig/Public/ControlRig.h`
> - `Engine/Plugins/Animation/ControlRig/Source/ControlRig/Public/Rigs/RigHierarchyComponents.h`
> - `Engine/Plugins/Animation/ControlRig/Source/ControlRig/Public/Units/RigUnit.h`
> - `Engine/Plugins/Animation/ControlRig/Source/ControlRig/Public/Rigs/FKControlRig.h`

## 1. 概述

Control Rig 是 UE5 中的高级程序化动画系统（Procedural Animation），提供了一个可视化节点图来实现复杂的骨骼控制逻辑。与传统的 AnimNode 系统不同，Control Rig 使用 `FRigUnit` 节点在自己的层级结构（`FRigHierarchy`）中操作，然后将结果写回到骨骼姿势中。它是 Full Body IK、程序化动画、运行时骨骼修改的首选方案。

## 2. 核心架构

```
UControlRig (运行时实例)
├─ FRigHierarchy (Rig 层级结构)
│   ├─ Bones[]        - 骨骼元素
│   ├─ Controls[]     - 控制器元素（用户操作的 Gizmo）
│   ├─ Nulls[]        - 空间标记
│   ├─ Connectors[]   - 连接器（模块化 Rig）
│   └─ Curves[]       - 曲线值
│
├─ FRigVMExecuteContext (执行上下文)
│
├─ URigVM (虚拟机，执行节点图)
│   └─ FRigUnit[] 节点数组
│       ├─ FRigUnit_TwoBoneIKSimple
│       ├─ FRigUnit_FABRIK
│       ├─ FRigUnit_SetTransform
│       ├─ FRigUnit_GetTransform
│       └─ ... 数百个内置节点
│
└─ FControlRigAnimInstanceProxy (AnimGraph 集成)
```

## 3. UControlRig —— 核心类

```cpp
UCLASS(BlueprintType)
class UControlRig : public UObject
{
    // Rig 层级（管理所有骨骼/控制器/Null）
    UPROPERTY()
    FRigHierarchy Hierarchy;

    // Rig 虚拟机
    UPROPERTY()
    TObjectPtr<URigVM> VM;

    // 当前执行上下文
    FControlRigExecuteContext ExecuteContext;

    // 关键方法
    void Initialize(bool bInitRigUnits = true);
    void Execute(const FName& InEventName);
    void SetBoneInitialTransformsFromSkeletalMeshComponent(
        USkeletalMeshComponent* InSkelMeshComp);
};
```

## 4. FRigHierarchy —— Rig 层级

```cpp
struct FRigHierarchy
{
    // 所有元素的统一存储
    TArray<FRigBaseElement*> Elements;

    // 按类型分类的索引
    TArray<FRigBoneElement*> BoneElements;
    TArray<FRigControlElement*> ControlElements;
    TArray<FRigNullElement*> NullElements;
    TArray<FRigConnectorElement*> ConnectorElements;

    // 快速查找
    TMap<FRigElementKey, int32> KeyToIndexMap;

    // 获取/设置变换
    FTransform GetGlobalTransform(const FRigElementKey& Key) const;
    void SetGlobalTransform(const FRigElementKey& Key,
                            const FTransform& Transform);
    FTransform GetLocalTransform(const FRigElementKey& Key) const;
    void SetLocalTransform(const FRigElementKey& Key,
                           const FTransform& Transform);

    // 传播变换（脏标记系统）
    void PropagateTransform(const FRigElementKey& Key);
};
```

### Rig 元素类型

```
FRigBaseElement (基类)
├─ FRigTransformElement
│   ├─ FRigBoneElement        // 骨骼
│   │   - InitialTransform    // 初始姿势
│   │   - BoneType            // Imported / User
│   │
│   ├─ FRigControlElement     // 控制器
│   │   - ControlType         // Bool/Float/Int/Vector2D/
│   │   │                     // Position/Rotator/Scale/
│   │   │                     // Transform/TransformNoScale/EulerTransform
│   │   - Min/Max Limits      // 值范围限制
│   │   - Shape               // Gizmo 形状
│   │
│   └─ FRigNullElement        // Null（空间定位器）
│
├─ FRigCurveElement           // 曲线（浮点值）
│
└─ FRigConnectorElement       // 连接器（模块化 Rig 用）
```

## 5. FRigUnit —— 节点系统

```cpp
USTRUCT(BlueprintType)
struct FRigUnit : public FRigVMStruct
{
    GENERATED_BODY()

    // 核心执行方法（由 RigVM 调用）
    RIGVM_METHOD()
    virtual void Execute() {}
};

// 示例：设置骨骼变换
USTRUCT()
struct FRigUnit_SetTransform : public FRigUnitMutable
{
    UPROPERTY()
    FRigElementKey Item;       // 目标元素

    UPROPERTY()
    ERigVMTransformSpace Space; // Local / Global

    UPROPERTY()
    FTransform Value;          // 目标变换

    UPROPERTY()
    float Weight;              // 混合权重

    RIGVM_METHOD()
    virtual void Execute() override;
};
```

### 常用内置节点

```
层级操作:
├─ FRigUnit_GetTransform        // 获取变换
├─ FRigUnit_SetTransform        // 设置变换
├─ FRigUnit_GetRelativeTransform // 获取相对变换
├─ FRigUnit_PropagateTransform  // 传播变换到子骨骼

IK 求解:
├─ FRigUnit_TwoBoneIKSimple     // Two-Bone IK
├─ FRigUnit_FABRIK              // FABRIK
├─ FRigUnit_FullBodyIK          // 全身 IK
├─ FRigUnit_SpringIK            // 弹簧 IK
└─ FRigUnit_DistributeRotation  // 分布旋转

数学:
├─ FRigUnit_MathTransform*      // 变换数学操作
├─ FRigUnit_MathVector*         // 向量数学操作
└─ FRigUnit_MathQuaternion*     // 四元数数学操作

控制:
├─ FRigUnit_BeginExecution      // 前向求解入口
├─ FRigUnit_InverseExecution    // 逆向求解入口
└─ FRigUnit_SequenceExecution   // 顺序执行
```

## 6. 前向/逆向求解

Control Rig 支持两种求解方向：

```
前向求解 (Forward Solve):
  控制器 → 骨骼变换
  用户操作 Control → Rig 计算 → 输出骨骼姿势

  典型场景：运行时动画

逆向求解 (Backward Solve):
  骨骼变换 → 控制器
  输入动画姿势 → Rig 反推 → 输出 Control 值

  典型场景：动画烘焙、重定向

┌───────────────────────────────────────┐
│ Forward Solve                         │
│                                       │
│  Controls ──→ Rig Graph ──→ Bones    │
│  (Input)      (Compute)     (Output)  │
│                                       │
├───────────────────────────────────────┤
│ Backward Solve                        │
│                                       │
│  Bones ──→ Rig Graph ──→ Controls    │
│  (Input)   (Inverse)     (Output)     │
└───────────────────────────────────────┘
```

## 7. AnimGraph 集成

Control Rig 通过 `FAnimNode_ControlRig` 节点集成到 AnimGraph 中：

```
AnimGraph
│
├─ 状态机/BlendSpace → 基础姿势
│
├─ FAnimNode_ControlRig
│   ├─ 输入: 基础姿势
│   ├─ 将骨骼变换写入 FRigHierarchy
│   ├─ 执行 Control Rig 图（URigVM::Execute）
│   ├─ 从 FRigHierarchy 读回骨骼变换
│   └─ 输出: 修改后的姿势
│
└─ 输出最终姿势
```

## 8. 模块化 Rig（Modular Rig）

UE5.4+ 引入了模块化 Rig 系统，允许将 Rig 拆分为可复用的模块：

```
Modular Rig
├─ Module: Spine
│   ├─ Input Connector: Pelvis
│   ├─ Rig 逻辑: IK/FK 混合
│   └─ Output Connector: Chest
│
├─ Module: Arm_L
│   ├─ Input Connector: Shoulder_L
│   ├─ Rig 逻辑: Two-Bone IK + Twist
│   └─ Output Connector: Hand_L
│
├─ Module: Arm_R (复用 Arm 模块)
│
├─ Module: Leg_L
└─ Module: Leg_R
```

## 9. URigVM —— Rig 虚拟机

```cpp
UCLASS()
class URigVM : public UObject
{
    // 字节码
    TArray<uint8> ByteCode;

    // 内存（节点数据）
    TArray<FRigVMMemoryContainer> Memory;

    // 执行
    bool Execute(const FName& InEntryName);

    // 执行模式
    enum ERigVMExecuteMode
    {
        Default,       // 标准执行
        Debug,         // 调试模式（可断点）
        Lazy           // 懒求值（按需计算）
    };
};
```

## 10. 与传统 AnimNode 的对比

| 特性 | AnimNode (FAnimNode_Base) | Control Rig (FRigUnit) |
|------|--------------------------|----------------------|
| 编程模型 | USTRUCT + 虚函数 | USTRUCT + RigVM 字节码 |
| 编辑器 | AnimGraph | Control Rig Editor |
| 执行环境 | AnimInstance 上下文 | URigVM 虚拟机 |
| 数据模型 | FCompactPose | FRigHierarchy |
| IK 支持 | 基础（TwoBone/FABRIK） | 全面（含 Full Body IK） |
| 前向/逆向 | 仅前向 | 双向 |
| 模块化 | Linked AnimGraph | Modular Rig |
| 主要用途 | 动画播放/混合 | 程序化骨骼操作 |

## 11. 小结

Control Rig 为 UE5 提供了强大的程序化动画能力：

1. **独立层级系统** —— `FRigHierarchy` 管理 Bones/Controls/Nulls
2. **节点图执行** —— `URigVM` 编译和执行 Rig 图
3. **双向求解** —— 支持前向和逆向两种求解方向
4. **AnimGraph 无缝集成** —— 通过 `FAnimNode_ControlRig` 融入动画管线
5. **模块化设计** —— Modular Rig 支持 Rig 逻辑的组件化复用
