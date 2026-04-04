# 第26章 平台抽象层与渲染路径

> **源码路径**：`Engine/Source/Runtime/Core/Public/HAL/` & `Engine/Source/Runtime/Renderer/Private/`

---

## 26.1 FPlatformProcess / FPlatformMemory / FPlatformMisc

### 26.1.1 平台抽象层概述

UE5 通过 HAL（Hardware Abstraction Layer）提供统一的平台接口，核心位于 `Runtime/Core/Public/HAL/`：

| 类 | 文件 | 职责 |
|----|------|------|
| `FPlatformProcess` | `PlatformProcess.h` | 进程管理：启动/终止进程、DLL 加载、信号量、事件 |
| `FPlatformMemory` | `PlatformMemory.h` | 内存管理：物理/虚拟内存统计、大页分配、OOM 处理 |
| `FPlatformMisc` | `PlatformMisc.h` | 杂项：GUID 生成、环境变量、平台信息查询 |
| `FPlatformFileManager` | `PlatformFileManager.h` | 文件系统：路径解析、目录遍历、文件读写 |
| `FPlatformTime` | `PlatformTime.h` | 时间：高精度计时器、Cycle 计数 |
| `FPlatformMath` | `PlatformMath.h` | 数学：平台特定 SIMD 优化、快速三角函数 |
| `FPlatformAtomics` | `PlatformAtomics.h` | 原子操作：CAS、原子加减、内存屏障 |

### 26.1.2 平台实现模式

每个平台在对应的 `Platform/XXX/` 目录下提供特化实现：

```
Core/Public/HAL/
├── Platform.h                    // 平台检测宏定义
├── PlatformProcess.h             // 通用接口
├── PlatformMemory.h
├── ...
│
Core/Private/
├── Windows/WindowsPlatformProcess.cpp
├── Linux/LinuxPlatformProcess.cpp
├── Mac/MacPlatformProcess.cpp
├── Android/AndroidPlatformProcess.cpp
├── IOS/IOSPlatformProcess.cpp
└── ...
```

**条件编译模式**：

```cpp
// FPlatformProcess 选择机制
#if PLATFORM_WINDOWS
    typedef FWindowsPlatformProcess FPlatformProcess;
#elif PLATFORM_LINUX
    typedef FLinuxPlatformProcess FPlatformProcess;
#elif PLATFORM_ANDROID
    typedef FAndroidPlatformProcess FPlatformProcess;
// ...
#endif
```

---

## 26.2 各平台 RHI 后端选择

### 26.2.1 RHI 后端映射

| 平台 | 默认 RHI | 可选 RHI | 说明 |
|------|---------|---------|------|
| Windows | D3D12 | D3D11, Vulkan | D3D12 为 UE5 默认 |
| Linux | Vulkan | OpenGL | Vulkan 为首选 |
| macOS | Metal | — | 仅支持 Metal |
| iOS | Metal | — | 仅支持 Metal |
| Android | Vulkan | OpenGL ES 3.1 | 高端设备优先 Vulkan |
| PlayStation | AGC (GNM) | — | 平台专属 API |
| Xbox | D3D12 | — | 平台定制 D3D12 |
| Nintendo Switch | NVN / Vulkan | — | 平台专属 API |

### 26.2.2 RHI 选择机制

```cpp
// 运行时 RHI 创建（简化流程）
FDynamicRHI* PlatformCreateDynamicRHI()
{
    // 1. 检查命令行参数 -d3d11, -d3d12, -vulkan, -metal
    // 2. 检查 DefaultGraphicsRHI 配置
    // 3. 回退到平台默认值

    #if PLATFORM_WINDOWS
        return new FD3D12DynamicRHI();      // 默认
    #elif PLATFORM_ANDROID
        if (SupportsVulkan())
            return new FVulkanDynamicRHI();
        else
            return new FOpenGLDynamicRHI();  // 回退
    #endif
}
```

### 26.2.3 Feature Level

```
ERHIFeatureLevel:
  ES3_1    → OpenGL ES 3.1 / Vulkan Mobile   (移动端)
  SM5      → D3D11 / Vulkan Desktop           (PC 标准)
  SM6      → D3D12 / Vulkan 1.3              (PC 高端，支持光追)
```

