# 第8.6节 阴影系统

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/ShadowRendering.h/cpp`、`Engine/Source/Runtime/Renderer/Private/ShadowDepthRendering.h/cpp`

---

### 8.6.1 阴影类型总览

| 阴影类型 | 适用光源 | 技术特点 |
|----------|---------|---------|
| Cascaded Shadow Maps (CSM) | 平行光 | 多级联分辨率，近处高精度 |
| Virtual Shadow Maps (VSM) | 所有类型 | 虚拟化页面，按需渲染 |
| Per-Object Shadow | 移动物体 | 单独阴影图 |
| Distance Field Shadow | 平行光 | 基于 SDF 的软阴影 |
| Ray Traced Shadow | 所有类型 | 硬件光追（可选） |
| Contact Shadow | 所有类型 | 屏幕空间接触阴影 |

### 8.6.2 级联阴影图（CSM）

```
┌──────────────────────────────────────────────────┐
│              Cascaded Shadow Maps                │
│                                                  │
│   Camera ──▶ ┌─────┬─────┬─────┬──────┐        │
│              │ C0  │ C1  │ C2  │  C3  │        │
│              │近距 │中距  │远距 │最远距│        │
│              │高分 │中分  │低分 │最低分│        │
│              └─────┴─────┴─────┴──────┘        │
│                                                  │
│   每个级联独立的 Shadow Depth Pass               │
│   分辨率：通常 2048×2048 per cascade             │
│   PCF / PCSS 软阴影滤波                          │
└──────────────────────────────────────────────────┘
```
