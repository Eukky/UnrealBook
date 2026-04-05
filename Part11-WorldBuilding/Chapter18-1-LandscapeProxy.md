# 第18.1节 ALandscapeProxy 与高度图数据结构

## 源码路径
```
Engine/Source/Runtime/Landscape/Classes/LandscapeProxy.h
Engine/Source/Runtime/Landscape/Classes/Landscape.h
Engine/Source/Runtime/Landscape/Classes/LandscapeStreamingProxy.h
Engine/Source/Runtime/Landscape/Classes/LandscapeInfo.h
Engine/Source/Runtime/Landscape/Classes/LandscapeComponent.h
```

## 概述

UE5 的地形系统以 `ALandscapeProxy` 为核心 Actor 类型，通过层级化的组件结构（Landscape → Component → Section → Subsection）管理大规模地形。高度数据以 uint16 格式存储在纹理中，配合精心设计的 LOD 和流送机制，支持从几平方公里到数百平方公里的开放世界地形。

## 1. Landscape Actor 层级

```
Landscape Actor 继承与组合关系：

  AActor
    └─ APartitionActor
        └─ ALandscapeProxy (基类)
            ├─ ALandscape           (主地形 Actor)
            └─ ALandscapeStreamingProxy  (流送代理 Actor)

  ALandscape:
    - 整个地形的"主体"
    - 持有共享设置（材质、LOD 配置等）
    - 编辑器中管理地形编辑操作

  ALandscapeStreamingProxy:
    - 地形分块的流送单位
    - 每个 StreamingProxy 包含一组 LandscapeComponent
    - 可以独立加载/卸载（World Partition 集成）
```

```
World Partition 下的地形布局：

  ┌──────────────────────────────────────────┐
  │              ALandscape (主体)            │
  │  设置: 材质, LOD, 分辨率                  │
  └──────────────────────────────────────────┘
        │ 管理
        v
  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │Streaming │  │Streaming │  │Streaming │
  │Proxy (0,0)│  │Proxy (1,0)│  │Proxy (2,0)│
  │ ┌──┬──┐  │  │ ┌──┬──┐  │  │ ┌──┬──┐  │
  │ │C │C │  │  │ │C │C │  │  │ │C │C │  │
  │ ├──┼──┤  │  │ ├──┼──┤  │  │ ├──┼──┤  │
  │ │C │C │  │  │ │C │C │  │  │ │C │C │  │
  │ └──┴──┘  │  │ └──┴──┘  │  │ └──┴──┘  │
  └──────────┘  └──────────┘  └──────────┘
  C = ULandscapeComponent
```

## 2. ULandscapeInfo —— 地形注册表

```cpp
// Engine/Source/Runtime/Landscape/Classes/LandscapeInfo.h
UCLASS()
class ULandscapeInfo : public UObject
{
    // ===== 关联的 Actor =====
    UPROPERTY()
    TLazyObjectPtr<ALandscape> LandscapeActor;
    // 主地形 Actor 的弱引用

    // ===== 所有地形代理 =====
    TSet<ALandscapeProxy*> Proxies;
    // 所有 LandscapeProxy（包括主体和流送代理）

    // ===== 组件空间映射 =====
    TMap<FIntPoint, ULandscapeComponent*> XYtoComponentMap;
    // (X,Y) 坐标 → Component 的快速查找表

    // ===== 图层信息 =====
    UPROPERTY()
    TArray<FLandscapeInfoLayerSettings> Layers;
    // 所有地形图层的信息

    // ===== 关键方法 =====
    ULandscapeComponent* GetComponentAtLocation(FIntPoint Key);
    ALandscapeProxy* GetLandscapeProxyForLevel(ULevel* Level);
    void RegisterActor(ALandscapeProxy* Proxy);
};
```

## 3. ULandscapeComponent —— 地形组件

