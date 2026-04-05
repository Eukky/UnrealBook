# 第18.2节 地形 LOD 与分块渲染

## 源码路径
```
Engine/Source/Runtime/Landscape/Private/LandscapeRender.cpp
Engine/Source/Runtime/Landscape/Public/LandscapeRender.h
Engine/Source/Runtime/Landscape/Classes/LandscapeComponent.h
Engine/Source/Runtime/Landscape/Classes/LandscapeNaniteComponent.h
```

## 概述

地形渲染是开放世界游戏中最重要的渲染子系统之一。UE5 的地形 LOD 系统采用基于距离的连续 LOD 切换，配合 Morphing（形变过渡）技术消除 LOD 切换时的跳变。同时 UE5 引入了地形与 Nanite 的集成，在支持的平台上可以使用 Nanite 虚拟化几何来渲染地形。

## 1. 地形 LOD 架构

```
地形 LOD 系统架构：

  ULandscapeComponent
       │
       ├─ FLandscapeComponentSceneProxy (传统渲染)
       │   ├─ LOD 0: 全分辨率 (63x63 quads)
       │   ├─ LOD 1: 1/2 分辨率 (31x31 quads)
       │   ├─ LOD 2: 1/4 分辨率 (15x15 quads)
       │   ├─ LOD 3: 1/8 分辨率 (7x7 quads)
       │   └─ LOD N: 最低分辨率
       │
       └─ ULandscapeNaniteComponent (Nanite 渲染)
           └─ Nanite Mesh Proxy
               └─ 自动 LOD (Nanite 管理)
```

## 2. LOD 计算策略

```cpp
// LOD 计算在 FLandscapeComponentSceneProxy 中执行
// 每帧根据相机距离确定每个 Component 的 LOD 级别

// LOD 计算公式（简化）：
int32 CalculateLOD(const FVector& ViewOrigin, float ComponentSize)
{
    float Distance = FVector::Distance(ViewOrigin, ComponentCenter);

    // 基于距离的 LOD 选择
    // LODDistributionSetting 控制 LOD 分布
    float LODScale = CVarLandscapeLODDistributionScale;

    int32 LODLevel = FMath::FloorToInt(
        FMath::Log2(Distance / (ComponentSize * LODScale))
    );

    LODLevel = FMath::Clamp(LODLevel, ForcedLOD, MaxLOD);
    LODLevel += LODBias;

    return LODLevel;
}
```

### LOD 分布可视化

```
LOD 级别与距离关系（俯视图）：

                    相机位置
                      ●
                     /|\
              LOD 0 / | \ LOD 0
              ┌────┬──┼──┬────┐
              │ L0 │L0│L0│ L0 │
              ├────┼──┼──┼────┤
       LOD 1  │ L1 │L0│L0│ L1 │  LOD 1
              ├────┼──┼──┼────┤
              │ L1 │L1│L1│ L1 │
              ├────┼──┼──┼────┤
       LOD 2  │ L2 │L2│L2│ L2 │  LOD 2
              └────┴──┴──┴────┘
                    LOD 3+
```

## 3. Morphing LOD（形变过渡）

```
Morphing LOD 消除 LOD 切换时的跳变：

  传统 LOD 切换（有跳变）：
  LOD 0: ──/\──/\──/\──/\──   突然切换
  LOD 1: ──/  \──/  \──/  \─  ← 明显跳变

  Morphing LOD（平滑过渡）：
  LOD 0→1 过渡区间:
  ──/\──/\──   渐变   ──/ \──/ \──
    完整细节    →→→     简化细节

  原理：
  在 Vertex Shader 中，根据 MorphAlpha 插值顶点高度
  MorphAlpha = 0 → 使用高 LOD 顶点
  MorphAlpha = 1 → 使用低 LOD 顶点

  Vertex Shader 伪代码：
  float Height0 = SampleHeightmap(UV_LOD0);  // 高 LOD 高度
  float Height1 = SampleHeightmap(UV_LOD1);  // 低 LOD 高度
  float FinalHeight = lerp(Height0, Height1, MorphAlpha);
```

