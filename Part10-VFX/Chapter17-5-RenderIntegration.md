# 第17.5节 与渲染管线的集成

> **源码路径**：
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraRenderer.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraRendererSprites.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraRendererMeshes.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraRendererRibbons.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraRendererProperties.h`
> - `Engine/Plugins/FX/Niagara/Source/NiagaraVertexFactories/Public/`

## 17.5.1 概述

Niagara 的渲染集成分为两个层级：**渲染属性**（资产端配置）和**渲染器**（运行时执行）。

```
┌──────────────────────────────────────────────────────┐
│              Niagara 渲染架构                          │
│                                                       │
│  资产端 (UNiagaraRendererProperties)                  │
│  ├── UNiagaraSpriteRendererProperties    (精灵)       │
│  ├── UNiagaraMeshRendererProperties      (网格)       │
│  ├── UNiagaraRibbonRendererProperties    (条带)       │
│  ├── UNiagaraLightRendererProperties     (光源)       │
│  ├── UNiagaraComponentRendererProperties (组件)       │
│  ├── UNiagaraDecalRendererProperties     (贴花)       │
│  └── UNiagaraVolumeRendererProperties    (体积)       │
│                                                       │
│  运行时 (FNiagaraRenderer) — 渲染线程                  │
│  ├── FNiagaraRendererSprites    → Sprite Billboard    │
│  ├── FNiagaraRendererMeshes     → Instanced Mesh      │
│  ├── FNiagaraRendererRibbons    → Ribbon/Trail        │
│  ├── FNiagaraRendererLights     → 点光源              │
│  ├── FNiagaraRendererComponents → 组件实例化           │
│  ├── FNiagaraRendererDecals     → 贴花投射            │
│  └── FNiagaraRendererVolumes    → 体积雾/云           │
│                                                       │
│  Vertex Factory (顶点工厂)                             │
│  ├── FNiagaraSpriteVertexFactory                      │
│  ├── FNiagaraMeshVertexFactory                        │
│  └── FNiagaraRibbonVertexFactory                      │
│                                                       │
└──────────────────────────────────────────────────────┘
```

## 17.5.2 FNiagaraRenderer — 渲染器基类

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Public/NiagaraRenderer.h
class FNiagaraRenderer
{
public:
    FNiagaraRenderer(ERHIFeatureLevel::Type FeatureLevel,
                     const UNiagaraRendererProperties* InProps,
                     const FNiagaraEmitterInstance* Emitter);

    virtual ~FNiagaraRenderer();

    // 初始化渲染资源
    virtual void Initialize(const UNiagaraRendererProperties* InProps,
                            const FNiagaraEmitterInstance* Emitter,
                            const FNiagaraSystemInstanceController& InComponent);

    // 创建/释放渲染线程资源
    virtual void CreateRenderThreadResources(FRHICommandListBase& RHICmdList) {}
    virtual void ReleaseRenderThreadResources() {}

    // 视图相关性判断
    virtual FPrimitiveViewRelevance GetViewRelevance(
        const FSceneView* View,
        const FNiagaraSceneProxy* SceneProxy) const;

    // 生成 Mesh Element (核心渲染方法)
    virtual void GetDynamicMeshElements(
        const TArray<const FSceneView*>& Views,
        const FSceneViewFamily& ViewFamily,
        uint32 VisibilityMap,
        FMeshElementCollector& Collector,
        const FNiagaraSceneProxy* SceneProxy) const {}

    // 生成动态数据（游戏线程→渲染线程传递）
    virtual FNiagaraDynamicDataBase* GenerateDynamicData(
        const FNiagaraSceneProxy* Proxy,
        const UNiagaraRendererProperties* InProperties,
        const FNiagaraEmitterInstance* Emitter) const;

    // 排序和裁剪
    static int32 SortAndCullIndices(
        const FNiagaraGPUSortInfo& SortInfo,
        const FNiagaraDataBuffer& Buffer,
        FGlobalDynamicReadBuffer::FAllocation& OutIndices);
};
```

## 17.5.3 FNiagaraRendererSprites — 精灵渲染

