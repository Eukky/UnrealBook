# 第11.2节 USkeleton / USkeletalMesh / UAnimSequence 数据结构

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Animation/Skeleton.h`
> - `Engine/Source/Runtime/Engine/Classes/Engine/SkeletalMesh.h`
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimSequence.h`
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimSequenceBase.h`

## 1. 概述

UE5 动画系统的数据层由三大核心资产组成：
- **USkeleton** —— 定义骨骼树结构，是所有动画资产共享的骨骼拓扑基础
- **USkeletalMesh** —— 网格几何体 + 骨骼绑定 + LOD，负责渲染
- **UAnimSequence** —— 关键帧动画数据 + 压缩存储，是动画求值的最终数据源

```
    USkeleton (骨骼拓扑)
    ├── USkeletalMesh A (角色 Mesh)
    ├── USkeletalMesh B (武器 Mesh)
    ├── UAnimSequence 1 (Idle)
    ├── UAnimSequence 2 (Run)
    └── UBlendSpace 1 (Locomotion)
```

## 2. USkeleton —— 骨骼树定义

### 2.1 核心结构

```cpp
UCLASS()
class USkeleton : public UObject
{
    // 参考骨骼信息 —— 存储骨骼层级、名称和初始变换
    FReferenceSkeleton ReferenceSkeleton;

    // 每根骨骼的重定向模式
    UPROPERTY()
    TArray<FBoneNode> BoneTree;

    // Skeleton 到 SkeletalMesh 的映射表
    UPROPERTY()
    TArray<FSkeletonToMeshLinkup> LinkupCache;

    // 动画曲线元数据
    UPROPERTY()
    TObjectPtr<UAnimCurveMetaData> AnimCurveMetaData;

    // Blend Profile（用于 per-bone 混合权重）
    UPROPERTY()
    TArray<TObjectPtr<UBlendProfile>> BlendProfiles;

    // 虚拟骨骼（Virtual Bones）
    UPROPERTY()
    TArray<FVirtualBone> VirtualBones;
};
```

### 2.2 FReferenceSkeleton

```cpp
struct FReferenceSkeleton
{
    // 骨骼信息数组（名称、父索引、初始变换）
    TArray<FMeshBoneInfo> RawRefBoneInfo;

    // 参考姿势（骨骼本地空间）
    TArray<FTransform> RawRefBonePose;

    // 名称到索引的快速查找
    TMap<FName, int32> RawNameToIndexMap;

    // 获取骨骼数量
    int32 GetRawBoneNum() const;

    // 查找骨骼索引
    int32 FindRawBoneIndex(FName BoneName) const;
};
```

### 2.3 骨骼重定向模式

```cpp
namespace EBoneTranslationRetargetingMode
{
    enum Type : int
    {
        Animation,          // 直接使用动画数据
        Skeleton,           // 使用 Skeleton 固定位移
        AnimationScaled,    // 动画位移按比例缩放
        AnimationRelative,  // 相对于重定向姿势的增量
        OrientAndScale      // 应用朝向与缩放增量
    };
}
```

## 3. USkeletalMesh —— 网格与骨骼绑定

### 3.1 核心数据

```cpp
UCLASS()
class USkeletalMesh : public UStreamableRenderAsset
{
    // 绑定的 Skeleton
    UPROPERTY()
    TObjectPtr<USkeleton> Skeleton;

    // LOD 数据数组
    TArray<FSkeletalMeshLODInfo> LODInfo;

    // 渲染资源（GPU 侧）
    TUniquePtr<FSkeletalMeshRenderData> SkeletalMeshRenderData;

    // 物理资产
    UPROPERTY()
    TObjectPtr<UPhysicsAsset> PhysicsAsset;

    // Morph Target 列表
    UPROPERTY()
    TArray<TObjectPtr<UMorphTarget>> MorphTargets;

    // 材质接口
    UPROPERTY()
    TArray<FSkeletalMaterial> Materials;
};
```

### 3.2 LOD 结构层级

```
USkeletalMesh
  └─ FSkeletalMeshRenderData
       ├─ LODRenderData[0] (LOD0 - 最高精度)
       │   ├─ FSkelMeshRenderSection[0]
       │   │   ├─ 顶点缓冲 (Position, Normal, Tangent, UV)
       │   │   ├─ 索引缓冲
       │   │   └─ 蒙皮权重 (BoneIndex + BoneWeight, 最多8根骨骼影响)
       │   └─ RequiredBones[]  // 该 LOD 需要求值的骨骼列表
       │
       ├─ LODRenderData[1] (LOD1)
       └─ LODRenderData[2] (LOD2)
```

### 3.3 蒙皮权重格式

```cpp
struct FSkinWeightInfo
{
    // 影响该顶点的骨骼索引（最多 MAX_TOTAL_INFLUENCES = 12）
    FBoneIndexType InfluenceBones[MAX_TOTAL_INFLUENCES];
    // 对应权重（uint8, 0-255 映射 0.0-1.0）
    uint8 InfluenceWeights[MAX_TOTAL_INFLUENCES];
};
```

## 4. UAnimSequence —— 关键帧动画数据

### 4.1 类层级

```
UAnimationAsset
  └─ UAnimSequenceBase
       ├─ UAnimSequence          // 标准关键帧序列
       ├─ UAnimComposite         // 动画组合
       └─ UAnimStreamable        // 流式动画