### MorphAlpha 计算

```
MorphAlpha 基于距离在过渡区间内线性插值：

  MorphAlpha
  1.0 ─────────────────────────────╱
                                 ╱
                                ╱
  0.0 ──────────────────────────╱
      |          |             |            |
    LOD_Near   MorphStart   MorphEnd    LOD_Far
      (LOD N)              (LOD N+1 开始生效)
```

## 4. FLandscapeComponentSceneProxy

```cpp
// 地形组件的渲染代理
class FLandscapeComponentSceneProxy : public FPrimitiveSceneProxy
{
    // ===== 高度图引用 =====
    FTexture2DRHIRef HeightmapTexture;  // GPU 高度图纹理
    TArray<FTexture2DRHIRef> WeightmapTextures; // 权重图纹理

    // ===== LOD 数据 =====
    int32 MaxLOD;                     // 最大 LOD 级别
    float LODDistanceFactor;          // LOD 距离因子
    TArray<float> LODScreenSizeArray; // 每级 LOD 的屏幕尺寸阈值

    // ===== 索引缓冲 =====
    // 每级 LOD 使用不同的索引缓冲
    // 共享索引缓冲（所有同分辨率的 Component 共用）
    FLandscapeSharedBuffers* SharedBuffers;

    // ===== 渲染方法 =====
    virtual void GetDynamicMeshElements(
        const TArray<const FSceneView*>& Views,
        const FSceneViewFamily& ViewFamily,
        uint32 VisibilityMap,
        FMeshElementCollector& Collector) const override;

    // ===== LOD 接缝处理 =====
    // 相邻 Component LOD 不同时需要处理接缝
    void GetLODConnectivity(
        int32 LODLevel,
        int32 NeighborLODs[4]) const;
};
```

## 5. LOD 接缝处理 (Stitching)

```
相邻 Component LOD 不同时的接缝问题：

  问题：
  ┌─────────────┬──────────┐
  │  LOD 0      │  LOD 1   │
  │  ●──●──●──● │  ●───●   │  ← 顶点不对齐 = 缝隙
  │  │  │  │  │ │  │   │   │
  │  ●──●──●──● │  ●───●   │
  └─────────────┴──────────┘

  解决方案：在边界处使用退化三角形(Degenerate Triangles)
  将高 LOD 的边界顶点"压缩"到低 LOD 的位置

  ┌─────────────┬──────────┐
  │  LOD 0      │  LOD 1   │
  │  ●──●──●──● ●───●      │
  │  │  │  │ ╲╱│   │      │  ← 顶点对齐
  │  ●──●──●──● ●───●      │
  └─────────────┴──────────┘

  实现：每条边有 4 种 LOD 组合
  边界顶点在 VS 中根据相邻 LOD 调整位置
```

## 6. Nanite 地形集成

```
UE5 Nanite 地形渲染：

  传统渲染路径:
    HeightmapTexture → VertexShader 位移 → 三角形光栅化

  Nanite 渲染路径:
    预处理：将高度图烘焙为 Nanite Mesh
    运行时：使用 Nanite 的虚拟化几何管线渲染
    优势：
      - 自动 LOD（像素级别的细节调整）
      - 遮挡剔除更精确
      - 与其他 Nanite 物体统一渲染管线

  ULandscapeNaniteComponent:
    - 从 LandscapeComponent 生成 Nanite Mesh
    - 存储预构建的 Nanite 数据
    - 在支持 Nanite 的平台上替代传统渲染

  启用条件：
    r.Landscape.RenderNanite = 1
    平台支持 Nanite (SM6+)
```

### Nanite vs 传统渲染对比

