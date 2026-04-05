# 第15.7节 CommonUI 插件

> **源码路径**：
> - `Engine/Plugins/Runtime/CommonUI/Source/CommonUI/Public/`
> - `Engine/Plugins/Runtime/CommonUI/Source/CommonInput/Public/`

## 15.7.1 概述

CommonUI 是 Epic 官方提供的 UI 框架插件，旨在解决大型项目和跨平台游戏中的常见 UI 问题。它建立在 UMG 之上，提供了统一的输入路由、可激活 Widget 栈、多平台适配等功能。

```
┌─────────────────────────────────────────────────┐
│            CommonUI 架构                          │
├─────────────────────────────────────────────────┤
│                                                  │
│  应用层                                          │
│  ├── UCommonActivatableWidget  (可激活Widget)     │
│  ├── UCommonButtonBase         (统一按钮)         │
│  ├── UCommonTabListWidgetBase  (Tab 列表)         │
│  └── UCommonActivatableWidgetSwitcher            │
│                                                  │
│  输入层 (CommonInput)                             │
│  ├── UCommonInputSubsystem    (输入管理子系统)     │
│  ├── FCommonInputActionDataBase (输入动作数据)     │
│  └── CommonInputTypeEnum      (Keyboard/Gamepad) │
│                                                  │
│  平台适配层                                       │
│  ├── UCommonUIRichTextData    (平台图标)           │
│  ├── UCommonHardwareVisibilityBorder             │
│  └── 平台特定输入图标映射                          │
│                                                  │
└─────────────────────────────────────────────────┘
```

## 15.7.2 UCommonActivatableWidget

`UCommonActivatableWidget` 是 CommonUI 的核心 Widget 类型，支持**激活/去激活**生命周期：

```cpp
// Engine/Plugins/Runtime/CommonUI/Source/CommonUI/Public/CommonActivatableWidget.h
UCLASS(Abstract, Blueprintable)
class UCommonActivatableWidget : public UUserWidget
{
    GENERATED_BODY()

public:
    //=== 激活生命周期 ===

    // 请求激活此 Widget
    UFUNCTION(BlueprintCallable, Category = "Activation")
    void ActivateWidget();

    // 请求去激活此 Widget
    UFUNCTION(BlueprintCallable, Category = "Activation")
    void DeactivateWidget();

    // 查询激活状态
    UFUNCTION(BlueprintPure, Category = "Activation")
    bool IsActivated() const;

    //=== 蓝图可重写事件 ===
    UFUNCTION(BlueprintImplementableEvent, Category = "Activation")
    void BP_OnActivated();

    UFUNCTION(BlueprintImplementableEvent, Category = "Activation")
    void BP_OnDeactivated();

    //=== 输入配置 ===
    // Widget 激活时的输入模式
    UPROPERTY(EditDefaultsOnly, Category = "Activation")
    ECommonInputMode InputMode;
    //   Menu   → 只接受 UI 输入
    //   Game   → 只接受游戏输入
    //   All    → 两者都接受

    // 去激活时是否将焦点返回给上一个 Widget
    UPROPERTY(EditDefaultsOnly, Category = "Activation")
    bool bAutoRestoreFocus;

protected:
    virtual void NativeOnActivated();
    virtual void NativeOnDeactivated();

    // 返回操作处理
    virtual bool NativeOnHandleBackAction();
};
```

### 激活栈

```
┌─────────────────────────────────────────┐
│      Activatable Widget 栈               │
│                                          │
│  顶部 (活跃,接收输入)                     │
│  ┌──────────────────────┐               │
│  │ Dialog (Menu Mode)    │ ← 最后激活    │
│  ├──────────────────────┤               │
│  │ Inventory (Menu Mode) │ ← 被遮盖      │
│  ├──────────────────────┤               │
│  │ HUD (Game Mode)       │ ← 被遮盖      │
│  └──────────────────────┘               │
│  底部                                    │
│                                          │
│  按 Back/B 按钮:                          │
│  → Dialog.NativeOnHandleBackAction()     │
│  → DeactivateWidget()                   │
│  → Inventory 成为栈顶，获得焦点           │
└─────────────────────────────────────────┘
```

## 15.7.3 输入路由统一

CommonUI 的一大核心贡献是**统一的输入路由**，解决了 UMG 中 UI 输入与游戏输入冲突的问题：

```cpp
// UCommonInputSubsystem — 全局输入管理子系统
UCLASS()
class UCommonInputSubsystem : public ULocalPlayerSubsystem
{
public:
    // 当前输入类型
    UFUNCTION(BlueprintPure, Category = "CommonInput")
    ECommonInputType GetCurrentInputType() const;
    // MouseAndKeyboard, Gamepad, Touch

    // 当前平台
    UFUNCTION(BlueprintPure, Category = "CommonInput")
    FName GetCurrentPlatform() const;

    // 输入类型变化委托
    UPROPERTY(BlueprintAssignable, Category = "CommonInput")
    FInputTypeChangedDelegate OnInputMethodChanged;

    // 设置输入模式
    void SetInputMode(ECommonInputMode Mode);
};
```

### 输入模式

```
┌────────────────────────────────────────────────┐
│   ECommonInputMode                              │
├────────────────────────────────────────────────┤
│                                                 │
│   Menu:                                         │
│   ├── UI 接收所有输入                            │
│   ├── 游戏输入被阻断                             │
│   └── 鼠标光标可见                               │
│                                                 │
│   Game:                                         │
│   ├── 游戏接收所有输入                            │
│   ├── UI 不接收输入                              │
│   └── 鼠标光标隐藏                               │
│                                                 │
│   All:                                          │
│   ├── UI 和游戏都接收输入                         │
│   ├── 适用于 HUD 等不阻断游戏的 UI               │
│   └── 鼠标光标按需显示                            │
│                                                 │
└────────────────────────────────────────────────┘
```

