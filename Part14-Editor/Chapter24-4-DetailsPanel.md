# 第24.4节 Details Panel 属性自定义

## 源码位置

```
Engine/Source/Editor/PropertyEditor/Public/IDetailCustomization.h
Engine/Source/Editor/PropertyEditor/Public/DetailLayoutBuilder.h
Engine/Source/Editor/PropertyEditor/Public/DetailWidgetRow.h
Engine/Source/Editor/PropertyEditor/Public/IPropertyTypeCustomization.h
Engine/Source/Editor/PropertyEditor/Public/PropertyEditorModule.h
```

## 概述

Details Panel（细节面板）是 UE5 编辑器中最常用的属性编辑界面。当选中一个 Actor 或资产时，Details Panel 会自动显示其所有 UPROPERTY 属性。UE5 提供了两种自定义机制：`IDetailCustomization`（对象级别的完整自定义）和 `IPropertyTypeCustomization`（类型级别的属性自定义），允许开发者完全控制属性的显示方式。

## IDetailCustomization：对象级别自定义

### 接口定义

```cpp
class IDetailCustomization
{
public:
    virtual ~IDetailCustomization() {}

    // 核心方法：自定义 Details Panel 的布局
    virtual void CustomizeDetails(IDetailLayoutBuilder& DetailBuilder) = 0;
};
```

### IDetailLayoutBuilder

```cpp
class IDetailLayoutBuilder
{
public:
    // --- 分类管理 ---
    IDetailCategoryBuilder& EditCategory(
        FName CategoryName,
        const FText& NewLocalizedDisplayName = FText::GetEmpty(),
        ECategoryPriority::Type CategoryType = ECategoryPriority::Default);

    // 隐藏分类
    void HideCategory(FName CategoryName);

    // --- 属性访问 ---
    TSharedRef<IPropertyHandle> GetProperty(
        FName PropertyName,
        const UClass* ClassOutermost = nullptr,
        FName InstanceName = NAME_None) const;

    // 隐藏属性
    void HideProperty(TSharedRef<IPropertyHandle> Property);
    void HideProperty(FName PropertyName, const UClass* ClassOutermost = nullptr);

    // --- 获取选中对象 ---
    void GetObjectsBeingCustomized(TArray<TWeakObjectPtr<UObject>>& OutObjects) const;

    // --- 强制刷新 ---
    void ForceRefreshDetails();
};
```

### 完整自定义示例

```cpp
// 注册自定义
FPropertyEditorModule& PropertyModule =
    FModuleManager::LoadModuleChecked<FPropertyEditorModule>("PropertyEditor");

PropertyModule.RegisterCustomClassLayout(
    UMyActor::StaticClass()->GetFName(),
    FOnGetDetailCustomizationInstance::CreateStatic(
        &FMyActorDetailCustomization::MakeInstance));

// 实现
class FMyActorDetailCustomization : public IDetailCustomization
{
public:
    static TSharedRef<IDetailCustomization> MakeInstance()
    {
        return MakeShareable(new FMyActorDetailCustomization);
    }

    virtual void CustomizeDetails(IDetailLayoutBuilder& DetailBuilder) override
    {
        // 1. 获取并重排分类
        IDetailCategoryBuilder& MainCategory =
            DetailBuilder.EditCategory("Main", LOCTEXT("Main", "Main Settings"),
                                        ECategoryPriority::Important);

        // 2. 隐藏不需要的属性
        DetailBuilder.HideProperty("InternalProperty");
        DetailBuilder.HideCategory("Advanced");

        // 3. 获取属性句柄
        TSharedRef<IPropertyHandle> NameHandle =
            DetailBuilder.GetProperty("DisplayName");
        TSharedRef<IPropertyHandle> ValueHandle =
            DetailBuilder.GetProperty("Value");

        // 4. 添加自定义行
        MainCategory.AddCustomRow(LOCTEXT("Header", "Custom Header"))
            .WholeRowContent()
            [
                SNew(STextBlock)
                    .Text(LOCTEXT("HeaderText", "== My Custom Section =="))
                    .Font(FCoreStyle::GetDefaultFontStyle("Bold", 14))
            ];

        // 5. 添加带自定义 Widget 的属性行
        MainCategory.AddProperty(NameHandle)
            .CustomWidget()
            .NameContent()
            [
                SNew(STextBlock).Text(LOCTEXT("Name", "Asset Name"))
            ]
            .ValueContent()
            .MaxDesiredWidth(300.0f)
            [
                SNew(SHorizontalBox)
                + SHorizontalBox::Slot()
                .FillWidth(1.0f)
                [
                    SNew(SEditableTextBox)
                        .Text(this, &FMyActorDetailCustomization::GetNameText)
                        .OnTextCommitted(this, &FMyActorDetailCustomization::OnNameCommitted)
                ]
                + SHorizontalBox::Slot()
                .AutoWidth()
                [
                    SNew(SButton)
                        .Text(LOCTEXT("Reset", "Reset"))
                        .OnClicked(this, &FMyActorDetailCustomization::OnResetClicked)
                ]
            ];

        // 6. 添加按钮行
        MainCategory.AddCustomRow(LOCTEXT("Actions", "Actions"))
            .ValueContent()
            [
                SNew(SButton)
                    .Text(LOCTEXT("Compile", "Compile Asset"))
                    .OnClicked(this, &FMyActorDetailCustomization::OnCompileClicked)
            ];
    }
};
```