```

### 4.2 核心数据结构

```cpp
UCLASS()
class UAnimSequence : public UAnimSequenceBase
{
    // 动画数据模型（Editor 侧原始数据）
    #if WITH_EDITOR
    TScriptInterface<IAnimationDataModel> DataModel;
    #endif

    // 压缩后的骨骼轨道数据
    TSharedPtr<ICompressedAnimData> CompressedData;

    // 使用的压缩编解码器
    UPROPERTY()
    TObjectPtr<UAnimBoneCompressionCodec> BoneCompressionCodec;

    // 曲线压缩编解码器
    UPROPERTY()
    TObjectPtr<UAnimCurveCompressionCodec> CurveCompressionCodec;

    // 帧数和采样率
    int32 NumberOfSampledKeys;
    FFrameRate SamplingFrameRate;

    // 插值类型
    EAnimInterpolationType Interpolation;

    // Additive 动画设置
    UPROPERTY()
    EAdditiveAnimationType AdditiveAnimType;
    UPROPERTY()
    TObjectPtr<UAnimSequence> RefPoseSeq;  // 参考姿势序列
};
```

### 4.3 原始轨道数据

```cpp
// 位移轨道
struct FTranslationTrack
{
    TArray<FVector3f> PosKeys;   // 位置关键帧
    TArray<float> Times;          // 时间戳
};

// 旋转轨道
struct FRotationTrack
{
    TArray<FQuat4f> RotKeys;     // 旋转关键帧
    TArray<float> Times;
};

// 缩放轨道
struct FScaleTrack
{
    TArray<FVector3f> ScaleKeys; // 缩放关键帧
    TArray<float> Times;
};

// 原始动画轨道 —— 每根骨骼一个
struct FRawAnimSequenceTrack
{
    TArray<FVector3f> PosKeys;
    TArray<FQuat4f> RotKeys;
    TArray<FVector3f> ScaleKeys;
};
```

### 4.4 动画数据模型 (IAnimationDataModel)

UE5 引入了 `IAnimationDataModel` 接口，将编辑器侧的原始数据与运行时压缩数据分离：

```
┌─────────────────────────────────────┐
│  IAnimationDataModel (Editor)       │
│  ├─ Bone Tracks (原始关键帧)         │
│  ├─ Float Curves (浮点曲线)          │
│  ├─ Transform Curves (变换曲线)      │
│  └─ Attributes (自定义属性)          │
└──────────────┬──────────────────────┘
               │ Cook/Compress
               ▼
┌─────────────────────────────────────┐
│  ICompressedAnimData (Runtime)      │
│  ├─ 压缩骨骼轨道                     │
│  ├─ 压缩曲线                         │
│  └─ 元数据 (帧数/采样率等)           │
└─────────────────────────────────────┘
```

## 5. Additive 动画

UE5 支持两种 Additive 动画类型：

```cpp
enum EAdditiveAnimationType
{
    AAT_None,               // 非 Additive
    AAT_LocalSpaceBase,     // 本地空间 Additive（基于参考姿势的增量）
    AAT_RotationOffsetMeshSpace  // Mesh 空间旋转偏移（用于 AimOffset）
};
```

Additive 动画的求值公式：
```
FinalPose = BasePose + AdditivePose
AdditivePose = CurrentFrame - ReferencePose
```

## 6. 动画曲线系统

`UAnimSequenceBase` 中的曲线数据（Morph Target、Material、Custom 曲线）：

```cpp
class UAnimSequenceBase : public UAnimationAsset
{
    // 动画通知
    UPROPERTY()
    TArray<FAnimNotifyEvent> Notifies;

    // 原始曲线数据
    UPROPERTY()
    FRawCurveTracks RawCurveData;

    // 序列长度（秒）
    UPROPERTY()
    float SequenceLength;

    // 帧率
    UPROPERTY()
    float RateScale;
};
```

## 7. Skeleton 兼容性与重映射

不同 Skeleton 之间的动画共享通过 `FSkeletonRemapping` 实现：

```
Skeleton A (Source)          Skeleton B (Target)
┌──────────────┐            ┌──────────────┐
│ Bone0: Root  │ ───────>   │ Bone0: Root  │
│ Bone1: Spine │ ───────>   │ Bone1: Spine │
│ Bone2: Head  │ ───────>   │ Bone3: Head  │ (不同索引)
│ Bone3: Tail  │ ───X       │              │ (目标无此骨骼)
└──────────────┘            └──────────────┘
```

## 8. 小结

| 资产类型 | 核心职责 | 运行时开销 |
|---------|---------|-----------|
| USkeleton | 定义骨骼拓扑、曲线元数据、重定向规则 | 低（共享） |
| USkeletalMesh | 网格几何、蒙皮权重、LOD、Morph Target | 中（GPU 渲染） |
| UAnimSequence | 关键帧数据、压缩存储、Additive 信息 | 取决于压缩率 |

三者通过 Skeleton 作为纽带关联，确保同一骨骼拓扑下的所有 Mesh 和动画资产可以互相引用和共享。
