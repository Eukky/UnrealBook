# 第14.2节 SWidget 基类与 Widget 层级

> **源码路径**：
> - `Engine/Source/Runtime/SlateCore/Public/Widgets/SWidget.h`
> - `Engine/Source/Runtime/SlateCore/Public/Widgets/SCompoundWidget.h`
> - `Engine/Source/Runtime/SlateCore/Public/Widgets/SLeafWidget.h`
> - `Engine/Source/Runtime/SlateCore/Public/Widgets/SPanel.h`

## 14.2.1 SWidget 基类概览

`SWidget` 是 Slate 中所有可交互 UI 元素的抽象基类。源码注释明确指出：**不要直接继承 SWidget**，而应该从 `SLeafWidget`、`SCompoundWidget` 或 `SPanel` 继承。

```
                    FSlateControlledConstruction
                    TSharedFromThis<SWidget>
                              |
                          SWidget (抽象基类)
                         /    |        \
                        /     |         \
              SLeafWidget  SCompoundWidget  SPanel
              (无子节点)    (单子节点)      (多子节点)
                  |           |              |
              STextBlock   SBorder       SBoxPanel
              SImage       SButton       SOverlay
              SSlider      SCheckBox     SGridPanel
```

## 14.2.2 SWidget 核心接口

```cpp
// Engine/Source/Runtime/SlateCore/Public/Widgets/SWidget.h
class SWidget
    : public FSlateControlledConstruction,
      public TSharedFromThis<SWidget>
{
public:
    //=== 渲染 ===
    // Paint 是公共入口，内部调用 OnPaint
    int32 Paint(const FPaintArgs& Args,
                const FGeometry& AllottedGeometry,
                const FSlateRect& MyCullingRect,
                FSlateWindowElementList& OutDrawElements,
                int32 LayerId,
                const FWidgetStyle& InWidgetStyle,
                bool bParentEnabled) const;

    //=== Tick ===
    virtual void Tick(const FGeometry& AllottedGeometry,
                      const double InCurrentTime,
                      const float InDeltaTime);

    //=== 输入事件 ===
    virtual FReply OnFocusReceived(const FGeometry&, const FFocusEvent&);
    virtual void OnFocusLost(const FFocusEvent&);
    virtual FReply OnKeyDown(const FGeometry&, const FKeyEvent&);
    virtual FReply OnKeyUp(const FGeometry&, const FKeyEvent&);
    virtual FReply OnMouseButtonDown(const FGeometry&, const FPointerEvent&);
    virtual FReply OnMouseButtonUp(const FGeometry&, const FPointerEvent&);
    virtual FReply OnMouseMove(const FGeometry&, const FPointerEvent&);
    virtual void OnMouseEnter(const FGeometry&, const FPointerEvent&);
    virtual void OnMouseLeave(const FPointerEvent&);
    virtual FReply OnMouseWheel(const FGeometry&, const FPointerEvent&);
    virtual FReply OnDragDetected(const FGeometry&, const FPointerEvent&);

protected:
    //=== 布局（子类必须实现） ===
    virtual FVector2D ComputeDesiredSize(float LayoutScaleMultiplier) const = 0;
    virtual FChildren* GetChildren() = 0;
    virtual void OnArrangeChildren(const FGeometry& AllottedGeometry,
                                    FArrangedChildren& ArrangedChildren) const = 0;

    //=== 绘制（子类必须实现） ===
    virtual int32 OnPaint(const FPaintArgs& Args,
                          const FGeometry& AllottedGeometry,
                          const FSlateRect& MyCullingRect,
                          FSlateWindowElementList& OutDrawElements,
                          int32 LayerId,
                          const FWidgetStyle& InWidgetStyle,
                          bool bParentEnabled) const = 0;
};
```

### Paint vs OnPaint

`Paint()` 是公共方法，负责：
1. Culling 检测（Widget 是否在可见区域内）
2. 可见性检查（`EVisibility`）
3. 调用子类的 `OnPaint()` 虚函数
4. 统计计数（`STAT_SlateNumPaintedWidgets`）

```
  外部调用 Paint()
        |
        v
  ┌──────────────┐
  │ 可见性检查    │── Collapsed/Hidden → 跳过
  │ Culling 检查  │── 不在视口内 → 跳过
  └──────┬───────┘
         v
  ┌──────────────┐
  │ OnPaint()     │ ← 子类虚函数
  │ (生成绘制元素) │
  └──────────────┘
```

## 14.2.3 SLeafWidget — 叶节点

`SLeafWidget` 表示没有子节点的 Widget，是最基本的可视构建块：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Widgets/SLeafWidget.h
class SLeafWidget : public SWidget
{
public:
    // 无子节点
    virtual FChildren* GetChildren() override;           // 返回空
    virtual void OnArrangeChildren(...) const override;  // 空实现

