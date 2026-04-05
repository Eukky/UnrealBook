# 第8.4节 Base Pass 与 GBuffer 布局

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/BasePassRendering.h/cpp/inl`、`Engine/Source/Runtime/RenderCore/Public/GBufferInfo.h`

---

### 8.4.1 Base Pass 概述

**源文件**：`BasePassRendering.h/cpp/inl`

Base Pass 是延迟渲染管线的核心，负责将所有不透明物体的材质属性写入 GBuffer。UE5 使用 **模板化 Shader 类** 实现不同光照贴图策略下的 Base Pass：

```cpp
template<typename LightMapPolicyType>
class TBasePassVS : public FMeshMaterialShader { ... };

template<typename LightMapPolicyType>
class TBasePassPS : public FMeshMaterialShader { ... };
```

### 8.4.2 GBuffer 布局

**源文件**：`Engine/Source/Runtime/RenderCore/Public/GBufferInfo.h`

UE5 的 GBuffer 布局通过 `EGBufferSlot` 枚举定义，支持多种压缩格式。典型的 GBuffer 配置如下：

```
┌───────────────────────────────────────────────────────────────┐
│                     GBuffer 布局（PC 延迟渲染）                │
├──────────┬────────────┬──────────────────────────────────────┤
│  Target  │   格式     │  内容                                 │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferA │ R10G10B10A2│ WorldNormal.xyz (八面体编码)          │
│          │            │ PerObjectGBufferData (2 bits)         │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferB │ R8G8B8A8   │ Metallic | Specular | Roughness      │
│          │            │ ShadingModelId (4b) | SelectiveOutput │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferC │ R8G8B8A8   │ BaseColor.rgb | GenericAO             │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferD │ R8G8B8A8   │ CustomData (材质特定，如次表面颜色、  │
│          │            │ 清漆、各向异性等)                     │
├──────────┼────────────┼──────────────────────────────────────┤
│ GBufferE │ R8G8B8A8   │ PrecomputedShadowFactor              │
│          │            │ (预计算阴影)                          │
├──────────┼────────────┼──────────────────────────────────────┤
│ Velocity │ R16G16F    │ 运动向量 (屏幕空间)                   │
├──────────┼────────────┼──────────────────────────────────────┤
│ SceneColor│ R11G11B10F│ 自发光 / 直接输出颜色                 │
├──────────┼────────────┼──────────────────────────────────────┤
│ SceneDepth│ D32F/D24S8│ 深度 + 模板                           │
└──────────┴────────────┴──────────────────────────────────────┘
```

### 8.4.3 GBuffer 压缩与编码

- **法线编码**：使用八面体编码（Octahedral Encoding）将单位法线压缩到 2 个通道
- **BaseColor 压缩**：支持 RGB565、RGB444 等压缩模式
- **GBuffer 量化**：支持 6-bit、4-bit、2-bit 量化精度级别
- **Shading Model ID**：使用 4 位编码，支持最多 16 种着色模型

### 8.4.4 Substrate（UE5.x 新材质系统）

UE5 新版本引入 Substrate 材质系统，替代传统 GBuffer 方案：
- `Substrate::AddSubstrateDBufferBasePass()` — DBuffer 集成
- `Substrate::AddSubstrateMaterialClassificationPass()` — 材质分类
- 支持多层材质、更灵活的着色模型
