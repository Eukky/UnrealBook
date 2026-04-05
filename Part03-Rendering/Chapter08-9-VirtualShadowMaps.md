# 第8.9节 Virtual Shadow Maps（UE5）

> **源码路径**：`Engine/Source/Runtime/Renderer/Private/VirtualShadowMaps/`

---

### 8.9.1 VSM 系统架构总览

Virtual Shadow Maps（虚拟阴影图）是 UE5 引入的全新阴影系统，取代传统级联阴影图。其核心理念是**虚拟化**——使用一张巨大的虚拟阴影纹理，仅按需为可见区域分配物理内存页。

**源文件目录**：`Engine/Source/Runtime/Renderer/Private/VirtualShadowMaps/`

| 文件 | 行数 | 职责 |
|------|------|------|
| `VirtualShadowMapArray.h/cpp` | ~6,300 | 核心 VSM 阵列管理 |
| `VirtualShadowMapCacheManager.h/cpp` | ~3,000 | 帧间缓存管理 |
| `VirtualShadowMapClipmap.h/cpp` | ~820 | 平行光 Clipmap |
| `VirtualShadowMapProjection.h/cpp` | ~960 | 阴影投影采样 |
| `VirtualShadowMapShaders.h` | ~80 | Shader 基类 |

**Shader 文件目录**：`Engine/Shaders/Private/VirtualShadowMaps/`（约 37 个 .usf/.ush 文件）

```
┌─────────────────────────────────────────────────────────────────┐
│                   VSM 架构总览                                    │
│                                                                   │
│   虚拟纹理空间                    物理页面池                      │
│   ┌──────────────┐              ┌──────────┐                     │
│   │ 16K×16K pages│    页表      │ 物理页面  │                    │
│   │ per shadow   │───────────▶│ 128×128   │                    │
│   │ map          │  (Virtual   │ texels    │                    │
│   │              │   → Physical)│ per page  │                    │
│   │  仅标记可见  │              │           │                    │
│   │  区域的页面  │              │ 按需分配  │                    │
│   └──────────────┘              │ LRU 驱逐  │                    │
│                                  └──────────┘                     │
│                                                                   │
│   支持:                                                           │
│   • 平行光 → Clipmap（多级联旋转平移）                            │
│   • 点光源/聚光灯 → 立方体面/锥体投影                            │
│   • 静态/动态几何体分离缓存                                       │
│   • 与 Nanite 深度集成（共享光栅化管线）                          │
└─────────────────────────────────────────────────────────────────┘
```

### 8.9.2 核心数据结构

#### FVirtualShadowMapArray

这是 VSM 系统的核心管理类，负责每帧的 VSM 资源管理：

```cpp
class FVirtualShadowMapArray
{
    // GPU 资源
    FRDGTextureRef PhysicalPagePoolRDG;     // 物理阴影深度存储（Texture2DArray）
    FRDGTextureRef PageTableRDG;            // 虚拟→物理页面映射表
    FRDGTextureRef PageFlagsRDG;            // 页面状态标志
    FRDGTextureRef PageReceiverMasksRDG;    // 8×8 接收者可见性掩码
    FRDGTextureRef HZBPhysicalArrayRDG;     // 分层 Z-Buffer
    FRDGBufferRef ProjectionDataRDG;        // 投影矩阵参数
    FRDGBufferRef CachedPageInfosRDG;       // 缓存页面元数据

    // 分配管理
    int32 NumFullShadowMaps;                // 完整 VSM 数量
    int32 NumSinglePageShadowMaps;          // 单页 VSM 数量
    int32 NumShadowMapSlots;                // 总 VSM 槽位
};
```

#### FVirtualShadowMapProjectionShaderData

每个灯光的投影变换数据，传递到 GPU Shader：

```cpp
struct FVirtualShadowMapProjectionShaderData
{
    FMatrix44f TranslatedWorldToShadowUVMatrix;  // 世界→阴影UV
    FMatrix44f ShadowViewToClipMatrix;           // 阴影视图→裁剪
    FVector3f LightDirection;                     // 光照方向
    uint32 LightType;                             // 光源类型
    float LightRadius;                            // 光源半径
    float LightSourceRadius;                      // 光源面积半径（软阴影）

    // Clipmap 专用
    FVector3f ClipmapWorldOriginOffset;           // Clipmap 原点偏移
    uint32 ClipmapLevel;                          // Clipmap 级别
};
```

