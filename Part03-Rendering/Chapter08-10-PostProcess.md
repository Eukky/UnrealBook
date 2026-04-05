# 第8.10节 后处理管线

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/PostProcess/`

---

### 8.10.1 后处理链概述

**源文件**：`PostProcess/` 目录

UE5 的后处理管线在所有场景渲染完成后执行，以固定顺序应用一系列全屏图像效果：

```
SceneColor (HDR)
     │
     ▼
┌─────────────────┐
│ Eye Adaptation  │  自动曝光 / 手动曝光
└────────┬────────┘
         ▼
┌─────────────────┐
│     Bloom       │  多层降采样 → 模糊 → 叠加
└────────┬────────┘
         ▼
┌─────────────────┐
│  Depth of Field │  BokehDOF / DiaphragmDOF（光圈模拟）
└────────┬────────┘
         ▼
┌─────────────────┐
│  Motion Blur    │  基于速度向量的运动模糊
└────────┬────────┘
         ▼
┌─────────────────┐
│   TSR / TAA     │  时序超分辨率 / 时序抗锯齿
└────────┬────────┘
         ▼
┌─────────────────┐
│ Lens Distortion │  镜头畸变
└────────┬────────┘
         ▼
┌─────────────────┐
│  Color Grading  │  LUT 颜色校正
└────────┬────────┘
         ▼
┌─────────────────┐
│  Tone Mapping   │  HDR → SDR（ACES / Filmic）
└────────┬────────┘
         ▼
┌─────────────────┐
│  FXAA (可选)    │  快速近似抗锯齿（若未用 TAA/TSR）
└────────┬────────┘
         ▼
┌─────────────────┐
│ UI Composition  │  最终 UI 合成输出
└─────────────────┘
```

### 8.10.2 TSR（Temporal Super Resolution）

**源文件**：`PostProcess/TemporalSuperResolution.cpp`

TSR 是 UE5 的核心时域超分辨率系统，替代传统 TAA：

- **输入**：低分辨率渲染结果 + 运动向量 + 深度
- **核心算法**：
  - 子像素抖动采样（Halton 序列）
  - 运动向量重投影历史帧
  - 邻域裁剪（Neighborhood Clamping）抗鬼影
  - 闪烁检测与抑制（`AddTSRMeasureFlickeringLuma`）
  - 薄几何体覆盖率检测
- **输出**：原始分辨率或更高分辨率的抗锯齿图像
- **性能**：支持 Screen Percentage（如 50% → 100% 超分）

### 8.10.3 Bloom

多层级降采样→高斯模糊→逐级叠加：

```
SceneColor
  → Downsample 1/2
    → Downsample 1/4
      → Downsample 1/8
        → Downsample 1/16
          → Downsample 1/32 (最模糊)
        ← Upsample + Blend
      ← Upsample + Blend
    ← Upsample + Blend
  ← Upsample + Blend
← Final Blend → SceneColor
```

### 8.10.4 Tone Mapping

UE5 支持多种色调映射曲线：
- **ACES**（Academy Color Encoding System）— 默认
- **Filmic** — 类似胶片的 S 曲线
- **Legacy** — UE4 风格
