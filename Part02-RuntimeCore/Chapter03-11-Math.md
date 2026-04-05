# 第3.11节 数学库

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Math/Vector.h`
> - `Engine/Source/Runtime/Core/Public/Math/Vector2D.h`
> - `Engine/Source/Runtime/Core/Public/Math/Vector4.h`
> - `Engine/Source/Runtime/Core/Public/Math/Rotator.h`
> - `Engine/Source/Runtime/Core/Public/Math/Quat.h`
> - `Engine/Source/Runtime/Core/Public/Math/Matrix.h`
> - `Engine/Source/Runtime/Core/Public/Math/Transform.h`
> - `Engine/Source/Runtime/Core/Public/Math/Box.h`
> - `Engine/Source/Runtime/Core/Public/Math/Sphere.h`
> - `Engine/Source/Runtime/Core/Public/Math/Plane.h`
> - `Engine/Source/Runtime/Core/Public/Math/VectorRegister.h`

## 3.11.1 概述

UE5 的数学库是完全自实现的，不依赖 GLM 或 Eigen。所有核心数学类型都是模板化的，支持 `float`（32位）和 `double`（64位，用于大世界坐标 Large World Coordinates）。

```
UE5 数学类型体系
+----------------------------------------------+
| 标量       | FMath (工具函数集合)               |
+----------------------------------------------+
| 向量       | FVector, FVector2D, FVector4      |
+----------------------------------------------+
| 旋转       | FRotator (Euler), FQuat (四元数)  |
+----------------------------------------------+
| 矩阵       | FMatrix (4x4)                    |
+----------------------------------------------+
| 变换       | FTransform (位置+旋转+缩放)       |
+----------------------------------------------+
| 几何体     | FBox, FSphere, FPlane, FCapsule   |
+----------------------------------------------+
| SIMD       | VectorRegister (SSE/NEON)        |
+----------------------------------------------+
```

## 3.11.2 FVector：三维向量

### 模板定义

```cpp
// UE5 中 FVector 是模板的别名
namespace UE::Math
{
    template<typename T>
    struct TVector
    {
        static_assert(std::is_floating_point_v<T>);

        T X, Y, Z;

        static constexpr int32 NumComponents = 3;
        static const TVector<T> ZeroVector;
        static const TVector<T> OneVector;
        static const TVector<T> UpVector;       // (0, 0, 1)
        static const TVector<T> ForwardVector;  // (1, 0, 0)
        static const TVector<T> RightVector;    // (0, 1, 0)
    };
}

using FVector   = UE::Math::TVector<double>;   // UE5 默认 double (LWC)
using FVector3f = UE::Math::TVector<float>;    // 显式 float 版本
using FVector3d = UE::Math::TVector<double>;   // 显式 double 版本
```

### 常用操作

```cpp
FVector A(1.0, 2.0, 3.0);
FVector B(4.0, 5.0, 6.0);

// 算术运算
FVector C = A + B;           // 分量加法
FVector D = A * 2.0;         // 标量乘法
FVector E = A * B;           // 分量乘法 (非点乘)

// 向量运算
double  Dot     = FVector::DotProduct(A, B);    // 点乘
FVector Cross   = FVector::CrossProduct(A, B);  // 叉乘
double  Len     = A.Size();                      // 长度 (含 sqrt)
double  LenSq   = A.SizeSquared();               // 长度平方 (避免 sqrt)
FVector Normal  = A.GetSafeNormal();             // 归一化 (带安全检查)

// 距离
double Dist   = FVector::Dist(A, B);
double Dist2D = FVector::Dist2D(A, B);  // 仅 XY 平面

// 插值
FVector Lerped = FMath::Lerp(A, B, 0.5);
FVector VLerp  = FMath::VInterpTo(Current, Target, DeltaTime, Speed);

// 投影与反射
FVector Projected = A.ProjectOnTo(B);
FVector Reflected = FMath::GetReflectionVector(Direction, Normal);

// 旋转
FVector Rotated = A.RotateAngleAxis(90.0, FVector::UpVector);
```

### UE5 坐标系

```
UE5 使用左手坐标系:
    Z (Up)
    |
    |
    +------ X (Forward)
   /
  Y (Right)

注意：与 OpenGL 的右手坐标系不同
Pitch = 绕 Y 轴旋转
Yaw   = 绕 Z 轴旋转
Roll  = 绕 X 轴旋转
```

## 3.11.3 FVector2D 与 FVector4

```cpp
// 2D 向量
using FVector2D = UE::Math::TVector2<double>;
FVector2D ScreenPos(1920.0, 1080.0);
double Length2D = ScreenPos.Size();

// 4D 向量 (常用于齐次坐标或颜色)
using FVector4 = UE::Math::TVector4<double>;
FVector4 HomoPos(X, Y, Z, 1.0);   // 齐次坐标
FVector4 Color(R, G, B, A);
```

## 3.11.4 FRotator：欧拉角旋转

```cpp
// FRotator 使用 Pitch/Yaw/Roll 表示旋转 (度数)
namespace UE::Math
{
    template<typename T>
    struct TRotator
    {
        T Pitch;  // 俯仰 - 绕 Y 轴
        T Yaw;    // 偏航 - 绕 Z 轴
        T Roll;   // 翻滚 - 绕 X 轴
    };
}

