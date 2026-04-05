# 第14.3节 声明式语法宏：SNew、SAssignNew

> **源码路径**：
> - `Engine/Source/Runtime/SlateCore/Public/Widgets/DeclarativeSyntaxSupport.h`
> - `Engine/Source/Runtime/SlateCore/Public/Widgets/SWidget.h`

## 14.3.1 概述

Slate 的声明式语法是其最具特色的设计之一。通过一组精心设计的 C++ 宏和运算符重载，开发者可以在纯 C++ 中以接近标记语言的方式描述 UI 结构。

## 14.3.2 SNew 宏展开

`SNew` 是创建 Slate Widget 最常用的宏：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Widgets/DeclarativeSyntaxSupport.h

#define SNew( WidgetType, ... ) \
    MakeTDecl<WidgetType>( #WidgetType, __FILE__, __LINE__, \
        RequiredArgs::MakeRequiredArgs(__VA_ARGS__) ) \
    <<= TYPENAME_OUTSIDE_TEMPLATE WidgetType::FArguments()
```

展开步骤：

```
SNew(STextBlock)
  .Text(FText::FromString("Hello"))

展开为:
──────────────────────────────────────────────────────
MakeTDecl<STextBlock>("STextBlock", __FILE__, __LINE__,
    RequiredArgs::MakeRequiredArgs())
    <<= STextBlock::FArguments()
        .Text(FText::FromString("Hello"))

执行流程:
1. MakeTDecl<STextBlock>(...) → 创建 TSlateDecl<STextBlock> 临时对象
2. STextBlock::FArguments() → 创建参数对象
3. .Text(...) → 链式调用设置参数，返回 FArguments&
4. <<= 运算符 → 将 FArguments 传给 TSlateDecl
5. TSlateDecl 析构时 → 调用 STextBlock::Construct(FArguments)
6. 返回 TSharedRef<STextBlock>
```

### TSlateDecl 结构

```cpp
template<class WidgetType, typename RequiredArgsPayloadType>
struct TSlateDecl
{
    TSharedRef<WidgetType> _Widget;         // 预分配的 Widget
    RequiredArgsPayloadType RequiredArgs;    // 必要参数

    // <<= 运算符触发构建
    TSharedRef<WidgetType> operator<<=(
        const typename WidgetType::FArguments& InArgs)
    {
        _Widget->SWidgetConstruct(InArgs);       // 基类初始化
        RequiredArgs.CallConstruct(_Widget, InArgs); // 调用 Construct
        return _Widget;
    }

    // Expose 用于 SAssignNew
    TSlateDecl& Expose(TSharedPtr<WidgetType>& OutPtr)
    {
        OutPtr = _Widget;
        return *this;
    }
};
```

## 14.3.3 SAssignNew 宏

`SAssignNew` 在创建 Widget 的同时将引用保存到变量中：

```cpp
#define SAssignNew( ExposeAs, WidgetType, ... ) \
    MakeTDecl<WidgetType>( #WidgetType, __FILE__, __LINE__, \
        RequiredArgs::MakeRequiredArgs(__VA_ARGS__) ) \
    . Expose( ExposeAs ) \
    <<= TYPENAME_OUTSIDE_TEMPLATE WidgetType::FArguments()

// 使用示例
TSharedPtr<STextBlock> MyText;
SAssignNew(MyText, STextBlock)
    .Text(FText::FromString("Stored Reference"));
// MyText 现在持有对创建的 STextBlock 的引用
```

## 14.3.4 SLATE_BEGIN_ARGS / SLATE_END_ARGS

每个 Widget 通过这对宏声明其参数结构：

```cpp
#define SLATE_BEGIN_ARGS( InWidgetType ) \
    public: \
    struct FArguments : public TSlateBaseNamedArgs<InWidgetType> \
    { \
        typedef FArguments WidgetArgsType; \
        typedef InWidgetType WidgetType; \
        FORCENOINLINE FArguments()

#define SLATE_END_ARGS() \
    };
```

展开后等价于：

```cpp
// SMyWidget 的参数声明
public:
struct FArguments : public TSlateBaseNamedArgs<SMyWidget>
{
    typedef FArguments WidgetArgsType;
    typedef SMyWidget WidgetType;
    FArguments()
        : _MyValue(0.0f)        // 默认值在此初始化
        , _IsEnabled(true)
    {}

    // SLATE_ARGUMENT / SLATE_ATTRIBUTE / SLATE_EVENT 在此展开
    // ...
};
```

## 14.3.5 属性宏家族

### SLATE_ARGUMENT — 简单值参数

```cpp
#define SLATE_ARGUMENT( ArgType, ArgName ) \
    ArgType _##ArgName; \
    WidgetArgsType& ArgName( ArgType InArg ) \
    { \
        _##ArgName = InArg; \
        return static_cast<WidgetArgsType*>(this)->Me(); \
    }
```

特点：直接存储值，不支持委托绑定。

```cpp
// 声明
SLATE_ARGUMENT(float, LineHeight)

// 使用
SNew(SMyWidget).LineHeight(20.0f)

