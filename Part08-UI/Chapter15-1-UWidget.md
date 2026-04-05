# 第15.1节 UWidget 与 UUserWidget 基础

> **源码路径**：
> - `Engine/Source/Runtime/UMG/Public/Components/Widget.h`
> - `Engine/Source/Runtime/UMG/Public/Blueprint/UserWidget.h`
> - `Engine/Source/Runtime/UMG/Public/Blueprint/WidgetTree.h`
> - `Engine/Source/Runtime/UMG/Public/Components/Visual.h`

## 15.1.1 概述

UMG（Unreal Motion Graphics）是 UE5 面向设计师和蓝图的高级 UI 框架。它建立在 Slate 之上，通过 UObject 体系将 Slate Widget 包装为可在编辑器中可视化编辑的组件。

```
┌──────────────────────────────────────────────┐
│              UMG 与 Slate 的关系               │
│                                               │
│  UMG 层 (UObject, 蓝图可用)                    │
│  ┌── UUserWidget ──────────────────────────┐  │
│  │  ┌── UButton ──┐  ┌── UTextBlock ──┐   │  │
│  │  │  UWidget     │  │  UWidget        │   │  │
│  │  └──────────────┘  └─────────────────┘   │  │
│  └──────────────────────────────────────────┘  │
│       │ TakeWidget()                            │
│       v                                         │
│  Slate 层 (C++, 高性能)                         │
│  ┌── SObjectWidget ────────────────────────┐   │
│  │  ┌── SButton ──┐  ┌── STextBlock ──┐   │   │
│  │  │  SWidget     │  │  SWidget        │   │   │
│  │  └──────────────┘  └─────────────────┘   │   │
│  └──────────────────────────────────────────┘   │
└──────────────────────────────────────────────────┘
```

## 15.1.2 UWidget 基类

`UWidget` 是所有 UMG Widget 的基类，继承自 `UVisual`：

```cpp
// Engine/Source/Runtime/UMG/Public/Components/Widget.h
UCLASS(Abstract, BlueprintType)
class UWidget : public UVisual, public INotifyFieldValueChanged
{
    GENERATED_BODY()

public:
    // 可见性
    UPROPERTY(EditAnywhere, Category = "Behavior")
    ESlateVisibility Visibility;

    // 渲染变换
    UPROPERTY(EditAnywhere, Category = "Render Transform")
    FWidgetTransform RenderTransform;

    // 渲染变换中心点
    UPROPERTY(EditAnywhere, Category = "Render Transform")
    FVector2D RenderTransformPivot;

    // 导航
    UPROPERTY(EditAnywhere, Category = "Navigation")
    FWidgetNavigationData Navigation;

    // 工具提示
    UPROPERTY(EditAnywhere, Category = "Behavior")
    FText ToolTipText;

    // 是否启用
    UPROPERTY(EditAnywhere, Category = "Behavior")
    bool bIsEnabled;

    // BindWidget 元数据支持
    // UPROPERTY(meta=(BindWidget))
    // UTextBlock* TitleText;

public:
    //=== 核心方法 ===

    // 获取对应的 SWidget（创建或返回缓存的）
    virtual TSharedRef<SWidget> TakeWidget();

    // 由子类重写：创建底层 SWidget
    virtual TSharedRef<SWidget> RebuildWidget();

    // 将 UWidget 属性同步到 SWidget
    virtual void SynchronizeProperties();

    // Slot 管理
    UPanelSlot* Slot;  // 父容器分配的 Slot

    // 获取父 Widget
    UPanelWidget* GetParent() const;

    // 从父容器移除
    virtual void RemoveFromParent();

protected:
    // 缓存的 SWidget
    TWeakPtr<SWidget> MyWidget;
    TSharedRef<SWidget> MyGCWidget;  // GC 安全引用
};
```

### 关键元数据

