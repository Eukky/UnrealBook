# 第14.6节 输入事件路由与 Focus 系统

> **源码路径**：
> - `Engine/Source/Runtime/Slate/Public/Framework/Application/SlateApplication.h`
> - `Engine/Source/Runtime/SlateCore/Public/Input/Reply.h`
> - `Engine/Source/Runtime/SlateCore/Public/Input/Events.h`
> - `Engine/Source/Runtime/Slate/Public/Framework/Application/NavigationConfig.h`
> - `Engine/Source/Runtime/Slate/Public/Framework/Application/SlateUser.h`

## 14.6.1 FSlateApplication — 输入中枢

`FSlateApplication` 是 Slate 框架的全局单例，负责窗口管理、输入路由和渲染调度：

```cpp
// Engine/Source/Runtime/Slate/Public/Framework/Application/SlateApplication.h
class FSlateApplication
    : public FSlateApplicationBase,
      public FGenericApplicationMessageHandler
{
public:
    static FSlateApplication& Get();

    // 主循环
    void Tick(ESlateTickType TickType = ESlateTickType::All);

    // 输入事件处理入口（来自平台层）
    virtual bool OnKeyDown(int32 KeyCode, uint32 CharacterCode, bool IsRepeat) override;
    virtual bool OnKeyUp(int32 KeyCode, uint32 CharacterCode, bool IsRepeat) override;
    virtual bool OnMouseDown(const TSharedPtr<FGenericWindow>& Window, EMouseButtons::Type Button, FVector2D CursorPos) override;
    virtual bool OnMouseUp(EMouseButtons::Type Button) override;
    virtual bool OnMouseMove() override;
    virtual bool OnMouseWheel(float Delta) override;

    // Focus 管理
    void SetKeyboardFocus(const TSharedPtr<SWidget>& Widget, EFocusCause Cause);
    void SetAllUserFocus(const TSharedPtr<SWidget>& Widget, EFocusCause Cause);
    TSharedPtr<SWidget> GetKeyboardFocusedWidget() const;

private:
    // 用户管理（支持多用户/手柄）
    TArray<TSharedRef<FSlateUser>> Users;

    // 事件路由
    FPopupSupport PopupSupport;
    FMenuStack MenuStack;
};
```

## 14.6.2 事件路由流程

### 鼠标事件路由

```
平台输入 (OS Message)
    │
    v
FSlateApplication::OnMouseDown()
    │
    ├── 1. LocateWindowUnderMouse()  → 找到鼠标下的窗口
    │
    ├── 2. WidgetUnderMouse = HitTest → FWidgetPath
    │      (从窗口根节点开始，递归 HitTest 找到最深的 Widget)
    │
    ├── 3. RoutePointerDownEvent(FWidgetPath)
    │      │
    │      ├── 隧道阶段 (Tunnel / Preview)
    │      │   从根到叶：调用 OnPreviewMouseButtonDown()
    │      │   任何 Widget 返回 Handled → 停止
    │      │
    │      └── 冒泡阶段 (Bubble)
    │          从叶到根：调用 OnMouseButtonDown()
    │          任何 Widget 返回 Handled → 停止
    │
    └── 4. 处理 FReply
           - SetUserFocus → 设置焦点
           - CaptureMouse → 鼠标捕获
           - DetectDrag → 开始拖拽检测
```

### 键盘事件路由

```
FSlateApplication::OnKeyDown()
    │
    ├── 1. 获取当前焦点 Widget 的 FWidgetPath
    │
    ├── 2. RoutePointerDownEvent/ProcessKeyDown
    │      │
    │      ├── 隧道阶段：OnPreviewKeyDown()
    │      │   （从根到焦点 Widget 的路径上每个 Widget）
    │      │
    │      └── 冒泡阶段：OnKeyDown()
    │          （从焦点 Widget 向根冒泡）
    │
    └── 3. 如果未处理 → 检查导航（Tab/方向键）
```

## 14.6.3 FWidgetPath

`FWidgetPath` 表示从窗口根到目标 Widget 的完整路径：

```cpp
struct FWidgetPath
{
    FWidgetPath(TSharedPtr<SWindow> InWindow,
                const FArrangedChildren& InWidgets);

    // 路径中的 Widget 列表（从顶层到底层）
    FArrangedWidgets Widgets;

    // 获取路径中的 Widget
    TSharedRef<SWidget> GetLastWidget() const;  // 最深的 Widget

    // 路径操作
    bool ContainsWidget(const SWidget* Widget) const;
};
```

```
Window → SOverlay → SVerticalBox → SButton → STextBlock
  [0]      [1]        [2]          [3]        [4]

FWidgetPath.Widgets = [Window, SOverlay, SVerticalBox, SButton, STextBlock]
FWidgetPath.GetLastWidget() = STextBlock
```

## 14.6.4 FReply — 事件回复

Widget 通过返回 `FReply` 控制事件处理行为：

