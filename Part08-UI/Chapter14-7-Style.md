# 第14.7节 Slate 样式与主题

> **源码路径**：
> - `Engine/Source/Runtime/SlateCore/Public/Styling/SlateStyle.h`
> - `Engine/Source/Runtime/SlateCore/Public/Styling/ISlateStyle.h`
> - `Engine/Source/Runtime/SlateCore/Public/Styling/SlateBrush.h`
> - `Engine/Source/Runtime/SlateCore/Public/Styling/SlateColor.h`
> - `Engine/Source/Runtime/SlateCore/Public/Styling/SlateStyleRegistry.h`
> - `Engine/Source/Runtime/SlateCore/Public/Styling/AppStyle.h`
> - `Engine/Source/Runtime/SlateCore/Public/Fonts/SlateFontInfo.h`

## 14.7.1 样式系统概述

Slate 的样式系统将**视觉外观**与**逻辑结构**分离。样式以命名属性集合的形式组织，Widget 通过名称查找所需样式，从而实现可换肤和可主题化的 UI。

```
┌─────────────────────────────────────────────────────┐
│                  样式系统架构                         │
├─────────────────────────────────────────────────────┤
│                                                      │
│  FSlateStyleSet ("EditorStyle")                      │
│  ├── Brushes:   "Button.Normal" → FSlateBrush        │
│  ├── Fonts:     "NormalText"    → FSlateFontInfo     │
│  ├── Colors:    "AccentColor"   → FLinearColor       │
│  ├── Floats:    "CornerRadius"  → float              │
│  ├── Margins:   "Padding"       → FMargin            │
│  └── Sounds:    "ClickSound"    → FSlateSound        │
│                                                      │
│  FSlateStyleRegistry (全局注册表)                     │
│  ├── "EditorStyle"  → FSlateStyleSet*                │
│  ├── "CoreStyle"    → FSlateStyleSet*                │
│  └── "MyGameStyle"  → FSlateStyleSet*                │
│                                                      │
│  Widget 使用:                                        │
│  FAppStyle::Get().GetBrush("Button.Normal")          │
└─────────────────────────────────────────────────────┘
```

## 14.7.2 ISlateStyle 接口

```cpp
// Engine/Source/Runtime/SlateCore/Public/Styling/ISlateStyle.h
class ISlateStyle
{
public:
    virtual const FName& GetStyleSetName() const = 0;

    // 查找各类样式属性
    virtual float GetFloat(const FName PropertyName, ...) const = 0;
    virtual const FLinearColor& GetColor(const FName PropertyName, ...) const = 0;
    virtual const FSlateColor GetSlateColor(const FName PropertyName, ...) const = 0;
    virtual const FMargin& GetMargin(const FName PropertyName, ...) const = 0;
    virtual const FSlateBrush* GetBrush(const FName PropertyName, ...) const = 0;
    virtual const FSlateSound& GetSound(const FName PropertyName, ...) const = 0;
    virtual FSlateFontInfo GetFontStyle(const FName PropertyName, ...) const = 0;

    // 资源管理
    virtual void GetResources(TArray<const FSlateBrush*>& OutResources) const = 0;
};
```

## 14.7.3 FSlateStyleSet

`FSlateStyleSet` 是 `ISlateStyle` 的主要实现，存储一组命名样式属性：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Styling/SlateStyle.h
class FSlateStyleSet : public ISlateStyle
{
public:
    FSlateStyleSet(const FName& InStyleSetName);

    // 内容根目录（用于资源路径解析）
    virtual void SetContentRoot(const FString& InContentRootDir);
    FString RootToContentDir(const FString& RelativePath, const TCHAR* Extension);

    // 设置样式属性
    template<typename DefinitionType>
    void Set(const FName PropertyName, const DefinitionType& InStyleDefinition);