```cpp
// Engine/Source/Runtime/Landscape/Classes/LandscapeComponent.h
UCLASS()
class ULandscapeComponent : public UPrimitiveComponent
{
    // ===== 位置标识 =====
    UPROPERTY()
    int32 SectionBaseX;  // 组件在地形中的 X 位置
    UPROPERTY()
    int32 SectionBaseY;  // 组件在地形中的 Y 位置

    // ===== 几何参数 =====
    UPROPERTY()
    int32 ComponentSizeQuads;     // 组件边长（以四边形为单位）
    UPROPERTY()
    int32 SubsectionSizeQuads;    // 子分区边长
    UPROPERTY()
    int32 NumSubsections;         // 子分区数量 (1x1 或 2x2)

    // ===== 高度图纹理 =====
    UPROPERTY()
    TObjectPtr<UTexture2D> HeightmapTexture;
    // R+G 通道存储高度 (uint16)
    // B+A 通道存储法线

    // ===== 权重图纹理 =====
    UPROPERTY()
    TArray<TObjectPtr<UTexture2D>> WeightmapTextures;
    // 每张纹理 RGBA 4 个通道，每通道一个图层权重

    // ===== LOD =====
    UPROPERTY()
    int32 ForcedLOD;              // 强制 LOD 级别 (-1 = 自动)
    UPROPERTY()
    int32 LODBias;                // LOD 偏移

    // ===== 碰撞 =====
    UPROPERTY()
    TObjectPtr<ULandscapeHeightfieldCollisionComponent> CollisionComponent;

    // ===== Nanite 组件 =====
    UPROPERTY()
    TObjectPtr<ULandscapeNaniteComponent> NaniteComponent;
};
```

## 4. 高度图数据格式

```
高度图存储格式：

  每个像素 = 4 字节 (RGBA8 或 RG16)

  方案一 (RGBA8):
  ┌────────┬────────┬────────┬────────┐
  │  R(8b) │  G(8b) │  B(8b) │  A(8b) │
  │ Height │ Height │NormalX │NormalY │
  │ High   │ Low    │        │        │
  └────────┴────────┴────────┴────────┘
  Height = (R << 8) | G  → uint16 [0, 65535]
  实际高度 = (Height - 32768) * ZScale

  世界高度范围：
  0      → -ZScale * 32768 (最低点)
  32768  → 0              (零平面)
  65535  → +ZScale * 32767 (最高点)

  典型 ZScale 值:
  默认分辨率下 1cm 对应约 0.0078125 的 uint16 单位
```

### 地形网格拓扑

```
Component 内部网格结构：

  ComponentSizeQuads = 63 (常见值)
  NumSubsections = 2 (2x2 子分区)
  SubsectionSizeQuads = 31

  一个 Component (63x63 quads):
  ┌───────────────────┬───────────────────┐
  │                   │                   │
  │  Subsection(0,0)  │  Subsection(1,0)  │
  │  31x31 quads      │  31x31 quads      │
  │                   │                   │
  ├───────────────────┼───────────────────┤
  │                   │                   │
  │  Subsection(0,1)  │  Subsection(1,1)  │
  │  31x31 quads      │  31x31 quads      │
  │                   │                   │
  └───────────────────┴───────────────────┘

  顶点数 = (ComponentSizeQuads + 1)^2 = 64 * 64 = 4096
```

## 5. 地形分辨率配置

```
常见地形分辨率配置：

  ┌────────────────────┬────────────┬──────────────┬──────────┐
  │ 配置名              │ Component  │ Subsection   │ Sections │
  │                    │ Size       │ Size         │ per Comp │
  ├────────────────────┼────────────┼──────────────┼──────────┤
  │ 小型 (8km^2)       │ 63x63      │ 63x63        │ 1x1      │
  │ 中型 (推荐)        │ 127x127    │ 63x63        │ 2x2      │
  │ 大型              │ 255x255    │ 127x127      │ 2x2      │
  └────────────────────┴────────────┴──────────────┴──────────┘

  地形总分辨率 = NumComponents * ComponentSizeQuads + 1
  例如: 16x16 Components * 127 quads = 2033x2033 顶点
  覆盖面积: 约 2km x 2km (默认缩放)
```

## 6. 碰撞组件

