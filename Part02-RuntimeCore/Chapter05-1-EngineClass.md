# 第5.1节 UEngine / UGameEngine / UEditorEngine 层级

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Engine/Engine.h`
> **辅助文件**：`GameEngine.h`、`EditorEngine.h`、`UnrealEngine.cpp`

## 5.1.1 概述

`UEngine` 是 Unreal Engine 运行时的核心单例对象，管理着整个引擎的初始化、主循环和关闭流程。它有两个主要子类：`UGameEngine`（用于独立游戏运行时）和 `UEditorEngine`（用于编辑器模式）。全局指针 `GEngine` 始终指向当前活跃的引擎实例。

## 5.1.2 继承层级

```
UObject
  └── UEngine                        // 引擎基类
        ├── UGameEngine              // 独立游戏 / 打包游戏
        └── UEditorEngine            // 编辑器模式
              └── UUnrealEdEngine    // Unreal编辑器具体实现
```

### 选择逻辑

```
程序启动
  │
  ├── 编辑器模式 (WITH_EDITOR && !命令行模式)
  │     GEngine = NewObject<UUnrealEdEngine>();
  │
  └── 游戏模式 (Standalone / 打包游戏 / 命令行)
        GEngine = NewObject<UGameEngine>();
```

## 5.1.3 UEngine 基类核心成员

```cpp
// Engine.h
class UEngine : public UObject, public FExec
{
public:
    // ============ 视口与渲染 ============
    /** 默认纹理、材质等全局资源引用 */
    UPROPERTY()
    UTexture2D* DefaultTexture;

    UPROPERTY()
    UMaterial* DefaultMaterial;

    UPROPERTY()
    UMaterial* WireframeMaterial;

    /** 当前帧率 */
    float CurrentFrameRate;

    // ============ 世界管理 ============
    /** 世界上下文列表（每个独立世界一个） */
    TIndirectArray<FWorldContext> WorldList;

    // ============ 字体与HUD ============
    UPROPERTY()
    UFont* TinyFont;

    UPROPERTY()
    UFont* SmallFont;

    UPROPERTY()
    UFont* MediumFont;

    UPROPERTY()
    UFont* LargeFont;

    // ============ 全局设置 ============
    /** 最大帧率 */
    UPROPERTY(Config)
    float MaxFPS;

    /** 固定帧率（0表示不使用固定帧率） */
    UPROPERTY(Config)
    float FixedFrameRate;

    /** 是否使用固定帧率 */
    UPROPERTY(Config)
    bool bUseFixedFrameRate;

    // ============ 关键方法 ============
    virtual void Init(IEngineLoop* InEngineLoop);
    virtual void Start();
    virtual void Tick(float DeltaSeconds, bool bIdleMode);
    virtual void PreExit();
    virtual void ShutdownAfterError();

    /** 获取世界上下文 */
    FWorldContext& GetWorldContextFromWorld(const UWorld* InWorld);
    FWorldContext& CreateNewWorldContext(EWorldType::Type WorldType);

    /** 浏览URL（切换关卡/地图） */
    virtual EBrowseReturnVal::Type Browse(FWorldContext& WorldContext,
        FURL URL, FString& Error);

    /** 加载地图 */
    virtual bool LoadMap(FWorldContext& WorldContext,
        FURL URL, class UPendingNetGame* Pending, FString& Error);
};

// 全局引擎指针
extern ENGINE_API UEngine* GEngine;
```

## 5.1.4 UGameEngine：游戏运行时

```cpp
// GameEngine.h
class UGameEngine : public UEngine
{
public:
    /** 游戏实例（跨关卡持久化） */
    UPROPERTY()
    UGameInstance* GameInstance;

    /** 游戏视口客户端 */
    UPROPERTY()
    UGameViewportClient* GameViewportClient;

    /** 游戏视口控件 */
    TSharedPtr<SViewport> GameViewportWidget;
    TSharedPtr<FSceneViewport> SceneViewport;

    // 覆盖的核心方法
    virtual void Init(IEngineLoop* InEngineLoop) override;
    virtual void Start() override;
    virtual void Tick(float DeltaSeconds, bool bIdleMode) override;
    virtual void PreExit() override;

    /** 创建游戏视口 */
    void CreateGameViewport(UGameViewportClient* Viewport);

    /** 切换地图 */
    bool HandleTravelCommand(const TCHAR* Cmd, FOutputDevice& Ar);
};
```

### UGameEngine::Init 流程

```
UGameEngine::Init()
│
├── Super::Init()                        // 基类初始化
│     ├── 加载全局默认资源（材质、纹理、字体）
│     └── 注册控制台命令
│
├── 创建 GameInstance
│     GameInstance = NewObject<UGameInstance>(this, GameInstanceClass);
│     GameInstance->InitializeStandalone();
│
├── 创建 FWorldContext
│     FWorldContext& Context = CreateNewWorldContext(EWorldType::Game);
│
├── 创建 UGameViewportClient
│     GameViewportClient = NewObject<UGameViewportClient>(this);
│     GameViewportClient->Init(Context, GameInstance);
│
└── 浏览初始地图
      Browse(Context, DefaultURL, Error);
