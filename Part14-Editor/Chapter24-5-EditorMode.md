# 第24.5节 Editor Mode：FEdMode 与 Viewport 交互

## 源码位置

```
Engine/Source/Editor/UnrealEd/Public/EdMode.h
Engine/Source/Editor/UnrealEd/Private/EdMode.cpp
Engine/Source/Editor/UnrealEd/Public/Tools/UEdMode.h
Engine/Source/Editor/UnrealEd/Public/EditorModeManager.h
Engine/Source/Editor/UnrealEd/Public/EditorModeRegistry.h
```

## 概述

Editor Mode（编辑模式）是 UE5 编辑器中用于扩展 Viewport 交互行为的机制。每种编辑模式可以拦截 Viewport 的鼠标、键盘输入，渲染自定义叠加层（Overlay），并提供专属的 Gizmo 和工具。内置的编辑模式包括默认选择模式、地形编辑模式、植被绘制模式等。

## FEdMode 基类（旧版）

```cpp
// EdMode.h
class FEdMode : public TSharedFromThis<FEdMode>,
                public FGCObject,
                public FEditorCommonDrawHelper,
                public FLegacyEdModeWidgetHelper
{
public:
    FEdMode();
    virtual ~FEdMode();

    // --- Viewport 输入处理 ---
    virtual bool MouseEnter(FEditorViewportClient* ViewportClient,
                             FViewport* Viewport, int32 x, int32 y);
    virtual bool MouseLeave(FEditorViewportClient* ViewportClient,
                             FViewport* Viewport);
    virtual bool MouseMove(FEditorViewportClient* ViewportClient,
                            FViewport* Viewport, int32 x, int32 y);
    virtual bool CapturedMouseMove(FEditorViewportClient* InViewportClient,
                                    FViewport* InViewport, int32 InMouseX, int32 InMouseY);
    virtual bool InputKey(FEditorViewportClient* ViewportClient,
                           FViewport* Viewport, FKey Key, EInputEvent Event);
    virtual bool InputAxis(FEditorViewportClient* InViewportClient,
                            FViewport* Viewport, int32 ControllerId,
                            FKey Key, float Delta, float DeltaTime);
    virtual bool InputDelta(FEditorViewportClient* InViewportClient,
                             FViewport* InViewport, FVector& InDrag,
                             FRotator& InRot, FVector& InScale);

    // --- 渲染 ---
    virtual void Render(const FSceneView* View, FViewport* Viewport, FPrimitiveDrawInterface* PDI);
    virtual void DrawHUD(FEditorViewportClient* ViewportClient,
                          FViewport* Viewport, const FSceneView* View, FCanvas* Canvas);

    // --- 模式生命周期 ---
    virtual void Enter();      // 进入模式
    virtual void Exit();       // 退出模式
    virtual void Tick(FEditorViewportClient* ViewportClient, float DeltaTime);

    // --- 选择 ---
    virtual bool Select(AActor* InActor, bool bInSelected);
    virtual bool IsSelectionAllowed(AActor* InActor, bool bInSelection) const;

    // --- 工具 ---
    virtual void SetCurrentTool(EModeTools InID);
    virtual FModeTool* GetCurrentTool();

    // --- 模式信息 ---
    FEditorModeID GetID() const { return Info.ID; }
    FEditorModeInfo Info;

protected:
    // 当前模式的工具列表
    TArray<FModeTool*> Tools;
    FModeTool* CurrentTool;

    // 所属的模式管理器
    FEditorModeTools* Owner;
};
```

## UEdMode 基类（UE5 新版）

UE5 推荐使用 `UEdMode`（基于 UObject），替代旧版 `FEdMode`：

```cpp
UCLASS(Abstract)
class UEdMode : public UObject
{
    GENERATED_BODY()

public:
    // 进入/退出
    virtual void Enter();
    virtual void Exit();

    // 输入处理
    virtual bool InputKey(FEditorViewportClient* ViewportClient,
                           FViewport* Viewport, FKey Key, EInputEvent Event);
    virtual bool MouseMove(FEditorViewportClient* ViewportClient,
                            FViewport* Viewport, int32 x, int32 y);

    // 渲染
    virtual void Render(const FSceneView* View, FViewport* Viewport,
                         FPrimitiveDrawInterface* PDI);

    // 工具管理
    virtual void CreateToolkit();
    virtual TSharedPtr<FModeToolkit> GetToolkit() { return Toolkit; }

    // 模式信息
    FEditorModeInfo Info;

protected:
    TSharedPtr<FModeToolkit> Toolkit;
};
```

## FModeTool：Viewport 工具

```cpp
class FModeTool
{
public:
    virtual FString GetName() const = 0;

    // 处理输入
    virtual bool InputKey(FEditorViewportClient* ViewportClient,
                           FViewport* Viewport, FKey Key, EInputEvent Event);
    virtual bool InputDelta(FEditorViewportClient* InViewportClient,
                             FViewport* InViewport, FVector& InDrag,
                             FRotator& InRot, FVector& InScale);

    // 渲染工具可视化
    virtual void Render(const FSceneView* View, FViewport* Viewport,
                         FPrimitiveDrawInterface* PDI);

    // Gizmo 支持
    virtual bool StartModify() { return false; }
    virtual bool EndModify() { return false; }
};
```

## Gizmo 交互

编辑模式可以自定义 Gizmo（操纵器）用于 Viewport 中的交互：

