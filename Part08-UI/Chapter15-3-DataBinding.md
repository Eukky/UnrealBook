# 第15.3节 数据绑定

> **源码路径**：
> - `Engine/Source/Runtime/UMG/Public/Binding/PropertyBinding.h`
> - `Engine/Source/Runtime/UMG/Public/FieldNotification/`
> - `Engine/Plugins/Runtime/ModelViewViewModel/` — MVVM 插件
> - `Engine/Source/Runtime/UMG/Public/Binding/`

## 15.3.1 概述

UMG 提供了多层数据绑定机制，从简单的 PropertyBinding 到 UE5 引入的 FieldNotify 和 MVVM 框架：

```
┌─────────────────────────────────────────────────┐
│              UMG 数据绑定层级                     │
├─────────────────────────────────────────────────┤
│                                                  │
│  Level 1: 手动更新                               │
│  → NativeTick() 中直接设置属性                    │
│  → 最简单但低效                                  │
│                                                  │
│  Level 2: PropertyBinding (UE4 传统)              │
│  → UPropertyBinding 子类                         │
│  → 蓝图函数绑定到 Widget 属性                     │
│                                                  │
│  Level 3: FieldNotify (UE5)                      │
│  → INotifyFieldValueChanged 接口                 │
│  → 属性变化时主动通知                             │
│                                                  │
│  Level 4: MVVM (UE5 插件)                        │
│  → UMVVMViewModelBase                            │
│  → 完整的 Model-View-ViewModel 架构              │
│                                                  │
└─────────────────────────────────────────────────┘
```

## 15.3.2 PropertyBinding — 传统属性绑定

`UPropertyBinding` 是 UE4 时代的绑定机制，通过蓝图函数绑定 Widget 属性：

```cpp
// Engine/Source/Runtime/UMG/Public/Binding/PropertyBinding.h
UCLASS()
class UPropertyBinding : public UObject
{
    GENERATED_BODY()

public:
    // 源对象和属性路径
    UPROPERTY()
    TWeakObjectPtr<UObject> SourceObject;

    UPROPERTY()
    FDynamicPropertyPath SourcePath;

    // 目标 Widget
    UPROPERTY()
    FName DestinationProperty;
};
```

### 内置绑定类型

```cpp
// Engine/Source/Runtime/UMG/Public/Binding/
UBoolBinding         // bool 属性绑定
UFloatBinding        // float 属性绑定
UInt32Binding        // int32 属性绑定
UTextBinding         // FText 属性绑定
UColorBinding        // FLinearColor 属性绑定
UBrushBinding        // FSlateBrush 属性绑定
UVisibilityBinding   // ESlateVisibility 属性绑定
UCheckedStateBinding // ECheckBoxState 属性绑定
UWidgetBinding       // UWidget* 属性绑定
UMouseCursorBinding  // EMouseCursor 属性绑定
```

### 使用方式（蓝图中）

```
1. 在 Widget Designer 中选择一个属性（如 Text）
2. 点击 "Bind" 下拉
3. 选择 "Create Binding" → 创建蓝图函数
4. 函数返回值自动绑定到该属性

底层: 创建一个 UTextBinding 对象
每帧调用绑定函数获取最新值
```

## 15.3.3 FieldNotify — UE5 属性变化通知

UE5 引入了 `FieldNotify` 机制，允许属性变化时**主动通知**而非每帧轮询：

```cpp
// Engine/Source/Runtime/UMG/Public/FieldNotification/IFieldValueChanged.h
class INotifyFieldValueChanged
{
public:
    // 广播属性变化
    FFieldNotificationDelegate& GetFieldNotificationDelegate();

    // 获取类描述器
    virtual UE::FieldNotification::IClassDescriptor const& GetFieldNotificationDescriptor() const;
};
```

### 使用 FieldNotify 宏

```cpp
UCLASS()
class UMyWidget : public UUserWidget
{
    GENERATED_BODY()

    // 声明 FieldNotify 字段
    UPROPERTY(BlueprintReadWrite, FieldNotify, Setter, Getter)
    int32 Score;

    // Getter
    int32 GetScore() const { return Score; }

    // Setter（自动触发通知）
    void SetScore(int32 NewScore)
    {
        if (Score != NewScore)
        {
            Score = NewScore;
            BroadcastFieldValueChanged(
                UE::FieldNotification::FFieldId(...));
        }
    }
};
```

### FieldNotify 关键类

```cpp
// Engine/Source/Runtime/UMG/Public/FieldNotification/FieldId.h
namespace UE::FieldNotification
{
    struct FFieldId
    {
        FName FieldName;
        int32 Index;  // 在类描述器中的索引
    };
}

// Engine/Source/Runtime/UMG/Public/FieldNotification/FieldMulticastDelegate.h
// 多播委托，当字段值变化时触发
class FFieldMulticastDelegate
{
public:
    FDelegateHandle Add(UObject* InObject,
                        TFunction<void(UObject*, FFieldId)> InFunc);
    void Remove(FDelegateHandle Handle);
    void Broadcast(UObject* InObject, FFieldId InFieldId);
};

// Engine/Source/Runtime/UMG/Public/FieldNotification/IClassDescriptor.h
class IClassDescriptor
{
public:
    virtual int32 GetFieldCount() const = 0;
    virtual FFieldId GetFieldId(int32 Index) const = 0;
    virtual FName GetFieldName(int32 Index) const = 0;
};
```

