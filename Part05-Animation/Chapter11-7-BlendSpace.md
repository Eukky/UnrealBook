# 第11.7节 混合空间 (BlendSpace)

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Animation/BlendSpace.h`
> - `Engine/Source/Runtime/Engine/Private/Animation/BlendSpace.cpp`
> - `Engine/Source/Runtime/Engine/Classes/Animation/BlendSpace1D.h`
> - `Engine/Source/Runtime/AnimGraphRuntime/Public/AnimNodes/AnimNode_BlendSpacePlayer.h`

## 1. 概述

BlendSpace 是 UE5 中用于多维动画混合的资产，允许根据输入参数（如速度、方向）在多个采样动画之间进行插值混合。UE5 支持两种 BlendSpace：
- **UBlendSpace** —— 二维混合空间（X + Y 两个轴）
- **UBlendSpace1D** —— 一维混合空间（仅一个轴）

典型应用场景包括角色 Locomotion（速度 + 方向）、AimOffset（Pitch + Yaw）等。

## 2. 类层级

```
UAnimationAsset
  └─ UBlendSpace
       ├─ UAimOffsetBlendSpace          // AimOffset（旋转偏移专用）
       └─ UBlendSpace1D
            └─ UAimOffsetBlendSpace1D   // 1D AimOffset
```

## 3. 核心数据结构

### 3.1 UBlendSpace

```cpp
UCLASS()
class UBlendSpace : public UAnimationAsset
{
    // 坐标轴参数
    UPROPERTY()
    FInterpolationParameter InterpolationParam[3]; // X, Y, (Z 预留)

    // 坐标轴范围
    UPROPERTY()
    float AxisMinValue[2];  // X/Y 最小值
    UPROPERTY()
    float AxisMaxValue[2];  // X/Y 最大值

    // 网格分段数
    UPROPERTY()
    int32 NumGridPoints[2]; // X/Y 网格数

    // 采样点列表
    UPROPERTY()
    TArray<FBlendSample> SampleData;

    // 三角形网格（Delaunay 三角剖分）
    TArray<FBlendTriangle> GridSamples;

    // 首选三角剖分方向
    UPROPERTY()
    EPreferredTriangulationDirection PreferredTriangulationDirection;
};
```

### 3.2 FBlendSample —— 采样点

```cpp
USTRUCT()
struct FBlendSample
{
    // 此采样点使用的动画序列
    UPROPERTY()
    TObjectPtr<UAnimSequence> Animation;

    // 在 BlendSpace 坐标系中的位置
    UPROPERTY()
    FVector SampleValue;

    // 采样播放速率
    UPROPERTY()
    float RateScale;
};
```

### 3.3 FBlendTriangle

```cpp
struct FBlendTriangle
{
    // 三个顶点在 SampleData 中的索引
    int32 SampleIndices[3];

    // 三角形顶点坐标（缓存）
    FVector Vertices[3];
};
```

## 4. 三角形网格插值算法

BlendSpace 的核心是 Delaunay 三角剖分 + 重心坐标插值：

```
Y (方向)
▲
│    S3(Run_L)──────S4(Run_Fwd)──────S5(Run_R)
│      │  ╲    T5   │   T6   ╱  │
│      │   ╲        │       ╱   │
│      │ T3 ╲       │ T4  ╱    │
│    S1(Idle_L)─────S2(Idle_Fwd)────S3(Idle_R)
│      │   T1  ╲    │   ╱  T2  │
│              Input Point P
└───────────────────────────────────> X (速度)

步骤：
1. 将输入参数 (X, Y) 映射到 BlendSpace 坐标
2. 找到包含该点的三角形（遍历 GridSamples）
3. 计算重心坐标 (w1, w2, w3) 使得 P = w1*V1 + w2*V2 + w3*V3
4. 按权重混合三个顶点对应的动画：
   FinalPose = w1 * Anim1 + w2 * Anim2 + w3 * Anim3
```

### 重心坐标计算

```cpp
// 简化的重心坐标计算
void CalculateBarycentricCoordinates(
    FVector P, FVector A, FVector B, FVector C,
    float& OutW1, float& OutW2, float& OutW3)
{
    FVector V0 = C - A;
    FVector V1 = B - A;
    FVector V2 = P - A;

    float Dot00 = FVector::DotProduct(V0, V0);
    float Dot01 = FVector::DotProduct(V0, V1);
    float Dot02 = FVector::DotProduct(V0, V2);
    float Dot11 = FVector::DotProduct(V1, V1);
    float Dot12 = FVector::DotProduct(V1, V2);

    float InvDenom = 1.f / (Dot00 * Dot11 - Dot01 * Dot01);
    OutW3 = (Dot00 * Dot12 - Dot01 * Dot02) * InvDenom; // w_B
    OutW2 = (Dot11 * Dot02 - Dot01 * Dot12) * InvDenom; // w_C
    OutW1 = 1.f - OutW2 - OutW3;                         // w_A
}
```

## 5. 输入参数平滑

BlendSpace 支持多种输入参数平滑方式，避免动画抖动：

```cpp
UENUM()
enum class EFilterInterpolationType : uint8
{
    BSIT_Average,        // 平均值平滑
    BSIT_Linear,         // 线性插值
    BSIT_Cubic,          // 三次插值
    BSIT_EaseIn,         // 缓入
    BSIT_EaseOut,        // 缓出
    BSIT_EaseInOut,      // 缓入缓出
    BSIT_SpringDamper    // 弹簧阻尼器（UE5 新增）
};