using FRotator = UE::Math::TRotator<double>;

FRotator Rot(45.0, 90.0, 0.0);  // Pitch=45, Yaw=90, Roll=0

// 常用操作
FRotator Normalized = Rot.GetNormalized();     // 归一化到 [-180, 180)
FRotator Clamped    = Rot.Clamp();             // 同上
FVector  Forward    = Rot.Vector();            // 旋转后的前方向量
FRotator Delta      = (RotB - RotA).GetNormalized();

// 插值
FRotator Interp = FMath::RInterpTo(Current, Target, DeltaTime, Speed);
FRotator Lerped = FMath::Lerp(RotA, RotB, Alpha);  // 注意：欧拉角插值可能有万向锁

// 转换为四元数（推荐用于插值）
FQuat Quat = Rot.Quaternion();
```

### 万向锁问题

```
欧拉角的万向锁 (Gimbal Lock):
当 Pitch = +-90 度时，Yaw 和 Roll 轴重合
导致失去一个自由度

解决方案: 使用 FQuat (四元数) 进行旋转插值
FQuat 没有万向锁问题，且提供平滑的球面线性插值 (Slerp)
```

## 3.11.5 FQuat：四元数

```cpp
namespace UE::Math
{
    template<typename T>
    struct alignas(16) TQuat
    {
        T X, Y, Z, W;
        // 表示: W + Xi + Yj + Zk
        // 单位四元数 |Q| = 1 表示旋转
    };
}

using FQuat = UE::Math::TQuat<double>;

// 从轴角创建
FQuat Q = FQuat(FVector::UpVector, FMath::DegreesToRadians(90.0));

// 从旋转器创建
FQuat Q2 = FRotator(45, 90, 0).Quaternion();

// 四元数运算
FQuat Combined = Q1 * Q2;               // 组合旋转 (先 Q2 后 Q1)
FVector Rotated = Q.RotateVector(V);     // 旋转向量
FQuat Inverse   = Q.Inverse();           // 逆四元数

// 球面线性插值 (推荐的旋转插值方式)
FQuat Slerped = FQuat::Slerp(Q1, Q2, Alpha);

// 快速球面插值 (精度略低但更快)
FQuat FastLerped = FQuat::FastLerp(Q1, Q2, Alpha);
FastLerped.Normalize();

// 转回 FRotator
FRotator Rot = Q.Rotator();

// 获取旋转轴和角度
FVector Axis;
float Angle;
Q.ToAxisAndAngle(Axis, Angle);
```

## 3.11.6 FTransform：变换

FTransform 封装了**位置 + 旋转 + 缩放**三要素：

```cpp
namespace UE::Math
{
    template<typename T>
    struct TTransform
    {
        TQuat<T>   Rotation;     // 旋转（四元数）
        TVector<T> Translation;  // 位置
        TVector<T> Scale3D;      // 缩放
    };
}

using FTransform = UE::Math::TTransform<double>;
```

### 变换顺序

```
变换应用顺序: Scale -> Rotate -> Translate

对位置向量: Result = Scale(V) -> Rotate(V) -> Translate(V)
对方向向量: Result = Scale(V) -> Rotate(V)  (不应用位移)
```

### 常用操作

```cpp
FTransform T(FQuat::Identity, FVector(100, 0, 0), FVector(1, 1, 1));

// 变换点（应用完整变换）
FVector WorldPos = T.TransformPosition(LocalPos);

// 变换方向（仅旋转+缩放，不应用位移）
FVector WorldDir = T.TransformVector(LocalDir);

// 变换组合
FTransform Combined = ChildTransform * ParentTransform;
// Combined 表示先应用 ChildTransform 再应用 ParentTransform

// 逆变换
FTransform Inverse = T.Inverse();
FVector LocalPos = Inverse.TransformPosition(WorldPos);

// 也可以直接用
FVector LocalPos2 = T.InverseTransformPosition(WorldPos);

// 插值
FTransform Blended = UKismetMathLibrary::TLerp(T1, T2, Alpha);
// 位置线性插值，旋转 Slerp，缩放线性插值

// 相对变换
FTransform Relative = WorldTransform.GetRelativeTransform(ParentTransform);
```

## 3.11.7 FMatrix：4x4 矩阵

```cpp
namespace UE::Math
{
    template<typename T>
    struct alignas(16) TMatrix
    {
        union
        {
            T M[4][4];  // 行主序
        };
    };
}

using FMatrix = UE::Math::TMatrix<double>;

// 常用构造
FMatrix Identity = FMatrix::Identity;
FMatrix FromTransform = T.ToMatrixWithScale();
FMatrix FromTransformNoScale = T.ToMatrixNoScale();