### 8.9.3 页面管理系统

#### 虚拟地址空间

```
页面大小:         128×128 texels
虚拟空间:         128×128 pages (Level 0)
总虚拟分辨率:     16,384×16,384 texels
Mip 层级:         最多 8 级 (VSM_MAX_MIP_LEVELS)
单页 VSM 上限:    8,192 个 (VSM_MAX_SINGLE_PAGE_SHADOW_MAPS)
```

#### 页面标志位（Page Flags）

定义于 `VirtualShadowMapPageAccessCommon.ush`：

```
VSM_FLAG_ALLOCATED        (1<<0)  // 已分配物理内存
VSM_FLAG_DYNAMIC_UNCACHED (1<<1)  // 动态内容需重新渲染
VSM_FLAG_STATIC_UNCACHED  (1<<2)  // 静态内容需重新渲染
VSM_FLAG_DETAIL_GEOMETRY  (1<<3)  // 非粗糙页面
VSM_FLAG_PRIMARY_REQUEST  (1<<4)  // 主要可见性请求
VSM_FLAG_SECONDARY_REQUEST(1<<5)  // 次要预滤波请求

// 扩展标志
VSM_EXTENDED_FLAG_DYNAMIC_INITIALIZED   // 动态页面已初始化
VSM_EXTENDED_FLAG_STATIC_INITIALIZED    // 静态页面已初始化
VSM_EXTENDED_FLAG_INVALIDATE_DYNAMIC    // 需重新渲染动态内容
VSM_EXTENDED_FLAG_INVALIDATE_STATIC     // 需重新渲染静态内容
VSM_EXTENDED_FLAG_UNREFERENCED          // 本帧未被引用
```

#### 页面分配流程

```
┌────────────────────┐
│ 1. 页面标记        │  从屏幕像素/Froxel 反投影到阴影空间
│    BeginMarkPages  │  确定需要哪些虚拟页面
└────────┬───────────┘
         ▼
┌────────────────────┐
│ 2. 缓存失效        │  检查 Primitive 变化（移动/添加/删除）
│    ProcessInvalid  │  标记受影响页面需重新渲染
└────────┬───────────┘
         ▼
┌────────────────────┐
│ 3. 物理页面分配    │  为标记的虚拟页面分配物理内存
│    BuildPageAlloc  │  使用 LRU 策略驱逐未使用页面
└────────┬───────────┘
         ▼
┌────────────────────┐
│ 4. 更新页表        │  建立虚拟→物理映射关系
│    UpdatePageAddrs │  写入 PageTable 纹理
└────────────────────┘
```

### 8.9.4 Clipmap（平行光阴影）

**源文件**：`VirtualShadowMapClipmap.h/cpp`

平行光使用 Clipmap 方案，围绕相机位置组织多级联的阴影区域：

```cpp
class FVirtualShadowMapClipmap
{
    struct FLevelData
    {
        FMatrix ViewToClip;                // 级联视图→裁剪矩阵
        FVector WorldCenter;               // 级联世界中心
        FInt64Point CornerOffset;          // 页面空间角落偏移
        FVector2f DynamicDepthCullRange;   // Z 范围剔除
    };

    TArray<FLevelData> LevelData;          // 各级联数据
    int32 FirstLevel;                      // 起始级联（最精细）
    FMatrix WorldToLightViewRotationMatrix; // 世界→光照旋转
};
```

```
┌──────────────────────────────────────────────────┐
│              VSM Clipmap 层级结构                  │
│                                                    │
│   Level 6 (最精细):  覆盖约 64m，分辨率最高       │
│   Level 7:           覆盖约 128m                   │
│   Level 8:           覆盖约 256m                   │
│   ...                                              │
│   Level 15-18:       粗糙页面（Coarse Pages）      │
│   ...                                              │
│   Level 22 (最粗糙): 覆盖数公里范围                │
│                                                    │
│       ┌──────────────────────┐                    │
│       │    Level N+2         │                    │
│       │   ┌──────────────┐   │                    │
│       │   │   Level N+1  │   │                    │
│       │   │  ┌────────┐  │   │                    │
│       │   │  │Level N │  │   │                    │
│       │   │  │(Camera)│  │   │                    │
│       │   │  └────────┘  │   │                    │
│       │   └──────────────┘   │                    │
│       └──────────────────────┘                    │
│                                                    │
│   关键特性:                                        │
│   • 级联随相机平移而滚动（不重新渲染整张图）       │
│   • 静态几何体缓存不受相机移动影响                 │
│   • 使用 64-bit 精度避免浮点抖动                   │
└──────────────────────────────────────────────────┘
```