    // 子类必须实现
    virtual int32 OnPaint(...) const override = 0;
    virtual FVector2D ComputeDesiredSize(float) const override = 0;
};
```

**典型子类**：`STextBlock`、`SImage`、`SSlider`

## 14.2.4 SCompoundWidget — 单子节点

`SCompoundWidget` 包含一个 `ChildSlot`，是构建组合 Widget 的基础：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Widgets/SCompoundWidget.h
class SCompoundWidget : public SWidget
{
protected:
    FCompoundWidgetOneChildSlot ChildSlot;  // 唯一子节点插槽

private:
    TSlateAttribute<FVector2D> ContentScaleAttribute;     // 内容缩放
    TSlateAttribute<FLinearColor> ColorAndOpacityAttribute; // 颜色/透明度
    TSlateAttribute<FSlateColor> ForegroundColorAttribute;  // 前景色

public:
    // 布局：委托给 ChildSlot
    virtual FVector2D ComputeDesiredSize(float) const override;
    virtual FChildren* GetChildren() override;
    virtual void OnArrangeChildren(...) const override;

    // 渲染：绘制子节点并应用 ColorAndOpacity
    virtual int32 OnPaint(...) const override;
};
```

使用示例：

```cpp
class SMyButton : public SCompoundWidget
{
    SLATE_BEGIN_ARGS(SMyButton) {}
        SLATE_DEFAULT_SLOT(FArguments, Content)
    SLATE_END_ARGS()

    void Construct(const FArguments& InArgs)
    {
        ChildSlot
        [
            InArgs._Content.Widget  // 放入外部传入的内容
        ];
    }
};
```

## 14.2.5 SPanel — 多子节点

`SPanel` 是所有多子节点容器的基类，子节点通过 Slot 系统管理：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Widgets/SPanel.h
class SPanel : public SWidget
{
public:
    // 子类必须实现：如何排列子节点
    virtual void OnArrangeChildren(const FGeometry&,
                                    FArrangedChildren&) const override = 0;
    virtual FVector2D ComputeDesiredSize(float) const override = 0;
    virtual FChildren* GetChildren() override = 0;

    // 默认 Paint 实现：遍历已排列子节点并逐一 Paint
    virtual int32 OnPaint(...) const override;

protected:
    // 便利方法：绘制已排列的子节点
    int32 PaintArrangedChildren(const FPaintArgs& Args,
                                 const FArrangedChildren& ArrangedChildren,
                                 ...) const;
};
```

**典型子类**：`SBoxPanel`（`SHorizontalBox`/`SVerticalBox`）、`SOverlay`、`SGridPanel`

## 14.2.6 Widget 生命周期

```
┌──────────────────────────────────────────────────────────────┐
│                    Widget 生命周期                             │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. 构造 (Construction)                                       │
│     SNew(SMyWidget) → MakeTDecl → new SMyWidget              │
│     → Construct(FArguments) 被调用                             │
│     → Widget 加入 Widget 树                                   │
│                                                              │
│  2. 预计算 (Prepass)                                          │
│     SlatePrepass → ComputeDesiredSize()                      │
│     自底向上计算每个 Widget 的期望尺寸                          │
│                                                              │
│  3. 排列 (Arrange)                                            │
│     OnArrangeChildren() 自顶向下分配实际空间                   │
│                                                              │
│  4. Tick                                                      │
│     每帧调用 Tick()（如果 Widget 已注册 ActiveTimer）           │
│                                                              │
│  5. 绘制 (Paint)                                              │
│     Paint() → OnPaint() → 生成 FSlateDrawElement              │
│                                                              │
│  6. 失效 (Invalidation)                                       │
│     Invalidate(EInvalidateWidgetReason) 标记需要重新处理       │
│     - Layout: 需要重新 Prepass + Arrange                      │
│     - Paint: 需要重新 Paint                                   │
│     - Volatility: 重新计算 volatile 状态                       │
│                                                              │
│  7. 销毁 (Destruction)                                        │
│     从父节点移除 → TSharedPtr 引用计数归零 → 析构              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## 14.2.7 EInvalidateWidgetReason 枚举

```cpp
// Engine/Source/Runtime/SlateCore/Public/Widgets/InvalidateWidgetReason.h
enum class EInvalidateWidgetReason : uint8
{
    None            = 0,
    Layout          = 1 << 0,  // 需要重新布局
    Paint           = 1 << 1,  // 需要重新绘制
    Volatility      = 1 << 2,  // Volatile 状态变化
    ChildOrder      = 1 << 3,  // 子节点顺序变化
    RenderTransform = 1 << 4,  // 渲染变换变化
    Visibility      = 1 << 5,  // 可见性变化
    AttributeRegistration = 1 << 6,
    Prepass         = 1 << 7,  // 需要重新 Prepass
};
```

## 14.2.8 FSlateControlledConstruction

SWidget 继承自 `FSlateControlledConstruction`，它禁止了 `new` 运算符的直接使用，强制通过 `SNew` 宏创建 Widget：

```cpp
class FSlateControlledConstruction
{
private:
    // 禁止 new（声明为 private）
    void* operator new(size_t) = delete;

protected:
    // 只允许内部分配
    friend struct FSlateNewHelper;
    static void* AllocateRawMemory(size_t Size);
    static void FreeRawMemory(void* Ptr);
};
```

这确保所有 SWidget 对象都通过受控的分配路径创建，便于内存追踪和统计。

## 14.2.9 Widget 层级总览表

| 基类 | 子节点数 | 典型用途 | 关键成员 |
|------|---------|---------|---------|
| `SLeafWidget` | 0 | 纯视觉元素 | 无 Children |
| `SCompoundWidget` | 1 | 组合 Widget、装饰器 | `ChildSlot` |
| `SPanel` | N | 布局容器 | `TPanelChildren<Slot>` |

这三个基类覆盖了所有 UI 组合模式，开发者只需选择合适的基类并实现必要的虚函数即可创建自定义 Widget。
