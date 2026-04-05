# 第15.6节 Rich Text 与本地化集成

> **源码路径**：
> - `Engine/Source/Runtime/UMG/Public/Components/RichTextBlock.h`
> - `Engine/Source/Runtime/UMG/Public/Components/RichTextBlockDecorator.h`
> - `Engine/Source/Runtime/Core/Public/Internationalization/Text.h`
> - `Engine/Source/Runtime/Core/Public/Internationalization/TextLocalizationManager.h`

## 15.6.1 URichTextBlock 概述

`URichTextBlock` 是 UMG 的富文本组件，支持在文本中内嵌不同样式、图片和自定义装饰器：

```
普通 TextBlock:     "Hello World"
Rich TextBlock:     "<Bold>Hello</> <img id="star"/> <Red>World</>"
                       ↑                    ↑              ↑
                    粗体样式            内嵌图片         红色样式
```

## 15.6.2 URichTextBlock 类

```cpp
// Engine/Source/Runtime/UMG/Public/Components/RichTextBlock.h
UCLASS(MinimalAPI)
class URichTextBlock : public UTextLayoutWidget
{
    GENERATED_BODY()

protected:
    // 显示的文本（支持标记语法）
    UPROPERTY(EditAnywhere, Category = Content, meta = (MultiLine = "true"))
    FText Text;

    // 样式表（DataTable，行类型为 FRichTextStyleRow）
    UPROPERTY(EditAnywhere, Category = Appearance)
    TObjectPtr<UDataTable> TextStyleSet;

    // 自定义装饰器类列表
    UPROPERTY(EditAnywhere, Category = Appearance)
    TArray<TSubclassOf<URichTextBlockDecorator>> DecoratorClasses;

    // 默认文本样式（可选覆盖）
    UPROPERTY(EditAnywhere, Category = Appearance,
              meta = (EditCondition = bOverrideDefaultStyle))
    FTextBlockStyle DefaultTextStyleOverride;

    // 文本溢出策略
    UPROPERTY(EditAnywhere, Category = Clipping)
    ETextOverflowPolicy TextOverflowPolicy;

public:
    UFUNCTION(BlueprintCallable, Category = "Widget")
    void SetText(const FText& InText);

    UFUNCTION(BlueprintCallable, Category = "Widget")
    void SetTextStyleSet(UDataTable* NewTextStyleSet);

    // 获取底层 SRichTextBlock
    virtual TSharedRef<SWidget> RebuildWidget() override;
    virtual void SynchronizeProperties() override;
};
```

### FRichTextStyleRow

```cpp
// 样式表行结构
USTRUCT()
struct FRichTextStyleRow : public FTableRowBase
{
    GENERATED_USTRUCT_BODY()

    // 文本样式（字体、颜色、阴影等）
    UPROPERTY(EditAnywhere, Category = Appearance)
    FTextBlockStyle TextStyle;
};
```

样式表示例（DataTable）：

| Row Name | Font | Size | Color |
|----------|------|------|-------|
| Default | Roboto-Regular | 16 | White |
| Bold | Roboto-Bold | 16 | White |
| Red | Roboto-Regular | 16 | Red |
| Title | Roboto-Bold | 24 | Gold |

## 15.6.3 Rich Text 标记语法

```
基本样式标记:
<StyleName>文本内容</>

示例:
"<Bold>重要信息</> 普通文本 <Red>警告</>"

嵌套标记:
"<Bold><Red>加粗红色</></>"

内嵌装饰器:
"获得 <img id="coin"/> x100"
"按下 <key id="Jump"/> 跳跃"

Hyperlink:
"<a id="link1">点击这里</>"
```

## 15.6.4 URichTextBlockDecorator — 自定义装饰器

```cpp
// Engine/Source/Runtime/UMG/Public/Components/RichTextBlockDecorator.h
UCLASS(Abstract, Blueprintable)
class URichTextBlockDecorator : public UObject
{
    GENERATED_BODY()

public:
    // 创建 Slate 装饰器
    virtual TSharedPtr<ITextDecorator> CreateDecorator(
        URichTextBlock* InOwner);
};
```

### 内置装饰器：图片

```cpp
// URichTextBlockImageDecorator — 内嵌图片
UCLASS()
class URichTextBlockImageDecorator : public URichTextBlockDecorator
{
    // 图片样式表（DataTable）
    UPROPERTY(EditAnywhere, Category = Appearance)
    TObjectPtr<UDataTable> ImageSet;
    // 行类型: FRichImageRow
    // 包含 FSlateBrush 定义图片资源和尺寸
};

// 使用: "<img id="ImageRowName"/>"
```

### 自定义装饰器示例

