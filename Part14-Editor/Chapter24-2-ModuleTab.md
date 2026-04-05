# 第24.2节 编辑器模块加载与 Tab 管理

## 源码位置

```
Engine/Source/Runtime/Slate/Public/Framework/Docking/TabManager.h
Engine/Source/Runtime/Slate/Private/Framework/Docking/TabManager.cpp
Engine/Source/Runtime/Slate/Public/Framework/Docking/SDockTab.h
Engine/Source/Editor/UnrealEd/Public/Toolkits/AssetEditorToolkit.h
```

## 概述

UE5 编辑器的界面基于 Tab（标签页）和 Docking（停靠）系统构建。`FTabManager` 管理所有标签页的注册、创建和布局，`SDockTab` 是单个标签页的 Slate Widget。编辑器的模块化设计允许各个模块在启动时注册自己的标签页，形成灵活可定制的工作区。

## FGlobalTabmanager：全局 Tab 管理器

```cpp
// 全局 Tab 管理器单例
TSharedRef<FGlobalTabmanager> FGlobalTabmanager::Get();

// 注册全局 Tab
FGlobalTabmanager::Get()->RegisterNomadTabSpawner(
    TabID,
    FOnSpawnTab::CreateStatic(&SpawnMyTab))
    .SetDisplayName(LOCTEXT("MyTab", "My Tab"))
    .SetMenuType(ETabSpawnerMenuType::Enabled)
    .SetIcon(FSlateIcon(StyleSetName, "MyTab.Icon"));
```

### Tab 类型

```
+--------------------+------------------------------------------+
| Tab 类型           | 说明                                     |
+--------------------+------------------------------------------+
| NomadTab           | 独立标签，可在任何位置打开               |
|                    | (如 Output Log, Content Browser)         |
+--------------------+------------------------------------------+
| DocumentTab        | 文档标签，属于某个资产编辑器             |
|                    | (如蓝图图表、材质图表)                   |
+--------------------+------------------------------------------+
| MajorTab           | 主标签，代表一个完整的编辑器             |
|                    | (如 Level Editor, Blueprint Editor)      |
+--------------------+------------------------------------------+
```

## SDockTab：标签页 Widget

```cpp
class SDockTab : public SBorder
{
    // Tab 标识
    FTabId TabId;

    // Tab 标签（显示名称）
    FText TabLabel;

    // Tab 图标
    const FSlateBrush* TabIcon;

    // Tab 角色
    ETabRole TabRole;  // MajorTab / PanelTab / NomadTab / DocumentTab

    // 是否可关闭
    bool bCanEverClose;

    // 内容 Widget
    TSharedPtr<SWidget> Content;

    // Tab 关闭时的回调
    FOnTabClosed OnTabClosed;
    FCanCloseTab OnCanCloseTab;

    // 设置内容
    void SetContent(TSharedRef<SWidget> InContent);
};
```

## 编辑器 Tab 注册流程

编辑器模块在启动时通过 `StartupModule()` 注册自己的 Tab：

```cpp
// 典型的编辑器模块 Tab 注册
class FMyEditorModule : public IModuleInterface
{
public:
    virtual void StartupModule() override
    {
        // 注册 Tab Spawner
        FGlobalTabmanager::Get()->RegisterNomadTabSpawner(
            "MyEditorTab",
            FOnSpawnTab::CreateRaw(this, &FMyEditorModule::SpawnMyTab))
            .SetDisplayName(LOCTEXT("MyEditorTab", "My Editor"))
            .SetGroup(WorkspaceMenu::GetMenuStructure().GetToolsCategory())
            .SetIcon(FSlateIcon(FAppStyle::GetAppStyleSetName(), "LevelEditor.Tabs.Details"));
    }

    virtual void ShutdownModule() override
    {
        FGlobalTabmanager::Get()->UnregisterNomadTabSpawner("MyEditorTab");
    }

private:
    TSharedRef<SDockTab> SpawnMyTab(const FSpawnTabArgs& Args)
    {
        return SNew(SDockTab)
            .TabRole(ETabRole::NomadTab)
            [
                SNew(SMyEditorWidget)
            ];
    }
};
```

## 工作区布局（Workspace Layout）

编辑器布局定义了 Tab 的排列方式：

