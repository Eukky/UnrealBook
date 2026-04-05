# 第9.5节 PBR Shading Model 解析

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Public/Materials/MaterialEnumeration.h`
> - `Engine/Shaders/Private/ShadingModelsMaterial.ush`
> - `Engine/Shaders/Private/DeferredShadingCommon.ush`
> **核心枚举**：`EMaterialShadingModel`

---

## 1. PBR 基础

UE5 的默认渲染基于 Physically Based Rendering (PBR) 模型，使用 Cook-Torrance 微表面 BRDF：

```
f(l,v) = f_diffuse + f_specular

f_diffuse  = Albedo / PI                           (Lambert)
f_specular = D(h) * F(v,h) * G(l,v,h) / (4 * NdotL * NdotV)

其中:
    D = GGX Normal Distribution Function
    F = Schlick Fresnel Approximation
    G = Smith Geometry Function
```

---

## 2. EMaterialShadingModel 枚举

```cpp
UENUM()
enum EMaterialShadingModel : int
{
    MSM_Unlit                 = 0,   // 无光照
    MSM_DefaultLit            = 1,   // 默认 PBR (Cook-Torrance)
    MSM_Subsurface            = 2,   // 次表面散射
    MSM_PreintegratedSkin     = 3,   // 预积分皮肤
    MSM_ClearCoat             = 4,   // 清漆/车漆
    MSM_SubsurfaceProfile     = 5,   // 次表面 Profile (Separable SSS)
    MSM_TwoSidedFoliage       = 6,   // 双面植被
    MSM_Hair                  = 7,   // 头发 (Marschner)
    MSM_Cloth                 = 8,   // 布料 (Charlie Sheen)
    MSM_Eye                   = 9,   // 眼球
    MSM_SingleLayerWater      = 10,  // 单层水面
    MSM_ThinTranslucent       = 11,  // 薄层半透明
    MSM_Strata                = 12,  // Substrate (UE5.x 新系统)
    MSM_NUM                   = 13,
    MSM_FromMaterialExpression = MSM_NUM, // 从表达式动态选择
};
```

---

## 3. DefaultLit — 标准 PBR 模型

```
材质输入:
    BaseColor    ← 反照率 (非金属: Diffuse色, 金属: F0色)
    Metallic     ← 金属度 (0=电介质, 1=金属)
    Specular     ← 高光度 (默认0.5 = 4% 反射率)
    Roughness    ← 粗糙度 (0=镜面, 1=完全漫射)
    Normal       ← 法线扰动

GBuffer 编码:
    GBuffer A: WorldNormal.xyz + PerObjectData
    GBuffer B: Metallic | Specular | Roughness | ShadingModelID
    GBuffer C: BaseColor.rgb | IndirectIrradiance
    GBuffer D: 自定义数据 (AO, etc.)
    GBuffer E: 预计算阴影 (可选)
```

---

## 4. 各 Shading Model 的 GBuffer 编码差异

不同 Shading Model 复用 GBuffer 通道存储特有数据：

```
+-----------------------+---------------------------+---------------------------+
| Shading Model         | GBuffer B.a (Custom)      | GBuffer D                 |
+-----------------------+---------------------------+---------------------------+
| DefaultLit            | ShadingModelID             | AO                        |
| Subsurface            | ShadingModelID             | SubsurfaceColor           |
| SubsurfaceProfile     | ShadingModelID             | ProfileID + Opacity       |
| ClearCoat             | ShadingModelID             | ClearCoatRoughness        |
| Hair                  | ShadingModelID             | Backlit + ScatterDistance  |
| Cloth                 | ShadingModelID             | FuzzColor                 |
| Eye                   | ShadingModelID             | IrisMask + IrisDistance   |
| TwoSidedFoliage       | ShadingModelID             | SubsurfaceColor           |
| SingleLayerWater      | (特殊路径，不写GBuffer)   | N/A                       |
+-----------------------+---------------------------+---------------------------+
```

GBuffer B 的 `ShadingModelID` 字段（4 bit）标识当前像素使用的 Shading Model，延迟光照阶段根据此 ID 选择对应的 BRDF。

---

## 5. Subsurface Scattering (SSS) 模型

### 5.1 MSM_Subsurface — 简易次表面

```
适用: 蜡烛、玉石、简单皮肤
原理: 在 Diffuse 光照上叠加 Subsurface Color 的背光散射
性能: 低开销，不需要额外 Pass

GBuffer 编码:
    GBuffer D.rgb = SubsurfaceColor
    GBuffer D.a   = Opacity
