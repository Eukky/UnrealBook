# 第18.3节 地形材质与图层混合

## 源码路径
```
Engine/Source/Runtime/Landscape/Classes/LandscapeLayerInfoObject.h
Engine/Source/Runtime/Landscape/Classes/LandscapeComponent.h
Engine/Source/Runtime/Landscape/Classes/Materials/             - 地形材质类
Engine/Source/Runtime/Landscape/Classes/LandscapeMaterialInstanceConstant.h
```

## 概述

UE5 地形材质系统通过图层混合（Layer Blending）实现多种地表类型的无缝过渡。每个地形组件存储多张权重图纹理（Weightmap Textures），在 Shader 中根据权重混合不同图层的材质属性（Diffuse、Normal、Roughness 等）。本节分析权重图存储、图层混合算法以及材质 Shader 的生成机制。

## 1. 地形材质系统架构

```
地形材质渲染管线：

  ULandscapeComponent
  ├─ HeightmapTexture  (高度 + 法线)
  ├─ WeightmapTextures[] (图层权重)
  └─ MaterialInterface (地形材质)
       │
       v
  Landscape Material Shader
  ├─ 采样权重图 → 获取每图层权重
  ├─ 采样各图层纹理 (Diffuse/Normal/Roughness)
  └─ 加权混合输出最终材质属性

  ┌──────────────────────────────────────────────┐
  │  最终颜色 = Σ(Weight_i * LayerColor_i)       │
  │  最终法线 = Σ(Weight_i * LayerNormal_i)       │
  │  最终粗糙度 = Σ(Weight_i * LayerRoughness_i)  │
  │  约束: Σ(Weight_i) = 1.0                      │
  └──────────────────────────────────────────────┘
```

## 2. ULandscapeLayerInfoObject —— 图层信息

```cpp
// Engine/Source/Runtime/Landscape/Classes/LandscapeLayerInfoObject.h
UCLASS(MinimalAPI, BlueprintType)
class ULandscapeLayerInfoObject : public UObject
{
    // 图层名称（如 "Grass", "Rock", "Sand"）
    UPROPERTY(VisibleAnywhere)
    FName LayerName;

    // 关联的物理材质
    // 当此图层为主导图层时，用于物理碰撞
    UPROPERTY(EditAnywhere)
    TObjectPtr<UPhysicalMaterial> PhysMaterial;

    // 硬度 [0-1]
    // 影响侵蚀工具对此图层的影响程度
    UPROPERTY(EditAnywhere)
    float Hardness;

    // 最小碰撞权重 [0-1]
    // 低于此权重时不作为碰撞的主导图层
    UPROPERTY(EditAnywhere)
    float MinimumCollisionRelevanceWeight;

    // 混合方法
    // - WeightBlending: 传统权重混合
    // - AlphaBlending: Alpha 混合（不参与权重归一化）
    ELandscapeTargetLayerBlendMethod BlendMethod;
};
```

## 3. 权重图存储 (Weightmap Textures)

```
权重图纹理存储方案：

  每张纹理 RGBA 4 通道，每通道 8-bit
  每个通道存储一个图层的权重 [0-255]

  示例：3 个图层 (Grass, Rock, Sand)

  WeightmapTexture[0]:
  ┌──────────┬──────────┬──────────┬──────────┐
  │  R: Grass│  G: Rock │  B: Sand │  A: (空) │
  │  权重    │  权重    │  权重    │          │
  └──────────┴──────────┴──────────┴──────────┘

  每个像素：R + G + B = 255 (归一化)
  例如: R=180, G=50, B=25 → Grass:70%, Rock:20%, Sand:10%

  如果超过 4 个图层：使用多张纹理
  WeightmapTexture[0]: Layer 0-3
  WeightmapTexture[1]: Layer 4-7
  ...

  权重图分辨率 = ComponentSizeQuads + 1
  即与顶点分辨率一致
```

### 权重图使用追踪

```cpp
// Engine/Source/Runtime/Landscape/Classes/LandscapeWeightmapUsage.h
// 追踪每张权重图纹理中哪些通道被使用

USTRUCT()
struct FLandscapeWeightmapUsage
{
    // 每个通道对应的 LayerInfo
    UPROPERTY()
    TObjectPtr<ULandscapeLayerInfoObject> ChannelUsage[4];
    // [0]=R通道, [1]=G通道, [2]=B通道, [3]=A通道
};
```

## 4. 图层混合模式

### 4.1 Weight-Based Blending（权重混合）

```
标准权重混合：

  FinalColor = W_grass * GrassColor
             + W_rock  * RockColor
             + W_sand  * SandColor

  约束: W_grass + W_rock + W_sand = 1.0

  特点：
  - 简单高效
  - 混合区域较"糊"，看起来像油漆混合
  - 适合草地/泥土等软过渡
```

### 4.2 Height-Based Blending（高度混合）

```
高度混合（更自然的过渡效果）：

  每个图层提供一张 Height 纹理（表面高度/位移）
  混合时不是简单加权，而是让"高处"的图层覆盖"低处"的

  算法（简化）：
  HeightBlend(Weight_i, Height_i):
    BlendHeight_i = Height_i + Weight_i * BlendRadius
    MaxHeight = max(BlendHeight_i)
    Threshold = MaxHeight - FalloffRange
    FinalWeight_i = max(BlendHeight_i - Threshold, 0)
    Normalize: FinalWeight_i /= Σ(FinalWeight_i)

  效果对比：
  权重混合:  [Grass════════Rock]  糊状过渡
  高度混合:  [Grass│┃│Rock┃│Grass] 岩石在高处突出

  ┌─────────────────────────────┐
  │ 高度混合示意                 │
  │  Rock  ████                 │
  │  ▓▓▓  ████  ▓▓▓            │
  │  Grass Grass Grass          │
  │  ─────────────────          │
  │  岩石在高处覆盖草地          │
  └─────────────────────────────┘
```

