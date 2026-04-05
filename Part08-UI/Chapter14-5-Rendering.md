# 第14.5节 渲染流程

> **源码路径**：
> - `Engine/Source/Runtime/SlateCore/Public/Rendering/DrawElements.h`
> - `Engine/Source/Runtime/SlateCore/Public/Rendering/ElementBatcher.h`
> - `Engine/Source/Runtime/SlateCore/Public/Rendering/SlateRenderer.h`
> - `Engine/Source/Runtime/SlateCore/Public/Rendering/SlateRenderBatch.h`
> - `Engine/Source/Runtime/SlateRHIRenderer/` — RHI 渲染器实现

## 14.5.1 渲染管线总览

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────┐
│  SWidget     │    │ FSlateWindow │    │ FSlateElement│    │ GPU      │
│  ::OnPaint() │ →  │ ElementList  │ →  │ Batcher      │ →  │ Submit   │
│  生成绘制元素 │    │ 收集元素      │    │ 合批处理      │    │ DrawCall │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────┘

详细流程:
FSlateApplication::Tick()
  └── DrawWindows()
      └── PrivateDrawWindows()
          ├── DrawWindowAndChildren()
          │   └── Window->Paint()             ← 递归遍历 Widget 树
          │       └── OnPaint()               ← 各 Widget 生成 FSlateDrawElement
          │           → FSlateWindowElementList.AddItem()
          │
          ├── FSlateRenderer::DrawWindows()   ← 提交渲染
          │   └── ElementBatcher.AddElements()
          │       → 合并相同材质/纹理的元素为 FSlateRenderBatch
          │
          └── RHI DrawCall                     ← GPU 执行
```

## 14.5.2 FSlateDrawElement

`FSlateDrawElement` 是 Slate 渲染的基本单元，由 Widget 的 `OnPaint()` 生成：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Rendering/DrawElementCoreTypes.h
class FSlateDrawElement
{
    // 绘制类型
    EElementType ElementType;  // Box, Text, Line, Spline, ...

    // 变换
    FSlateRenderTransform RenderTransform;
    FVector2D Position;
    FVector2D LocalSize;

    // 裁剪
    FClipStateHandle ClipStateHandle;

    // 层级
    int32 LayerId;
    uint8 SceneIndex;

    // Payload (联合体，根据 ElementType 选择)
    // - FSlateBoxPayload     → 纹理 + 着色
    // - FSlateTextPayload    → 字体 + 文本
    // - FSlateLinePayload    → 线段顶点
    // ...
};
```

### 常见绘制元素工厂方法

```cpp
// 绘制一个矩形区域（带纹理/颜色）
FSlateDrawElement::MakeBox(
    OutDrawElements,          // FSlateWindowElementList&
    LayerId,                  // int32
    AllottedGeometry.ToPaintGeometry(), // FPaintGeometry
    Brush,                    // const FSlateBrush*
    DrawEffects,              // ESlateDrawEffect
    Tint                      // FLinearColor
);

// 绘制文本
FSlateDrawElement::MakeText(
    OutDrawElements, LayerId,
    PaintGeometry,
    Text,                     // FString
    FontInfo,                 // FSlateFontInfo
    DrawEffects,
    TextColor
);

// 绘制线段
FSlateDrawElement::MakeLines(
    OutDrawElements, LayerId,
    PaintGeometry,
    Points,                   // TArray<FVector2D>
    DrawEffects,
    Tint,
    bAntialias,
    Thickness
);
```

## 14.5.3 FSlateWindowElementList

每个窗口对应一个 `FSlateWindowElementList`，收集该窗口所有 Widget 产生的绘制元素：

```cpp
class FSlateWindowElementList
{
    TSharedPtr<SWindow> PaintWindow;

    // 绘制元素按层存储
    FSlateDrawElementMap DrawElements;

    // 延迟绘制层（用于弹出菜单等）
    TArray<FSlateDrawLayerHandle> DrawLayers;

    // 缓存数据（用于 Invalidation 优化）
    FSlateCachedElementData* CachedElementData;
};
```

## 14.5.4 FSlateElementBatcher — 批处理

Batcher 将大量 `FSlateDrawElement` 合并为更少的 `FSlateRenderBatch`，减少 GPU DrawCall：

```cpp
// Engine/Source/Runtime/SlateCore/Public/Rendering/ElementBatcher.h
class FSlateElementBatch
{
    struct FBatchKey
    {
        const FShaderParams ShaderParams;
        const ESlateBatchDrawFlag DrawFlags;
        const ESlateShader ShaderType;           // Default, Font, LineSegment...
        const ESlateDrawPrimitive DrawPrimitiveType; // TriangleList, LineList
        const ESlateDrawEffect DrawEffects;
        const FClipStateHandle ClipStateHandle;  // 裁剪状态
        int8 SceneIndex;
    };

    const FSlateShaderResource* ShaderResource;  // 纹理资源
    FBatchKey BatchKey;
};
```

### 合批条件

两个 `FSlateDrawElement` 可以合入同一 Batch 的条件：

