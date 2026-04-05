# 第14.4节 布局系统

> **源码路径**：
> - `Engine/Source/Runtime/SlateCore/Public/Widgets/SBoxPanel.h`
> - `Engine/Source/Runtime/SlateCore/Public/Widgets/SOverlay.h`
> - `Engine/Source/Runtime/Slate/Public/Widgets/Layout/SBox.h`
> - `Engine/Source/Runtime/Slate/Public/Widgets/Layout/SSplitter.h`
> - `Engine/Source/Runtime/Slate/Public/Widgets/Layout/SGridPanel.h`
> - `Engine/Source/Runtime/SlateCore/Public/Layout/`

## 14.4.1 两遍布局算法

Slate 的布局采用经典的**两遍算法**（Two-pass Layout）：

```
第一遍 (Bottom-Up): ComputeDesiredSize
═══════════════════════════════════════
  叶节点 → 根据自身内容计算期望尺寸
  父节点 → 汇总子节点期望尺寸 + 自身 padding/margin

第二遍 (Top-Down): OnArrangeChildren
═══════════════════════════════════════
  根节点 → 获得窗口尺寸作为 AllottedGeometry
  父节点 → 将可用空间分配给各子节点

                ┌─ Window (1920x1080) ─┐
                │                       │
  Prepass ↑     │   ┌── VBox ──────┐   │    ↓ Arrange
  (Bottom-Up)   │   │ [TextBlock]  │   │    (Top-Down)
                │   │ [HBox]       │   │
                │   │   [Btn][Img] │   │
                │   └──────────────┘   │
                └───────────────────────┘
```

### ComputeDesiredSize 详解

```cpp
// SWidget::Prepass 触发递归
void SWidget::SlatePrepass(float InLayoutScaleMultiplier)
{
    // 先递归子节点
    FChildren* Children = GetChildren();
    for (int32 i = 0; i < Children->Num(); ++i)
    {
        Children->GetChildAt(i).SlatePrepass(InLayoutScaleMultiplier);
    }
    // 然后计算自身
    CachedDesiredSize = ComputeDesiredSize(InLayoutScaleMultiplier);
}
```

### OnArrangeChildren 详解

```cpp
// SPanel 子类实现此方法分配空间
virtual void OnArrangeChildren(
    const FGeometry& AllottedGeometry,     // 父节点分配的空间
    FArrangedChildren& ArrangedChildren    // 输出：子节点排列结果
) const = 0;

// FArrangedChildren 中每个元素包含：
struct FArrangedWidget
{
    FGeometry Geometry;       // 子节点的几何信息(位置+大小)
    TSharedRef<SWidget> Widget;
};
```

## 14.4.2 Slot 系统

Slot 是子节点的**布局描述符**，告诉父容器如何放置该子节点：

```cpp
// SBoxPanel::TSlot (用于 SHorizontalBox / SVerticalBox)
template<typename SlotType>
class TSlot : public TBasicLayoutWidgetSlot<SlotType>,
              public TResizingWidgetSlotMixin<SlotType>
{
    // 来自 TBasicLayoutWidgetSlot:
    //   HAlign, VAlign, Padding, MaxSize
    // 来自 TResizingWidgetSlotMixin:
    //   SizeRule(AutoSize/FillSize), SizeValue
};
```

### 尺寸规则

```
┌────────────────────────────────────────────┐
│  SizeRule = AutoSize                        │
│  → 子节点获得其 DesiredSize                  │
│  剩余空间留给 FillSize 的 Slot               │
├────────────────────────────────────────────┤
│  SizeRule = FillSize(Weight)                │
│  → 子节点按 Weight 比例瓜分剩余空间          │
│  例: Fill(1.0) 和 Fill(2.0) → 1:2 比例      │
└────────────────────────────────────────────┘

示例: SVerticalBox 总高度 300px
┌─────────────────────┐
│ Slot 0: Auto (50px) │  ← DesiredSize = 50
├─────────────────────┤
│ Slot 1: Fill(1.0)   │  ← (300-50) * 1/3 = 83px
├─────────────────────┤
│ Slot 2: Fill(2.0)   │  ← (300-50) * 2/3 = 167px
└─────────────────────┘
```

## 14.4.3 SBoxPanel (SHorizontalBox / SVerticalBox)

```cpp
// Engine/Source/Runtime/SlateCore/Public/Widgets/SBoxPanel.h
class SBoxPanel : public SPanel
{
protected:
    TPanelChildren<FSlot> Children;
    EOrientation Orientation;  // Horizontal 或 Vertical

    // 布局算法核心
    virtual void OnArrangeChildren(...) const override
    {
        // 1. 计算所有 AutoSize Slot 占用的空间
        // 2. 剩余空间按 FillWeight 分配
        // 3. 应用 HAlign/VAlign/Padding
    }

    virtual FVector2D ComputeDesiredSize(float) const override
    {
        // 主轴: 累加所有子节点 DesiredSize
        // 交叉轴: 取最大值
    }
};

// SHorizontalBox 和 SVerticalBox 只是 Orientation 不同
class SHorizontalBox : public SBoxPanel { /* Horizontal */ };
class SVerticalBox : public SBoxPanel { /* Vertical */ };
```

## 14.4.4 SOverlay