```

### 5.2 MSM_SubsurfaceProfile — 高质量 SSS

```
适用: 高质量皮肤、精细角色
原理: 使用 Separable Screen-Space SSS
    1. 渲染正常光照结果
    2. 屏幕空间高斯模糊 (按 Profile 定义的散射距离)
    3. 混合
额外输入: USubsurfaceProfile 资产

GBuffer 编码:
    GBuffer D.r = SubsurfaceProfile ID (查表)
    GBuffer D.g = Subsurface Opacity
```

---

## 6. ClearCoat 清漆模型

```
适用: 车漆、手机屏幕、木地板清漆
原理: 双层 BRDF
    Layer 1: 底层 (DefaultLit BRDF)
    Layer 2: 清漆层 (固定 IOR，独立粗糙度)

额外输入:
    ClearCoat          ← 清漆层强度 (0-1)
    ClearCoatRoughness ← 清漆层粗糙度

GBuffer 编码:
    GBuffer D.r = ClearCoat
    GBuffer D.g = ClearCoatRoughness
    GBuffer B 法线用于底层
    ClearCoat 法线存储在 GBuffer D.ba
```

---

## 7. Hair 头发模型

```
适用: 头发、毛发
基于: Marschner 头发散射模型

光散射路径:
    R  = 直接反射 (Primary Highlight)
    TT = 透射-透射 (Backlit Color)
    TRT = 透射-反射-透射 (Secondary Highlight)

额外输入:
    Backlit        ← 背光强度
    Scatter        ← 散射距离

特殊处理:
    - 各向异性高光
    - Tangent-based 法线（沿发丝方向）
    - 双面渲染
```

---

## 8. Cloth 布料模型

```
适用: 织物、布料
基于: Charlie/Ashikhmin Sheen BRDF

f_cloth = f_diffuse + f_sheen

f_sheen = D_Charlie(h) * V_Ashikhmin(l,v) * FuzzColor

额外输入:
    FuzzColor ← 绒毛/绒面颜色

GBuffer 编码:
    GBuffer D.rgb = FuzzColor

特点:
    - 无金属度概念
    - 粗糙度控制 Sheen 扩散
    - 比 DefaultLit 更柔和的高光响应
```

---

## 9. Eye 眼球模型

```
适用: 角色眼球
特殊处理:
    - 虹膜折射
    - 虹膜深度视差
    - 角膜清漆层
    - 巩膜次表面散射
    - 角膜焦散

额外输入:
    IrisMask       ← 虹膜遮罩
    IrisDistance    ← 虹膜深度
```

---

## 10. SingleLayerWater 水面模型

```
适用: 河流、湖泊、海洋
特殊处理:
    - 非延迟路径（单独 Pass）
    - 水面反射 + 水下折射
    - 深度衰减着色
    - 焦散效果

不写入 GBuffer，使用专用渲染路径:
    1. 渲染水面几何
    2. 采样场景深度计算水深
    3. 根据水深混合吸收/散射颜色
    4. 应用反射 (SSR / Planar Reflection)
```

---

## 11. Substrate (Strata) — 新一代材质系统

UE5.x 引入的 Substrate 系统替代传统 Shading Model 枚举：

```
传统方式:
    选择 Shading Model → 固定输入引脚

Substrate 方式:
    组合 BSDF 节点 → 自由叠加材质层

示例:
    [Slab BSDF (Diffuse)]
        + [Weight Blend]
    [Slab BSDF (ClearCoat)]
        → 自由组合多层材质
```

Substrate 使用通用的 GBuffer 编码格式，不再依赖 `ShadingModelID` 分发。

---

## 12. Shading Model 选择指南

```
+---------------------+-------------------------------------+
| 场景                 | 推荐 Shading Model                 |
+---------------------+-------------------------------------+
| 一般表面             | DefaultLit                          |
| 角色皮肤             | SubsurfaceProfile                   |
| 蜡/玉石             | Subsurface                          |
| 车漆                 | ClearCoat                           |
| 头发                 | Hair                                |
| 布料                 | Cloth                               |
| 眼球                 | Eye                                 |
| 水面                 | SingleLayerWater                    |
| 植被                 | TwoSidedFoliage                    |
| UI/发光体            | Unlit                               |
| 复杂多层材质         | Substrate (UE 5.x)                 |
+---------------------+-------------------------------------+
```

---

## 13. 小结

UE5 通过 `EMaterialShadingModel` 枚举提供了多种针对不同材质类型优化的 Shading Model。每种模型在 GBuffer 编码、光照计算和额外输入引脚上都有特定设计。延迟光照阶段根据 `ShadingModelID` 选择对应的 BRDF 函数。新一代 Substrate 系统则通过组合式 BSDF 节点提供了更灵活的材质描述能力，代表了材质系统的未来方向。