```
┌────────────────────────────────────────────┐
│  合批条件（全部满足才合批）                   │
├────────────────────────────────────────────┤
│ 1. 相同的 ShaderResource（纹理）            │
│ 2. 相同的 ShaderType（着色器类型）           │
│ 3. 相同的 DrawPrimitiveType                 │
│ 4. 相同的 DrawEffects                       │
│ 5. 相同的 DrawFlags                         │
│ 6. 相同的 ClipState（裁剪状态）              │
│ 7. 相同的 SceneIndex                        │
│ 8. Layer 相邻（不能跨 Layer 合批）           │
└────────────────────────────────────────────┘
```

## 14.5.5 FSlateRenderBatch

合批后的最终渲染单元：

```cpp
struct FSlateRenderBatch
{
    const FSlateShaderResource* ShaderResource;
    ESlateShader ShaderType;
    ESlateDrawPrimitive DrawPrimitiveType;
    ESlateDrawEffect DrawEffects;
    ESlateBatchDrawFlag DrawFlags;
    FShaderParams ShaderParams;

    // 顶点/索引范围
    uint32 VertexOffset;
    uint32 NumVertices;
    uint32 IndexOffset;
    uint32 NumIndices;

    // 裁剪
    FSlateClippingState* ClippingState;
    int8 SceneIndex;
    int32 LayerId;
};
```

## 14.5.6 FSlateRenderer 抽象层

```cpp
// Engine/Source/Runtime/SlateCore/Public/Rendering/SlateRenderer.h
class FSlateRenderer
{
public:
    virtual void DrawWindows(FSlateDrawBuffer& DrawBuffer) = 0;

    // 纹理管理
    virtual FSlateResourceHandle GetResourceHandle(const FSlateBrush& Brush) = 0;
    virtual FSlateUpdatableTexture* CreateUpdatableTexture(uint32 Width, uint32 Height) = 0;

    // 字体服务
    TSharedPtr<FSlateFontServices> GetFontServices();

    // 视口管理
    virtual void CreateViewport(const TSharedRef<SWindow> Window) = 0;
    virtual void RequestResize(const TSharedPtr<SWindow> Window, uint32 W, uint32 H) = 0;
};
```

### FSlateRHIRenderer

UE5 默认的 Slate 渲染器，使用 RHI（Rendering Hardware Interface）：

```
FSlateRHIRenderer
    │
    ├── FSlateRHIResourceManager    → 管理纹理 Atlas、字体 Atlas
    │   ├── TextureAtlases          → 小纹理合并到大 Atlas
    │   └── FontAtlases             → 字体字形缓存
    │
    ├── FSlateRHIRenderingPolicy    → 生成 RHI 顶点/索引缓冲
    │   ├── VertexBuffer            → FSlateVertex (Pos, UV, Color, ...)
    │   └── IndexBuffer
    │
    └── DrawWindow_RenderThread()   → 在渲染线程执行
        ├── SetRenderTarget          → 设置渲染目标
        ├── SetViewport              → 设置视口
        ├── For each RenderBatch:
        │   ├── BindShader           → 绑定 Slate Shader
        │   ├── BindTexture          → 绑定纹理资源
        │   ├── SetClipRect          → 设置裁剪矩形
        │   └── DrawPrimitive        → 提交 DrawCall
        └── Present
```

## 14.5.7 Shader 类型

```cpp
enum class ESlateShader : uint8
{
    Default,             // 标准纹理采样 + 着色
    Border,              // 九宫格边框
    GrayscaleFont,       // 灰度字体（SDF/Bitmap）
    ColorFont,           // 彩色字体
    LineSegment,         // 线段（抗锯齿）
    PostProcess,         // 后处理效果
    RoundedBox,          // 圆角矩形
    Custom,              // 自定义材质
};
```

## 14.5.8 Invalidation 与缓存渲染

UE5 的 Slate Invalidation 系统避免每帧重新 Paint 整棵树：

```
┌─────────────────────────────────────────────┐
│     FSlateInvalidationRoot                   │
│                                              │
│  ┌── FWidgetProxy 列表 ──────────────────┐  │
│  │  [Widget0: Clean]                      │  │
│  │  [Widget1: Dirty(Paint)]  ← 需要重绘   │  │
│  │  [Widget2: Clean]                      │  │
│  │  [Widget3: Dirty(Layout)] ← 需要重排   │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  只有 Dirty 的 Widget 才重新处理              │
│  其余使用 FSlateCachedElementList 缓存       │
└─────────────────────────────────────────────┘
```

```cpp
// 缓存的绘制元素
struct FSlateCachedElementList
{
    const SWidget* OwningWidget;
    FSlateDrawElementMap DrawElements;     // 缓存的绘制元素
    FSlateCachedFastPathRenderingData* CachedRenderingData; // 缓存的顶点/索引
};
```

## 14.5.9 性能统计

Slate 提供了丰富的性能计数器：

```cpp
STAT_SlateTotalWidgetsPerFrame    // 每帧 Widget 总数
STAT_SlateNumPaintedWidgets       // 实际 Paint 的 Widget 数
STAT_SlateNumTickedWidgets        // Tick 的 Widget 数
STAT_SlateElements                // 绘制元素总数
STAT_SlateElements_Box            // Box 元素数
STAT_SlateElements_Text           // 文本元素数
STAT_SlateAddElements             // 添加元素耗时
STAT_SlateInvalidation_RecachedElements  // 重缓存的元素数
```

通过控制台命令 `stat slate` 可以查看这些统计数据，帮助优化 UI 性能。
