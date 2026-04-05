# 第28.4节 Draw Debug 系列函数

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Public/DrawDebugHelpers.h`
> - `Engine/Source/Runtime/Engine/Private/DrawDebugHelpers.cpp`
> - `Engine/Source/Runtime/Engine/Classes/Engine/Canvas.h`
> - `Engine/Source/Runtime/Engine/Classes/GameFramework/HUD.h`

## 1. 概述

Draw Debug 系列函数是 UE5 中最便捷的可视化调试工具，允许开发者在 3D 世界空间中绘制线段、球体、方块、箭头等几何形状，以直观地展示物理碰撞、AI 路径、射线检测结果等不可见的运行时数据。这些函数开销极低，且在 Shipping 版本中自动被编译移除。

## 2. 核心 Draw Debug 函数

```cpp
// 所有函数定义在 DrawDebugHelpers.h 中
// 命名空间: 全局函数

// ===== 基本形状 =====

// 绘制线段
void DrawDebugLine(
    const UWorld* World,
    FVector const& LineStart,
    FVector const& LineEnd,
    FColor const& Color,
    bool bPersistentLines = false,
    float LifeTime = -1.f,
    uint8 DepthPriority = 0,
    float Thickness = 0.f
);

// 绘制点
void DrawDebugPoint(
    const UWorld* World,
    FVector const& Position,
    float Size,
    FColor const& Color,
    bool bPersistentLines = false,
    float LifeTime = -1.f,
    uint8 DepthPriority = 0
);

// 绘制箭头
void DrawDebugDirectionalArrow(
    const UWorld* World,
    FVector const& LineStart,
    FVector const& LineEnd,
    float ArrowSize,
    FColor const& Color,
    bool bPersistentLines = false,
    float LifeTime = -1.f,
    uint8 DepthPriority = 0,
    float Thickness = 0.f
);

// ===== 3D 形状 =====

// 绘制球体
void DrawDebugSphere(
    const UWorld* World,
    FVector const& Center,
    float Radius,
    int32 Segments,
    FColor const& Color,
    bool bPersistentLines = false,
    float LifeTime = -1.f,
    uint8 DepthPriority = 0,
    float Thickness = 0.f
);

// 绘制盒体
void DrawDebugBox(
    const UWorld* World,
    FVector const& Center,
    FVector const& Extent,
    FColor const& Color,
    bool bPersistentLines = false,
    float LifeTime = -1.f,
    uint8 DepthPriority = 0,
    float Thickness = 0.f
);

// 绘制旋转盒体
void DrawDebugBox(
    const UWorld* World,
    FVector const& Center,
    FVector const& Extent,
    const FQuat& Rotation,
    FColor const& Color, ...
);

// 绘制胶囊体
void DrawDebugCapsule(
    const UWorld* World,
    FVector const& Center,
    float HalfHeight,
    float Radius,
    const FQuat& Rotation,
    FColor const& Color, ...
);

// 绘制圆柱体
void DrawDebugCylinder(
    const UWorld* World,
    FVector const& Start,
    FVector const& End,
    float Radius,
    int32 Segments,
    FColor const& Color, ...
);

// 绘制圆锥
void DrawDebugCone(
    const UWorld* World,
    FVector const& Origin,
    FVector const& Direction,
    float Length,
    float AngleWidth,
    float AngleHeight,
    int32 NumSides,
    FColor const& Color, ...
);
```

## 3. 高级绘制函数

```cpp
// 绘制坐标系
void DrawDebugCoordinateSystem(
    const UWorld* World,
    FVector const& AxisLoc,
    FRotator const& AxisRot,
    float Scale,
    bool bPersistentLines = false,
    float LifeTime = -1.f,
    uint8 DepthPriority = 0,
    float Thickness = 0.f
);