**CVar 配置**：
- `r.Shadow.Virtual.Clipmap.FirstLevel` (默认 6) — 最精细级别
- `r.Shadow.Virtual.Clipmap.LastLevel` (默认 22) — 最粗糙级别
- `r.Shadow.Virtual.Clipmap.FirstCoarseLevel` (默认 15) — 粗糙级别起始
- `r.Shadow.Virtual.Clipmap.ZRangeScale` (默认 1000.0) — 深度范围缩放

### 8.9.5 缓存系统

**源文件**：`VirtualShadowMapCacheManager.h/cpp`

VSM 的帧间缓存是其性能优势的关键所在。

#### FVirtualShadowMapArrayCacheManager

```cpp
class FVirtualShadowMapArrayCacheManager
{
    // 物理页面持久存储
    TRefCountPtr<IPooledRenderTarget> PhysicalPagePool;
    TRefCountPtr<IPooledRenderTarget> HZBPhysicalPagePoolArray;

    // 按灯光索引的缓存条目
    TMap<FVirtualShadowMapCacheKey, TSharedPtr<FVirtualShadowMapPerLightCacheEntry>> CacheEntries;

    // 前帧数据
    FVirtualShadowMapArrayFrameData PrevBuffers;

    // Primitive 追踪
    TBitArray<> CachePrimitiveAsDynamic;         // 标记动态 Primitive
    TArray<uint32> LastPrimitiveInvalidatedFrame; // 上次失效帧号
};
```

#### 静态 vs 动态缓存

```
┌──────────────────────────────────────────────────────────┐
│                    VSM 缓存策略                            │
│                                                            │
│   静态缓存 (Static Cache):                                │
│   • 适用于不移动的几何体                                   │
│   • 渲染一次后无限复用                                     │
│   • 仅在 Primitive 失效时重新渲染                          │
│   • 转换阈值: r.Shadow.Virtual.Cache.FramesStaticThreshold │
│     (默认 100 帧无失效 → 视为静态)                         │
│                                                            │
│   动态缓存 (Dynamic Cache):                               │
│   • 适用于移动/动画物体                                   │
│   • 每帧重新渲染受影响页面                                │
│   • 与静态缓存合并后输出最终阴影                          │
│                                                            │
│   Static + Dynamic = Final Shadow                         │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐            │
│   │ 静态页面 │ + │ 动态页面 │ = │ 最终阴影 │            │
│   │(缓存复用)│   │(每帧渲染)│   │          │            │
│   └──────────┘   └──────────┘   └──────────┘            │
└──────────────────────────────────────────────────────────┘
```

#### 缓存失效触发条件

| 触发条件 | 说明 |
|----------|------|
| Primitive 变换改变 | 物体移动/旋转/缩放 |
| Primitive 添加/删除 | 场景物体增减 |
| 可变形网格 | `bHasDeformableMesh` 标记的物体 |
| WPO 动画 | 基于距离阈值的 World Position Offset |
| 灯光移动 | Clipmap 级联平移/重定位 |
| 接收者可见性 | 像素/Froxel 标记可见页面变化 |

#### GPU 侧失效处理

通过 `VirtualShadowMapCacheGPUInvalidation.usf` 在 GPU 上执行：
- 处理 Primitive 实例更新
- 可选 HZB 遮挡测试（`r.Shadow.Virtual.Cache.InvalidateUseHZB`）
- 跳过被完全遮挡的 Primitive 的失效处理

### 8.9.6 渲染流程

#### Nanite 几何体渲染