## 5. 材质 Shader 生成

```
Landscape 材质 Shader 编译流程：

  材质编辑器中的 Landscape Layer Blend 节点
       │
       v
  Material Compiler (HLSL 生成)
       │
       ├─ 生成权重采样代码
       │   float W_grass = WeightmapTexture.SampleLevel(UV, 0).r;
       │   float W_rock  = WeightmapTexture.SampleLevel(UV, 0).g;
       │   ...
       │
       ├─ 生成图层纹理采样代码
       │   float3 GrassColor = GrassTexture.Sample(UV * Tiling);
       │   float3 RockColor  = RockTexture.Sample(UV * Tiling);
       │   ...
       │
       └─ 生成混合代码
           float3 FinalColor = W_grass * GrassColor
                             + W_rock  * RockColor + ...;
```

### Landscape Layer Blend 节点类型

```
材质蓝图中的混合节点：

  LB_WeightBlend:  标准权重混合
  LB_AlphaBlend:   Alpha 混合（用于贴花效果）
  LB_HeightBlend:  高度混合（更自然的过渡）

  节点连接方式：
  ┌────────────────────────┐
  │ Landscape Layer Blend  │
  │ ├─ Layer: Grass        │──→ BaseColor
  │ │  └─ Input: GrassTex  │
  │ ├─ Layer: Rock         │
  │ │  └─ Input: RockTex   │
  │ └─ Layer: Sand         │
  │    └─ Input: SandTex   │
  └────────────────────────┘
```

## 6. Landscape Layer Coords（图层坐标）

```
地形纹理坐标系统：

  默认 UV 覆盖整个组件 [0,1]
  图层纹理通常需要 Tiling（平铺）

  Landscape Layer Coords 节点:
  ├─ MappingType: XY / XZ / YZ
  ├─ MappingScale: 纹理缩放
  ├─ MappingRotation: 旋转角度
  └─ MappingPanU/V: 平移

  世界空间 UV 计算：
  UV = WorldPosition.xy * MappingScale + MappingPan
  这保证纹理在 Component 边界无缝衔接
```

## 7. Virtual Texture 优化

```
Runtime Virtual Texture (RVT) 用于地形材质：

  不使用 RVT:
    每帧每像素都要：
    1. 采样所有权重图
    2. 采样所有图层纹理
    3. 计算混合
    → 开销随图层数线性增长

  使用 RVT:
    首次渲染:
    1. 地形材质渲染到 RVT 页面
    2. 缓存混合后的 BaseColor/Normal/Roughness

    后续帧:
    1. 直接采样 RVT 缓存
    2. 一次纹理采样替代 N 次
    → 开销恒定，与图层数无关

  RVT 页面更新触发:
  - 首次可见
  - 编辑器修改权重图
  - LOD 切换
  - 运行时材质参数变化
```

## 8. 物理材质图层

```
运行时碰撞的物理材质选择：

  每个地形碰撞点需要确定一个 PhysicalMaterial

  选择逻辑：
  1. 在碰撞点采样权重图
  2. 找到权重最大的图层
  3. 使用该图层的 ULandscapeLayerInfoObject::PhysMaterial
  4. 如果权重 < MinimumCollisionRelevanceWeight → 跳过

  Landscape Physical Material 节点：
  ├─ 更精确的多材质碰撞
  └─ 可在材质中定义物理材质映射

  用途：
  - 脚步声（草地/石头/沙地不同声音）
  - 粒子效果（着弹/行走）
  - 载具轮胎摩擦力
```

## 9. 编辑层 (Edit Layers)

```
UE5 Edit Layers 支持非破坏性地形编辑：

  Edit Layer 堆栈：
  ┌──────────────────────────┐
  │ Layer 2: Detail Sculpt   │  ← 最上层
  │ (权重 = Additive)        │
  ├──────────────────────────┤
  │ Layer 1: Road Flatten    │
  │ (权重 = Alpha Blend)     │
  ├──────────────────────────┤
  │ Layer 0: Base Terrain    │  ← 基础层
  │ (高度图导入)              │
  └──────────────────────────┘

  最终高度 = 按堆栈顺序合并所有层
  最终权重 = 按堆栈顺序合并所有层的权重修改

  优势：
  - 可以独立开启/关闭每层修改
  - 支持多人协作（不同人编辑不同层）
  - 可以撤销特定层的所有修改
```

## 10. 性能考虑

```
地形材质性能优化建议：

  图层数限制：
  - 每个 Component 建议 ≤ 4 个图层
  - 超过 4 个需要额外纹理采样（打破 4 通道限制）
  - 使用 RVT 可以缓解多图层开销

  纹理采样优化：
  - 使用 Texture Array 替代独立纹理
  - 减少采样器数量
  - 合理设置 Mip Level

  权重图压缩：
  - 权重图默认不压缩（8bit 精度重要）
  - 可使用 BC4/BC7 压缩节省内存
  - 移动端使用 ASTC/ETC 格式

  Shader 复杂度：
  - 避免过于复杂的材质函数
  - 使用材质质量级别 (Quality Switch)
  - 远处使用简化材质（Material LOD）
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `ULandscapeLayerInfoObject` | 图层信息对象（名称/物理材质/混合模式） |
| `FLandscapeWeightmapUsage` | 权重图通道使用追踪 |
| `ULandscapeMaterialInstanceConstant` | 地形材质实例 |
| `FLandscapeInfoLayerSettings` | 图层设置（Info + Owner） |
| `ULandscapeEditLayer` | 编辑层（非破坏性编辑） |