```cpp
// UWidget 的 UPROPERTY 元数据关键字
meta=(BindWidget)          // 要求在 Designer 中绑定同名 Widget
meta=(BindWidgetOptional)  // 可选绑定
meta=(BindWidgetAnim)      // 绑定动画
meta=(DesignerRebuild)     // 属性变化时重建预览
meta=(IsBindableEvent)     // 暴露动态委托到面板
```

## 15.1.3 UUserWidget — 蓝图 Widget

`UUserWidget` 是用户创建自定义 UI 的主要基类，对应蓝图中的 "Widget Blueprint"：

```cpp
// Engine/Source/Runtime/UMG/Public/Blueprint/UserWidget.h
UCLASS(Abstract, Blueprintable, BlueprintType)
class UUserWidget : public UWidget, public INamedSlotInterface
{
    GENERATED_BODY()

public:
    //=== 生命周期 ===

    // C++ 构造后调用（Widget 构建完毕）
    virtual void NativeConstruct();

    // Widget 即将销毁时调用
    virtual void NativeDestruct();

    // 蓝图可重写的生命周期事件
    UFUNCTION(BlueprintImplementableEvent, Category = "User Interface")
    void Construct();

    UFUNCTION(BlueprintImplementableEvent, Category = "User Interface")
    void Destruct();

    //=== Tick ===
    UPROPERTY(EditAnywhere, Category = "User Interface")
    EWidgetTickFrequency TickFrequency;

    virtual void NativeTick(const FGeometry& MyGeometry, float InDeltaTime);

    UFUNCTION(BlueprintImplementableEvent, Category = "User Interface")
    void Tick(FGeometry MyGeometry, float InDeltaTime);

    //=== 动画 ===
    UFUNCTION(BlueprintCallable, Category = "User Interface|Animation")
    void PlayAnimation(UWidgetAnimation* InAnimation, float StartAtTime = 0.0f,
                       int32 NumLoopsToPlay = 1,
                       EUMGSequencePlayMode::Type PlayMode = EUMGSequencePlayMode::Forward,
                       float PlaybackSpeed = 1.0f,
                       bool bRestoreState = false);

    UFUNCTION(BlueprintCallable, Category = "User Interface|Animation")
    void StopAnimation(UWidgetAnimation* InAnimation);

    //=== Widget 树 ===
    UPROPERTY(Instanced)
    UWidgetTree* WidgetTree;  // 此 UserWidget 的 Widget 树

    //=== 输入 ===
    UPROPERTY(EditAnywhere, Category = "Interaction")
    bool bIsFocusable;

    UPROPERTY(EditAnywhere, Category = "Interaction")
    bool bStopAction;

    //=== 动画播放器 ===
    UPROPERTY(Transient)
    TArray<TObjectPtr<UUMGSequencePlayer>> ActiveSequencePlayers;
};
```

## 15.1.4 Widget 树构建流程

```
1. 蓝图编译时:
   UWidgetBlueprintGeneratedClass
   → 包含序列化的 UWidgetTree
   → WidgetTree 包含所有子 UWidget 对象

2. 运行时实例化:
   UUserWidget::Initialize()
   ├── DuplicateObject(WidgetTree) → 创建 WidgetTree 副本
   ├── 遍历 WidgetTree，为每个 UWidget 调用 TakeWidget()
   │   → 创建对应的 SWidget
   │   → 同步属性: SynchronizeProperties()
   └── 构建 SWidget 树结构

3. NativeConstruct()
   └── Blueprint Event: Construct()
       → 用户初始化逻辑
```

### UWidgetTree

```cpp
// Engine/Source/Runtime/UMG/Public/Blueprint/WidgetTree.h
UCLASS()
class UWidgetTree : public UObject
{
    GENERATED_BODY()

public:
    // 根 Widget
    UPROPERTY()
    TObjectPtr<UWidget> RootWidget;

    // 所有 Widget（平坦存储，用于快速遍历）
    UPROPERTY()
    TArray<TObjectPtr<UWidget>> AllWidgets;

    // 查找 Widget
    UWidget* FindWidget(const FName& Name) const;

    // 遍历
    void ForEachWidget(TFunctionRef<void(UWidget*)> Func) const;
};
```

