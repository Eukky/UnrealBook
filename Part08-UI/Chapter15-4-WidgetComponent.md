# 第15.4节 UWidgetComponent：3D 世界空间 UI

> **源码路径**：
> - `Engine/Source/Runtime/UMG/Public/Components/WidgetComponent.h`
> - `Engine/Source/Runtime/UMG/Private/Components/WidgetComponent.cpp`
> - `Engine/Source/Runtime/UMG/Public/Components/WidgetInteractionComponent.h`
> - `Engine/Source/Runtime/UMG/Public/Slate/WidgetRenderer.h`

## 15.4.1 概述

`UWidgetComponent` 允许将 UMG Widget 渲染到 3D 世界空间中，实现如角色头顶血条、交互面板、全息投影等效果。

```
┌──────────────────────────────────────────────┐
│          UWidgetComponent 工作原理             │
│                                               │
│  UUserWidget                                  │
│      │                                        │
│      v  TakeWidget()                          │
│  SWidget 树                                   │
│      │                                        │
│      v  FWidgetRenderer                       │
│  渲染到 UTextureRenderTarget2D               │
│      │                                        │
│      v  作为材质纹理                           │
│  UMeshComponent (Plane/Cylinder)              │
│      │                                        │
│      v  在 3D 世界中显示                       │
│  ┌─────────┐                                  │
│  │         │  ← 3D 空间中的 UI 面板           │
│  │  HP 100 │                                  │
│  │  ██████ │                                  │
│  └─────────┘                                  │
└──────────────────────────────────────────────┘
```

## 15.4.2 EWidgetSpace — 空间模式

```cpp
// Engine/Source/Runtime/UMG/Public/Components/WidgetComponent.h
UENUM(BlueprintType)
enum class EWidgetSpace : uint8
{
    World,   // 3D 世界空间：渲染为网格，可被遮挡
    Screen   // 屏幕空间：始终面向摄像机，不被遮挡
};
```

### World 模式

```
摄像机
  \
   \    ┌────────────┐
    \   │  Widget    │ ← 渲染到 3D 平面
     \  │  Content   │    可以被其他物体遮挡
      → └────────────┘    有透视变形
         ↑
     World Position
```

### Screen 模式

```
                          ┌────────────┐
屏幕空间:                  │  Widget    │ ← 始终面向摄像机
Widget 投影到              │  Content   │    始终在最前方
屏幕上对应位置             └────────────┘    无透视变形
```

## 15.4.3 核心属性

```cpp
UCLASS(Blueprintable, ClassGroup="UserInterface", meta=(BlueprintSpawnableComponent))
class UWidgetComponent : public UMeshComponent
{
    GENERATED_BODY()

public:
    //=== Widget 设置 ===
    UPROPERTY(EditAnywhere, Category = "User Interface")
    EWidgetSpace Space;  // World 或 Screen

    UPROPERTY(EditAnywhere, Category = "User Interface")
    TSubclassOf<UUserWidget> WidgetClass;  // Widget 蓝图类

    UPROPERTY(EditAnywhere, Category = "User Interface")
    FIntPoint DrawSize;  // 渲染分辨率 (如 1024x512)

    //=== 渲染设置 ===
    UPROPERTY(EditAnywhere, Category = "User Interface")
    EWidgetBlendMode BlendMode;  // Opaque/Masked/Transparent

    UPROPERTY(EditAnywhere, Category = "User Interface")
    EWidgetGeometryMode GeometryMode;  // Plane/Cylinder

    UPROPERTY(EditAnywhere, Category = "User Interface")
    float CylinderArcAngle;  // 圆柱弧度（Cylinder 模式）

    UPROPERTY(EditAnywhere, Category = "User Interface")
    bool bDrawAtDesiredSize;  // 是否按 Widget 期望尺寸渲染

    //=== 交互设置 ===
    UPROPERTY(EditAnywhere, Category = "Interaction")
    bool bReceiveHardwareInput;  // 是否接收硬件输入

    UPROPERTY(EditAnywhere, Category = "Interaction")
    EWindowVisibility WindowVisibility;

    //=== 运行时数据 ===
    UPROPERTY(Transient)
    TObjectPtr<UUserWidget> Widget;  // 运行时 Widget 实例

    UPROPERTY(Transient)
    TObjectPtr<UTextureRenderTarget2D> RenderTarget;  // 渲染目标

    UPROPERTY(Transient)
    TObjectPtr<UMaterialInstanceDynamic> MaterialInstance;  // 动态材质
};
```

## 15.4.4 渲染到纹理流程

```
UWidgetComponent::TickComponent()
    │
    ├── 1. 确保 Widget 实例存在
    │   if (!Widget) InitWidget();
    │   → CreateWidget<UUserWidget>(WidgetClass)
    │
    ├── 2. 检查是否需要重绘
    │   if (Widget 是 Volatile || 需要重绘)
    │
    ├── 3. FWidgetRenderer::DrawWindow()
    │   ├── 设置 RenderTarget
    │   ├── SlatePrepass (计算布局)
    │   ├── Paint (生成绘制元素)
    │   ├── FSlateElementBatcher (批处理)
    │   └── ISlate3DRenderer::DrawWindow_GameThread()
    │       → 将 Slate 绘制元素渲染到 RenderTarget
    │
    └── 4. 更新材质
        MaterialInstance->SetTextureParameterValue(
            "SlateUI", RenderTarget);
```

