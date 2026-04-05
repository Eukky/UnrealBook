# 第26.4节 主机平台特殊处理

> **源码路径**：`Engine/Source/Runtime/Core/Public/HAL/` & 各平台 SDK 集成目录

---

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
