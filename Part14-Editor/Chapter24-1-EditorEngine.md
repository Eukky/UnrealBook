# 第24.1节 UEditorEngine 启动流程

## 源码位置

```
Engine/Source/Editor/UnrealEd/Classes/Editor/EditorEngine.h
Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp
Engine/Source/Editor/UnrealEd/Public/Editor.h
Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp
```

## 概述

`UEditorEngine` 是 UE5 编辑器的引擎核心，继承自 `UEngine`，在编辑器模式下替代 `UGameEngine` 作为全局引擎实例。它管理编辑器的初始化、Tick 循环、关卡加载、PIE（Play In Editor）启动等核心功能。全局指针 `GEditor` 指向当前的 `UEditorEngine` 实例。

## 类继承层次

```
UObject
  └── UEngine
        ├── UGameEngine           // 游戏运行时使用
        └── UEditorEngine         // 编辑器模式使用
              └── UUnrealEdEngine // 实际的编辑器引擎实现
```

## 全局访问

```cpp
// Editor.h
extern UNREALED_API class UEditorEngine* GEditor;
```

## 编辑器启动序列

编辑器的启动流程从 `FEngineLoop` 开始，经过多个阶段：

```
main() / WinMain()
  └── FEngineLoop::Init()
        ├── FEngineLoop::PreInit()
        │     ├── 加载核心模块 (Core, CoreUObject, Engine)
        │     ├── 创建 GConfig (配置系统)
        │     ├── 初始化 Slate 应用
        │     └── 创建渲染设备
        │
        ├── FEngineLoop::PreInitPreStartupScreen()
        │     └── 加载启动画面
        │
        ├── FEngineLoop::PreInitPostStartupScreen()
        │     ├── 加载 Editor 模块
        │     ├── UEditorEngine::InitEditor()
        │     │     ├── 初始化事务系统 (UTransactor)
        │     │     ├── 加载默认地图
        │     │     └── 注册编辑器委托
        │     └── 初始化编辑器子系统
        │
        └── FEngineLoop::Init()
              ├── GEditor->Init()
              │     ├── 创建编辑器世界 (UWorld)
              │     ├── 初始化编辑器模式 (FEditorModeTools)
              │     ├── 注册资产编辑器
              │     └── 加载用户布局设置
              └── 创建编辑器主窗口
```

## 编辑器模块启动顺序

编辑器由众多模块组成，按依赖关系有序加载：

```
Phase 1: 核心框架
  ├── UnrealEd          // 编辑器核心
  ├── PropertyEditor    // 属性面板
  ├── EditorStyle       // 编辑器样式
  └── EditorFramework   // 编辑器框架

Phase 2: 资产编辑器
  ├── MaterialEditor    // 材质编辑器
  ├── Cascade           // 粒子编辑器
  ├── PhAT              // 物理资产编辑器
  ├── Kismet            // 蓝图编辑器
  └── AnimationEditor   // 动画编辑器

Phase 3: 工具模块
  ├── LevelEditor       // 关卡编辑器
  ├── ContentBrowser    // 内容浏览器
  ├── WorldBrowser      // 世界浏览器
  ├── SceneOutliner     // 场景大纲
  └── DetailsPanel      // 细节面板

Phase 4: 插件和扩展
  └── 各种编辑器插件模块
```

## FMainFrameHandler

`FMainFrameHandler` 负责编辑器的主循环 Tick：

```cpp
// 编辑器 Tick 循环
FEngineLoop::Tick()
  ├── GEditor->Tick(DeltaTime)
  │     ├── 处理编辑器命令
  │     ├── 更新编辑器 Viewport
  │     ├── 更新编辑器子系统
  │     ├── Tick 事务系统
  │     └── 处理延迟操作
  ├── FSlateApplication::Get().Tick()
  │     └── 处理 UI 输入和渲染
  └── 处理平台消息
```

### UEditorEngine::Tick 核心逻辑

```cpp
void UEditorEngine::Tick(float DeltaSeconds, bool bIdleMode)
{
    // 1. 更新编辑器子系统
    for (auto& Subsystem : EditorSubsystems)
    {
        Subsystem->Tick(DeltaSeconds);
    }

    // 2. Tick 编辑器世界
    if (EditorWorld)
    {
        EditorWorld->Tick(LEVELTICK_ViewportsOnly, DeltaSeconds);
    }

    // 3. 处理自动保存
    if (AutosaveManager)
    {
        AutosaveManager->Tick(DeltaSeconds);
    }

    // 4. 处理 PIE 相关
    if (PlayWorld)
    {
        TickPIE(DeltaSeconds);
    }

    // 5. 广播 Tick 事件
    FEditorDelegates::Tick.Broadcast(DeltaSeconds);
}
```

