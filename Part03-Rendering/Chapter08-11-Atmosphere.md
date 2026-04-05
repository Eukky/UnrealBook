# 第8.11节 大气与天空

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/SkyAtmosphereRendering.h/cpp`、`Engine/Source/Runtime/Renderer/Private/VolumetricCloudRendering.h/cpp`、`Engine/Source/Runtime/Renderer/Private/VolumetricFog.h/cpp`

---

### 8.11.1 Sky Atmosphere

**源文件**：`SkyAtmosphereRendering.h/cpp`

基于物理的大气散射模型，使用预计算 LUT：

```
┌──────────────────────────────────────────────┐
│           Sky Atmosphere LUTs                │
│                                              │
│  1. Transmittance LUT                        │
│     大气透射率查找表                          │
│     维度: (Height, CosViewAngle)             │
│                                              │
│  2. Multi-Scattering LUT                     │
│     多重散射查找表                            │
│     维度: (Height, CosViewAngle)             │
│                                              │
│  3. Sky-View LUT                             │
│     天空视图查找表                            │
│     维度: (Azimuth, Elevation)               │
│                                              │
│  4. Aerial Perspective LUT                   │
│     大气透视查找表（3D）                      │
│     维度: (X, Y, Depth)                      │
└──────────────────────────────────────────────┘
```

### 8.11.2 体积云（Volumetric Cloud）

**源文件**：`VolumetricCloudRendering.h/cpp`

- 基于 Ray Marching 的体积云渲染
- 使用噪声纹理定义云形
- 支持异步计算（`r.VolumetricCloud.AsyncCompute`）
- 支持降分辨率渲染后重建

### 8.11.3 指数高度雾（Exponential Height Fog）

```
FogDensity = FogDensity0 * exp(-FogHeightFalloff * (Height - FogHeight))
```

- 支持两层雾密度
- 支持方向性散射（Directional Inscattering）
- 与体积雾（Volumetric Fog）协同

### 8.11.4 体积雾（Volumetric Fog）

**源文件**：`VolumetricFog.h/cpp`

使用 Froxel 网格的 3D 体积雾：

```
1. 注入阶段: 将灯光散射/吸收注入 3D Froxel 网格
2. 传播阶段: 沿视线方向累积散射
3. 合成阶段: 在最终渲染时从 Froxel 采样雾效果
```