---

## 26.3 移动端渲染路径

### 26.3.1 移动端渲染架构总览

**核心源文件**：

| 文件 | 行数 | 职责 |
|------|------|------|
| `MobileShadingRenderer.cpp` | 主文件 | `FMobileSceneRenderer::Render()` 主渲染函数 |
| `MobileBasePassRendering.h/cpp` | — | Base Pass Shader 定义与光照策略 |
| `MobileBasePass.cpp` | — | Base Pass 执行 |
| `MobileDeferredShadingPass.h/cpp` | — | 移动端延迟着色 |
| `MobileDistortionPass.h/cpp` | — | 扰动效果 |
| `MobileSeparateTranslucencyPass.h/cpp` | — | 分离半透明 |
| `MobileFogRendering.cpp` | — | 雾渲染 |
| `MobileLocalLightsBuffer.cpp` | — | 局部灯光缓冲区 |
| `MobileReflectionEnvironmentCapture.h/cpp` | — | 天空反射捕获 |
| `MobileSSR.h/cpp` | — | 屏幕空间反射 |
| `MobileDecalRendering.cpp` | — | 贴花渲染 |
| `MobileSingleLayerWaterRendering.cpp` | — | 单层水体 |
| `MobileTranslucentRendering.cpp` | — | 半透明渲染 |
| `ShadowSetupMobile.cpp` | — | 移动端阴影设置 |
| `PostProcess/PostProcessMobile.h/cpp` | — | 移动端后处理 |
| `PostProcess/PostProcessAmbientOcclusionMobile.h/cpp` | — | 移动端 SSAO |

**Shader 文件**（`Engine/Shaders/Private/`）：

| 文件 | 职责 |
|------|------|
| `MobileBasePassCommon.ush` | Base Pass 公共定义 |
| `MobileBasePassVertexShader.usf` | 顶点 Shader |
| `MobileBasePassPixelShader.usf` | 像素 Shader |
| `MobileDeferredShading.usf` | 延迟着色 Shader |
| `MobileDeferredUtils.usf` | 延迟工具函数 |
| `MobileFog.usf` | 雾 Shader |
| `MobileGGX.ush` | GGX 高光 |
| `MobileLightingCommon.ush` | 光照公共函数 |
| `MobileLocalLightsBuffer.usf` | 局部灯光 Shader |
| `MobileSSR.ush` | SSR Shader |
| `PostProcessMobile.usf` | 后处理 Shader |

### 26.3.2 FMobileSceneRenderer

```cpp
class FMobileSceneRenderer : public FSceneRenderer
{
    // 渲染模式标志
    bool bGammaSpace;                    // 是否 Gamma 空间（LDR 模式）
    bool bDeferredShading;               // 是否启用移动端延迟着色
    bool bRequiresDBufferDecals;         // DBuffer 贴花支持
    bool bUseVirtualTexturing;           // 虚拟纹理
    bool bSupportsSimpleLights;          // 简单光支持
    bool bTonemapSubpass;                // 子 Pass 色调映射
    bool bRequiresMultiPass;             // 多 Pass 渲染（MSAA/半透明分离）
    bool bIsFullDepthPrepassEnabled;     // 全深度预 Pass
    bool bEnableClusteredLocalLights;    // 聚类局部光
    bool bEnableClusteredReflections;    // 聚类反射捕获
};
```

### 26.3.3 移动端前向渲染 vs 延迟渲染

UE5 移动端支持两种渲染路径：

```
┌─────────────────────────────────────────────────────────────────────┐
│                    移动端渲染路径选择                                │
│                                                                     │
│  ┌──────────────────────┐     ┌──────────────────────────┐         │
│  │   前向渲染 (Forward) │     │   延迟渲染 (Deferred)    │         │
│  │   (默认)              │     │   (高端设备)              │         │
│  ├──────────────────────┤     ├──────────────────────────┤         │
│  │ • 单 Pass 光照       │     │ • GBuffer + 光照 Pass    │         │
│  │ • 低带宽消耗         │     │ • 支持更多灯光           │         │
│  │ • 适合大部分设备     │     │ • 需要 Framebuffer Fetch │         │
│  │ • 灯光数量受限       │     │ • 或 Pixel Local Storage │         │
│  │ • 每物体计算所有光照 │     │ • 逐灯光 Pass            │         │
│  └──────────────────────┘     └──────────────────────────┘         │
│                                                                     │
│  选择依据: IsMobileDeferredShadingEnabled(ShaderPlatform)          │
│  • Vulkan 高端 Android（Adreno、Mali 高端）→ 延迟                  │
│  • 部分 iOS 设备 → 延迟                                            │
│  • 其余设备 → 前向                                                  │
└─────────────────────────────────────────────────────────────────────┘
```

