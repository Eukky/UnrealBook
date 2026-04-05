# 第29.5节 GPU Profiling

> **源码路径**：
> - `Engine/Source/Runtime/RHI/Public/RHIGPUReadback.h`
> - `Engine/Source/Runtime/Renderer/Private/SceneRendering.cpp`
> - `Engine/Source/Runtime/RenderCore/Public/ProfilingDebugging/RealtimeGPUProfiler.h`
> - `Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp`

## 1. 概述

GPU Profiling 是优化渲染性能的核心技能。当 `stat unit` 显示 GPU 时间是帧时间瓶颈时，需要深入分析 GPU 各 Pass 的耗时、Shader 复杂度和带宽使用。UE5 提供了内置的 GPU 统计工具，同时支持 RenderDoc、PIX 等外部工具的集成。

## 2. GPU Profiling 工具链

```
内置工具:
├─ stat GPU                  // GPU Pass 计时
├─ stat RHI                  // 资源统计
├─ ProfileGPU                // GPU 详细报告
├─ r.ShowMaterialDrawEvents  // 材质级事件
├─ Shader Complexity View    // Shader 复杂度可视化
├─ Buffer Visualization      // GBuffer 可视化
└─ Unreal Insights (GPU Channel)

外部工具:
├─ RenderDoc               // 帧捕获与分析
├─ PIX (Windows/Xbox)      // Microsoft GPU 分析
├─ Nsight Graphics (NVIDIA) // NVIDIA GPU 分析
├─ Radeon GPU Profiler (AMD) // AMD GPU 分析
└─ Xcode GPU Tools (Apple) // Metal 分析
```

## 3. stat GPU 详解

```
stat GPU 显示内容:
┌────────────────────────────────────────────────────┐
│ GPU Frame Time: 12.34 ms                            │
│                                                    │
│ ├─ PrePass (Z-PrePass):        0.45 ms             │
│ ├─ BasePass:                   2.31 ms             │
│ ├─ ShadowDepths:               1.89 ms             │
│ ├─ Lighting:                   2.56 ms             │
│ │   ├─ DirectLighting:         1.23 ms             │
│ │   ├─ IndirectLighting:       0.89 ms             │
│ │   └─ ReflectionEnvironment:  0.44 ms             │
│ ├─ Translucency:               0.78 ms             │
│ ├─ PostProcessing:             1.95 ms             │
│ │   ├─ TemporalAA:            0.45 ms             │
│ │   ├─ Bloom:                  0.34 ms             │
│ │   ├─ MotionBlur:             0.28 ms             │
│ │   └─ Tonemap:                0.12 ms             │
│ ├─ Lumen:                      1.85 ms             │
│ │   ├─ LumenScene:            0.67 ms             │
│ │   ├─ LumenRadiosity:        0.58 ms             │
│ │   └─ LumenReflections:      0.60 ms             │
│ └─ Nanite:                     0.55 ms             │
└────────────────────────────────────────────────────┘
```

## 4. ProfileGPU 命令

```
// 控制台输入 ProfileGPU 生成详细 GPU 报告
// 输出到日志和屏幕:

ProfileGPU
├─ 每个 RDG Pass 的耗时
├─ Draw Call 数量
├─ 三角形数量
├─ 资源状态转换
└─ 按层级缩进显示

// 也可用快捷键: Ctrl+Shift+Comma
```

## 5. RenderDoc 集成

```
UE5 内置 RenderDoc 集成:

启用方式:
├─ 启动参数: -renderdoc
├─ 插件: 启用 RenderDoc Plugin
└─ 快捷键: 默认无，可在 Plugin 中配置

使用流程:
[1] 启动带 RenderDoc 的 UE5
[2] 在需要分析的帧按下捕获键
[3] RenderDoc 自动打开并加载帧数据
[4] 分析:
    ├─ Event Browser: 逐 Draw Call 查看
    ├─ Pipeline State: 查看 Shader/状态
    ├─ Texture Viewer: 查看 RT 输出
    ├─ Mesh Viewer: 查看几何体
    └─ Performance Counters: GPU 计数器
```

## 6. 动态分辨率 (Dynamic Resolution)

```cpp
// r.ScreenPercentage 控制渲染分辨率
// 动态分辨率根据 GPU 负载自动调整

// 启用动态分辨率
r.DynamicRes.OperationMode = 2  // 0=Off, 1=Game, 2=Game+Editor

// 配置参数
r.DynamicRes.MinScreenPercentage = 50     // 最低 50%
r.DynamicRes.MaxScreenPercentage = 100    // 最高 100%
r.DynamicRes.FrameTimeBudget = 16.67      // 目标帧时间 (ms)
r.DynamicRes.TargetedGPUHeadroom = 0.9    // GPU 余量比例
r.DynamicRes.ChangePercentageThreshold = 2 // 最小变化阈值

// 动态分辨率工作原理
Frame N GPU Time = 14ms, Budget = 16.67ms
  → 余量充足, ScreenPercentage 可以提高

Frame N GPU Time = 20ms, Budget = 16.67ms
  → 超出预算, ScreenPercentage 降低
  → 新分辨率 = 当前 * (Budget / GPU Time)
  → 例: 100% * (16.67 / 20) = 83%
```