## 15.1.5 生命周期详解

```
┌─────────────────────────────────────────────────┐
│              UUserWidget 生命周期                 │
├─────────────────────────────────────────────────┤
│                                                  │
│  CreateWidget<UMyWidget>(PlayerController)       │
│       │                                          │
│       ├── UUserWidget::Initialize()              │
│       │   ├── DuplicateObject(WidgetTree)        │
│       │   ├── Build SWidget tree                 │
│       │   └── SynchronizeProperties() for all    │
│       │                                          │
│       ├── NativeConstruct()                      │
│       │   └── Blueprint: Construct()             │
│       │                                          │
│  ─── Widget 活跃期 ────────────────────────────  │
│       │                                          │
│       ├── NativeTick()  (每帧)                    │
│       │   └── Blueprint: Tick()                  │
│       │                                          │
│       ├── NativePaint() / OnPaint()              │
│       │                                          │
│       ├── Input Events                           │
│       │   OnKeyDown / OnMouseButtonDown / etc.   │
│       │                                          │
│  ─── 移除 ──────────────────────────────────────  │
│       │                                          │
│       ├── RemoveFromParent() 或 RemoveFromViewport()│
│       │                                          │
│       ├── NativeDestruct()                       │
│       │   └── Blueprint: Destruct()              │
│       │                                          │
│       └── GC 回收 UObject                         │
│                                                  │
└─────────────────────────────────────────────────┘
```

## 15.1.6 TickFrequency

```cpp
enum class EWidgetTickFrequency : uint8
{
    Never = 0,   // 永不 Tick
    Auto,        // 自动检测（有蓝图 Tick、动画或 Latent Action 时 Tick）
};
```

设置为 `Never` 可以显著减少 UMG 的 CPU 开销，对于静态 UI 推荐使用。

## 15.1.7 添加到视口

```cpp
// C++ 中添加 Widget 到屏幕
UMyWidget* Widget = CreateWidget<UMyWidget>(GetWorld(), MyWidgetClass);
Widget->AddToViewport(ZOrder);  // 添加到游戏视口

// 蓝图中
// Create Widget → Add to Viewport

// 底层实现
void UUserWidget::AddToViewport(int32 ZOrder)
{
    UGameViewportSubsystem::Get()->AddWidgetForPlayer(
        OwningLocalPlayer,
        TakeWidget(),        // 获取 SWidget
        ZOrder
    );
}
```

## 15.1.8 meta=(BindWidget) 模式

```cpp
// C++ UserWidget 中声明
UCLASS()
class UMyHUD : public UUserWidget
{
    GENERATED_BODY()

public:
    // Designer 中必须存在同名的 UTextBlock
    UPROPERTY(meta=(BindWidget))
    UTextBlock* ScoreText;

    // 可选绑定
    UPROPERTY(meta=(BindWidgetOptional))
    UProgressBar* HealthBar;

    // 绑定动画
    UPROPERTY(Transient, meta=(BindWidgetAnim))
    UWidgetAnimation* FadeInAnimation;

    virtual void NativeConstruct() override
    {
        Super::NativeConstruct();
        ScoreText->SetText(FText::FromString("0"));
        if (HealthBar) HealthBar->SetPercent(1.0f);
        PlayAnimation(FadeInAnimation);
    }
};
```

## 15.1.9 小结

| 类 | 角色 |
|----|------|
| `UVisual` | UMG 可视元素的最基层基类 |
| `UWidget` | 所有 UMG Widget 的基类，包装 SWidget |
| `UUserWidget` | 蓝图 Widget 的基类，支持生命周期/Tick/动画 |
| `UWidgetTree` | 管理 UUserWidget 内部的 Widget 子树 |
| `UPanelWidget` | 可以容纳子 Widget 的容器基类 |
| `UPanelSlot` | 描述子 Widget 在容器中的布局参数 |