```cpp
// 自定义按键图标装饰器
UCLASS()
class UKeyIconDecorator : public URichTextBlockDecorator
{
    GENERATED_BODY()

public:
    virtual TSharedPtr<ITextDecorator> CreateDecorator(
        URichTextBlock* InOwner) override
    {
        return MakeShared<FKeyIconDecorator>(InOwner);
    }
};

// FKeyIconDecorator 实现 ITextDecorator 接口
class FKeyIconDecorator : public FRichTextDecorator
{
public:
    // 检查标记是否匹配此装饰器
    virtual bool Supports(const FTextRunParseResults& RunInfo,
                          const FString& Text) const override
    {
        return RunInfo.Name == TEXT("key");
    }

    // 创建内嵌 Widget
    virtual TSharedPtr<SWidget> CreateDecoratorWidget(
        const FTextRunInfo& RunInfo,
        const FTextBlockStyle& DefaultStyle) const override
    {
        FName KeyName = RunInfo.MetaData[TEXT("id")];
        // 根据 KeyName 返回对应的按键图标 SWidget
        return SNew(SImage).Image(GetKeyIcon(KeyName));
    }
};
```

## 15.6.5 FText 本地化系统

UE5 的文本本地化基于 `FText`，提供完整的多语言支持：

```cpp
// Engine/Source/Runtime/Core/Public/Internationalization/Text.h
class FText
{
public:
    // 从本地化表创建
    static FText FromStringTable(FName TableId, const FString& Key);

    // 本地化宏
    // LOCTEXT("Key", "Default English Text")
    // NSLOCTEXT("Namespace", "Key", "Default English Text")

    // 格式化
    static FText Format(FTextFormat Fmt, ...);
    // FText::Format(LOCTEXT("Score", "Score: {0}"), Score)

    // 数字/日期格式化（区域感知）
    static FText AsNumber(int64 Val, const FNumberFormattingOptions* Options);
    static FText AsDate(const FDateTime& DateTime);
    static FText AsCurrency(int64 Val, const FString& CurrencyCode);

    // 比较
    bool EqualTo(const FText& Other) const;
    bool IsEmpty() const;

    // 转换
    FString ToString() const;
    bool IsFromStringTable() const;
};
```

### FTextLocalizationManager

```cpp
// Engine/Source/Runtime/Core/Public/Internationalization/TextLocalizationManager.h
class FTextLocalizationManager
{
public:
    static FTextLocalizationManager& Get();

    // 查找本地化文本
    bool FindLocalizedResource(const FTextKey& Namespace,
                                const FTextKey& Key,
                                FString& OutLocalizedString) const;

    // 设置当前语言
    void SetCurrentCulture(const FString& CultureName);
    // "en", "zh-CN", "ja", "ko", etc.

    // 加载本地化数据
    void LoadLocalizationTargets(const TArray<FString>& Targets);
};
```

### 本地化工作流

```
1. 标记可本地化文本:
   LOCTEXT("HealthLabel", "Health")
   NSLOCTEXT("GameUI", "ScoreLabel", "Score")

2. 收集文本 (Localization Dashboard):
   Content/Localization/Game/
   ├── en/Game.locres        (英文，默认)
   ├── zh-CN/Game.locres     (简体中文)
   ├── ja/Game.locres         (日文)
   └── ko/Game.locres         (韩文)

3. 翻译 (.po 文件):
   msgid "Health"
   msgstr "生命值"

4. 运行时:
   FTextLocalizationManager::Get().SetCurrentCulture("zh-CN");
   // 所有 FText 自动使用中文翻译

5. String Table (数据驱动):
   UStringTable 资产 → 可在编辑器中管理
   FText::FromStringTable("ST_UI", "HealthLabel")
```

## 15.6.6 FText 与 UMG 集成

```
UTextBlock / URichTextBlock
    │
    ├── Text 属性类型: FText (非 FString)
    │   → 自动支持本地化
    │   → 编辑器显示翻译预览
    │
    ├── 格式化绑定:
    │   UPROPERTY(meta=(MultiLine="true"))
    │   FText DisplayText;
    │   → FText::Format(Pattern, Args...)
    │
    └── 文本方向:
        → 自动检测 RTL (阿拉伯语/希伯来语)
        → FlowDirection 布局适配
```

## 15.6.7 小结

| 组件 | 职责 |
|------|------|
| `URichTextBlock` | 富文本 Widget，支持标记语法 |
| `FRichTextStyleRow` | DataTable 行，定义命名文本样式 |
| `URichTextBlockDecorator` | 自定义内嵌元素（图片/图标/控件） |
| `FText` | 本地化文本容器 |
| `FTextLocalizationManager` | 全局本地化管理器 |
| `LOCTEXT` / `NSLOCTEXT` | 编译期本地化文本标记 |
| `FText::Format` | 区域感知的文本格式化 |
| `UStringTable` | 数据驱动的字符串表 |
