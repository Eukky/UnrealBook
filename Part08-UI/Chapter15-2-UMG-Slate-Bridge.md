# 第15.2节 UMG 与 Slate 的桥接关系

> **源码路径**：
> - `Engine/Source/Runtime/UMG/Public/Components/Widget.h` — `UWidget::TakeWidget()`
> - `Engine/Source/Runtime/UMG/Public/Slate/SObjectWidget.h`
> - `Engine/Source/Runtime/UMG/Private/Components/Widget.cpp`

## 15.2.1 桥接架构

UMG 的每个 `UWidget` 都对应一个底层的 `SWidget`。两者通过 `TakeWidget()` 方法桥接：

```
UMG 层 (UObject, GC 管理)          Slate 层 (TSharedPtr, 引用计数)
┌──────────────────────┐           ┌──────────────────────┐
│ UUserWidget           │           │ SObjectWidget         │
│ ├── UButton           │ ──────→  │ ├── SButton            │
│ │   └── UTextBlock    │           │ │   └── STextBlock     │
│ ├── UImage            │           │ ├── SImage             │
│ └── UVerticalBox      │           │ └── SVerticalBox       │
│     ├── UTextBlock    │           │     ├── STextBlock     │
│     └── UProgressBar  │           │     └── SProgressBar   │
└──────────────────────┘           └──────────────────────┘
       ↑ UObject GC                       ↑ SharedPtr

关键: SObjectWidget 通过 FGCObject 引用 UUserWidget
     防止 UObject 被 GC 回收
```

## 15.2.2 TakeWidget() 机制

`TakeWidget()` 是 UWidget 到 SWidget 转换的核心入口：

```cpp
// UWidget::TakeWidget() 简化逻辑
TSharedRef<SWidget> UWidget::TakeWidget()
{
    TSharedPtr<SWidget> SafeWidget = MyWidget.Pin();
    if (!SafeWidget.IsValid())
    {
        // 首次调用: 创建底层 SWidget
        SafeWidget = RebuildWidget();
        MyWidget = SafeWidget;
        MyGCWidget = SafeWidget; // 防止被提前释放
    }

    // 同步 UWidget 属性到 SWidget
    SynchronizeProperties();

    return SafeWidget.ToSharedRef();
}
```

### RebuildWidget

每个 UWidget 子类重写 `RebuildWidget()` 创建对应的 SWidget：

```cpp
// UButton::RebuildWidget()
TSharedRef<SWidget> UButton::RebuildWidget()
{
    MyButton = SNew(SButton)
        .OnClicked(BIND_UOBJECT_DELEGATE(FOnClicked, SlateHandleClicked))
        .OnPressed(BIND_UOBJECT_DELEGATE(FSimpleDelegate, SlateHandlePressed))
        .OnReleased(BIND_UOBJECT_DELEGATE(FSimpleDelegate, SlateHandleReleased))
        .OnHovered(BIND_UOBJECT_DELEGATE(FSimpleDelegate, SlateHandleHovered))
        .OnUnhovered(BIND_UOBJECT_DELEGATE(FSimpleDelegate, SlateHandleUnhovered));

    if (GetChildrenCount() > 0)
    {
        UPanelSlot* ContentSlot = GetContentSlot();
        if (ContentSlot->Content)
        {
            MyButton->SetContent(ContentSlot->Content->TakeWidget());
        }
    }

    return MyButton.ToSharedRef();
}
```

### SynchronizeProperties

每个 UWidget 子类重写 `SynchronizeProperties()` 将 UPROPERTY 同步到 SWidget：

```cpp
// UTextBlock::SynchronizeProperties()
void UTextBlock::SynchronizeProperties()
{
    Super::SynchronizeProperties();

    // 将 UWidget 属性同步到 SWidget
    MyTextBlock->SetText(GetText());
    MyTextBlock->SetColorAndOpacity(GetColorAndOpacity());
    MyTextBlock->SetFont(GetFont());
    MyTextBlock->SetJustification(GetJustification());
    MyTextBlock->SetAutoWrapText(GetAutoWrapText());
    // ...
}
```

## 15.2.3 SObjectWidget — UUserWidget 的 Slate 宿主

`SObjectWidget` 是一个特殊的 `SCompoundWidget`，它负责：
1. 持有 `UUserWidget` 的强引用（通过 `FGCObject`）防止 GC
2. 转发 Slate 事件到 `UUserWidget`
3. 管理 `UUserWidget` 的 Tick

```cpp
// Engine/Source/Runtime/UMG/Public/Slate/SObjectWidget.h
class SObjectWidget : public SCompoundWidget, public FGCObject
{
public:
    void Construct(const FArguments& InArgs, UUserWidget* InWidgetObject);

    // GC 引用管理
    virtual void AddReferencedObjects(FReferenceCollector& Collector) override;

    UUserWidget* GetWidgetObject() const { return WidgetObject; }

    // 事件转发到 UUserWidget
    virtual void Tick(const FGeometry&, const double, const float) override;
    virtual int32 OnPaint(...) const override;
    virtual FReply OnFocusReceived(const FGeometry&, const FFocusEvent&) override;
    virtual FReply OnKeyDown(const FGeometry&, const FKeyEvent&) override;
    virtual FReply OnMouseButtonDown(const FGeometry&, const FPointerEvent&) override;
    // ... 所有输入事件

private:
    UUserWidget* WidgetObject;  // 指向 UUserWidget (UObject)
};
```