```

## 5.1.5 UEditorEngine：编辑器模式

```cpp
// EditorEngine.h
class UEditorEngine : public UEngine
{
public:
    /** 编辑器世界 */
    UPROPERTY()
    UWorld* EditorWorld;

    /** PIE (Play In Editor) 实例列表 */
    TArray<FWorldContext*> WorldContextForPIE;

    /** 正在编辑的关卡 */
    UPROPERTY()
    ULevel* EditorLevel;

    /** 编辑器专用方法 */
    virtual void PlayInEditor(UWorld* InWorld, bool bInSimulateInEditor);
    virtual void EndPlayMap();
    virtual bool CanPlayInEditor() const;

    /** 编辑器Tick */
    virtual void Tick(float DeltaSeconds, bool bIdleMode) override;

    /** PIE相关 */
    int32 PlayInEditorSessionCount;
    bool bIsSimulatingInEditor;
};
```

## 5.1.6 GEngine 全局指针的设置时机

```
main() / WinMain()
  │
  └── FEngineLoop::PreInit()
        │
        ├── 加载引擎模块
        │
        ├── 确定引擎类
        │     UClass* EngineClass = WITH_EDITOR
        │         ? UUnrealEdEngine::StaticClass()
        │         : UGameEngine::StaticClass();
        │
        ├── 创建引擎实例
        │     GEngine = NewObject<UEngine>(GetTransientPackage(), EngineClass);
        │
        └── 初始化
              GEngine->ParseCommandline();
              GEngine->Init(this);  // this = FEngineLoop
```

## 5.1.7 FWorldContext：世界上下文

`UEngine` 通过 `FWorldContext` 管理多个独立的世界：

```cpp
struct FWorldContext
{
    /** 世界类型 */
    EWorldType::Type WorldType;

    /** 关联的世界 */
    TWeakObjectPtr<UWorld> World;

    /** 关联的 GameInstance */
    TWeakObjectPtr<UGameInstance> OwningGameInstance;

    /** 关联的 GameViewportClient */
    TWeakObjectPtr<UGameViewportClient> GameViewport;

    /** 旅行 URL */
    FURL LastURL;

    /** PIE实例ID（仅PIE模式） */
    int32 PIEInstance;
};
```

### 多World场景

```
编辑器模式下的 WorldList:
┌──────────────────────────────────────────────┐
│ WorldContext[0]: Type=Editor, World=EditorWorld │
│ WorldContext[1]: Type=PIE,   World=PIEWorld_0  │  ← PIE实例1
│ WorldContext[2]: Type=PIE,   World=PIEWorld_1  │  ← PIE实例2
└──────────────────────────────────────────────┘

独立游戏模式下:
┌──────────────────────────────────────────────┐
│ WorldContext[0]: Type=Game,  World=GameWorld  │  ← 唯一世界
└──────────────────────────────────────────────┘
```

## 5.1.8 引擎初始化时序总览

```
FEngineLoop::PreInit()
  ├── 低级系统初始化（内存、线程、文件系统）
  ├── 模块加载（Core, CoreUObject, Engine, ...）
  ├── GEngine 创建与初始化
  └── 资源预加载

FEngineLoop::Init()
  ├── GEngine->Start()                  // 触发首个地图加载
  ├── 广播 OnPostEngineInit 委托
  └── 各子系统完成初始化

FEngineLoop::Tick()  ← 每帧循环
  ├── GEngine->UpdateTimeAndHandleMaxTickRate()
  ├── GEngine->Tick(DeltaTime, bIdleMode)
  │     ├── 遍历所有 WorldContext
  │     ├── 更新每个 World
  │     └── 处理地图切换请求
  └── RHI 提交渲染命令

FEngineLoop::Exit()
  ├── GEngine->PreExit()
  ├── 模块卸载
  └── 低级系统关闭
```

## 5.1.9 常用 GEngine 全局访问模式

```cpp
// 检查是否在编辑器中运行
if (GEngine->IsEditor())
{
    // 编辑器特有逻辑
}

// 获取游戏视口
if (UGameViewportClient* Viewport = GEngine->GameViewport)
{
    FVector2D ViewportSize;
    Viewport->GetViewportSize(ViewportSize);
}

// 屏幕调试消息（常用调试工具）
if (GEngine)
{
    GEngine->AddOnScreenDebugMessage(-1, 5.0f, FColor::Yellow,
        TEXT("Hello Debug!"));
}

// 获取当前世界（通过WorldContext）
UWorld* World = GEngine->GetWorldFromContextObject(ContextObject);
```

## 5.1.10 小结

`UEngine` 是引擎运行时的中枢，`UGameEngine` 和 `UEditorEngine` 分别服务于游戏和编辑器两种模式。`GEngine` 全局指针提供了对引擎核心功能的访问入口，`FWorldContext` 管理多世界并存的场景。引擎的初始化、每帧更新和关闭都通过 `UEngine` 的虚函数体系统一调度。