```cpp
// 定义布局
TSharedRef<FTabManager::FLayout> Layout = FTabManager::NewLayout("MyLayout_v1")
->AddArea
(
    FTabManager::NewPrimaryArea()
    ->SetOrientation(Orient_Vertical)
    ->Split
    (
        // 顶部：工具栏
        FTabManager::NewStack()
        ->AddTab("Toolbar", ETabState::OpenedTab)
    )
    ->Split
    (
        // 中间：水平分割
        FTabManager::NewSplitter()
        ->SetOrientation(Orient_Horizontal)
        ->SetSizeCoefficient(0.8f)
        ->Split
        (
            // 左侧：Viewport
            FTabManager::NewStack()
            ->SetSizeCoefficient(0.7f)
            ->AddTab("Viewport", ETabState::OpenedTab)
        )
        ->Split
        (
            // 右侧：垂直分割
            FTabManager::NewSplitter()
            ->SetOrientation(Orient_Vertical)
            ->SetSizeCoefficient(0.3f)
            ->Split
            (
                FTabManager::NewStack()
                ->AddTab("Details", ETabState::OpenedTab)
            )
            ->Split
            (
                FTabManager::NewStack()
                ->AddTab("WorldOutliner", ETabState::OpenedTab)
            )
        )
    )
    ->Split
    (
        // 底部：Content Browser
        FTabManager::NewStack()
        ->SetSizeCoefficient(0.3f)
        ->AddTab("ContentBrowser", ETabState::OpenedTab)
    )
);
```

### 布局结构示意

```
+--------------------------------------------+
|                 Toolbar                     |
+----------------------------+---------------+
|                            |   Details     |
|                            |   Panel       |
|        Viewport            +---------------+
|                            | World         |
|                            | Outliner      |
+----------------------------+---------------+
|           Content Browser                  |
+--------------------------------------------+
```

## FTabManager 核心 API

```cpp
class FTabManager : public TSharedFromThis<FTabManager>
{
public:
    // 注册 Tab Spawner
    FTabSpawnerEntry& RegisterTabSpawner(const FName TabId,
                                          const FOnSpawnTab& OnSpawnTab);
    void UnregisterTabSpawner(const FName TabId);

    // 查找/调用 Tab
    TSharedPtr<SDockTab> FindExistingLiveTab(FTabId TabId) const;
    TSharedPtr<SDockTab> TryInvokeTab(FTabId TabId);

    // 关闭 Tab
    void CloseTab(TSharedRef<SDockTab> TabToClose);

    // 布局管理
    void SetLayout(TSharedRef<FLayout> InLayout);
    TSharedRef<FLayout> GetLayout() const;

    // 恢复布局
    void RestoreFrom(const TSharedRef<FLayout>& Layout,
                      const TSharedPtr<SWindow>& OwnerWindow);

    // 保存/加载用户自定义布局
    FString PersistLayout() const;

    // 布局节点类型
    struct FLayout;     // 整体布局
    struct FArea;       // 区域（主区域/浮动窗口）
    struct FSplitter;   // 分割器
    struct FStack;      // Tab 栈（可包含多个 Tab）
};
```

## 布局持久化

编辑器布局可以保存和恢复：

```
保存路径: [Project]/Saved/Config/[Platform]/EditorLayout.ini

布局持久化流程:
  1. 用户拖拽 Tab 到新位置
  2. FTabManager 记录当前布局状态
  3. 编辑器关闭时序列化布局到 INI
  4. 下次启动时从 INI 恢复布局
```

## WorkspaceMenu：模块菜单注册

```cpp
// 在 Window 菜单中注册项目
namespace WorkspaceMenu
{
    TSharedRef<FWorkspaceItem> GetMenuStructure()
    {
        // 返回菜单层级结构
        // Window -> General -> Tools -> ...
    }
}

// 注册时绑定到菜单分组
FGlobalTabmanager::Get()->RegisterNomadTabSpawner(...)
    .SetGroup(WorkspaceMenu::GetMenuStructure().GetToolsCategory());
```

## 编辑器核心 Tab 列表

```
+------------------------------+-------------------+-------------------+
| Tab 名称                     | Tab ID            | 所属模块          |
+------------------------------+-------------------+-------------------+
| Level Viewport               | LevelEditorViewport| LevelEditor      |
| Content Browser              | ContentBrowser1    | ContentBrowser   |
| Details Panel                | LevelEditorDetails | LevelEditor      |
| World Outliner               | LevelEditorOutliner| LevelEditor      |
| Output Log                   | OutputLog          | OutputLog        |
| Message Log                  | MessageLog         | MessageLog       |
| Blueprint Editor             | BlueprintEditor    | Kismet           |
| Material Editor              | MaterialEditor     | MaterialEditor   |
+------------------------------+-------------------+-------------------+
```

## 小结

UE5 编辑器的模块和 Tab 管理系统提供了高度灵活的界面框架：

1. **FGlobalTabmanager**：全局单例管理所有 Tab 的注册和生命周期
2. **SDockTab**：支持拖拽、停靠、浮动的标签页 Widget
3. **布局系统**：通过 Area/Splitter/Stack 层级结构定义和持久化工作区布局
4. **模块化注册**：各编辑器模块在 `StartupModule` 中独立注册 Tab，实现松耦合
5. **菜单集成**：通过 WorkspaceMenu 将 Tab 注册到 Window 菜单中