```cpp
struct FReply
{
    static FReply Handled();    // 事件已处理，停止路由
    static FReply Unhandled();  // 事件未处理，继续路由

    // 链式操作
    FReply& SetUserFocus(TSharedRef<SWidget> Widget, EFocusCause Cause);
    FReply& CaptureMouse(TSharedRef<SWidget> Widget);
    FReply& ReleaseMouseCapture();
    FReply& UseHighPrecisionMouseMovement(TSharedRef<SWidget> Widget);
    FReply& DetectDrag(TSharedRef<SWidget> Widget, FKey MouseButton);
    FReply& BeginDragDrop(TSharedRef<FDragDropOperation> Operation);
    FReply& SetNavigation(EUINavigation Nav, ENavigationGenesis Genesis);
    FReply& LockMouseToWidget(TSharedRef<SWidget> Widget);
    FReply& ClearUserFocus(EFocusCause Cause);
};

// 使用示例
FReply SMyWidget::OnMouseButtonDown(const FGeometry& MyGeometry,
                                     const FPointerEvent& MouseEvent)
{
    if (MouseEvent.GetEffectingButton() == EKeys::LeftMouseButton)
    {
        return FReply::Handled()
            .CaptureMouse(SharedThis(this))
            .SetUserFocus(SharedThis(this), EFocusCause::Mouse);
    }
    return FReply::Unhandled();
}
```

## 14.6.5 Focus 系统

### FSlateUser

UE5 支持多用户（Split Screen / 多手柄），每个用户有独立的 Focus 状态：

```cpp
class FSlateUser
{
    int32 UserIndex;

    // 当前焦点
    FWeakWidgetPath FocusPath;       // 焦点 Widget 路径
    FWidgetPath WidgetUnderPointer;  // 鼠标/指针下的 Widget

    // 指针状态
    FVector2D PointerPosition;
    TWeakPtr<SWidget> PointerCaptor; // 鼠标捕获 Widget

    // 焦点变更
    void SetFocusPath(const FWidgetPath& NewFocus, EFocusCause Cause);
};
```

### Focus 导航

```
Tab 键导航:
┌──────────────────────────────────────────┐
│ FNavigationConfig::GetNavigationAction() │
│                                          │
│ Tab     → EUINavigation::Next            │
│ Shift+Tab → EUINavigation::Previous      │
│ ↑       → EUINavigation::Up              │
│ ↓       → EUINavigation::Down            │
│ ←       → EUINavigation::Left            │
│ →       → EUINavigation::Right           │
└──────────────────────────────────────────┘
            │
            v
FSlateApplication::ProcessNavigation()
    │
    ├── 获取当前焦点 Widget
    │
    ├── 调用 Widget::OnNavigation()
    │   → Widget 可以自定义导航目标
    │
    ├── 如果未处理 → FNavigationConfig::GetNavigationDestination()
    │   → 使用空间搜索找最近的可聚焦 Widget
    │
    └── SetUserFocus(DestWidget)
```

### EFocusCause

```cpp
enum class EFocusCause : uint8
{
    Mouse,              // 鼠标点击
    Navigation,         // Tab/方向键导航
    SetDirectly,        // 代码直接设置
    Cleared,            // 焦点被清除
    OtherWidgetLostFocus, // 其他 Widget 失去焦点
    WindowActivate,     // 窗口激活
};
```

## 14.6.6 事件冒泡与隧道

```
                  ┌─ Window ─────────────────────────┐
                  │                                    │
  Tunnel(隧道)    │  ┌─ Panel ─────────────────────┐  │  Bubble(冒泡)
  (根→叶)         │  │                              │  │  (叶→根)
  OnPreview***    │  │  ┌─ Button ──────────────┐  │  │  On***
       │          │  │  │                        │  │  │     ↑
       │          │  │  │   ┌── TextBlock ──┐   │  │  │     │
       └──────────┼──┼──┼───┤  (焦点Widget)  ├───┼──┼──┼─────┘
                  │  │  │   └───────────────┘   │  │  │
                  │  │  └────────────────────────┘  │  │
                  │  └──────────────────────────────┘  │
                  └────────────────────────────────────┘

顺序：
1. Window.OnPreviewKeyDown()     [隧道]
2. Panel.OnPreviewKeyDown()      [隧道]
3. Button.OnPreviewKeyDown()     [隧道]
4. TextBlock.OnKeyDown()         [冒泡]  ← 从焦点开始
5. Button.OnKeyDown()            [冒泡]
6. Panel.OnKeyDown()             [冒泡]
7. Window.OnKeyDown()            [冒泡]
```

## 14.6.7 鼠标捕获与拖拽

```cpp
// 鼠标捕获：一旦捕获，所有鼠标事件只发送到捕获 Widget
FReply::Handled().CaptureMouse(SharedThis(this));
// 释放
FReply::Handled().ReleaseMouseCapture();

// 拖拽检测
FReply::Handled().DetectDrag(SharedThis(this), EKeys::LeftMouseButton);
// 拖拽开始后
virtual void OnDragDetected(const FGeometry&, const FPointerEvent&) override
{
    // 创建拖拽操作
    return FReply::Handled().BeginDragDrop(MakeShared<FMyDragOp>());
}
```

## 14.6.8 小结

| 机制 | 描述 |
|------|------|
| 事件路由 | 隧道（根→叶）+ 冒泡（叶→根）两阶段 |
| FWidgetPath | 完整的 Widget 路径，用于事件路由 |
| FReply | Widget 返回处理结果和后续动作 |
| Focus 系统 | 每个 FSlateUser 维护独立焦点状态 |
| Tab 导航 | FNavigationConfig 配置导航规则 |
| 鼠标捕获 | CaptureMouse 将后续事件锁定到指定 Widget |
