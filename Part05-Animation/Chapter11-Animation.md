# 第11章 动画框架

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Animation/`

UE5 的动画系统围绕骨骼网格体和 AnimGraph 构建，提供状态机、混合空间、蒙太奇、IK、Control Rig 等丰富的动画功能。本章从骨骼驱动出发，逐层分析动画实例、节点系统和高级动画特性。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 11.1 | [Chapter11-1-SkeletalMesh.md](Chapter11-1-SkeletalMesh.md) | USkeletalMeshComponent 与骨骼动画驱动 |
| 11.2 | [Chapter11-2-AnimDataStructure.md](Chapter11-2-AnimDataStructure.md) | USkeleton / USkeletalMesh / UAnimSequence 数据结构 |
| 11.3 | [Chapter11-3-AnimInstance.md](Chapter11-3-AnimInstance.md) | UAnimInstance 与 AnimGraph |
| 11.4 | [Chapter11-4-AnimBPCompile.md](Chapter11-4-AnimBPCompile.md) | 动画蓝图编译流程 |
| 11.5 | [Chapter11-5-AnimNode.md](Chapter11-5-AnimNode.md) | AnimNode 节点系统：FAnimNode_Base |
| 11.6 | [Chapter11-6-StateMachine.md](Chapter11-6-StateMachine.md) | 状态机：FAnimNode_StateMachine |
| 11.7 | [Chapter11-7-BlendSpace.md](Chapter11-7-BlendSpace.md) | 混合空间 (BlendSpace) |
| 11.8 | [Chapter11-8-Montage.md](Chapter11-8-Montage.md) | 动画蒙太奇与动画通知 |
| 11.9 | [Chapter11-9-IK.md](Chapter11-9-IK.md) | IK 系统 |
| 11.10 | [Chapter11-10-ControlRig.md](Chapter11-10-ControlRig.md) | Control Rig |
| 11.11 | [Chapter11-11-AnimCompression.md](Chapter11-11-AnimCompression.md) | 动画压缩与流送 |