## 编辑器主窗口创建

编辑器主窗口基于 Slate 框架构建：

```
SWindow (主窗口)
  └── SBorder
        └── SOverlay
              ├── SMainFrame
              │     ├── MenuBar (菜单栏)
              │     ├── ToolBar (工具栏)
              │     └── SDockingArea (可停靠区域)
              │           ├── SDockTab (Viewport)
              │           ├── SDockTab (Content Browser)
              │           ├── SDockTab (Details Panel)
              │           ├── SDockTab (World Outliner)
              │           └── SDockTab (Output Log)
              └── SStatusBar (状态栏)
```

## 核心委托

`UEditorEngine` 通过 `FEditorDelegates` 提供编辑器级别的事件：

```cpp
struct FEditorDelegates
{
    // 编辑器启动完成
    static FSimpleMulticastDelegate OnEditorInitialized;

    // 地图打开/关闭
    static FOnMapOpened OnMapOpened;
    static FSimpleMulticastDelegate OnMapClosed;

    // PIE 事件
    static FOnPIEEvent BeginPIE;
    static FOnPIEEvent EndPIE;

    // 资产事件
    static FOnAssetsPreDelete OnAssetsPreDelete;
    static FOnAssetsDeleted OnAssetsDeleted;

    // Tick
    static FOnEditorTick Tick;

    // 关卡 Actor 事件
    static FOnNewActorsDropped OnNewActorsDropped;
    static FOnEditCutActorsBegin OnEditCutActorsBegin;
};
```

## Play In Editor (PIE)

PIE 是编辑器中测试游戏的核心功能：

```cpp
// PIE 启动流程
GEditor->RequestPlaySession(RequestParams)
  ├── 创建 PIE World (复制编辑器 World)
  ├── 初始化 GameInstance
  ├── 创建 GameMode / PlayerController
  ├── 设置 PIE Viewport
  └── 开始游戏 Tick

// PIE 世界独立于编辑器世界运行
EditorWorld (编辑状态)  <->  PIEWorld (游戏状态)
  不可修改 <--------------------> 可运行游戏逻辑
```

## 编辑器子系统

```cpp
// UEditorEngine 管理的核心子系统
UEditorEngine
  ├── UTransBuffer (事务/撤销系统)
  ├── UAssetEditorSubsystem (资产编辑器管理)
  ├── ULayersSubsystem (层级管理)
  ├── UEditorActorSubsystem (Actor 操作工具)
  ├── FEditorModeTools (编辑模式管理)
  └── UAutoSaveManager (自动保存)
```

## UEditorEngine 核心方法

```cpp
class UEditorEngine : public UEngine
{
    // --- 地图操作 ---
    bool Map_Load(const TCHAR* Str, FOutputDevice& Ar);
    bool Map_Save(const TCHAR* Str, FOutputDevice& Ar);

    // --- Actor 操作 ---
    AActor* AddActor(ULevel* Level, UClass* Class, const FTransform& Transform);
    void SelectActor(AActor* Actor, bool bSelect, bool bNotify);
    void SelectNone(bool bNoteSelectionChange, bool bDeselectBSPSurfs);

    // --- PIE ---
    void RequestPlaySession(const FRequestPlaySessionParams& InRequestParams);
    void EndPlayMap();

    // --- 编辑器世界 ---
    UWorld* GetEditorWorldContext().World();

    // --- 事务 ---
    UTransactor* Trans;  // 撤销/重做系统

    // --- 选择 ---
    USelection* GetSelectedActors() const;
    USelection* GetSelectedComponents() const;
};
```

## 小结

`UEditorEngine` 是 UE5 编辑器的引擎核心：

1. **启动顺序**：从 `FEngineLoop::Init` 开始，依次加载核心模块、Editor 模块、工具模块
2. **Tick 循环**：在每帧 Tick 中更新编辑器子系统、Viewport、事务系统和 PIE
3. **主窗口**：基于 Slate 的 Dock 布局系统，支持标签页自由拖拽
4. **PIE 支持**：通过复制编辑器 World 创建独立的 PIE 运行环境
5. **全局事件**：`FEditorDelegates` 提供了丰富的编辑器生命周期回调
