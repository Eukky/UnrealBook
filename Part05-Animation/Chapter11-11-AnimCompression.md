# 第11.11节 动画压缩与流送

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimBoneCompressionCodec.h`
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimCompress.h`
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimCurveCompressionCodec.h`
> - `Engine/Source/Runtime/Engine/Classes/Animation/AnimSequence.h`
> - `Engine/Plugins/Animation/ACLPlugin/Source/ACLPlugin/`

## 1. 概述

动画数据是游戏中占用内存最大的资源之一。一个完整的角色动画集可能包含数百个动画序列，原始数据量可达数百 MB。UE5 提供了多层级的动画压缩系统，从传统的引擎内置编解码器到外部的 ACL（Animation Compression Library）库，将动画数据压缩至原始大小的 5-20%，同时保持视觉质量。

## 2. 压缩架构总览

```
原始动画数据 (Editor)
│
├─ IAnimationDataModel
│   ├─ Bone Tracks (每骨骼: Position/Rotation/Scale 关键帧)
│   ├─ Float Curves
│   └─ Transform Curves
│
│  ══════ 压缩流水线 ══════
│
├─ [1] 骨骼轨道压缩 (UAnimBoneCompressionCodec)
│   ├─ 关键帧减少 (Remove Trivial/Linear Keys)
│   ├─ 量化 (16-bit/固定精度)
│   └─ ACL 压缩 (ACL Plugin)
│
├─ [2] 曲线压缩 (UAnimCurveCompressionCodec)
│   ├─ Uniform Sampling
│   └─ Rich Curve 压缩
│
└─ [3] 输出: ICompressedAnimData (Runtime)
```

## 3. 压缩编解码器层级

### 3.1 骨骼轨道压缩

```
UAnimBoneCompressionCodec (基类)
├─ UAnimCompress (引擎内置基类)
│   ├─ UAnimCompress_RemoveTrivialKeys
│   │   // 移除不变化的关键帧
│   │
│   ├─ UAnimCompress_RemoveLinearKeys
│   │   // 移除线性可预测的关键帧
│   │
│   ├─ UAnimCompress_RemoveEverySecondKey
│   │   // 每隔一帧删除
│   │
│   ├─ UAnimCompress_BitwiseCompressOnly
│   │   // 仅进行位压缩（量化）
│   │
│   ├─ UAnimCompress_PerTrackCompression
│   │   // 每轨道独立选择最佳压缩
│   │
│   └─ UAnimCompress_LeastDestructive
│       // 选择失真最小的压缩方案
│
└─ UAnimBoneCompressionCodec_ACL
    // Animation Compression Library (第三方高性能库)
```

### 3.2 曲线压缩

```
UAnimCurveCompressionCodec (基类)
├─ UAnimCurveCompressionCodec_UniformlySampled
│   // 均匀采样 + 量化
│
├─ UAnimCurveCompressionCodec_UniformIndexable
│   // 均匀索引 + 量化
│
└─ UAnimCurveCompressionCodec_CompressedRichCurve
    // 压缩的 Rich Curve 格式
```

## 4. 传统引擎压缩格式

### 4.1 旋转压缩格式

```cpp
// AnimationCompressionFormat 枚举
enum AnimationCompressionFormat : int
{
    ACF_None,               // 无压缩 (FQuat, 128-bit)
    ACF_Float96NoW,         // 3x float32 去掉 W 分量 (96-bit)
    ACF_Fixed48NoW,         // 3x fixed16 去掉 W 分量 (48-bit)
    ACF_IntervalFixed32NoW, // 区间映射 + 3x ~11-bit (32-bit)
    ACF_Fixed32NoW,         // 3x ~11-bit 固定精度 (32-bit)
    ACF_Float32NoW,         // 3x ~11-bit 浮点 (32-bit)
    ACF_Identity            // 单位旋转（无数据存储）
};
```

### 4.2 位移压缩格式

```
ACF_None          → FVector (96-bit)
ACF_Float96NoW    → 3x float32 (96-bit)
ACF_IntervalFixed32NoW → 区间映射到 32-bit
ACF_Identity      → 零位移（无数据存储）
```

### 4.3 压缩比示例

```
原始 FQuat  : 16 bytes/帧/骨骼 (128-bit)
ACF_Fixed48 :  6 bytes/帧/骨骼 (48-bit)  → 压缩率 37.5%
ACF_Fixed32 :  4 bytes/帧/骨骼 (32-bit)  → 压缩率 25%

60 骨骼, 30fps, 5秒动画:
  原始: 60 * (16+12+12) * 150帧 = 360,000 bytes (351 KB)
  压缩: 60 * (4+4+0) * 150帧   = 72,000 bytes (70 KB)
  压缩率: ~20%
```

## 5. ACL 压缩库

ACL（Animation Compression Library）是 UE5 默认推荐的高性能压缩方案：

```
ACL 特点:
├─ 基于 Range Reduction + Uniform Quantization
├─ 自适应每轨道精度选择
├─ 支持恒定/线性/量化三种模式自动选择
├─ 解压速度极快（SIMD 优化）
├─ 压缩率通常优于引擎内置 20-40%
└─ UE5 中通过 ACLPlugin 集成