## 15.3.4 MVVM 框架 (ModelViewViewModel 插件)

UE5 提供了 `ModelViewViewModel` 插件，实现完整的 MVVM 架构：

```
┌─────────────────────────────────────────────────┐
│                 MVVM 架构                        │
│                                                  │
│  Model (数据层)                                   │
│  ├── 游戏逻辑数据                                 │
│  └── 数据库/网络数据                              │
│         │                                        │
│         v                                        │
│  ViewModel (UMVVMViewModelBase)                   │
│  ├── 封装 Model 数据                              │
│  ├── 提供 FieldNotify 属性                        │
│  ├── 命令（Command）处理                          │
│  └── 数据转换                                     │
│         │                                        │
│         v (绑定)                                  │
│  View (UUserWidget)                               │
│  ├── 显示 ViewModel 的数据                        │
│  └── 用户交互 → 调用 ViewModel 命令               │
│                                                  │
└─────────────────────────────────────────────────┘
```

### UMVVMViewModelBase

```cpp
// Engine/Plugins/Runtime/ModelViewViewModel/Source/
UCLASS(Abstract, Blueprintable)
class UMVVMViewModelBase : public UObject, public INotifyFieldValueChanged
{
    GENERATED_BODY()

public:
    // FieldNotify 属性
    UPROPERTY(BlueprintReadWrite, FieldNotify, Setter, Getter)
    FText PlayerName;

    UPROPERTY(BlueprintReadWrite, FieldNotify, Setter, Getter)
    int32 Health;

    UPROPERTY(BlueprintReadWrite, FieldNotify, Setter, Getter)
    float HealthPercent;

    // Setter 自动触发 FieldNotify
    void SetHealth(int32 NewHealth)
    {
        if (UE::MVVM::SetPropertyValue(Health, NewHealth))
        {
            // Health 变化时自动更新 HealthPercent
            SetHealthPercent(static_cast<float>(NewHealth) / MaxHealth);
        }
    }
};
```

### 绑定表达式

MVVM 插件提供了声明式的绑定表达式语法：

```cpp
// 在 Widget Blueprint 的 MVVM 面板中配置
// 绑定格式: ViewModel.Property → Widget.Property

// 单向绑定 (ViewModel → View)
"ViewModel.PlayerName" → "TextBlock_Name.Text"

// 双向绑定 (ViewModel ↔ View)
"ViewModel.InputText" ↔ "EditableText.Text"

// 带转换的绑定
"ViewModel.Health" → Conv_IntToText → "TextBlock_HP.Text"

// 条件绑定
"ViewModel.IsAlive" → "HealthBar.Visibility"
    (转换: bool → ESlateVisibility)
```

### MVVMView

```cpp
// MVVMView 负责管理 Widget 和 ViewModel 之间的绑定
UCLASS()
class UMVVMView : public UObject
{
    // 绑定列表
    UPROPERTY()
    TArray<FMVVMViewBinding> Bindings;

    // 关联的 ViewModel
    UPROPERTY()
    TObjectPtr<UMVVMViewModelBase> ViewModel;

    // 初始化所有绑定
    void InitializeBindings(UUserWidget* Widget);

    // 执行单个绑定
    void ExecuteBinding(const FMVVMViewBinding& Binding);
};
```

## 15.3.5 绑定机制对比

| 特性 | PropertyBinding | FieldNotify | MVVM |
|------|----------------|-------------|------|
| 更新方式 | 每帧轮询 | 变化通知 | 变化通知 |
| 性能 | 低（轮询） | 高（按需） | 高（按需） |
| 蓝图支持 | 完整 | 完整 | 完整 |
| C++ 支持 | 有限 | 完整 | 完整 |
| 双向绑定 | 不支持 | 手动实现 | 内置支持 |
| 数据转换 | 不支持 | 手动实现 | 内置 Converter |
| 架构复杂度 | 简单 | 中等 | 较高 |
| 推荐场景 | 原型/简单 UI | 通用 | 大型项目 |

## 15.3.6 Binding States

UE5 还引入了 Widget State 系统：

```cpp
// Engine/Source/Runtime/UMG/Public/Binding/States/WidgetStateBitfield.h
// Widget 可以有多种视觉状态（Normal, Hovered, Pressed, Selected, Disabled）
// 状态变化时自动切换绑定的样式
struct FWidgetStateBitfield
{
    uint8 bIsHovered : 1;
    uint8 bIsPressed : 1;
    uint8 bIsSelected : 1;
    uint8 bIsDisabled : 1;
};
```

## 15.3.7 小结

数据绑定选择指南：

- **小型项目/原型**：直接在 Tick 或 PropertyBinding 中更新
- **中型项目**：使用 FieldNotify 实现属性变化通知
- **大型项目/团队开发**：采用 MVVM 插件实现清晰的数据-视图分离
- **关键原则**：尽量避免每帧轮询，优先使用变化驱动的绑定方式