## 7. Shader 复杂度可视化

```
视口可视化模式:
├─ Shader Complexity
│   ├─ 颜色映射: 绿(简单) → 黄 → 红(复杂)
│   ├─ 基于指令数估算
│   └─ 帮助定位过度复杂的材质
│
├─ Shader Complexity with Quads
│   └─ 同上 + 显示 Quad Overdraw
│
├─ Light Complexity
│   └─ 每个像素受多少灯光影响
│
├─ Stationary Light Overlap
│   └─ 固定光源重叠区域
│
└─ Buffer Visualization
    ├─ BaseColor
    ├─ Metallic
    ├─ Roughness
    ├─ WorldNormal
    ├─ AmbientOcclusion
    ├─ Opacity
    └─ SceneDepth

// 控制台命令
viewmode ShaderComplexity
viewmode LightComplexity
viewmode LitComplexity
show Buffers          // 切换 Buffer 可视化
```

## 8. 常见 GPU 瓶颈

### 8.1 像素着色器瓶颈（最常见）

```
症状: BasePass 或 Lighting 耗时长
原因:
├─ 材质过于复杂（多层纹理、复杂数学）
├─ Overdraw 过高（半透明叠加）
├─ 光照计算密集（多动态光源）
└─ 后处理链过长

解决:
├─ 简化材质（减少纹理采样和指令数）
├─ 使用材质 LOD（远处用简化材质）
├─ 减少半透明 Overdraw
├─ 限制动态光源数量
└─ 裁剪后处理效果
```

### 8.2 顶点/几何瓶颈

```
症状: PrePass 耗时长, 三角形数过多
原因:
├─ 高面数模型未使用 LOD / Nanite
├─ 过多的小物体（Draw Call 开销）
└─ 顶点着色器复杂（WPO/骨骼蒙皮）

解决:
├─ 启用 Nanite（静态网格）
├─ 设置合理的 LOD 距离
├─ 合并小物体（HLOD / ISM）
├─ 使用 Mesh Distance Field 替代高面数遮挡体
└─ 简化 WPO 节点
```

### 8.3 带宽瓶颈

```
症状: 纹理密集区域帧率下降
原因:
├─ 高分辨率纹理过多
├─ GBuffer 写入带宽不足
├─ 过多的 Full-Screen Pass
└─ 未使用纹理压缩

解决:
├─ 降低纹理分辨率 / 使用流送
├─ 减少 GBuffer 通道
├─ 合并后处理 Pass
├─ 使用压缩纹理格式 (BC/ASTC)
└─ Virtual Texture 减少带宽
```

## 9. GPU 性能优化清单

```
渲染 Pass 优化:
□ 检查 stat GPU 中各 Pass 耗时
□ 优化耗时最长的 Pass
□ 减少 Shadow Cascades (CSM)
□ 调整 Lumen 质量设置
□ 配置 Nanite 参数

材质优化:
□ 检查 Shader Complexity 视图
□ 简化红色区域的材质
□ 使用材质 LOD
□ 减少纹理采样数
□ 避免不必要的 World Position Offset

Draw Call 优化:
□ 检查 stat scenerendering 中 Draw Calls 数
□ 使用 ISM / HISM 减少 Draw Call
□ 启用 Nanite (静态网格)
□ 使用 HLOD 合并远处物体
□ 材质合批（相同材质使用材质实例）

分辨率优化:
□ 启用动态分辨率
□ 配置合理的 ScreenPercentage 范围
□ 使用 TSR 上采样提升画质
□ 测试不同 r.ScreenPercentage 值的画质/性能权衡
```

## 10. Insights GPU 分析

```
Unreal Insights GPU 视图:
├─ 启用: -trace=gpu
├─ 显示每个 GPU Event 的耗时
├─ 可以按 Pass / Material / Mesh 分组
├─ 支持帧对比分析
└─ 时间线显示 GPU/CPU 并行度

GPU Event 命名:
├─ SCOPED_GPU_EVENT(RHICmdList, EventName)
├─ SCOPED_DRAW_EVENT(RHICmdList, EventName)
└─ RDG_EVENT_NAME("EventName")
```

## 11. 小结

GPU Profiling 的核心方法论：

| 步骤 | 工具 | 目标 |
|------|------|------|
| **识别瓶颈** | stat unit | 确认是 GPU 瓶颈 |
| **Pass 分析** | stat GPU / ProfileGPU | 找到最耗时的 Pass |
| **Shader 分析** | Shader Complexity / RenderDoc | 定位复杂材质 |
| **Draw Call** | stat scenerendering | 减少提交数量 |
| **分辨率** | 动态分辨率 + TSR | 平衡画质与性能 |
| **深度分析** | RenderDoc / PIX / Nsight | 帧级逐 Draw 分析 |
| **持续监控** | Unreal Insights GPU | 回归检测 |