```
Sprite Rendering:
┌─────────────────────────────────────────┐
│  每个粒子 → 一个面向摄像机的四边形        │
│                                          │
│  Vertex Layout (每粒子 4 顶点):          │
│  ┌──────┐                                │
│  │  3──2│  ← Billboard Quad              │
│  │  │  ││                                │
│  │  0──1│                                │
│  └──────┘                                │
│                                          │
│  属性来源 (Particle Data):               │
│  ├── Position    → Quad 中心位置          │
│  ├── SpriteSize  → Quad 大小              │
│  ├── Color       → 顶点颜色              │
│  ├── SpriteRotation → Billboard 旋转     │
│  ├── SubImageIndex → 动画帧索引          │
│  ├── DynamicMaterialParameter → 材质参数  │
│  └── NormalizedAge → 生命周期 (0~1)       │
│                                          │
│  Alignment 模式:                          │
│  ├── Unaligned   → 始终面向摄像机         │
│  ├── VelocityAligned → 沿速度方向对齐     │
│  └── CustomAlignment → 自定义朝向         │
│                                          │
│  Facing 模式:                             │
│  ├── FaceCamera        → 面向摄像机       │
│  ├── FaceCameraPosition → 面向摄像机位置  │
│  ├── FaceCameraPlane   → 平行于摄像机平面 │
│  └── CustomFacing      → 自定义朝向       │
└─────────────────────────────────────────┘
```

## 17.5.4 FNiagaraRendererMeshes — 网格渲染

```cpp
// Mesh Renderer: 每个粒子实例化一个 StaticMesh
class FNiagaraRendererMeshes : public FNiagaraRenderer
{
    // 使用 GPU Instancing 渲染
    // 每个粒子的 Transform 来自粒子属性:
    //   Position → 位置
    //   MeshOrientation (Quat) → 朝向
    //   Scale → 缩放
    //   Velocity → 可选速度对齐

    // 支持多 Mesh 变体
    // 通过 Particle.MeshIndex 选择不同 LOD 或 Mesh
};
```

### FNiagaraMeshVertexFactory

```cpp
// Engine/Plugins/FX/Niagara/Source/NiagaraVertexFactories/Public/NiagaraMeshVertexFactory.h
class FNiagaraMeshVertexFactory : public FLocalVertexFactory
{
    // 扩展标准 LocalVertexFactory
    // 添加粒子实例数据流:
    //   Transform (Float4x4)
    //   Color
    //   DynamicParameters
    //   CustomSorting

    // GPU 粒子模式:
    //   直接从 GPU Buffer 读取实例数据
    //   无需 CPU→GPU 传输
};
```

## 17.5.5 FNiagaraRendererRibbons — 条带/轨迹渲染

```
Ribbon Rendering:
┌─────────────────────────────────────────────────┐
│                                                  │
│  粒子轨迹 → 连续条带网格                          │
│                                                  │
│  P0 ──── P1 ──── P2 ──── P3 ──── P4             │
│  │  \    │  \    │  \    │  \    │               │
│  │   \   │   \   │   \   │   \   │               │
│  │    \  │    \  │    \  │    \  │               │
│  Q0 ──── Q1 ──── Q2 ──── Q3 ──── Q4             │
│                                                  │
│  P 和 Q 是条带的上下边缘顶点                      │
│  连接方式由 RibbonLinkOrder 决定:                 │
│  ├── Age         → 按粒子年龄连接                 │
│  ├── RibbonID    → 按 RibbonID 属性分组           │
│  └── RibbonLink  → 自定义连接顺序                 │
│                                                  │
│  Tessellation:                                    │
│  └── 自动细分以获得平滑曲线                        │
│      (Catmull-Rom 或 其他插值)                     │
│                                                  │
│  UV 模式:                                         │
│  ├── DistributedAlongRibbon → UV.x 沿条带均匀分布 │
│  ├── SegmentedAlongRibbon   → 每段重复 UV          │
│  └── TiledAlongRibbon       → 按世界空间长度平铺   │
│                                                  │
└─────────────────────────────────────────────────┘
```

## 17.5.6 其他渲染器

### FNiagaraRendererLights — 光源渲染