```
+------- Translation Gizmo --------+
|            Y (绿)                 |
|            |                      |
|            |                      |
|    X (红)--+--                    |
|           /                       |
|          / Z (蓝)                 |
+-----------------------------------+

交互流程:
  1. 鼠标悬停在 Gizmo 上 -> HitProxy 检测
  2. 鼠标按下 -> StartModify()
  3. 鼠标拖拽 -> InputDelta(InDrag, InRot, InScale)
  4. 鼠标释放 -> EndModify()
```

### HitProxy 系统

```cpp
// 用于 Viewport 中的点击检测
struct HEdModeHitProxy : public HHitProxy
{
    DECLARE_HIT_PROXY()
    HEdModeHitProxy(FEdMode* InEdMode) : EdMode(InEdMode) {}
    FEdMode* EdMode;
};

// 在 Render 中注册 HitProxy
void FMyEdMode::Render(const FSceneView* View, FViewport* Viewport,
                        FPrimitiveDrawInterface* PDI)
{
    PDI->SetHitProxy(new HEdModeHitProxy(this));
    // 绘制可点击的元素
    PDI->DrawLine(Start, End, Color, SDPG_Foreground);
    PDI->SetHitProxy(nullptr);
}
```

## 编辑模式注册

### 使用 FEditorModeRegistry

```cpp
// 注册自定义编辑模式
void FMyEditorModule::StartupModule()
{
    FEditorModeRegistry::Get().RegisterMode<FMyEdMode>(
        FMyEdMode::EM_MyMode,                        // 模式 ID
        LOCTEXT("MyModeName", "My Custom Mode"),     // 显示名
        FSlateIcon(StyleSetName, "MyMode.Icon"),     // 图标
        true,                                         // 是否默认可见
        500                                           // 排序优先级
    );
}

void FMyEditorModule::ShutdownModule()
{
    FEditorModeRegistry::Get().UnregisterMode(FMyEdMode::EM_MyMode);
}
```

### FEditorModeTools

管理当前活跃的编辑模式：

```cpp
class FEditorModeTools
{
public:
    // 激活/停用模式
    void ActivateMode(FEditorModeID InID, bool bToggle = true);
    void DeactivateMode(FEditorModeID InID);

    // 查询
    bool IsModeActive(FEditorModeID InID) const;
    FEdMode* GetActiveMode(FEditorModeID InID) const;
    TArray<FEdMode*> GetActiveModes() const;

    // 模式兼容性检查
    bool IsCompatibleWith(FEditorModeID InID) const;

    // 输入转发（转发到活跃模式）
    bool InputKey(FEditorViewportClient* Client, FViewport* Viewport,
                   FKey Key, EInputEvent Event);
};
```

## 自定义编辑模式完整示例

```cpp
class FMyEdMode : public FEdMode
{
public:
    static const FEditorModeID EM_MyMode;

    // 进入模式
    virtual void Enter() override
    {
        FEdMode::Enter();
        // 设置工具
        // 初始化状态
    }

    // 退出模式
    virtual void Exit() override
    {
        // 清理
        FEdMode::Exit();
    }

    // 处理输入
    virtual bool InputKey(FEditorViewportClient* ViewportClient,
                           FViewport* Viewport, FKey Key, EInputEvent Event) override
    {
        if (Key == EKeys::LeftMouseButton && Event == IE_Pressed)
        {
            // 在 Viewport 中点击时的自定义逻辑
            FHitResult HitResult;
            if (ViewportClient->GetHitResultAtScreenPosition(/* ... */, HitResult))
            {
                // 处理命中
                return true;  // 消费此输入
            }
        }
        return FEdMode::InputKey(ViewportClient, Viewport, Key, Event);
    }

    // 渲染叠加层
    virtual void Render(const FSceneView* View, FViewport* Viewport,
                         FPrimitiveDrawInterface* PDI) override
    {
        // 绘制自定义可视化
        PDI->DrawLine(FVector::ZeroVector, FVector(100, 0, 0),
                       FLinearColor::Red, SDPG_Foreground);

        // 绘制球体
        DrawWireSphere(PDI, Center, FLinearColor::Green, Radius, 32, SDPG_Foreground);
    }

    // HUD 叠加
    virtual void DrawHUD(FEditorViewportClient* ViewportClient,
                          FViewport* Viewport, const FSceneView* View,
                          FCanvas* Canvas) override
    {
        // 在 Viewport 上绘制 2D 文本/图形
        FCanvasTextItem TextItem(FVector2D(10, 10),
            LOCTEXT("MyMode", "My Custom Mode Active"),
            GEngine->GetSmallFont(), FLinearColor::White);
        Canvas->DrawItem(TextItem);
    }
};

const FEditorModeID FMyEdMode::EM_MyMode = TEXT("EM_MyMode");
```

## 小结

Editor Mode 系统提供了完整的 Viewport 交互扩展框架：

1. **FEdMode/UEdMode**：编辑模式基类，拦截 Viewport 输入和渲染
2. **FModeTool**：模式内的工具，处理拖拽和 Gizmo 交互
3. **HitProxy**：Viewport 中的点击检测机制
4. **FEditorModeTools**：管理活跃模式，支持多模式共存（兼容性）
5. **FEditorModeRegistry**：全局注册自定义模式
6. **Render/DrawHUD**：3D 场景叠加和 2D HUD 渲染支持