// 在 Construct 中读取
void Construct(const FArguments& InArgs)
{
    float Height = InArgs._LineHeight;  // 直接读取
}
```

### SLATE_ATTRIBUTE — 可绑定属性

```cpp
// 简化版（实际宏更复杂，支持多种绑定方式）
#define SLATE_ATTRIBUTE( AttrType, AttrName ) \
    TAttribute<AttrType> _##AttrName; \
    WidgetArgsType& AttrName( TAttribute<AttrType> InAttr ) \
    { \
        _##AttrName = MoveTemp(InAttr); \
        return Me(); \
    } \
    // + _Static, _Lambda, _Raw, _UObject 变体
```

支持的绑定方式：

```cpp
// 静态值
SNew(STextBlock).Text(FText::FromString("Hello"))

// Lambda 绑定
SNew(STextBlock).Text_Lambda([this]() {
    return FText::FromString(CurrentName);
})

// 成员函数绑定
SNew(STextBlock).Text(this, &SMyWidget::GetDisplayText)

// 静态函数绑定
SNew(STextBlock).Text_Static(&UMyLib::GetGlobalText)
```

### SLATE_EVENT — 委托事件

```cpp
#define SLATE_EVENT( DelegateType, DelegateName ) \
    DelegateType _##DelegateName; \
    WidgetArgsType& DelegateName( const DelegateType& InDelegate ) \
    { \
        _##DelegateName = InDelegate; \
        return Me(); \
    } \
    WidgetArgsType& DelegateName( DelegateType&& InDelegate ) \
    { \
        _##DelegateName = MoveTemp(InDelegate); \
        return Me(); \
    }
```

使用示例：

```cpp
// 声明
SLATE_EVENT(FOnClicked, OnClicked)

// 使用
SNew(SButton).OnClicked(this, &SMyWidget::HandleClick)
SNew(SButton).OnClicked_Lambda([]() { return FReply::Handled(); })
```

## 14.3.6 子节点语法

### operator[] — 单子节点

`SCompoundWidget` 的 `ChildSlot` 支持 `operator[]`：

```cpp
SNew(SBorder)
[
    SNew(STextBlock).Text(FText::FromString("Inside Border"))
]
```

### operator+ — 多子节点 Slot

`SPanel` 子类使用 `operator+` 添加 Slot：

```cpp
SNew(SVerticalBox)
+ SVerticalBox::Slot()
  .AutoHeight()
  [
      SNew(STextBlock).Text(FText::FromString("Row 1"))
  ]
+ SVerticalBox::Slot()
  .FillHeight(1.0f)
  [
      SNew(STextBlock).Text(FText::FromString("Row 2"))
  ]
```

Slot 的 `operator[]` 设置该 Slot 的内容 Widget。

## 14.3.7 参数传递流程图

```
┌─────────────────────────────────────────────────────────┐
│  SNew(SMyWidget).Param1(val1).Param2(val2)[ChildWidget] │
└──────────────────────┬──────────────────────────────────┘
                       │
                       v
┌─────────────────────────────────────────────────────────┐
│  1. MakeTDecl<SMyWidget> → TSlateDecl 临时对象           │
│  2. FArguments() 默认构造                                │
│  3. .Param1(val1) → _Param1 = val1; return *this;       │
│  4. .Param2(val2) → _Param2 = val2; return *this;       │
│  5. <<= FArguments → 触发构建                            │
│     a. SMyWidget::SWidgetConstruct(InArgs)  // 基类      │
│     b. SMyWidget::Construct(InArgs)         // 用户代码  │
│  6. [ChildWidget] → ChildSlot.AttachWidget(ChildWidget)  │
│  7. 返回 TSharedRef<SMyWidget>                           │
└─────────────────────────────────────────────────────────┘
```

## 14.3.8 SLATE_DEFAULT_SLOT 与 SLATE_NAMED_SLOT

```cpp
// 默认插槽（用于 SCompoundWidget 的 ChildSlot）
SLATE_DEFAULT_SLOT(FArguments, Content)

// 命名插槽（用于有多个具名区域的 Widget）
SLATE_NAMED_SLOT(FArguments, Header)
SLATE_NAMED_SLOT(FArguments, Footer)

// 使用
SNew(SMyWidget)
.Header()
[
    SNew(STextBlock).Text(FText::FromString("Header"))
]
.Footer()
[
    SNew(STextBlock).Text(FText::FromString("Footer"))
]
[
    SNew(STextBlock).Text(FText::FromString("Default Content"))
]
```

## 14.3.9 小结

Slate 声明式语法的核心技巧：

| 技术手段 | 用途 |
|---------|------|
| `SNew` 宏 | 创建 Widget，展开为 `TSlateDecl` + `FArguments` |
| `operator<<=` | 将参数传递给 Widget 并触发 `Construct` |
| `SLATE_ARGUMENT` | 简单值参数（编译期确定） |
| `SLATE_ATTRIBUTE` | 可绑定属性（支持 `TAttribute` 委托） |
| `SLATE_EVENT` | 委托事件回调 |
| `operator[]` | 设置单子节点内容 |
| `operator+` | 向 Panel 添加 Slot |
| 链式调用 | 每个 setter 返回 `FArguments&` |
