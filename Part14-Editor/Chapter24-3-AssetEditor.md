# 第24.3节 FAssetEditorToolkit 自定义资产编辑器

## 源码位置

```
Engine/Source/Editor/UnrealEd/Public/Toolkits/AssetEditorToolkit.h
Engine/Source/Editor/UnrealEd/Private/Toolkits/AssetEditorToolkit.cpp
Engine/Source/Editor/UnrealEd/Public/Toolkits/IToolkitHost.h
Engine/Source/Editor/UnrealEd/Public/Toolkits/BaseAssetToolkit.h
Engine/Source/Editor/UnrealEd/Public/Subsystems/AssetEditorSubsystem.h
```

## 概述

`FAssetEditorToolkit` 是 UE5 中自定义资产编辑器的基类。当双击一个自定义资产时，编辑器会创建对应的 Toolkit 实例来编辑该资产。Toolkit 管理编辑器的 Tab 布局、菜单栏、工具栏和内容区域。

## 类继承层次

```
IToolkit (接口)
  └── FBaseToolkit
        └── FAssetEditorToolkit
              ├── FWorkflowCentricApplication (工作流编辑器)
              │     └── FBlueprintEditor
              ├── FBaseAssetToolkit (UE5 新基类)
              │     └── 自定义编辑器
              └── 各种内置编辑器
                    ├── FMaterialEditor
                    ├── FStaticMeshEditor
                    └── ...
```

## FAssetEditorToolkit 核心接口

```cpp
class FAssetEditorToolkit : public FBaseToolkit,
                             public IAssetEditorInstance,
                             public FGCObject
{
public:
    // --- 初始化 ---
    virtual void InitAssetEditor(
        const EToolkitMode::Type Mode,              // Standalone 或 WorldCentric
        const TSharedPtr<IToolkitHost>& InitToolkitHost,
        const FName AppIdentifier,
        const TSharedRef<FTabManager::FLayout>& StandaloneDefaultLayout,
        const bool bCreateDefaultStandaloneMenu,
        const bool bCreateDefaultToolbar,
        const TArray<UObject*>& ObjectsToEdit);

    // --- 菜单/工具栏扩展 ---
    virtual void ExtendMenu();
    virtual void ExtendToolbar();
    virtual void FillDefaultFileMenuCommands(FMenuBuilder& MenuBuilder);

    // --- Tab 管理 ---
    virtual void RegisterTabSpawners(const TSharedRef<FTabManager>& TabManager) override;
    virtual void UnregisterTabSpawners(const TSharedRef<FTabManager>& TabManager) override;

    // --- 获取编辑对象 ---
    const TArray<UObject*>* GetObjectsCurrentlyBeingEdited() const;

    // --- 编辑器名称 ---
    virtual FText GetBaseToolkitName() const override;
    virtual FText GetToolkitName() const override;
    virtual FText GetToolkitToolTipText() const override;
};
```

## 自定义资产编辑器完整示例

### 步骤 1：定义自定义资产

```cpp
// MyCustomAsset.h
UCLASS(BlueprintType)
class UMyCustomAsset : public UObject
{
    GENERATED_BODY()
public:
    UPROPERTY(EditAnywhere, Category = "My Asset")
    FString AssetName;

    UPROPERTY(EditAnywhere, Category = "My Asset")
    int32 Value;
};
```

### 步骤 2：创建编辑器 Toolkit

```cpp
// MyCustomAssetEditor.h
class FMyCustomAssetEditor : public FAssetEditorToolkit
{
public:
    void InitEditor(const EToolkitMode::Type Mode,
                     const TSharedPtr<IToolkitHost>& InitToolkitHost,
                     UMyCustomAsset* InAsset);

    // --- FAssetEditorToolkit 重写 ---
    virtual FName GetToolkitFName() const override { return "MyCustomAssetEditor"; }
    virtual FText GetBaseToolkitName() const override
    { return LOCTEXT("AppLabel", "My Custom Asset Editor"); }
    virtual FText GetToolkitName() const override;
    virtual FLinearColor GetWorldCentricTabColorScale() const override
    { return FLinearColor(0.3f, 0.2f, 0.5f, 0.5f); }
    virtual FString GetWorldCentricTabPrefix() const override { return "MyAsset"; }

    // Tab 注册
    virtual void RegisterTabSpawners(const TSharedRef<FTabManager>& TabManager) override;
    virtual void UnregisterTabSpawners(const TSharedRef<FTabManager>& TabManager) override;

private:
    // Tab 创建函数
    TSharedRef<SDockTab> SpawnPropertiesTab(const FSpawnTabArgs& Args);
    TSharedRef<SDockTab> SpawnPreviewTab(const FSpawnTabArgs& Args);

    UMyCustomAsset* EditingAsset;

    // Tab ID
    static const FName PropertiesTabId;
    static const FName PreviewTabId;
};
```

### 步骤 3：实现 Toolkit