```cpp
// Engine/Source/Runtime/Landscape/Classes/
//   LandscapeHeightfieldCollisionComponent.h

UCLASS()
class ULandscapeHeightfieldCollisionComponent : public UPrimitiveComponent
{
    // 使用 Heightfield 碰撞形状
    // 比三角网格碰撞高效得多

    UPROPERTY()
    TArray<uint16> CollisionHeightData;
    // 碰撞用高度数据（可以比渲染分辨率低）

    UPROPERTY()
    int32 CollisionSizeQuads;
    // 碰撞网格分辨率

    // Chaos 使用 Heightfield 隐式形状
    // 自动从高度数据构建 Chaos::FImplicitHeightField
};
```

## 7. 高度数据的编辑与存储

```
编辑时数据流：

  编辑器工具 (画笔/平滑/侵蚀)
       │
       v
  ULandscapeEditLayer (编辑层)
       │
       ├─ 多层编辑支持 (UE5 Edit Layers)
       │   Layer 0: Base heightmap
       │   Layer 1: Road sculpting
       │   Layer 2: Terrain details
       │   最终高度 = 合并所有层
       │
       v
  ULandscapeComponent::HeightmapTexture
       │
       ├─ GPU 纹理 (渲染用)
       └─ CPU 数据 (碰撞/编辑器用)

  运行时数据流：
  HeightmapTexture → VertexShader 顶点位移 → 地形渲染
  CollisionHeightData → Chaos Heightfield → 物理碰撞
```

## 8. Streaming 与 World Partition 集成

```
地形流送机制：

  传统模式 (Level Streaming):
    每个 ALandscapeStreamingProxy 在独立 Level 中
    随 Level 加载/卸载

  World Partition 模式:
    地形自动按网格划分
    每个 StreamingProxy 成为一个 Partition Actor
    按玩家距离自动流送

    流送网格 (Grid):
    ┌──────┬──────┬──────┬──────┐
    │ Load │ Load │ Load │      │
    ├──────┼──────┼──────┼──────┤
    │ Load │Player│ Load │      │
    ├──────┼──────┼──────┼──────┤
    │ Load │ Load │ Load │      │
    ├──────┼──────┼──────┼──────┤
    │      │      │      │      │
    └──────┴──────┴──────┴──────┘
```

## 9. 大世界坐标 (LWC) 支持

```cpp
// UE5 地形支持 Large World Coordinates
// 使用 double 精度世界坐标

// 地形组件的世界位置使用 double
// 高度值仍然是 uint16（组件内局部坐标）
// 实际世界高度 = ComponentWorldZ + (uint16_height - 32768) * ZScale

// 这允许地形放置在距原点很远的位置
// 而不会出现浮点精度问题
```

## 10. 编辑器工具集成

```
Landscape 编辑模式工具：

  ┌──────────────────────────────────────┐
  │ Sculpt Tools (雕塑工具)              │
  │  ├─ Sculpt       (自由雕塑)          │
  │  ├─ Smooth       (平滑)              │
  │  ├─ Flatten      (平坦化)            │
  │  ├─ Ramp         (斜坡)              │
  │  ├─ Erosion      (侵蚀)              │
  │  ├─ Hydro Erosion(水力侵蚀)          │
  │  └─ Noise        (噪声)              │
  ├──────────────────────────────────────┤
  │ Paint Tools (绘制工具)               │
  │  ├─ Paint Layer  (绘制图层权重)       │
  │  └─ Visibility   (可见性绘制)         │
  ├──────────────────────────────────────┤
  │ 管理                                 │
  │  ├─ Add/Remove Component              │
  │  ├─ Import/Export Heightmap           │
  │  └─ Splines                          │
  └──────────────────────────────────────┘

  Heightmap 导入格式: .r16 (Raw 16-bit), .png
  权重图导入格式: .png (8-bit grayscale per layer)
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `ALandscapeProxy` | 地形 Actor 基类 |
| `ALandscape` | 主地形 Actor（持有共享设置） |
| `ALandscapeStreamingProxy` | 地形流送代理（分块加载单位） |
| `ULandscapeInfo` | 地形注册表（组件索引、图层信息） |
| `ULandscapeComponent` | 地形组件（高度图+权重图+渲染代理） |
| `ULandscapeHeightfieldCollisionComponent` | 高度场碰撞组件 |
| `ULandscapeNaniteComponent` | Nanite 渲染组件 |
| `FLandscapeInfoLayerSettings` | 图层设置信息 |