// 绘制字符串（3D 空间）
void DrawDebugString(
    const UWorld* World,
    FVector const& TextLocation,
    const FString& Text,
    AActor* TestBaseActor = nullptr,
    FColor const& TextColor = FColor::White,
    float Duration = -1.f,
    bool bDrawShadow = false,
    float FontScale = 1.f
);

// 绘制视锥体
void DrawDebugFrustum(
    const UWorld* World,
    const FMatrix& FrustumToWorld,
    FColor const& Color, ...
);

// 绘制平面
void DrawDebugSolidPlane(
    const UWorld* World,
    FPlane const& Plane,
    FVector const& Loc,
    float Size,
    FColor const& Color, ...
);

// 绘制网格（三角形列表）
void DrawDebugMesh(
    const UWorld* World,
    TArray<FVector> const& Verts,
    TArray<int32> const& Indices,
    FColor const& Color, ...
);
```

## 4. 参数详解

```
公共参数:
├─ World            - 目标世界（决定在哪个视口中显示）
├─ Color            - 颜色（FColor: R/G/B/A）
├─ bPersistentLines - 是否持久显示（true = 不会自动消失）
├─ LifeTime         - 存活时间（秒，-1 = 单帧）
├─ DepthPriority    - 深度优先级
│   ├─ 0 = SDPG_World    （受深度测试影响，可被物体遮挡）
│   └─ 1 = SDPG_Foreground（始终在最前方显示）
└─ Thickness        - 线条粗细（0 = 1像素线）
```

## 5. 使用场景示例

### 5.1 射线检测可视化

```cpp
void VisualizeLineTrace(UWorld* World, FVector Start, FVector End)
{
    FHitResult Hit;
    bool bHit = World->LineTraceSingleByChannel(
        Hit, Start, End, ECC_Visibility);

    if (bHit)
    {
        // 绿色线: 射线到命中点
        DrawDebugLine(World, Start, Hit.ImpactPoint,
            FColor::Green, false, 2.f, 0, 1.f);
        // 红色线: 命中点到终点
        DrawDebugLine(World, Hit.ImpactPoint, End,
            FColor::Red, false, 2.f, 0, 1.f);
        // 命中点球体
        DrawDebugSphere(World, Hit.ImpactPoint, 10.f, 12,
            FColor::Yellow, false, 2.f);
        // 法线箭头
        DrawDebugDirectionalArrow(World,
            Hit.ImpactPoint,
            Hit.ImpactPoint + Hit.ImpactNormal * 50.f,
            10.f, FColor::Blue, false, 2.f);
    }
    else
    {
        DrawDebugLine(World, Start, End,
            FColor::Red, false, 2.f, 0, 1.f);
    }
}
```

### 5.2 AI 感知范围可视化

```cpp
void VisualizeAIPerception(AAIController* AI)
{
    FVector Location = AI->GetPawn()->GetActorLocation();

    // 视觉锥体
    DrawDebugCone(GetWorld(), Location,
        AI->GetPawn()->GetActorForwardVector(),
        /*Length=*/ 1500.f,
        /*AngleWidth=*/ FMath::DegreesToRadians(60.f),
        /*AngleHeight=*/ FMath::DegreesToRadians(45.f),
        12, FColor::Green, false, -1.f);

    // 听觉范围
    DrawDebugSphere(GetWorld(), Location,
        /*Radius=*/ 800.f, 24,
        FColor(0, 255, 0, 64), false, -1.f);
}
```

### 5.3 碰撞体积可视化

```cpp
void VisualizeCollision(UPrimitiveComponent* Comp)
{
    FVector Origin;
    FVector Extent;
    Comp->GetOwner()->GetActorBounds(false, Origin, Extent);

    DrawDebugBox(GetWorld(), Origin, Extent,
        Comp->GetComponentQuat(),
        Comp->IsOverlappingActor(nullptr) ? FColor::Red : FColor::Green,
        false, -1.f, 0, 2.f);
}
```

## 6. HUD 调试绘制

```cpp
// 通过 AHUD 子类在屏幕空间绘制
class AMyHUD : public AHUD
{
    virtual void DrawHUD() override
    {
        Super::DrawHUD();

        // 2D 文本
        DrawText(TEXT("Health: 100"), FColor::Green,
            50.f, 50.f);

        // 2D 矩形
        DrawRect(FColor(255, 0, 0, 128),
            10.f, 10.f, 200.f, 30.f);

        // 2D 线段
        DrawLine(0.f, 0.f, Canvas->SizeX, Canvas->SizeY,
            FColor::White, 2.f);

        // 在 3D 位置绘制 2D 信息
        FVector WorldPos = GetOwningPawn()->GetActorLocation();
        FVector2D ScreenPos;
        if (UGameplayStatics::ProjectWorldToScreen(
                GetOwningPlayerController(),
                WorldPos, ScreenPos))
        {
            DrawText(TEXT("Player"), FColor::White,
                ScreenPos.X, ScreenPos.Y);
        }
    }
};
```

## 7. FDebugDrawDelegateHelper

```cpp
// 用于在 AnimGraph 等线程安全环境中收集调试绘制请求
// 在 Game Thread 统一执行

