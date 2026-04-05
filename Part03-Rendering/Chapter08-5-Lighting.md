# 第8.5节 光照系统：直接光

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/LightRendering.h/cpp`

---

### 8.5.1 灯光收集与排序

**源文件**：`LightRendering.h/cpp`

```cpp
struct FSortedLightSetSceneInfo
{
    // 按类型排序的灯光列表
    TArray<FSortedLightSceneInfo> SortedLights;

    // 灯光类型范围索引
    int32 SimpleLightsEnd;        // 简单光（粒子等）结束位置
    int32 ClusteredSupportedEnd;  // 支持聚类的灯光结束
    int32 MegaLightsEnd;          // MegaLights 结束
    int32 UnbatchedLightStart;    // 非批量灯光开始
};
```

### 8.5.2 延迟光照 Pass

```
RenderLights()
│
├── 1. Simple Lights                    // 简单光（无阴影粒子光源）
│      └── 批量处理，低开销
│
├── 2. Directional Light                // 平行光（全屏 Pass）
│      ├── 全屏三角形绘制
│      ├── 读取 GBuffer 数据
│      ├── CSM / VSM 阴影采样
│      ├── 大气透射 (Atmospheric Transmittance)
│      └── 输出到 SceneColor（加法混合）
│
├── 3. Tiled/Clustered Local Lights     // 分块/聚类局部光
│      ├── 光照网格构建（PrepareForwardLightData）
│      ├── Frustum 分块剔除
│      └── 批量处理多个灯光
│
└── 4. Unbatched Local Lights           // 非批量局部光
       ├── 点光源 → 球体 Stencil Pass
       ├── 聚光灯 → 锥体 Stencil Pass
       ├── 逐光照读取 GBuffer
       └── 阴影采样 + 光照计算
```

### 8.5.3 灯光场景代理

```cpp
class FLightSceneProxy
{
    FLightSceneInfo* LightSceneInfo;    // 场景光照信息
    FLinearColor Color;                  // 光照颜色
    float Intensity;                     // 强度
    float AttenuationRadius;             // 衰减半径
    bool bCastShadows;                   // 是否投射阴影
    uint8 LightType;                     // 光源类型
    // ...
};
```

### 8.5.4 MegaLights（UE5.4+）

MegaLights 是 UE5 新增的大面积光源优化系统：
- 使用重要性采样（Importance Sampling）选择光照贡献最大的灯光
- 异步计算生成采样模式
- 与 Lumen 集成实现高质量多光源间接光照