## 15.7.4 UCommonButtonBase — 统一按钮

```cpp
UCLASS(Abstract, Blueprintable)
class UCommonButtonBase : public UCommonActivatableWidget
{
    GENERATED_BODY()

public:
    //=== 输入动作绑定 ===
    // 将 InputAction 绑定到按钮
    UPROPERTY(EditAnywhere, Category = "CommonButton")
    FDataTableRowHandle TriggeringInputAction;
    // 当按下对应 InputAction 时，等同于点击此按钮

    //=== 多平台样式 ===
    // 按钮在不同输入设备下自动切换样式
    // 键盘/鼠标模式 → 显示鼠标交互样式
    // 手柄模式     → 显示手柄按键图标

    //=== 选中状态 ===
    UPROPERTY(BlueprintReadOnly, Category = "CommonButton")
    bool bSelected;

    UFUNCTION(BlueprintCallable, Category = "CommonButton")
    void SetIsSelected(bool bInSelected);

    //=== 事件 ===
    UPROPERTY(BlueprintAssignable, Category = "CommonButton")
    FCommonButtonBaseClicked OnButtonClicked;

    UPROPERTY(BlueprintAssignable, Category = "CommonButton")
    FCommonButtonBaseClicked OnButtonDoubleClicked;
};
```

## 15.7.5 多平台 UI 适配

CommonUI 的自动平台适配机制：

```
┌─────────────────────────────────────────────────┐
│         多平台 UI 适配                            │
├─────────────────────────────────────────────────┤
│                                                  │
│ 1. 输入图标自动切换                               │
│    键盘模式: [Enter] 确认  [Esc] 取消            │
│    Xbox 模式: [A] 确认     [B] 取消              │
│    PS 模式:  [×] 确认     [○] 取消              │
│                                                  │
│ 2. UCommonActionWidget                            │
│    → 绑定 InputAction                            │
│    → 自动显示当前平台的按键图标                    │
│    → 输入设备切换时实时更新                        │
│                                                  │
│ 3. UCommonHardwareVisibilityBorder                │
│    → 根据当前硬件类型显示/隐藏子 Widget           │
│    → 例: 触屏设备显示虚拟摇杆                     │
│                                                  │
│ 4. 焦点导航适配                                   │
│    键鼠模式: 鼠标点击选择                         │
│    手柄模式: 方向键导航 + 自动聚焦                 │
│                                                  │
└─────────────────────────────────────────────────┘
```

### UCommonActionWidget

```cpp
UCLASS()
class UCommonActionWidget : public UWidget
{
    GENERATED_BODY()

public:
    // 绑定的输入动作
    UPROPERTY(EditAnywhere, Category = "CommonAction")
    FDataTableRowHandle InputActionDataRow;

    // 当输入方式变化时自动更新图标
    // 内部监听 UCommonInputSubsystem::OnInputMethodChanged
    // 自动切换为当前平台的按键图标

    // 获取当前平台的图标
    FSlateBrush GetIcon() const;
};
```

## 15.7.6 CommonUI 典型使用模式

```cpp
// 1. 创建可激活的菜单
UCLASS()
class UMainMenuWidget : public UCommonActivatableWidget
{
    GENERATED_BODY()

    virtual void NativeOnActivated() override
    {
        Super::NativeOnActivated();
        // 菜单激活 → 设置焦点到第一个按钮
        PlayButton->SetFocus();
    }

    virtual bool NativeOnHandleBackAction() override
    {
        // 按返回键 → 返回上一级菜单
        DeactivateWidget();
        return true;  // 已处理
    }

    UPROPERTY(meta=(BindWidget))
    UCommonButtonBase* PlayButton;
};

// 2. 使用 ActivatableWidgetSwitcher
UCLASS()
class UMenuSwitcher : public UCommonActivatableWidgetSwitcher
{
    // 管理多个 ActivatableWidget 的显示切换
    // 一次只显示一个，支持动画过渡
};

// 3. Tab 列表
UCLASS()
class USettingsMenu : public UCommonTabListWidgetBase
{
    // 管理 Tab 切换
    // 支持手柄 LB/RB 切换 Tab
};
```

## 15.7.7 CommonUI 与原生 UMG 对比

| 特性 | 原生 UMG | CommonUI |
|------|---------|----------|
| 输入模式管理 | 手动设置 InputMode | 自动随激活栈管理 |
| Back/返回处理 | 手动实现 | 内置 BackAction 链 |
| 焦点管理 | 手动 | 自动恢复焦点 |
| 多平台按键图标 | 手动切换 | 自动切换 |
| Widget 栈 | 手动管理 | ActivatableWidget 栈 |
| Tab 导航 | 手动实现 | CommonTabList |
| 输入设备检测 | 手动 | CommonInputSubsystem |

## 15.7.8 小结

CommonUI 解决的核心问题：

1. **输入路由统一**：通过 `ECommonInputMode` 和 Activatable Widget 栈自动管理 UI/游戏输入优先级
2. **多平台适配**：自动检测输入设备并切换按键图标和交互方式
3. **Widget 生命周期管理**：激活/去激活模式替代简单的显示/隐藏
4. **Back Action 链**：统一的返回操作处理机制
5. **适用于主机/PC/移动多端发布**的游戏项目