### 26.3.4 移动端前向渲染管线

#### 完整渲染流程

```
FMobileSceneRenderer::Render() [前向路径]
│
├── 1. 初始化
│   ├── InitSystemTextures()                 // 系统纹理
│   ├── InitViews / EndInitViews()           // 视图初始化 + 实例剔除
│   ├── GatherAndSortLights()                // 灯光收集排序
│   ├── RenderSkyAtmosphereLookUpTables()    // 天空大气 LUT
│   └── InitLocalFogVolumesForViews()        // 局部雾体积
│
├── 2. 阴影
│   ├── RenderShadowDepthMaps()              // CSM + 局部光阴影深度
│   └── Distance Field Shadows (可选)        // 距离场阴影
│
├── 3. 深度预 Pass（若 bIsFullDepthPrepassEnabled）
│   ├── Full Depth Prepass                   // 全不透明物体深度
│   └── Resolve Scene Depth                  // 深度解析
│
├── 4. SSAO
│   └── Screen-Space Ambient Occlusion       // 移动端 SSAO
│
├── 5. 阴影投影
│   └── Shadow Projection Masks              // 级联阴影投影
│
├── 6. 局部灯光缓冲区
│   └── MergeLocalLightsToBuffer()           // 聚类灯光数据写入
│
├── 7. DBuffer 贴花
│   └── DBuffer Decal Rendering              // 贴花到 DBuffer
│
├── 8. 局部雾体积
│   └── Half-Res Local Fog Volume            // 半分辨率雾
│
├── 9. Base Pass（前向单 Pass / 多 Pass）
│   │
│   │ [单 Pass 模式]
│   ├── Masked Depth Prepass                 // 遮罩物体深度
│   ├── Mobile Base Pass (Opaques)           // ★ 不透明物体（含光照计算）
│   ├── Opaque Sky Rendering                 // 天空渲染
│   ├── Mesh Decals                          // 网格贴花
│   ├── Translucency Rendering               // 半透明
│   ├── Fog Rendering                        // 雾
│   └── Occlusion Queries                    // 遮挡查询
│   │
│   │ [多 Pass 模式]（MSAA / 半透明分离）
│   ├── Pass 1: Opaque                       // 不透明 Pass
│   └── Pass 2: Translucency                 // 半透明 Pass
│
├── 10. 自定义渲染 Pass
│   └── Scene Captures / Reflection Captures
│
├── 11. 速度 Pass
│   └── Velocity Rendering                   // 运动向量
│
├── 12. 不透明 FX
│   └── GPU Particles Post-Opaque
│
└── 13. 后处理
    └── Mobile Post-Processing Chain
        ├── Mobile Bloom
        ├── Mobile Tonemap (or Subpass)
        ├── Color Grading
        └── Final Output
```

#### 前向光照计算

在前向渲染中，Base Pass 的像素 Shader 直接计算光照：

```
Mobile Base Pass Pixel Shader:
│
├── 材质属性求值
│   ├── BaseColor
│   ├── Roughness / Metallic / Specular
│   └── Normal / AO / Emissive
│
├── 平行光计算
│   ├── Lambert 漫反射
│   ├── MobileGGX 高光（简化 GGX）
│   └── CSM 阴影采样
│
├── 局部灯光（若启用聚类光照）
│   ├── 从 LocalLightsBuffer 读取
│   └── 遍历影响当前像素的灯光
│
├── 天空光 / 环境光
│   ├── SH 球谐光照
│   └── 反射捕获采样
│
├── 顶点雾 / 像素雾
│   └── 指数高度雾混合
│
└── 输出 SceneColor
```

### 26.3.5 移动端延迟渲染管线

#### 延迟渲染 GBuffer 布局