SOverlay 将所有子节点**叠放在同一区域**，后添加的在上层：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Widgets/SOverlay.h
class SOverlay : public SPanel
{
    // 所有子节点共享同一个 AllottedGeometry
    // 通过 HAlign/VAlign 控制子节点在区域内的对齐
    virtual void OnArrangeChildren(...) const override
    {
        for (auto& Slot : Children)
        {
            ArrangedChildren.AddWidget(
                AllottedGeometry.MakeChild(Slot, ...));
        }
    }
};
```

```
┌─────────────────────┐
│ SOverlay             │
│ ┌─────────────────┐ │
│ │ Slot 0 (底层)    │ │
│ │ ┌─────────────┐ │ │
│ │ │ Slot 1 (上层)│ │ │
│ │ └─────────────┘ │ │
│ └─────────────────┘ │
└─────────────────────┘
```

## 14.4.5 SBox

`SBox` 是一个约束盒子，可以强制子节点的尺寸：

```cpp
// Engine/Source/Runtime/Slate/Public/Widgets/Layout/SBox.h
class SBox : public SCompoundWidget
{
    // 约束属性
    TSlateAttribute<FOptionalSize> WidthOverride;   // 强制宽度
    TSlateAttribute<FOptionalSize> HeightOverride;  // 强制高度
    TSlateAttribute<FOptionalSize> MinDesiredWidth;
    TSlateAttribute<FOptionalSize> MinDesiredHeight;
    TSlateAttribute<FOptionalSize> MaxDesiredWidth;
    TSlateAttribute<FOptionalSize> MaxDesiredHeight;
    EHorizontalAlignment HAlign;
    EVerticalAlignment VAlign;
};
```

## 14.4.6 SSplitter

`SSplitter` 提供可拖拽的分割条：

```cpp
// Engine/Source/Runtime/Slate/Public/Widgets/Layout/SSplitter.h
class SSplitter : public SPanel
{
    EOrientation Orientation;
    float PhysicalSplitterHandleSize;  // 分割条像素大小
    ESplitterResizeMode ResizeMode;

    // 子 Slot 包含 SizeValue (比例值)
    // 拖拽时修改相邻 Slot 的 SizeValue
};
```

## 14.4.7 SGridPanel

`SGridPanel` 按行列网格排列子节点：

```cpp
// Engine/Source/Runtime/Slate/Public/Widgets/Layout/SGridPanel.h
class SGridPanel : public SPanel
{
    struct FSlot : public TSlot<FSlot>
    {
        int32 Column;      // 网格列
        int32 ColumnSpan;  // 跨列数
        int32 Row;         // 网格行
        int32 RowSpan;     // 跨行数
    };

    // 布局：
    // 1. 计算每列的最大宽度、每行的最大高度
    // 2. 按 ColFill/RowFill 分配剩余空间
    // 3. 将子节点放置在对应的单元格中
};
```

## 14.4.8 FGeometry

`FGeometry` 描述一个 Widget 在屏幕上的空间：

```cpp
struct FGeometry
{
    // 本地空间大小
    FVector2D GetLocalSize() const;

    // 本地 → 绝对坐标变换
    FSlateLayoutTransform GetAccumulatedLayoutTransform() const;
    FSlateRenderTransform GetAccumulatedRenderTransform() const;

    // 创建子 Geometry
    FGeometry MakeChild(FVector2D LocalSize,
                         FSlateLayoutTransform LayoutTransform) const;

    // 坐标转换
    FVector2D LocalToAbsolute(FVector2D LocalPoint) const;
    FVector2D AbsoluteToLocal(FVector2D AbsolutePoint) const;
};
```

## 14.4.9 布局计算完整流程

```
FSlateApplication::Tick()
    │
    ├── SlatePrepass(Window)          ← 第一遍: 计算 DesiredSize
    │   ├── SWindow::ComputeDesiredSize
    │   ├── SVerticalBox::ComputeDesiredSize
    │   │   ├── STextBlock::ComputeDesiredSize  → (100, 20)
    │   │   └── SButton::ComputeDesiredSize     → (80, 30)
    │   └── SVerticalBox DesiredSize            → (100, 50)
    │
    ├── OnArrangeChildren(Window)     ← 第二遍: 分配空间
    │   ├── SWindow gets (1920, 1080)
    │   ├── SVerticalBox gets (500, 400)
    │   │   ├── Slot[0] Auto → STextBlock gets (500, 20)
    │   │   └── Slot[1] Fill → SButton gets (500, 380)
    │   └── ...
    │
    └── Paint(Window)                 ← 使用排列结果绘制
        └── 每个 Widget 用自己的 FGeometry 绘制
```

## 14.4.10 对齐与 Padding

```
HAlign: Left | Center | Right | Fill
VAlign: Top  | Center | Bottom | Fill

Padding 应用顺序:
┌── Slot 边界 ──────────────────────┐
│  Padding.Left                      │
│  ┌── 对齐区域 ───────────────┐    │
│  │                            │    │
│  │  Widget (按 HAlign/VAlign  │    │
│  │        对齐放置)            │    │
│  │                            │    │
│  └────────────────────────────┘    │
│                      Padding.Right │
└────────────────────────────────────┘
```

| 容器类型 | 主轴方向 | 子节点数 | Slot 特性 |
|---------|---------|---------|----------|
| `SHorizontalBox` | 水平 | N | Auto/Fill + HAlign/VAlign |
| `SVerticalBox` | 垂直 | N | Auto/Fill + HAlign/VAlign |
| `SOverlay` | 层叠 | N | HAlign/VAlign |
| `SBox` | - | 1 | Width/Height Override |
| `SSplitter` | 水平/垂直 | N | 可拖拽比例 |
| `SGridPanel` | 网格 | N | Row/Col/Span |
