# 第8.3节 Mesh Drawing Pipeline：FMeshPassProcessor

> **源码路径**：`Engine/Source/Runtime/Renderer/Public/MeshPassProcessor.h/cpp/inl`、`Engine/Source/Runtime/Renderer/Private/MeshDrawCommands.h/cpp`

---

### 8.3.1 整体架构

**核心源文件**：
| 文件 | 职责 |
|------|------|
| `MeshPassProcessor.h/cpp/inl` | `FMeshPassProcessor` 基类与 Pass 处理逻辑 |
| `MeshDrawCommands.h/cpp` | `FMeshDrawCommand` 定义与缓存 |

UE5 的 Mesh 绘制管线围绕 **FMeshPassProcessor** 与 **FMeshDrawCommand** 构建。核心思想是将场景代理（SceneProxy）提交的 FMeshBatch 转换为可缓存的绘制命令。

```
┌─────────────────┐    ┌────────────────────┐    ┌──────────────────┐
│  FPrimitiveScene│    │  FMeshPassProcessor │    │  FMeshDrawCommand │
│  Proxy          │───▶│                    │───▶│                  │
│                 │    │  • 材质编译         │    │  • PSO 状态       │
│  提交 FMeshBatch│    │  • Shader 绑定      │    │  • Shader 绑定    │
│                 │    │  • 排序 Key 生成    │    │  • Draw 参数      │
└─────────────────┘    └────────────────────┘    └──────────────────┘
                                                         │
                                                         ▼ 缓存
                                                  ┌──────────────┐
                                                  │ 帧间复用     │
                                                  │ (若 Primitive│
                                                  │  未变化)     │
                                                  └──────────────┘
```

### 8.3.2 EMeshPass 枚举

```cpp
enum class EMeshPass : uint8
{
    DepthPass,                    // 深度预 Pass
    BasePass,                     // Base Pass（GBuffer）
    SkyPass,                      // 天空 Pass
    SingleLayerWaterPass,         // 单层水体
    SingleLayerWaterDepthPrepass, // 水体深度预 Pass
    CSMShadowDepth,              // 级联阴影深度
    VSMShadowDepth,              // 虚拟阴影图深度
    Distortion,                  // 扰动
    Velocity,                    // 速度
    TranslucencyStandard,        // 标准半透明
    TranslucencyAfterDOF,        // DOF 后半透明
    TranslucencyAfterMotionBlur, // 运动模糊后半透明
    LumenCardCapture,            // Lumen Card 采集
    NaniteMeshPass,              // Nanite
    CustomDepth,                 // 自定义深度
    MeshDecal_DBuffer,           // DBuffer 网格贴花
    // ... 更多 Pass
};
```

### 8.3.3 FMeshDrawCommand 结构

```cpp
struct FMeshDrawCommand
{
    // Pipeline State
    FGraphicsMinimalPipelineStateInitializer CachedPipelineId;

    // Shader Bindings
    FMeshDrawShaderBindings ShaderBindings;

    // Vertex/Index Buffer
    FVertexInputStream VertexStreams[MaxVertexStreams];
    FRHIBuffer* IndexBuffer;

    // Draw Parameters
    uint32 FirstIndex;
    uint32 NumPrimitives;
    uint32 NumInstances;
    // ...
};
```

**FMeshDrawCommand 缓存机制**：
- 当 Primitive 的几何数据、材质和变换均未发生变化时，FMeshDrawCommand 可跨帧复用
- 缓存存储在 `FScene::CachedMeshDrawCommandStateBuckets` 中
- 大幅减少每帧 CPU 开销（避免重复的材质编译与 Shader 绑定）

### 8.3.4 各 Pass 的 MeshPassProcessor

| Pass | Processor 类 | 职责 |
|------|-------------|------|
| Depth | `FDepthPassMeshProcessor` | 深度预 Pass |
| Base | `FBasePassMeshProcessor` | GBuffer 输出 |
| Shadow | `FShadowDepthPassMeshProcessor` | 阴影深度 |
| Velocity | `FVelocityMeshProcessor` | 运动向量 |
| Translucency | `FTranslucencyPassMeshProcessor` | 半透明 |
| Custom Depth | `FCustomDepthPassMeshProcessor` | 自定义深度 |
