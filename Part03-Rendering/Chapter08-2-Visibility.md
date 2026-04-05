# 第8.2节 可见性与遮挡剔除

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/SceneVisibility.h/cpp`

---

### 8.2.1 可见性判定系统

**源文件**：`SceneVisibility.h/cpp`

可见性系统负责确定当前帧哪些 Primitive 需要渲染。主要执行以下阶段：

#### 视锥剔除（Frustum Culling）

```
┌─────────────────────────────────────────────┐
│            Camera Frustum Culling            │
│                                             │
│  对场景中所有 Primitive 执行视锥体测试：      │
│                                             │
│  for each Primitive:                        │
│    BoundingSphere vs 6 Frustum Planes       │
│    → Inside / Outside / Intersect           │
│                                             │
│  使用 SIMD 并行化批量测试                    │
│  支持 Distance Culling（距离剔除）           │
└─────────────────────────────────────────────┘
```

#### HZB 遮挡剔除（Hierarchical Z-Buffer Occlusion）

```
┌──────────────────────────────────────────────┐
│         HZB Occlusion Culling                │
│                                              │
│  1. 上一帧深度构建 HZB Mipmap 金字塔         │
│  2. 将物体包围盒投影到屏幕空间               │
│  3. 在合适的 Mip 层级采样 HZB               │
│  4. 比较物体最近深度 vs HZB 最远深度         │
│  5. 若物体完全被遮挡 → 剔除                  │
│                                              │
│  ┌───┐                                       │
│  │ Z │ ← Mip 0 (全分辨率深度)               │
│  ├───┤                                       │
│  │ Z │ ← Mip 1 (1/2 分辨率, max depth)      │
│  ├───┤                                       │
│  │ Z │ ← Mip 2 (1/4 分辨率, max depth)      │
│  └───┘                                       │
└──────────────────────────────────────────────┘
```

#### 软件遮挡剔除（Software Occlusion）

在没有 GPU 查询支持时使用 CPU 光栅化做保守遮挡测试。主要用于大型遮挡体（如建筑）。

### 8.2.2 FInstanceCullingManager

**源文件**：`InstanceCulling/InstanceCullingManager.h/cpp`

GPU 驱动的实例剔除系统，通过 Compute Shader 执行大规模实例级别的可见性测试：

- 支持视锥剔除 + HZB 遮挡剔除
- 生成 Indirect Draw Arguments
- 与 Nanite 实例剔除共享基础设施
- 多视图支持（VR 立体渲染、阴影 Pass 等）