```
┌─────────────────────────────────────────────────────────────┐
│               移动端 GBuffer 布局                            │
├──────────┬──────────┬───────────────────────────────────────┤
│  Target  │  格式    │  内容                                  │
├──────────┼──────────┼───────────────────────────────────────┤
│ GBufferA │ R8G8B8A8 │ Normal.xy (编码) + PerObjectData      │
├──────────┼──────────┼───────────────────────────────────────┤
│ GBufferB │ R8G8B8A8 │ Metallic | Specular | Roughness       │
│          │          │ ShadingModelId                         │
├──────────┼──────────┼───────────────────────────────────────┤
│ GBufferC │ R8G8B8A8 │ BaseColor.rgb | AO                    │
├──────────┼──────────┼───────────────────────────────────────┤
│ GBufferD │ R8G8B8A8 │ CustomData（可选）                     │
├──────────┼──────────┼───────────────────────────────────────┤
│ DepthAux │ R16F/R32F│ 辅助深度（Framebuffer Fetch 使用）    │
├──────────┼──────────┼───────────────────────────────────────┤
│ SceneColor│ R11G11B10│ 最终颜色输出                          │
└──────────┴──────────┴───────────────────────────────────────┘
```

#### 子 Pass 架构（Vulkan / Metal）

移动端延迟渲染利用 **Render Pass Subpass** 实现高效的 GBuffer 访问，避免中间纹理读写：

```
┌──────────────────────────────────────────────────────────────┐
│            移动端延迟渲染 Subpass 流程                        │
│                                                              │
│  Render Pass Begin                                           │
│  │                                                           │
│  ├── Subpass 0: Base Pass                                    │
│  │   ├── 写入: SceneColor, GBufferA/B/C/D, SceneDepth       │
│  │   └── 所有不透明几何体的材质属性输出                      │
│  │                                                           │
│  ├── Subpass 1: Decals                                       │
│  │   ├── 读取: SceneDepth (InputAttachment)                  │
│  │   └── 写入: SceneColor, GBufferA/B/C                      │
│  │                                                           │
│  ├── Subpass 2: Deferred Shading                             │
│  │   ├── 读取: GBufferA/B/C/D, SceneDepth (InputAttachment) │
│  │   ├── 逐灯光光照计算                                     │
│  │   └── 写入: SceneColor                                    │
│  │                                                           │
│  Render Pass End                                             │
│                                                              │
│  特点:                                                       │
│  • GBuffer 数据在 Tile Memory 中传递，不写回主存            │
│  • 带宽消耗接近前向渲染                                     │
│  • 需要 Framebuffer Fetch 或 Pixel Local Storage 支持       │
│  • USE_GLES_FBF_DEFERRED 控制 FB Fetch 模式                 │
└──────────────────────────────────────────────────────────────┘
```

#### 延迟光照 Pass

```
Deferred Shading Pass (Subpass 2):
│
├── 全屏三角形绘制
│
├── 读取 GBuffer (InputAttachment / FBF)
│   ├── GBufferA → Normal
│   ├── GBufferB → Metallic, Specular, Roughness
│   ├── GBufferC → BaseColor, AO
│   └── SceneDepth → 重建世界位置
│
├── 平行光计算
│   ├── 漫反射 + 高光
│   └── CSM 阴影
│
├── 局部灯光（逐灯光 Pass 或聚类）
│   └── 从 LocalLightsBuffer 读取
│
├── 天空光 + 环境反射
│
└── 输出累加到 SceneColor
```

### 26.3.6 移动端光照策略

#### 局部灯光处理模式

通过 `EMobileLocalLightSetting` 枚举控制：

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| `LOCAL_LIGHTS_DISABLED` | 不支持动态局部灯光 | 低端设备 |
| `LOCAL_LIGHTS_ENABLED` | 逐 Shader 排列处理 | 中端设备（编译时间长） |
| `LOCAL_LIGHTS_BUFFER` | 结构化缓冲区聚类 | 高端设备（推荐） |

#### 阴影系统

```
移动端阴影限制:
├── 平行光: 最多 4 级联 CSM
│   ├── CSM 质量等级 0-3（PCF 采样数）
│   └── 距离裁剪
├── 点光源/聚光灯: 可选移动阴影
│   └── 单独 Shadow Depth Pass
├── 距离场阴影: 可选
├── 屏幕空间接触阴影: 可选
└── 不支持: VSM、光追阴影
```