## FDetailWidgetRow：属性行

```cpp
class FDetailWidgetRow
{
public:
    // 设置名称列内容
    FDetailWidgetDecl& NameContent();

    // 设置值列内容
    FDetailWidgetDecl& ValueContent();

    // 设置整行内容
    FDetailWidgetDecl& WholeRowContent();

    // 可见性控制
    FDetailWidgetRow& Visibility(TAttribute<EVisibility> InVisibility);

    // 过滤关键字
    FDetailWidgetRow& FilterString(const FText& InFilterString);
};
```

### Details Panel 行结构

```
+----------------------------------+
| Category: "Main Settings"        |
+----------------------------------+
| Name Column   | Value Column     |
+---------------+------------------+
| Display Name  | [EditableText]   |  <- PropertyRow
| Value         | [SpinBox: 42]    |  <- PropertyRow
|     == Custom Section ==         |  <- CustomRow (WholeRow)
| [Compile Asset]                  |  <- CustomRow with Button
+----------------------------------+
```

## IPropertyTypeCustomization：类型级别自定义

用于自定义特定结构体/类型在 Details Panel 中的显示：

```cpp
class IPropertyTypeCustomization
{
public:
    virtual ~IPropertyTypeCustomization() {}

    // 自定义表头行（折叠状态的显示）
    virtual void CustomizeHeader(
        TSharedRef<IPropertyHandle> PropertyHandle,
        FDetailWidgetRow& HeaderRow,
        IPropertyTypeCustomizationUtils& CustomizationUtils) = 0;

    // 自定义子属性（展开后的显示）
    virtual void CustomizeChildren(
        TSharedRef<IPropertyHandle> PropertyHandle,
        IDetailChildrenBuilder& ChildBuilder,
        IPropertyTypeCustomizationUtils& CustomizationUtils) = 0;
};
```

### 结构体自定义示例