```cpp
// 每个粒子生成一个点光源
// 属性映射:
//   Particle.Position → 光源位置
//   Particle.Color    → 光源颜色
//   Particle.LightRadius → 光源半径
//   Particle.LightExponent → 衰减指数
//   Particle.LightVolumetricScattering → 体积散射
```

### FNiagaraRendererComponents — 组件渲染

```cpp
// 每个粒子实例化一个 USceneComponent
// 用于需要完整 Actor/Component 功能的场景
// 例: 每个粒子附带一个音效、碰撞体等
// 性能较重，适合少量粒子
```

### FNiagaraRendererDecals — 贴花渲染

```cpp
// 每个粒子投射一个贴花
// 属性映射:
//   Particle.Position → 贴花位置
//   Particle.DecalSize → 贴花大小
//   Particle.DecalFade → 淡入淡出
```

## 17.5.7 渲染排序

Niagara 支持多种粒子排序策略：

```
┌────────────────────────────────────────────────┐
│  ENiagaraSortMode                               │
├────────────────────────────────────────────────┤
│                                                 │
│  None         → 不排序 (最快)                   │
│  ViewDepth    → 按到摄像机的距离排序 (后→前)     │
│  ViewDistance → 按到摄像机的距离排序             │
│  CustomAscending  → 按自定义属性升序            │
│  CustomDescending → 按自定义属性降序            │
│                                                 │
│  GPU 排序:                                      │
│  → 使用 GPU Sort Manager 在 GPU 端排序          │
│  → 避免 GPU→CPU 回读                            │
│  → 通过 Bitonic Sort 或 Radix Sort              │
└────────────────────────────────────────────────┘
```

## 17.5.8 渲染数据流

```
游戏线程                    渲染线程
───────────                ───────────
FNiagaraEmitterInstance    FNiagaraRenderer
    │                          │
    │ GenerateDynamicData()    │
    ├──────────────────────────→
    │  FNiagaraDynamicDataBase │
    │  ├── 粒子数据引用         │
    │  ├── 材质相关性           │
    │  └── 排序信息             │
    │                          │
    │                    GetDynamicMeshElements()
    │                          │
    │                    ├── 创建 FMeshBatch
    │                    │   ├── VertexFactory
    │                    │   ├── Material Proxy
    │                    │   ├── Instance Count
    │                    │   └── Sort Indices
    │                    │
    │                    └── 提交到 FMeshElementCollector
    │                          │
    │                    渲染管线执行
    │                    ├── Depth PrePass
    │                    ├── Base Pass (不透明)
    │                    └── Translucency Pass (半透明)
```

## 17.5.9 FNiagaraSceneProxy

```cpp
// Niagara 在场景中的代理对象
class FNiagaraSceneProxy : public FPrimitiveSceneProxy
{
public:
    // 持有所有 Emitter 的渲染器
    TArray<TSharedRef<FNiagaraRenderer>> EmitterRenderers;

    // 动态数据（每帧更新）
    TArray<FNiagaraDynamicDataBase*> DynamicDatas;

    // FPrimitiveSceneProxy 接口
    virtual void GetDynamicMeshElements(
        const TArray<const FSceneView*>& Views,
        const FSceneViewFamily& ViewFamily,
        uint32 VisibilityMap,
        FMeshElementCollector& Collector) const override
    {
        for (int32 i = 0; i < EmitterRenderers.Num(); ++i)
        {
            if (DynamicDatas[i])
            {
                EmitterRenderers[i]->GetDynamicMeshElements(
                    Views, ViewFamily, VisibilityMap,
                    Collector, this);
            }
        }
    }
};
```

## 17.5.10 小结

| 渲染器 | 几何体 | 典型用途 |
|--------|--------|---------|
| Sprite | Billboard Quad | 火花、烟雾、灰尘 |
| Mesh | Instanced StaticMesh | 碎片、弹壳、树叶 |
| Ribbon | 连续条带 | 轨迹、光剑尾迹、闪电 |
| Light | 点光源 | 火花发光、萤火虫 |
| Component | USceneComponent | 音效粒子、碰撞粒子 |
| Decal | 投射贴花 | 弹孔、血迹 |
| Volume | 3D 纹理体积 | 体积雾、体积云 |