### GC 安全机制

```
┌─────────────────────────────────────────────────────┐
│  SObjectWidget (Slate, SharedPtr 引用计数)            │
│  │                                                   │
│  ├── FGCObject::AddReferencedObjects()               │
│  │   → Collector.AddReferencedObject(WidgetObject)   │
│  │   → 确保 UUserWidget 不被 GC 回收                 │
│  │                                                   │
│  ├── WidgetObject = UUserWidget*                     │
│  │   → UObject, 受 GC 管理                           │
│  │   → 但因 SObjectWidget 持有引用不会被回收          │
│  │                                                   │
│  └── 当 SObjectWidget 析构时:                        │
│      → ResetWidget()                                 │
│      → 解除 GC 引用                                  │
│      → UUserWidget 可以被 GC 回收                     │
└─────────────────────────────────────────────────────┘
```

## 15.2.4 映射关系表

| UMG Widget | 对应 Slate Widget | 说明 |
|-----------|------------------|------|
| `UUserWidget` | `SObjectWidget` | 蓝图 Widget 容器 |
| `UButton` | `SButton` | 按钮 |
| `UTextBlock` | `STextBlock` | 文本 |
| `UImage` | `SImage` | 图片 |
| `UEditableText` | `SEditableText` | 可编辑文本 |
| `UCheckBox` | `SCheckBox` | 复选框 |
| `USlider` | `SSlider` | 滑动条 |
| `UProgressBar` | `SProgressBar` | 进度条 |
| `UHorizontalBox` | `SHorizontalBox` | 水平盒子 |
| `UVerticalBox` | `SVerticalBox` | 垂直盒子 |
| `UOverlay` | `SOverlay` | 叠加层 |
| `UCanvasPanel` | `SConstraintCanvas` | 画布面板 |
| `UScrollBox` | `SScrollBox` | 滚动框 |
| `UListView` | `SListView<T>` | 列表视图 |
| `UBorder` | `SBorder` | 边框装饰 |
| `URichTextBlock` | `SRichTextBlock` | 富文本 |

## 15.2.5 Widget 重建策略

当 UMG Widget 的属性在运行时发生变化时，有两种更新策略：

```
策略 1: 属性同步 (优先)
───────────────────────
UWidget 属性变化
  → SynchronizeProperties()
  → 直接调用 SWidget 的 setter
  → 无需重建 Widget

策略 2: 完全重建 (少见)
───────────────────────
结构性变化（如改变了子 Widget 结构）
  → RebuildWidget()
  → 创建新的 SWidget 子树
  → 旧 SWidget 被释放

// UWidget 提供了 TakeWidget 的内部缓存
// 只有 MyWidget 无效时才调用 RebuildWidget
```

## 15.2.6 双向事件桥接

```
Slate 输入事件 → SObjectWidget → UUserWidget → 蓝图
────────────────────────────────────────────────────

示例: 鼠标按下事件

SObjectWidget::OnMouseButtonDown(Geometry, MouseEvent)
  │
  ├── UUserWidget::NativeOnMouseButtonDown(Geometry, MouseEvent)
  │   │
  │   ├── C++ 处理 (如果重写了 NativeOnMouseButtonDown)
  │   │
  │   └── UUserWidget::OnMouseButtonDown(Geometry, MouseEvent)
  │       │
  │       └── Blueprint Event Graph 处理
  │
  └── 返回 FReply 给 Slate
```

## 15.2.7 SRetainerWidget — 离屏渲染优化

`SRetainerWidget` 将 UMG 子树渲染到纹理，避免每帧重绘不常变化的 UI：

```cpp
// Engine/Source/Runtime/UMG/Public/Slate/SRetainerWidget.h
class SRetainerWidget : public SCompoundWidget
{
    // 将子树渲染到 RenderTarget
    // 只有调用 RequestRender() 时才重新渲染
    // 适用于静态或低频更新的 UI 区域

    void RequestRender();                          // 请求重新渲染
    void SetRetainedRendering(bool bRetain);       // 开关缓存
    void SetRenderingPhase(int32 Phase);           // 渲染阶段
};
```

## 15.2.8 小结

UMG-Slate 桥接的核心要点：

1. **TakeWidget()** 是桥接入口：UWidget → SWidget 的转换
2. **RebuildWidget()** 创建底层 SWidget
3. **SynchronizeProperties()** 同步 UPROPERTY 到 SWidget
4. **SObjectWidget** 作为 UUserWidget 的 Slate 宿主，通过 FGCObject 防止 GC
5. 事件从 Slate 层通过 SObjectWidget 转发到 UUserWidget，再到蓝图
6. 两套内存管理系统（GC + SharedPtr）通过 SObjectWidget 协调