### 26.3.7 半透明渲染

移动端支持三种半透明颜色传输模式：

```cpp
enum EMobileTranslucentColorTransmittanceMode
{
    DUAL_SRC_BLENDING,       // 双源混合（高端硬件）
    PROGRAMMABLE_BLENDING,   // 可编程混合 / FBF（中端）
    SINGLE_SRC_BLENDING      // 单源 Alpha 混合（回退）
};
```

### 26.3.8 移动端后处理

**源文件**：`PostProcess/PostProcessMobile.h/cpp`

移动端后处理是 PC 版的精简子集：

```
移动端后处理链:
│
├── SSAO（可选，移动端优化版）
│
├── Bloom（移动端优化）
│   ├── 降采样 + 模糊
│   └── 合成
│
├── Sun Merge（太阳 Bloom 合并）
│
├── Tonemap
│   ├── Subpass 模式（Vulkan 内联色调映射）
│   ├── HDR → LDR 转换
│   ├── Color Grading（LUT）
│   └── Film Grain（可选）
│
├── DOF（可选，简化版）
│
├── Motion Blur（可选）
│
└── FXAA（可选）
```

**Subpass Tonemap** 是移动端的关键优化——将色调映射作为渲染 Pass 的最后一个子 Pass 执行，避免额外的全屏纹理读写。

### 26.3.9 移动端 vs PC 渲染特性对比

| 特性 | PC 延迟渲染 | 移动端前向 | 移动端延迟 |
|------|-------------|-----------|-----------|
| 着色模式 | 延迟 | 前向 | 延迟 (Subpass) |
| GBuffer | 4-5 RT | 无 | 4-5 RT (Tile Memory) |
| 阴影技术 | VSM + CSM | CSM | CSM |
| Nanite | 支持 | 不支持 | 不支持 |
| Lumen | 支持 | 不支持 | 不支持 |
| 局部灯光 | 逐灯光 Pass | 聚类/禁用 | 逐灯光 Pass |
| 反射 | Lumen / SSR | 聚类捕获 | SSR (可选) |
| 半透明 | 前向渲染 | 前向渲染 | 前向渲染 |
| 后处理 | 完整链 | 精简链 | 精简链 |
| 带宽 | 高 | 低 | 中（Tile 优化） |
| TSR/TAA | TSR | FXAA/TAA | FXAA/TAA |
| 体积雾 | 完整 | 简化 | 简化 |
| 毛发 | Hair Strands | 简化 | 简化 |
| 光追 | 支持 | 不支持 | 不支持 |

### 26.3.10 移动端特有优化

#### 1. 顶点雾（Vertex Fog）

```
顶点 Shader 中计算雾因子，通过插值器传到像素 Shader
比像素级雾计算大幅节省 ALU 开销
CVar: CVarMobileDisableVertexFog
```

#### 2. Tile-Based Deferred Rendering (TBDR) 优化

```
移动端 GPU 架构特点:
┌─────────────────────────────────────────────────┐
│  Tile Memory (On-Chip)                          │
│  ┌────┬────┬────┬────┐                          │
│  │Tile│Tile│Tile│... │  每个 Tile ~32×32 像素   │
│  └────┴────┴────┴────┘                          │
│                                                 │
│  优化策略:                                       │
│  • 使用 Subpass 让数据留在 Tile Memory           │
│  • 避免 Resolve 到主存（Memoryless Attachments）│
│  • Depth Prepass 帮助 Early-Z 提前剔除          │
│  • 减少 Render Target 切换（Load/Store 操作）   │
└─────────────────────────────────────────────────┘
```

#### 3. Memoryless Render Targets

```
不需要保留到下一帧的中间 RT 标记为 Memoryless:
• GBuffer（延迟模式下仅 Tile 内使用）
• 中间深度缓冲
• 减少主存带宽 + 内存占用
```

#### 4. 简化 GGX 高光

```
移动端使用简化版 GGX（MobileGGX.ush）:
• 省略 Fresnel 分母中的高阶项
• 使用近似 Visibility 项
• 精度足够但 ALU 指令数大幅减少
```