### FWidgetRenderer

```cpp
// Engine/Source/Runtime/UMG/Public/Slate/WidgetRenderer.h
class FWidgetRenderer
{
public:
    FWidgetRenderer(bool bUseGammaCorrection, bool bInClearTarget);

    // 将 Widget 树渲染到 RenderTarget
    void DrawWindow(
        FRenderTarget* RenderTarget,
        FHittestGrid& HitTestGrid,
        TSharedRef<SWindow> Window,
        float Scale,
        FVector2D DrawSize,
        float DeltaTime);

private:
    TSharedPtr<ISlate3DRenderer> Renderer;  // 3D Slate 渲染器
    TSharedPtr<FHittestGrid> HitTestGrid;   // 命中测试网格
    TSharedPtr<SVirtualWindow> VirtualWindow; // 虚拟窗口
};
```

## 15.4.5 交互射线检测

在 World 空间模式下，UWidgetComponent 支持通过射线检测实现交互：

```cpp
// UWidgetInteractionComponent — 配合使用的交互组件
UCLASS(Blueprintable, ClassGroup="UserInterface")
class UWidgetInteractionComponent : public USceneComponent
{
    // 射线方向和距离
    UPROPERTY(EditAnywhere, Category = "Interaction")
    float InteractionDistance;

    // 射线源
    UPROPERTY(EditAnywhere, Category = "Interaction")
    EWidgetInteractionSource InteractionSource;
    // World → 从组件位置沿 Forward 方向
    // Mouse → 从摄像机通过鼠标位置
    // CenterScreen → 从摄像机中心

    // 模拟输入
    UFUNCTION(BlueprintCallable, Category = "Interaction")
    void PressPointerKey(FKey Key);

    UFUNCTION(BlueprintCallable, Category = "Interaction")
    void ReleasePointerKey(FKey Key);

    // 射线检测结果
    UPROPERTY(BlueprintReadOnly, Category = "Interaction")
    FHitResult LastHitResult;

    UPROPERTY(BlueprintReadOnly, Category = "Interaction")
    TObjectPtr<UWidgetComponent> HoveredWidgetComponent;
};
```

### 射线检测流程

```
UWidgetInteractionComponent::Tick()
    │
    ├── 1. 射线检测 (LineTrace)
    │   → 检测世界中的 UWidgetComponent
    │
    ├── 2. 命中 UWidgetComponent
    │   ├── 获取命中点在 Widget 纹理上的 UV 坐标
    │   ├── UV → Widget 本地坐标
    │   └── HitTestGrid.GetBubblePath(LocalHitPoint)
    │       → 获取命中的 SWidget 路径
    │
    └── 3. 转发输入事件
        ├── 模拟鼠标移动 → OnMouseMove
        ├── PressPointerKey → OnMouseButtonDown
        └── ReleasePointerKey → OnMouseButtonUp
```

## 15.4.6 性能优化

```
┌─────────────────────────────────────────────────┐
│  UWidgetComponent 性能优化策略                    │
├─────────────────────────────────────────────────┤
│                                                  │
│ 1. 降低渲染频率                                   │
│    TickMode = Automatic                          │
│    → 只在可见时 Tick                              │
│                                                  │
│ 2. 降低分辨率                                     │
│    DrawSize = (256, 128) 而非 (1024, 512)         │
│    → 减少 RenderTarget 开销                       │
│                                                  │
│ 3. 按需重绘                                       │
│    RedrawTime = 0 → 仅在 Widget 变化时重绘        │
│    而非每帧重绘                                    │
│                                                  │
│ 4. 使用 Opaque BlendMode                          │
│    → 避免透明混合开销                              │
│                                                  │
│ 5. Screen 空间模式更高效                           │
│    → 不需要 RenderTarget                          │
│    → 直接渲染到屏幕                                │
│                                                  │
│ 6. 远距离隐藏                                     │
│    → 基于距离设置可见性                            │
│                                                  │
└─────────────────────────────────────────────────┘
```

## 15.4.7 Geometry 模式

```cpp
enum class EWidgetGeometryMode : uint8
{
    Plane,     // 平面
    Cylinder   // 圆柱面
};
```

```
Plane 模式:          Cylinder 模式:
┌──────────────┐     ╭──────────────╮
│              │     │              │
│   UI Content │     │  UI Content  │
│              │     │              │
└──────────────┘     ╰──────────────╯
                     弧度由 CylinderArcAngle 控制
```

## 15.4.8 小结

| 属性 | 说明 |
|------|------|
| `Space` | World（3D 网格）或 Screen（屏幕覆盖） |
| `DrawSize` | 渲染目标分辨率 |
| `BlendMode` | 混合模式（Opaque/Masked/Transparent） |
| `GeometryMode` | 几何形状（Plane/Cylinder） |
| `TickMode` | 更新频率控制 |
| `bReceiveHardwareInput` | 是否接收鼠标/键盘输入 |
| 配合组件 | `UWidgetInteractionComponent` 实现射线交互 |