struct FDebugDrawDelegateHelper
{
    // 注册调试绘制委托
    void RegisterDebugDrawDelegate();

    // 收集绘制数据（线程安全）
    void AddLine(FVector Start, FVector End, FColor Color);
    void AddSphere(FVector Center, float Radius, FColor Color);

    // 在渲染时执行
    void OnDrawDebug(class UCanvas* Canvas, APlayerController* PC);
};
```

## 8. 持久化调试绘制

```cpp
// 使用 ULineBatchComponent 进行持久化绘制
// 不同于 DrawDebug* 函数的即时绘制

ULineBatchComponent* LineBatcher = GetWorld()->PersistentLineBatcher;
LineBatcher->DrawLine(Start, End, Color, DepthPriority, Thickness, LifeTime);
LineBatcher->DrawSphere(Center, Radius, Segments, Color, LifeTime);

// ForegroundLineBatcher 始终在最前方
ULineBatchComponent* FgBatcher = GetWorld()->ForegroundLineBatcher;
```

## 9. 条件编译与性能

```cpp
// Draw Debug 函数在 Shipping 版本中被移除
#if ENABLE_DRAW_DEBUG
    void DrawDebugLine(...) { /* 实际实现 */ }
#else
    FORCEINLINE void DrawDebugLine(...) { /* 空实现 */ }
#endif

// ENABLE_DRAW_DEBUG 默认值:
// Debug/Development: 1
// Test: 1 (但可通过宏关闭)
// Shipping: 0

// 性能注意事项:
// - 每个 DrawDebug 调用都会创建 LineBatch 组件中的数据
// - 大量调试线段可能影响渲染性能
// - 建议使用 LifeTime 而非 bPersistentLines
// - 在生产环境中用 #if 包裹调试代码
```

## 10. 蓝图 Debug Draw

```
蓝图中可用的 Draw Debug 节点:
├─ Draw Debug Line
├─ Draw Debug Sphere
├─ Draw Debug Box
├─ Draw Debug Arrow
├─ Draw Debug Capsule
├─ Draw Debug String
├─ Draw Debug Plane
├─ Draw Debug Point
├─ Draw Debug Frustum
├─ Draw Debug Float History
└─ Draw Debug Camera

所有蓝图节点内部调用相同的 C++ DrawDebug* 函数
```

## 11. 小结

Draw Debug 系列函数是 UE5 开发中不可或缺的调试工具：

1. **即开即用** —— 一行代码即可在世界空间绘制任意形状
2. **丰富形状** —— 线段、球体、盒体、胶囊体、箭头、文本等
3. **零 Shipping 开销** —— Shipping 版本中编译移除
4. **C++ / Blueprint 通用** —— 两种编程方式均可使用
5. **线程安全** —— 通过 `FDebugDrawDelegateHelper` 支持异步收集