#### 5. HDR / LDR 渲染

```
bGammaSpace = true:
  → LDR 渲染（R8G8B8A8 SceneColor）
  → 直接输出到屏幕
  → 最低带宽和内存消耗

bGammaSpace = false:
  → HDR 渲染（R11G11B10F 或 RGBA16F SceneColor）
  → 需要色调映射 Pass
  → 支持 Bloom、Eye Adaptation 等
```

### 26.3.11 移动端不支持的特性

以下 PC 特性在移动端不可用：

| 不可用特性 | 替代方案 |
|-----------|---------|
| Nanite | 传统 LOD 系统 |
| Lumen GI | 静态光照贴图 / SSGI (有限) |
| Lumen Reflections | 反射捕获 / 平面反射 |
| Virtual Shadow Maps | CSM + PCF |
| Hair Strands (完整) | 简化毛发渲染 |
| 光线追踪 | 屏幕空间技术 |
| TSR | FXAA / 简化 TAA |
| 体积云 (完整) | 简化天空渲染 |
| MegaLights | 有限灯光数量 |

### 26.3.12 关键 CVar

| CVar | 说明 |
|------|------|
| `r.Mobile.ForwardLocalLights` | 前向局部灯光模式 |
| `r.Mobile.EnableClusteredReflections` | 聚类反射 |
| `r.Mobile.EnableMovableSpotlightsShadow` | 可移动聚光灯阴影 |
| `r.Mobile.UseGPUSceneTexture` | GPU Scene 纹理 |
| `r.Mobile.AmbientOcclusion` | 移动端 SSAO |
| `r.Mobile.ScreenSpaceReflections` | 移动端 SSR |
| `r.Mobile.TonemapSubpass` | Subpass 色调映射 |
| `r.Mobile.DisableVertexFog` | 禁用顶点雾 |
| `r.Mobile.HDR` | HDR 渲染开关 |
| `r.Mobile.ShadingPath` | 着色路径选择 (0=前向, 1=延迟) |
| `r.MobileNumDynamicPointLights` | 动态点光源数量上限 |
| `r.Mobile.SceneColorFormat` | 场景颜色格式 |

---

## 26.4 主机平台特殊处理

### 26.4.1 主机平台优化

主机平台（PlayStation、Xbox、Nintendo Switch）有专属的 RHI 实现和渲染优化：

#### PlayStation

- **AGC / GNM** RHI — 直接访问 GPU 硬件
- 异步计算管线深度优化
- 专属内存管理（Onion / Garlic 内存区域）
- 使用 PlayStation-specific Shader 编译器

#### Xbox

- **D3D12 定制版** — 平台特化的 D3D12 实现
- DirectX Raytracing (DXR) 支持
- Sampler Feedback 支持
- Variable Rate Shading (VRS)
- Xbox Series X|S 针对不同硬件配置的自动缩放

#### Nintendo Switch

- **NVN / Vulkan** — NVIDIA 定制 API
- 内存受限优化（4GB 共享内存）
- 动态分辨率缩放
- 自定义 LOD 偏移

### 26.4.2 跨平台 Shader 编译

```
HLSL (UE5 Shader 源码)
  │
  ├──→ DXBC/DXIL    (Windows D3D11/D3D12)
  ├──→ SPIR-V       (Vulkan, 所有平台)
  ├──→ Metal SL     (macOS / iOS)
  ├──→ GLSL ES      (Android OpenGL)
  └──→ Platform SDK (PlayStation / Xbox / Switch)
```

**Shader 交叉编译工具链**：
- `ShaderConductor` — 微软的 Shader 交叉编译框架
- `DXC` — DirectX Shader Compiler（HLSL → DXIL / SPIR-V）
- `glslang` — SPIR-V 工具链
- 平台 SDK 自带编译器

### 26.4.3 Variable Rate Shading (VRS)

UE5 支持在部分平台使用 VRS 降低像素着色成本：

```
VRS 级别:
  1×1 — 全分辨率（默认）
  1×2 / 2×1 — 一个维度半分辨率
  2×2 — 1/4 分辨率

应用区域:
  • 画面边缘（Foveated Rendering）
  • 快速移动区域
  • 非焦点区域
```