```cpp
// 自定义结构体
USTRUCT(BlueprintType)
struct FMyRange
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    float MinValue;

    UPROPERTY(EditAnywhere)
    float MaxValue;
};

// 注册类型自定义
PropertyModule.RegisterCustomPropertyTypeLayout(
    FMyRange::StaticStruct()->GetFName(),
    FOnGetPropertyTypeCustomizationInstance::CreateStatic(
        &FMyRangeCustomization::MakeInstance));

// 实现
class FMyRangeCustomization : public IPropertyTypeCustomization
{
public:
    static TSharedRef<IPropertyTypeCustomization> MakeInstance()
    {
        return MakeShareable(new FMyRangeCustomization);
    }

    virtual void CustomizeHeader(
        TSharedRef<IPropertyHandle> PropertyHandle,
        FDetailWidgetRow& HeaderRow,
        IPropertyTypeCustomizationUtils& Utils) override
    {
        TSharedPtr<IPropertyHandle> MinHandle =
            PropertyHandle->GetChildHandle(GET_MEMBER_NAME_CHECKED(FMyRange, MinValue));
        TSharedPtr<IPropertyHandle> MaxHandle =
            PropertyHandle->GetChildHandle(GET_MEMBER_NAME_CHECKED(FMyRange, MaxValue));

        HeaderRow
            .NameContent()
            [
                PropertyHandle->CreatePropertyNameWidget()
            ]
            .ValueContent()
            .MinDesiredWidth(200.0f)
            [
                SNew(SHorizontalBox)
                + SHorizontalBox::Slot().FillWidth(1.0f)
                [
                    MinHandle->CreatePropertyValueWidget()
                ]
                + SHorizontalBox::Slot().AutoWidth().Padding(4, 0)
                [
                    SNew(STextBlock).Text(LOCTEXT("To", " ~ "))
                ]
                + SHorizontalBox::Slot().FillWidth(1.0f)
                [
                    MaxHandle->CreatePropertyValueWidget()
                ]
            ];
    }

    virtual void CustomizeChildren(
        TSharedRef<IPropertyHandle> PropertyHandle,
        IDetailChildrenBuilder& ChildBuilder,
        IPropertyTypeCustomizationUtils& Utils) override
    {
        // 不显示子属性（已在 Header 中显示）
    }
};
```

显示效果：
```
Before (默认):
  + My Range
      Min Value: [0.0]
      Max Value: [100.0]

After (自定义):
  My Range: [0.0] ~ [100.0]
```

## IPropertyHandle：属性句柄

```cpp
class IPropertyHandle
{
public:
    // 获取/设置值
    FPropertyAccess::Result GetValue(float& OutValue) const;
    FPropertyAccess::Result SetValue(float NewValue);

    // 子属性
    TSharedPtr<IPropertyHandle> GetChildHandle(FName ChildName) const;
    uint32 GetNumChildren() const;

    // 属性元数据
    FProperty* GetProperty() const;
    FText GetPropertyDisplayName() const;
    bool IsValidHandle() const;

    // 创建默认 Widget
    TSharedRef<SWidget> CreatePropertyNameWidget() const;
    TSharedRef<SWidget> CreatePropertyValueWidget() const;

    // 变化通知
    FSimpleDelegate& SetOnPropertyValueChanged(FSimpleDelegate Delegate);
};
```

## 注册与反注册

```cpp
// 模块启动时注册
void FMyModule::StartupModule()
{
    FPropertyEditorModule& PropertyModule =
        FModuleManager::LoadModuleChecked<FPropertyEditorModule>("PropertyEditor");

    // 对象级别自定义
    PropertyModule.RegisterCustomClassLayout(
        UMyActor::StaticClass()->GetFName(),
        FOnGetDetailCustomizationInstance::CreateStatic(&FMyDetailCustom::MakeInstance));

    // 类型级别自定义
    PropertyModule.RegisterCustomPropertyTypeLayout(
        FMyStruct::StaticStruct()->GetFName(),
        FOnGetPropertyTypeCustomizationInstance::CreateStatic(&FMyTypeCustom::MakeInstance));
}

// 模块关闭时反注册
void FMyModule::ShutdownModule()
{
    if (FModuleManager::Get().IsModuleLoaded("PropertyEditor"))
    {
        FPropertyEditorModule& PropertyModule =
            FModuleManager::GetModuleChecked<FPropertyEditorModule>("PropertyEditor");

        PropertyModule.UnregisterCustomClassLayout(UMyActor::StaticClass()->GetFName());
        PropertyModule.UnregisterCustomPropertyTypeLayout(FMyStruct::StaticStruct()->GetFName());
    }
}
```

## 小结

Details Panel 自定义提供了两个层次的扩展：

1. **IDetailCustomization**：对象级别，完全控制某个类在 Details Panel 中的布局（分类、行、Widget）
2. **IPropertyTypeCustomization**：类型级别，自定义某个结构体/类型在任何 Details Panel 中的显示
3. **IPropertyHandle**：属性句柄，提供类型安全的属性读写和 Widget 创建
4. **FDetailWidgetRow**：支持 NameContent/ValueContent/WholeRowContent 三种行布局
5. **注册/反注册**：通过 `FPropertyEditorModule` 的 Register/Unregister API 管理生命周期