```cpp
void FVirtualShadowMapArray::RenderVirtualShadowMapsNanite(...)
{
    // 1. 为每个 VSM Mip 创建 Nanite PackedView
    CreateMipViews();

    // 2. 执行 Nanite 剔除 + 光栅化
    //    Nanite 直接输出深度到 PhysicalPagePool
    Nanite::CullRasterize(CullingContext, RasterContext, ...);

    // 3. 收集性能反馈（HW/SW cluster 数量）
    //    用于动态分辨率调节
}
```

#### 非 Nanite 几何体渲染

```cpp
void FVirtualShadowMapArray::RenderVirtualShadowMapsNonNanite(...)
{
    // 1. 构建每页绘制命令
    //    Shader: VirtualShadowMapBuildPerPageDrawCommands.usf

    // 2. 渲染到未缓存页面
    //    使用 Shadow Depth Pass 的 Mesh 命令

    // 3. 可选 HZB 遮挡剔除
}
```

### 8.9.7 阴影投影（Projection）

**源文件**：`VirtualShadowMapProjection.h/cpp`
**Shader**：`VirtualShadowMapProjection.usf`

在主渲染管线的光照阶段，VSM 通过以下步骤采样阴影：

```
┌─────────────────────────────────────────────────────────┐
│                VSM 阴影投影流程                           │
│                                                           │
│  1. 像素世界位置 → 阴影 UV 空间变换                      │
│  2. 查询 PageTable → 获取物理页面地址                    │
│  3. SMRT 多射线采样（软阴影）                            │
│  4. 输出阴影因子到 SceneColor                            │
└─────────────────────────────────────────────────────────┘
```

#### SMRT（Screen-space Multi-Ray Tracing）

SMRT 是 VSM 实现软阴影的核心算法：

```
对每个屏幕像素:
  沿光照方向发射 N 条射线（默认 7 条）
  每条射线在阴影空间中步进 M 个采样点（默认 8 个）
  统计遮挡比例 → 得到半影过渡

  自适应射线数（r.Shadow.Virtual.SMRT.AdaptiveRayCount）:
  若检测到完全遮挡或完全可见 → 提前退出
```

### 8.9.8 动态分辨率管理

VSM 支持根据 GPU 负载动态调节阴影分辨率：

```
r.Shadow.Virtual.DynamicRes.MaxPagePoolLoadFactor (默认 0.85)
  → 当物理页面池使用率超过阈值时降低分辨率

r.Shadow.Virtual.DynamicRes.TimeBudgetMs
  → 基于渲染时间预算调节

r.Shadow.Virtual.DynamicRes.MaxResolutionLodBias (默认 2.0)
  → 最大降分辨率偏移量
```

### 8.9.9 资源开销

```
典型物理页面池配置:
  默认: 2,048 页 ≈ 32 MB 阴影深度数据
  含静态缓存: ≈ 64 MB（双阵列）
  含动态 HZB: 额外 8-16 MB

页表元数据开销:
  PageTable 纹理:      ~512 KB
  PageFlags 纹理:      ~512 KB
  PageReceiverMasks:   ~512 KB（若启用）
  ProjectionData:      动态，取决于灯光数量
  总元数据:            ~2-4 MB（典型场景）
```

### 8.9.10 关键 CVar

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.Shadow.Virtual.Enable` | 1 | 主开关 |
| `r.Shadow.Virtual.MaxPhysicalPages` | 2048 | 物理页面池容量 |
| `r.Shadow.Virtual.Cache` | 1 | 缓存开关 |
| `r.Shadow.Virtual.Cache.AllocateViaLRU` | 1 | LRU 分配策略 |
| `r.Shadow.Virtual.SMRT.RayCountDirectional` | 7 | 平行光 SMRT 射线数 |
| `r.Shadow.Virtual.SMRT.RayCountLocal` | 7 | 局部光 SMRT 射线数 |
| `r.Shadow.Virtual.SMRT.SamplesPerRayDirectional` | 8 | 平行光每射线采样数 |
| `r.Shadow.Virtual.NormalBias` | 0.5 | 法线偏移 |
| `r.Shadow.Virtual.ScreenRayLength` | 0.015 | 接收者偏移距离 |
| `r.Shadow.Virtual.UseHZB` | 1 | HZB 遮挡剔除 |
| `r.Shadow.Virtual.MarkPixelPages` | 1 | 像素级页面标记 |
| `r.Shadow.Virtual.MarkPagesUsingFroxels` | 1 | Froxel 页面标记 |