```cpp
// MyCustomAssetEditor.cpp
const FName FMyCustomAssetEditor::PropertiesTabId("Properties");
const FName FMyCustomAssetEditor::PreviewTabId("Preview");

void FMyCustomAssetEditor::InitEditor(
    const EToolkitMode::Type Mode,
    const TSharedPtr<IToolkitHost>& InitToolkitHost,
    UMyCustomAsset* InAsset)
{
    EditingAsset = InAsset;

    // 定义默认布局
    const TSharedRef<FTabManager::FLayout> StandaloneDefaultLayout =
        FTabManager::NewLayout("MyAssetEditor_Layout_v1")
        ->AddArea
        (
            FTabManager::NewPrimaryArea()
            ->SetOrientation(Orient_Horizontal)
            ->Split
            (
                FTabManager::NewStack()
                ->SetSizeCoefficient(0.6f)
                ->AddTab(PreviewTabId, ETabState::OpenedTab)
            )
            ->Split
            (
                FTabManager::NewStack()
                ->SetSizeCoefficient(0.4f)
                ->AddTab(PropertiesTabId, ETabState::OpenedTab)
            )
        );

    // 初始化
    InitAssetEditor(Mode, InitToolkitHost,
        FName("MyCustomAssetEditorApp"),
        StandaloneDefaultLayout,
        true,   // 创建默认菜单
        true,   // 创建默认工具栏
        InAsset);
}

void FMyCustomAssetEditor::RegisterTabSpawners(
    const TSharedRef<FTabManager>& InTabManager)
{
    FAssetEditorToolkit::RegisterTabSpawners(InTabManager);

    WorkspaceMenuCategory = InTabManager->AddLocalWorkspaceMenuCategory(
        LOCTEXT("WorkspaceMenu", "My Asset Editor"));

    InTabManager->RegisterTabSpawner(PropertiesTabId,
        FOnSpawnTab::CreateSP(this, &FMyCustomAssetEditor::SpawnPropertiesTab))
        .SetDisplayName(LOCTEXT("PropertiesTab", "Properties"))
        .SetGroup(WorkspaceMenuCategory.ToSharedRef());

    InTabManager->RegisterTabSpawner(PreviewTabId,
        FOnSpawnTab::CreateSP(this, &FMyCustomAssetEditor::SpawnPreviewTab))
        .SetDisplayName(LOCTEXT("PreviewTab", "Preview"))
        .SetGroup(WorkspaceMenuCategory.ToSharedRef());
}

TSharedRef<SDockTab> FMyCustomAssetEditor::SpawnPropertiesTab(const FSpawnTabArgs& Args)
{
    FPropertyEditorModule& PropertyEditorModule =
        FModuleManager::GetModuleChecked<FPropertyEditorModule>("PropertyEditor");

    FDetailsViewArgs DetailsViewArgs;
    DetailsViewArgs.bHideSelectionTip = true;

    TSharedRef<IDetailsView> DetailsView = PropertyEditorModule.CreateDetailView(DetailsViewArgs);
    DetailsView->SetObject(EditingAsset);

    return SNew(SDockTab)
        .TabRole(ETabRole::PanelTab)
        [
            DetailsView
        ];
}
```

### 步骤 4：注册资产编辑器动作

```cpp
// MyCustomAssetActions.h
class FMyCustomAssetActions : public FAssetTypeActions_Base
{
public:
    virtual FText GetName() const override
    { return LOCTEXT("AssetName", "My Custom Asset"); }
    virtual FColor GetTypeColor() const override { return FColor(200, 100, 50); }
    virtual UClass* GetSupportedClass() const override { return UMyCustomAsset::StaticClass(); }
    virtual uint32 GetCategories() override { return EAssetTypeCategories::Misc; }

    // 双击打开编辑器
    virtual void OpenAssetEditor(const TArray<UObject*>& InObjects,
                                  TSharedPtr<IToolkitHost> EditWithinLevelEditor) override
    {
        for (UObject* Obj : InObjects)
        {
            if (UMyCustomAsset* Asset = Cast<UMyCustomAsset>(Obj))
            {
                TSharedRef<FMyCustomAssetEditor> Editor(new FMyCustomAssetEditor());
                Editor->InitEditor(
                    EditWithinLevelEditor.IsValid()
                        ? EToolkitMode::WorldCentric
                        : EToolkitMode::Standalone,
                    EditWithinLevelEditor,
                    Asset);
            }
        }
    }
};
```

## 工具栏扩展

```cpp
void FMyCustomAssetEditor::ExtendToolbar()
{
    TSharedPtr<FExtender> ToolbarExtender = MakeShareable(new FExtender);

    ToolbarExtender->AddToolBarExtension(
        "Asset",                        // 扩展点名称
        EExtensionHook::After,          // 在此点之后
        GetToolkitCommands(),           // 命令列表
        FToolBarExtensionDelegate::CreateLambda(
            [](FToolBarBuilder& ToolbarBuilder)
            {
                ToolbarBuilder.AddToolBarButton(
                    FMyCommands::Get().CompileAction,
                    NAME_None,
                    LOCTEXT("Compile", "Compile"),
                    LOCTEXT("CompileTooltip", "Compile this asset"),
                    FSlateIcon(FAppStyle::GetAppStyleSetName(), "PlayWorld.PlayInViewport"));
            }
        )
    );

    AddToolbarExtender(ToolbarExtender);
}
```

## 编辑器布局示意

```
+---------------------------------------------------+
| [File] [Edit] [Window] [Help]        My Asset Ed  |
+---------------------------------------------------+
| [Compile] [Save] [Browse]  <- 工具栏              |
+----------------------------+----------------------+
|                            |                      |
|    Preview Area            |   Properties Panel   |
|    (自定义视觉预览)        |   (Details View)     |
|                            |                      |
|                            |   AssetName: "Foo"   |
|                            |   Value: 42          |
|                            |                      |
+----------------------------+----------------------+
```

## 小结

`FAssetEditorToolkit` 提供了创建自定义资产编辑器的完整框架：

1. **Toolkit 基类**：管理编辑器生命周期、Tab 布局、菜单和工具栏
2. **Tab 注册**：通过 `RegisterTabSpawners` 注册自定义面板
3. **布局定义**：使用 `FTabManager::FLayout` 描述 Tab 的排列方式
4. **工具栏扩展**：通过 `FExtender` 在工具栏中添加自定义按钮
5. **资产关联**：通过 `FAssetTypeActions` 将资产类型与编辑器绑定