    void Set(const FName PropertyName, const float InFloat);
    void Set(const FName PropertyName, const FLinearColor& InColor);
    void Set(const FName PropertyName, const FSlateColor& InColor);
    void Set(const FName PropertyName, const FSlateBrush& InBrush);
    void Set(const FName PropertyName, const FSlateFontInfo& InFontInfo);
    void Set(const FName PropertyName, const FSlateSound& InSound);

    // 父样式回退
    void SetParentStyleName(const FName& InParentStyleName);

private:
    FName StyleSetName;
    FString ContentRootDir;

    // 各类属性存储
    TMap<FName, float> FloatValues;
    TMap<FName, FVector2D> Vector2DValues;
    TMap<FName, FLinearColor> ColorValues;
    TMap<FName, FSlateColor> SlateColorValues;
    TMap<FName, FMargin> MarginValues;
    TMap<FName, FSlateBrush*> BrushResources;
    TMap<FName, FSlateSound> Sounds;
    TMap<FName, FSlateFontInfo> FontInfoResources;
    TMap<FName, TSharedRef<FSlateWidgetStyle>> WidgetStyleValues;
};
```

## 14.7.4 FSlateBrush — 画刷

`FSlateBrush` 描述如何绘制一个矩形区域：

```cpp
struct FSlateBrush
{
    // 图片资源
    FName ResourceName;                    // 资源路径
    TObjectPtr<UObject> ResourceObject;     // UTexture2D 或 UMaterialInterface

    // 绘制方式
    ESlateBrushDrawType::Type DrawAs;
    //   NoDrawType  → 不绘制
    //   Box         → 九宫格拉伸
    //   Border      → 只绘制边框
    //   Image       → 简单拉伸
    //   RoundedBox  → 圆角矩形

    // 平铺方式
    ESlateBrushTileType::Type Tiling;
    //   NoTile      → 不平铺
    //   Horizontal  → 水平平铺
    //   Vertical    → 垂直平铺
    //   Both        → 双向平铺

    // 九宫格边距（Box 模式下的不拉伸区域）
    FMargin Margin;

    // 着色
    FSlateColor TintColor;

    // 图片大小
    FVector2f ImageSize;

    // 图片类型
    ESlateBrushImageType::Type ImageType;
    //   NoImage     → 纯色
    //   FullColor   → 全彩纹理
    //   Linear      → 线性空间纹理
};
```

### 九宫格示意

```
Box DrawType 的九宫格：
┌─────┬──────────────┬─────┐
│  TL │     Top      │  TR │   ← Margin.Top
├─────┼──────────────┼─────┤
│     │              │     │
│ Left│   Center     │Right│   ← 拉伸区域
│     │  (拉伸填充)   │     │
├─────┼──────────────┼─────┤
│  BL │    Bottom    │  BR │   ← Margin.Bottom
└─────┴──────────────┴─────┘
  ↑                     ↑
Margin.Left       Margin.Right

角落区域保持原始尺寸
边缘区域单方向拉伸
中心区域双向拉伸
```

## 14.7.5 FSlateFontInfo

```cpp
struct FSlateFontInfo
{
    // 字体资产
    TObjectPtr<const UObject> FontObject;  // UFont 或 UFontFace
    FName TypefaceFontName;                // 字体家族名

    // 合成字体（CompositeFont）
    TSharedPtr<const FCompositeFont> CompositeFont;

    // 渲染参数
    int32 Size;                            // 字号
    int32 LetterSpacing;                   // 字符间距
    FName FontMaterial;                    // 字体材质
    FFontOutlineSettings OutlineSettings;  // 描边设置
    float SkewAmount;                      // 倾斜量
};
```

## 14.7.6 FSlateColor

`FSlateColor` 支持直接颜色或使用主题色引用：

```cpp
struct FSlateColor
{
    // 使用方式
    enum class EColorUseRule
    {
        UseColor_Specified,           // 使用指定颜色
        UseColor_Specified_Link,      // 链接到其他颜色
        UseColor_Foreground,          // 使用前景色
        UseColor_Foreground_Subdued,  // 使用弱化前景色
    };

    FLinearColor SpecifiedColor;
    EColorUseRule ColorUseRule;