// 矩阵运算
FMatrix Product = MatA * MatB;
FMatrix Inv     = MatA.Inverse();
FMatrix Trans   = MatA.GetTransposed();
double  Det     = MatA.Determinant();

// 变换点/向量
FVector4 Transformed = MatA.TransformFVector4(FVector4(X, Y, Z, 1));
FVector  Position    = MatA.TransformPosition(FVector(X, Y, Z));
FVector  Direction   = MatA.TransformVector(FVector(X, Y, Z));

// 提取变换分量
FVector Scale   = MatA.GetScaleVector();
FVector Origin  = MatA.GetOrigin();
FRotator Rot    = MatA.Rotator();
```

## 3.11.8 几何体类型

```cpp
// 轴对齐包围盒
FBox Box(FVector(-50, -50, -50), FVector(50, 50, 50));
bool bContains = Box.IsInside(Point);
FBox Expanded  = Box.ExpandBy(10.0);
bool bOverlaps = Box.Intersect(OtherBox);
FVector Center = Box.GetCenter();
FVector Extent = Box.GetExtent();

// 包围球
FSphere Sphere(FVector::ZeroVector, 100.0);
bool bInside = Sphere.IsInside(Point);
bool bHit    = FMath::SphereAABBIntersection(Sphere, Box);

// 平面
FPlane Plane(FVector::UpVector, 0.0);  // Z=0 平面
double Dist = Plane.PlaneDot(Point);    // 点到平面距离（有符号）

// 胶囊体
FCapsuleShape Capsule;

// 包围盒+包围球组合
FBoxSphereBounds Bounds(Origin, BoxExtent, SphereRadius);
bool bVisible = Bounds.IntersectsOrContains(ViewFrustum);
```

## 3.11.9 SIMD 优化

UE5 通过 `VectorRegister` 对关键数学运算进行 SIMD 加速：

```cpp
#include "Math/VectorRegister.h"

// VectorRegister 对应平台的 SIMD 寄存器:
// x86/x64: __m128 (SSE) / __m256 (AVX)
// ARM:     float32x4_t (NEON)

// 基本操作
VectorRegister4Float A = VectorLoadAligned(FloatArray);
VectorRegister4Float B = VectorLoadAligned(OtherArray);
VectorRegister4Float C = VectorAdd(A, B);
VectorRegister4Float D = VectorMultiply(A, B);
VectorStoreAligned(C, ResultArray);

// 向量点乘 (SIMD)
VectorRegister4Float Dot = VectorDot4(A, B);

// 向量叉乘 (SIMD)
VectorRegister4Float Cross = VectorCross(A, B);

// 矩阵乘法使用 SIMD 加速
// FTransform 的向量化版本 (ENABLE_VECTORIZED_TRANSFORM)
// 在支持的平台上自动使用 SIMD 版本的 FTransform
```

### SIMD 使用条件

```
+--------------------+-----------------------------+
| 平台               | SIMD 指令集                  |
+--------------------+-----------------------------+
| Windows x64        | SSE2 (基线), SSE4, AVX2     |
| Linux x64          | SSE2, SSE4, AVX2            |
| Mac (Apple Silicon)| ARM NEON                    |
| iOS                | ARM NEON                    |
| Android (ARM)      | ARM NEON                    |
| Console            | 平台专有 SIMD               |
+--------------------+-----------------------------+
```

## 3.11.10 FMath 工具函数

```cpp
// 插值
float Lerp     = FMath::Lerp(A, B, Alpha);
float InterpTo = FMath::FInterpTo(Current, Target, DeltaTime, Speed);
float Ease     = FMath::InterpEaseInOut(A, B, Alpha, Exponent);

// 钳位
float Clamped  = FMath::Clamp(Value, Min, Max);
float Wrapped  = FMath::Wrap(Value, Min, Max);

// 角度
float Rad = FMath::DegreesToRadians(Degrees);
float Deg = FMath::RadiansToDegrees(Radians);

// 随机
float Rand  = FMath::FRand();             // [0, 1)
float Range = FMath::FRandRange(-1, 1);   // [-1, 1)
int32 IRand = FMath::RandRange(0, 100);   // [0, 100]

// 数学函数
float Sqrt = FMath::Sqrt(Value);
float Sin  = FMath::Sin(Radians);
float Atan2 = FMath::Atan2(Y, X);
float Abs   = FMath::Abs(Value);
float Pow   = FMath::Pow(Base, Exponent);

// 近似相等
bool bEqual = FMath::IsNearlyEqual(A, B, Tolerance);
bool bZero  = FMath::IsNearlyZero(Value, Tolerance);
```

## 3.11.11 小结

UE5 的数学库提供了游戏引擎所需的完整数学类型和运算。模板化设计支持 float/double 双精度，FTransform 封装了最常用的空间变换，FQuat 解决了欧拉角的万向锁问题，VectorRegister 通过 SIMD 加速关键运算。Large World Coordinates（LWC）特性通过 double 精度的 FVector 支持超大世界地图。