ACL 压缩流程:
┌─────────────────────────────────────┐
│ 1. 分析每个轨道的误差容限          │
│ 2. 对恒定轨道: 存储单个值           │
│ 3. 对线性轨道: 存储首末帧 + 插值   │
│ 4. 对其他轨道:                      │
│    a. Range Reduction (归一化到 0-1) │
│    b. 选择最佳量化精度 (8-24 bit)   │
│    c. 均匀采样 + 量化存储           │
│ 5. Segment 分段 (每段独立 Range)    │
└─────────────────────────────────────┘
```

## 6. 解压流程

```
FAnimSequenceDecompressionContext
│
├─ 输入: 时间 T、骨骼索引
│
├─ [1] 定位关键帧
│   ├─ 均匀采样: FrameIndex = T * SamplingRate
│   └─ 可变帧率: 二分查找 Time 数组
│
├─ [2] 解压关键帧数据
│   ├─ 反量化: int → float
│   ├─ 反区间映射: normalized → original range
│   └─ 重建 FQuat (从 3 分量恢复 W)
│
├─ [3] 插值
│   ├─ Position: FMath::Lerp
│   ├─ Rotation: FQuat::Slerp (或 FastSlerp)
│   └─ Scale: FMath::Lerp
│
└─ [4] 输出: FTransform (指定时间的骨骼变换)
```

## 7. 关键帧减少算法

### RemoveLinearKeys

```
原始关键帧:
K0 ──── K1 ──── K2 ──── K3 ──── K4
                  ↓
线性检测: K1 是否在 K0→K2 的线性路径上?
  如果误差 < MaxDelta → 移除 K1
                  ↓
压缩后:
K0 ──────────── K2 ──── K3 ──── K4

参数:
  MaxPosDiff = 0.01  (位置最大误差, cm)
  MaxAngleDiff = 0.1 (角度最大误差, 度)
```

### RemoveTrivialKeys

```
如果一个轨道的所有关键帧值相同（在阈值内）:
  → 存储为单个恒定值
  → 节省 (NumFrames - 1) * ValueSize 字节
```

## 8. 动画流送

UE5 支持动画数据的流式加载，减少初始加载时间：

```cpp
// UAnimSequence 继承自 UStreamableRenderAsset
class UAnimSequence : public UAnimSequenceBase
{
    // 流送状态
    // 通过 FStreamableManager 管理异步加载

    // Streaming LOD: 动画 LOD 分层
    // LOD0: 完整精度（近处角色）
    // LOD1: 降低采样率（中距离）
    // LOD2: 仅关键帧（远处）
};

// 流送加载流程
FStreamableManager::RequestAsyncLoad(AnimSequencePath)
│
├─ 检查 DDC 缓存
├─ 从 Pak 文件读取压缩数据
├─ 解压到内存
└─ 标记为可用
```

## 9. Variable Frame Stripping

UE5 支持按平台裁剪动画帧数（Strippable Frames）：

```cpp
// 编辑器设置
USTRUCT()
struct FVariableFrameStrippingSettings
{
    // 每 N 帧保留一帧的策略
    UPROPERTY()
    int32 StripFrameRate;

    // 平台可选择性移除帧以减少包大小
    // 例如: 移动平台上 60fps 动画裁剪为 30fps
};
```

## 10. DDC (Derived Data Cache) 集成

```
动画压缩与 DDC 的工作流:
┌──────────────────────────────────────────┐
│ 1. 计算 DDC Key                          │
│    = Hash(Skeleton + RawData +            │
│           CompressionCodec +              │
│           TargetPlatform)                 │
│                                          │
│ 2. 查询 DDC                              │
│    ├─ Hit → 直接加载压缩数据              │
│    └─ Miss → 执行压缩并存入 DDC           │
│                                          │
│ 3. Cook 时从 DDC 取出并写入 Pak          │
└──────────────────────────────────────────┘
```

## 11. 压缩质量控制

```cpp
// 压缩设置
UCLASS()
class UAnimBoneCompressionSettings : public UObject
{
    // 编解码器列表（按优先级尝试）
    UPROPERTY()
    TArray<TObjectPtr<UAnimBoneCompressionCodec>> Codecs;

    // 错误阈值
    UPROPERTY()
    float ErrorThreshold;  // 最大允许误差（cm）
};

// 压缩质量评估
struct FAnimCompressContext
{
    float MaxError;            // 最大误差
    float AverageError;        // 平均误差
    int32 MaxErrorBone;        // 最大误差骨骼
    float MaxErrorTime;        // 最大误差时间
    SIZE_T CompressedSize;     // 压缩后大小
};
```

## 12. 小结

UE5 的动画压缩系统是一个多层级的优化方案：

| 层级 | 技术 | 效果 |
|------|------|------|
| **关键帧减少** | RemoveLinearKeys/TrivialKeys | 减少 30-60% 帧数 |
| **量化** | Float → Fixed Point | 每值节省 50-75% |
| **ACL** | 自适应量化 + 分段压缩 | 额外 20-40% 压缩 |
| **帧裁剪** | Variable Frame Stripping | 平台特定减半 |
| **流送** | 异步加载 + LOD | 减少内存峰值 |
| **DDC** | 预计算缓存 | 避免重复压缩 |