struct FInterpolationParameter
{
    float InterpolationTime;    // 平滑时间（0 = 无平滑）
    float DampingRatio;         // 阻尼比（仅 SpringDamper）
    float MaxSpeed;             // 最大变化速率
    EFilterInterpolationType InterpolationType;
};
```

## 6. FAnimNode_BlendSpacePlayer

```cpp
USTRUCT()
struct FAnimNode_BlendSpacePlayer : public FAnimNode_AssetPlayerBase
{
    // 输入参数
    UPROPERTY()
    float X;  // X 轴输入值

    UPROPERTY()
    float Y;  // Y 轴输入值

    // 引用的 BlendSpace 资产
    UPROPERTY()
    TObjectPtr<UBlendSpace> BlendSpace;

    // 播放速率
    UPROPERTY()
    float PlayRate;

    // 是否循环
    UPROPERTY()
    bool bLoop;

    // 当前混合采样数据缓存
    TArray<FBlendSampleData> BlendSampleDataCache;

    // 内部累积时间
    float InternalTimeAccumulator;
};
```

## 7. BlendSpace 求值流程

```
FAnimNode_BlendSpacePlayer::Update_AnyThread()
│
├─ [1] 平滑输入参数
│   └─ FilterInput(X, Y, DeltaTime)
│       // 根据 InterpolationType 平滑 X/Y
│
├─ [2] 获取混合采样
│   └─ BlendSpace->GetSamplesFromBlendInput(
│        FVector(X, Y), BlendSampleDataCache)
│       ├─ 查找包含该点的三角形
│       ├─ 计算重心坐标
│       └─ 返回 FBlendSampleData[]
│           (每个元素: SampleIndex + Weight)
│
├─ [3] 更新各采样的时间
│   └─ 按 Sync Group 同步各采样的播放位置
│
└─ [4] 注册 FAnimTickRecord

FAnimNode_BlendSpacePlayer::Evaluate_AnyThread()
│
├─ 遍历 BlendSampleDataCache
│   ├─ 提取每个样本的 Pose（从对应的 UAnimSequence）
│   └─ 按权重混合
│
└─ 输出混合后的 FCompactPose
```

## 8. Per-Bone 混合

BlendSpace 支持 Per-Bone 的平滑速率差异：

```cpp
UENUM()
enum class EBlendSpacePerBoneBlendMode : uint8
{
    ManualPerBoneOverride,  // 手动指定每根骨骼的平滑时间
    BlendProfile            // 使用 BlendProfile 资产
};

// 例如：上半身快速响应方向变化，下半身平滑过渡
// 头部: InterpolationTime = 0.05s
// 脊柱: InterpolationTime = 0.1s
// 腿部: InterpolationTime = 0.2s
```

## 9. AimOffset

`UAimOffsetBlendSpace` 是 BlendSpace 的特化版本，用于角色瞄准偏移：

```
特点：
1. 使用 Additive 动画（Mesh Space Rotation Offset）
2. 输入为 Pitch 和 Yaw
3. 采样点通常为 9 个（3x3 网格）

     Pitch
      ▲
      │  AimUp_L    AimUp_C    AimUp_R
      │     ╲          │          ╱
      │      ╲         │         ╱
      │  AimMid_L───AimMid_C───AimMid_R
      │      ╱         │         ╲
      │     ╱          │          ╲
      │  AimDown_L  AimDown_C  AimDown_R
      └──────────────────────────────> Yaw
```

## 10. 性能特征

| 采样数 | 求值开销 | 说明 |
|-------|---------|------|
| 1-2 | 低 | 退化为单序列/线性混合 |
| 3 | 中 | 一个三角形，三次序列解压 |
| 4-6 | 中高 | 可能跨越多个三角形 |
| >6 | 高 | 多采样混合，考虑使用 LOD 减少 |

## 11. 小结

BlendSpace 通过 Delaunay 三角剖分和重心坐标插值，提供了多维动画混合的优雅解决方案。其关键特性：

1. **二维参数映射** —— 直觉地将游戏参数映射到动画混合
2. **输入平滑** —— 内置多种插值类型避免动画突变
3. **Sync Group 集成** —— 确保混合中的动画步伐同步
4. **Per-Bone 控制** —— 不同身体部位可使用不同的混合速率