```
┌───────────────┬──────────────────┬──────────────────┐
│ 特性           │ 传统渲染          │ Nanite 渲染      │
├───────────────┼──────────────────┼──────────────────┤
│ LOD 管理       │ 手动/基于距离     │ 自动/像素级       │
│ 接缝处理       │ 需要 Stitching   │ 不需要            │
│ Morphing      │ 需要              │ 不需要            │
│ 遮挡剔除       │ 组件级别          │ Cluster 级别      │
│ 内存占用       │ 低（高度图纹理）  │ 较高（Nanite 数据）│
│ GPU 开销       │ 中               │ 通常更低          │
│ 平台支持       │ 全平台            │ SM6+ 平台         │
│ 编辑实时性     │ 高（直接编辑）    │ 需要重建 Nanite    │
└───────────────┴──────────────────┴──────────────────┘
```

## 7. 渲染批次优化

```
地形渲染批次策略：

  共享索引缓冲 (FLandscapeSharedBuffers):
    - 所有同 LOD 同分辨率的 Component 共享索引缓冲
    - 只需为每种 LOD/接缝组合创建一次索引

  共享顶点工厂 (FLandscapeVertexFactory):
    - 使用 Vertex Texture Fetch (VTF)
    - 顶点位置从高度图纹理中采样
    - 减少顶点缓冲内存

  材质实例合批:
    - 相同材质的 Component 尽量合批
    - 不同权重图纹理打断合批

  Draw Call 优化:
    传统: 每个 Component 一个 Draw Call
    优化: 相邻同 LOD 的 Component 可合并
```

## 8. Virtual Texture 集成

```
地形与 Virtual Texture 的集成：

  Runtime Virtual Texture (RVT):
    地形材质渲染到 Virtual Texture 页面
    其他物体（如贴花、道路）可以混合到同一 RVT
    避免在每帧重新计算地形材质混合

    流程：
    1. 地形材质渲染 → RVT Page
    2. RVT Page 缓存在 GPU 内存
    3. 后续帧直接采样 RVT（跳过复杂材质计算）

  Virtual Heightfield Mesh (VHM):
    使用 Virtual Texture 存储高度数据
    支持更大范围的地形细分
```

## 9. 性能配置与调优

```
关键 CVar 配置：

  r.LandscapeLODDistributionScale    LOD 距离缩放
  r.LandscapeLOD0DistributionScale   LOD 0 特殊距离缩放
  r.Landscape.RenderNanite           是否使用 Nanite
  r.Landscape.MaxLOD                 最大 LOD 级别
  r.Landscape.LODBias                全局 LOD 偏移

  内存优化：
  - 远处 Component 使用 Streaming Texture
  - 高度图纹理 Mip 流送
  - 碰撞数据按需加载

  渲染优化：
  - 视锥体裁剪（组件级别）
  - 遮挡查询
  - 距离裁剪
  - Nanite 自动管理
```

## 10. 地形影子

```
地形阴影渲染策略：

  Cascaded Shadow Maps (CSM):
    每个 Cascade 使用对应 LOD 的地形
    近处 Cascade → 高 LOD 地形
    远处 Cascade → 低 LOD 地形

  Far Shadow:
    超远距离使用 FarShadow
    极低分辨率 Shadow Map
    覆盖数公里范围

  Virtual Shadow Maps (VSM, UE5):
    与 Nanite 集成时使用 VSM
    每像素精确阴影
    无 Cascade 切换伪影
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `FLandscapeComponentSceneProxy` | 地形渲染代理，管理 LOD 和绘制 |
| `FLandscapeSharedBuffers` | 共享索引缓冲（LOD 网格） |
| `FLandscapeVertexFactory` | 地形顶点工厂（VTF 高度采样） |
| `ULandscapeNaniteComponent` | Nanite 渲染组件 |
| `FLandscapeRenderSystem` | 地形渲染系统协调器 |
| `FLandscapeMorphParameters` | Morphing LOD 参数 |