    // 获取最终颜色
    FLinearColor GetColor(const FWidgetStyle& InWidgetStyle) const;
};
```

## 14.7.7 样式注册与查找

### FSlateStyleRegistry

```cpp
// Engine/Source/Runtime/SlateCore/Public/Styling/SlateStyleRegistry.h
class FSlateStyleRegistry
{
public:
    // 注册/注销样式集
    static void RegisterSlateStyle(const ISlateStyle& InSlateStyle);
    static void UnRegisterSlateStyle(const ISlateStyle& InSlateStyle);

    // 查找样式集
    static const ISlateStyle* FindSlateStyle(const FName& InSlateStyleName);
};
```

### FAppStyle — 全局应用样式

```cpp
// Engine/Source/Runtime/SlateCore/Public/Styling/AppStyle.h
class FAppStyle
{
public:
    // 获取当前应用样式（编辑器或运行时）
    static const ISlateStyle& Get();
    static void SetAppStyleSetName(const FName& InName);
    static FName GetAppStyleSetName();
};
```

## 14.7.8 创建自定义样式集

```cpp
// 1. 创建并注册样式集
TSharedRef<FSlateStyleSet> MyStyle = MakeShareable(
    new FSlateStyleSet("MyGameStyle"));
MyStyle->SetContentRoot(FPaths::ProjectContentDir() / TEXT("Slate"));

// 2. 添加画刷
MyStyle->Set("MyWidget.Background",
    FSlateImageBrush(
        MyStyle->RootToContentDir("Background", TEXT(".png")),
        FVector2D(64, 64)
    ));

// 3. 添加字体
MyStyle->Set("MyWidget.TitleFont",
    FSlateFontInfo(
        FPaths::EngineContentDir() / TEXT("Slate/Fonts/Roboto-Bold.ttf"),
        24
    ));

// 4. 添加颜色
MyStyle->Set("MyWidget.AccentColor",
    FLinearColor(0.2f, 0.6f, 1.0f));

// 5. 注册到全局
FSlateStyleRegistry::RegisterSlateStyle(*MyStyle);

// 6. 在 Widget 中使用
SNew(SBorder)
.BorderImage(FSlateStyleRegistry::FindSlateStyle("MyGameStyle")
    ->GetBrush("MyWidget.Background"))
```

## 14.7.9 Widget 样式类型

Slate 定义了一组 `FWidgetStyle` 结构体用于标准 Widget：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Styling/SlateTypes.h
struct FButtonStyle : public FSlateWidgetStyle
{
    FSlateBrush Normal;       // 正常状态画刷
    FSlateBrush Hovered;      // 悬停状态画刷
    FSlateBrush Pressed;      // 按下状态画刷
    FSlateBrush Disabled;     // 禁用状态画刷
    FMargin NormalPadding;
    FMargin PressedPadding;
    FSlateSound PressedSlateSound;
    FSlateSound HoveredSlateSound;
};

struct FTextBlockStyle : public FSlateWidgetStyle
{
    FSlateFontInfo Font;
    FSlateColor ColorAndOpacity;
    FVector2D ShadowOffset;
    FLinearColor ShadowColorAndOpacity;
    FLinearColor SelectedBackgroundColor;
    FLinearColor HighlightColor;
    FSlateBrush HighlightShape;
    FSlateBrush StrikeBrush;
    FSlateBrush UnderlineBrush;
};
```

## 14.7.10 小结

| 组件 | 职责 |
|------|------|
| `ISlateStyle` | 样式查找接口 |
| `FSlateStyleSet` | 命名属性集合存储 |
| `FSlateStyleRegistry` | 全局样式注册表 |
| `FAppStyle` | 当前应用的默认样式 |
| `FSlateBrush` | 矩形绘制描述（纹理/九宫格/圆角） |
| `FSlateFontInfo` | 字体渲染参数 |
| `FSlateColor` | 颜色值（支持主题色引用） |
| `F*Style` | Widget 特定样式结构（Button/TextBlock 等） |
