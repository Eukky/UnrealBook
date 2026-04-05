# 第8.13节 Volumetric Lightmap 体积光照贴图源码解析

> **相关源码路径：**
> - `Engine/Source/Runtime/Engine/Public/PrecomputedVolumetricLightmap.h`
> - `Engine/Source/Runtime/Engine/Private/PrecomputedVolumetricLightmap.cpp`
> - `Engine/Source/Runtime/Engine/Public/PrecomputedVolumetricLightmapStreaming.h`
> - `Engine/Source/Runtime/Engine/Private/PrecomputedVolumetricLightmapStreaming.cpp`
> - `Engine/Source/Runtime/Engine/Public/WorldPartition/StaticLightingData/VolumetricLightmapGrid.h`
> - `Engine/Source/Runtime/Engine/Classes/Lightmass/VolumetricLightmapDensityVolume.h`
> - `Engine/Source/Programs/UnrealLightmass/Private/Lighting/AdaptiveVolumetricLightmap.cpp`
> - `Engine/Source/Runtime/Renderer/Private/LightMapRendering.h`
> - `Engine/Source/Runtime/Renderer/Private/LightMapRendering.cpp`
> - `Engine/Source/Runtime/Renderer/Private/VisualizeVolumetricLightmap.cpp`
> - `Engine/Source/Runtime/Renderer/Private/ScenePrivate.h`
> - `Engine/Shaders/Private/VolumetricLightmapShared.ush`
> - `Engine/Shaders/Private/VolumetricLightmapStreaming.usf`

---

## 8.13.1 系统概述

Volumetric Lightmap (VLM) 是 UE5 中用于为动态物体提供**预烘焙间接光照**的核心系统。它取代了旧版的 Indirect Lighting Cache (ILC)，采用基于**自适应 Brick 的稀疏体素结构**在三维空间中存储球谐函数 (Spherical Harmonics, SH) 编码的间接光照信息。

### 核心设计目标

1. **高质量间接光照**：3 阶 SH (9 个系数) 编码，支持方向性间接光
2. **自适应精度**：在几何体和光源附近使用更高密度的 Brick，空旷区域使用粗糙 mipmap
3. **流式加载**：支持 World Partition 场景中 Sub-Level 的 Brick 数据按需加载/卸载
4. **GPU 高效采样**：两级间接寻址 (Indirection Texture + Brick Atlas)，硬件 trilinear 过滤
5. **CPU 回退路径**：Mobile 平台支持 CPU 端三线性插值采样

### 系统架构总览

```
+------------------------------------------------------------------+
|                    Lightmass Baking Pipeline                      |
|                                                                   |
|  World Volume --> Adaptive Octree --> Irradiance Sampling         |
|       |               |                    |                      |
|  AVolumetricLightmap  3 mip levels    SH Coefficients            |
|  DensityVolume        (细/中/粗)       per voxel                  |
+------------------------------------------------------------------+
                            |
                            v
+------------------------------------------------------------------+
|              FPrecomputedVolumetricLightmapData                   |
|                                                                   |
|  +-------------------+    +----------------------------------+   |
|  | IndirectionTexture|    |       BrickData (Atlas)          |   |
|  | 3D, R8G8B8A8      |    |  AmbientVector    (PF_FloatR11  |   |
|  | (OffsetX,Y,Z,Mip) |--->|                    G11B10)      |   |
|  +-------------------+    |  SHCoefficients[6] (PF_R8G8B8A8)|   |
|                           |  SkyBentNormal     (PF_R8G8B8A8)|   |
|                           |  DirLightShadowing (PF_G8)      |   |
|                           +----------------------------------+   |
+------------------------------------------------------------------+
                            |
              +-------------+-------------+
              |                           |
              v                           v
     +------------------+     +----------------------+
     |   GPU Sampling   |     |   CPU Sampling       |
     | (SM5+ Desktop)   |     |   (Mobile/ES3.1)     |
     |                  |     |                      |
     | Texture3D.Load   |     | FilteredVolumeLookup |
     | + trilinear      |     | + cache TMap         |
     +------------------+     +----------------------+
```

### Brick 自适应八叉树结构

Volumetric Lightmap 的空间组织基于一个**多级 mipmap Brick 结构**。每个 Brick 是一个固定大小（通常 4x4x4）的体素块，通过 Indirection Texture 进行间接寻址：

```
                    Indirection Texture (低分辨率 3D 纹理)
                    +-------+-------+-------+-------+
                   /       /       /       /       /|
                  / mip2  / mip2  / mip0  / mip1  / |
                 /       /       /       /       /  |
                +-------+-------+-------+-------+   |
               /       /       /       /       /|  +
              / mip2  / mip1  / mip0  / mip0  / | /|
             /       /       /       /       /  |/ |
            +-------+-------+-------+-------+   + +
            | mip2  | mip1  |       |       |  /| /
            | 16x   | 4x    | mip0  | mip0  | / |/
            | cell  | cell  | 1x    | 1x    |/  +
            +-------+-------+-------+-------+  /
            | mip2  | mip2  | mip1  | mip0  | /
            | 空旷区 | 空旷区 | 中密度 | 高密度 |/
            +-------+-------+-------+-------+

            每个 Indirection Texel 指向 Brick Atlas 中的
            一个 4x4x4 (padded 5x5x5) Brick 块
```

**三级 mip 密度**（由 `AVolumetricLightmapDensityVolume` 控制）：

| Mip Level | Cell Size         | 适用区域         |
|-----------|-------------------|------------------|
| mip0      | DetailCellSize    | 静态几何体/光源附近 |
| mip1      | DetailCellSize * 4  | 中等密度区域      |
| mip2      | DetailCellSize * 16 | 空旷开阔区域      |

---

## 8.13.2 核心数据结构

### FVolumetricLightmapDataLayer

这是单个数据层的基础存储单元，同时实现了 `FResourceBulkDataInterface` 接口用于 GPU 纹理上传：

```cpp
// PrecomputedVolumetricLightmap.h
class FVolumetricLightmapDataLayer : public FResourceBulkDataInterface
{
public:
    TArray<uint8> Data;          // CPU 端原始数据
    int32 DataSize;              // 冗余存储，用于 Data 被 Discard 后统计
    EPixelFormat Format;         // 像素格式 (PF_FloatR11G11B10, PF_R8G8B8A8 等)
    FTextureRHIRef Texture;      // GPU 3D 纹理资源
    FUnorderedAccessViewRHIRef UAV; // 用于 Compute Shader 写入
    bool bNeedsCPUAccess;        // Mobile 路径需要保留 CPU 数据

    void CreateTexture(FRHICommandListBase& RHICmdList, FIntVector Dimensions);
    void CreateTargetTexture(FRHICommandListBase& RHICmdList, FIntVector Dimensions);
    void CreateUAV(FRHICommandListBase& RHICmdList);

    // FResourceBulkDataInterface 实现
    virtual const void* GetResourceBulkData() const override { return Data.GetData(); }
    virtual uint32 GetResourceBulkDataSize() const override;
    virtual void Discard() override;  // 非 CPU 访问时释放 Data
};
```

**关键设计**：`CreateTexture()` 使用 `SetInitActionBulkData(this)` 将自身作为 BulkData 源，RHI 层在创建 3D 纹理时直接从 `Data` 数组读取初始化数据，避免额外的拷贝。`Discard()` 在上传完成后释放 CPU 端数据（除非 `bNeedsCPUAccess` 为 true，即 Mobile 路径）。

### FVolumetricLightmapBasicBrickDataLayers

定义每个 Brick 的完整数据层组合：

```cpp
// PrecomputedVolumetricLightmap.h
struct FVolumetricLightmapBasicBrickDataLayers
{
    FVolumetricLightmapDataLayer AmbientVector;           // L0 SH (环境光)
    FVolumetricLightmapDataLayer SHCoefficients[6];       // L1-L2 SH 系数
    FVolumetricLightmapDataLayer SkyBentNormal;           // 天空遮蔽方向
    FVolumetricLightmapDataLayer DirectionalLightShadowing; // 主方向光阴影
};
```

**数据层详解**：

| 数据层 | Format | 每体素字节 | 含义 |
|--------|--------|-----------|------|
| `AmbientVector` | `PF_FloatR11G11B10` | 4 bytes | L0 SH 系数 (R/G/B 环境光强度) |
| `SHCoefficients[0]` | `PF_R8G8B8A8` | 4 bytes | Red 通道 L1 SH (Y1, Y2, Y3) + L2 部分 |
| `SHCoefficients[1]` | `PF_R8G8B8A8` | 4 bytes | Red 通道 L2 SH 剩余部分 |
| `SHCoefficients[2]` | `PF_R8G8B8A8` | 4 bytes | Green 通道 L1 SH |
| `SHCoefficients[3]` | `PF_R8G8B8A8` | 4 bytes | Green 通道 L2 SH |
| `SHCoefficients[4]` | `PF_R8G8B8A8` | 4 bytes | Blue 通道 L1 SH |
| `SHCoefficients[5]` | `PF_R8G8B8A8` | 4 bytes | Blue 通道 L2 SH |
| `SkyBentNormal` | `PF_R8G8B8A8` | 4 bytes | XYZ 方向 + W 遮蔽度 (可选) |
| `DirectionalLightShadowing` | `PF_G8` | 1 byte | 主方向光遮蔽系数 |

**每体素总计**：4 + 24 + 4 + 1 = **33 bytes**（含 SkyBentNormal 为 37 bytes）

### FVolumetricLightmapBrickData

继承自 `FVolumetricLightmapBasicBrickDataLayers`，增加了资源管理功能：

```cpp
// PrecomputedVolumetricLightmap.h
class FVolumetricLightmapBrickData : public FVolumetricLightmapBasicBrickDataLayers
{
public:
    int32 GetMinimumVoxelSize() const;  // 计算单体素最小字节数
    void ReleaseRHI();                   // 释放所有 GPU 纹理
    SIZE_T GetAllocatedBytes() const;    // 统计总内存占用

    void SetNeedsCPUAccess(bool InAccess); // 设置所有层的 CPU 保留标志
};
```

`GetMinimumVoxelSize()` 的实现排除了 `SkyBentNormal`（因为它是条件性存在的），用于计算 Brick Atlas 的最小分配单元。

### FPrecomputedVolumetricLightmapData

核心数据容器类，继承自 `FRenderResource`，由 `UMapBuildDataRegistry` 管理生命周期：

```cpp
// PrecomputedVolumetricLightmap.h
class FPrecomputedVolumetricLightmapData : public FRenderResource
{
public:
    // === 空间信息 ===
    FBox Bounds;                         // 世界空间包围盒
    bool bTransient;                     // 是否为临时数据（未持久化）

    // === Indirection 层 ===
    FIntVector IndirectionTextureDimensions;  // 间接纹理 3D 尺寸
    FVolumetricLightmapDataLayer IndirectionTexture; // 间接寻址纹理

    // === Brick 数据层 ===
    int32 BrickSize;                     // Brick 逻辑尺寸 (通常为 4)
    FIntVector BrickDataDimensions;      // Brick Atlas 的 3D 尺寸
    FVolumetricLightmapBrickData BrickData; // 所有 Brick 的实际光照数据

    // === Sub-Level Streaming 支持 ===
    TResourceArray<FIntVector> SubLevelBrickPositions;      // Sub-Level Brick 在 Indirection 中的坐标
    TResourceArray<FColor> IndirectionTextureOriginalValues; // 被覆盖前的原始 Indirection 值
    FBufferRHIRef SubLevelBrickPositionsBuffer;
    FShaderResourceViewRHIRef SubLevelBrickPositionsSRV;
    FBufferRHIRef IndirectionTextureOriginalValuesBuffer;
    FShaderResourceViewRHIRef IndirectionTextureOriginalValuesSRV;

    // === Atlas 管理 ===
    int32 BrickDataBaseOffsetInAtlas;     // 在全局 Atlas 中的起始偏移
    TArray<FPrecomputedVolumetricLightmapData*> SceneDataAdded;

    // === CPU 路径支持 (Mobile) ===
    TArray<uint8> CPUSubLevelIndirectionTable;
    TArray<FPrecomputedVolumetricLightmapData*> CPUSubLevelBrickDataList;

    // FRenderResource 接口
    virtual void InitRHI(FRHICommandListBase& RHICmdList) override;
    virtual void ReleaseRHI() override;

    void AddToSceneData(FPrecomputedVolumetricLightmapData* SceneData);
    void RemoveFromSceneData(FPrecomputedVolumetricLightmapData* SceneData,
                             int32 PersistentLevelBrickDataBaseOffset);
    void HandleDataMovementInAtlas(int32 OldOffset, int32 NewOffset);
};
```

### FPrecomputedVolumetricLightmap

Level 级别的 VLM 包装器，管理场景注册/注销：

```cpp
// PrecomputedVolumetricLightmap.h
class FPrecomputedVolumetricLightmap
{
public:
    FPrecomputedVolumetricLightmapData* Data;  // 指向实际数据，由渲染线程拥有

    void AddToScene(FSceneInterface* Scene, UMapBuildDataRegistry* Registry,
                    FGuid LevelBuildDataId, bool bIsPersistentLevel);
    void RemoveFromScene(FSceneInterface* Scene);
    void SetData(FRHICommandListBase& RHICmdList, FPrecomputedVolumetricLightmapData* NewData,
                 FSceneInterface* Scene);
    void ApplyWorldOffset(const FVector& InOffset);

private:
    bool bAddedToScene;
    TWeakObjectPtr<UMapBuildDataRegistry> SourceRegistry;
    FVector WorldOriginOffset;  // World Origin Rebasing 偏移
};
```

**生命周期保证**：`Data` 指针的有效性由 `ULevel::MapBuildData` 的 GC 可见性属性保证。`SourceRegistry` 持有弱引用，确保不会阻止 GC 回收。

### FVolumetricLightmapBrickAtlas

全局 Brick Atlas 管理器，作为 `TGlobalResource` 的单例存在：

```cpp
// PrecomputedVolumetricLightmap.h
class FVolumetricLightmapBrickAtlas : public FRenderResource
{
public:
    FVolumetricLightmapBrickTextureSet TextureSet;  // 所有 3D 纹理集合

    struct Allocation
    {
        FPrecomputedVolumetricLightmapData* Data = nullptr;
        int32 Size = 0;
        int32 StartOffset = 0;
    };

    TArray<Allocation> Allocations;  // 按偏移排序的分配列表

    void Insert(int32 Index, FPrecomputedVolumetricLightmapData* Data);
    void Remove(FPrecomputedVolumetricLightmapData* Data);

private:
    bool bInitialized;
    int32 PaddedBrickSize;  // BrickSize + 1 (用于过滤边界)
};

// 全局实例
extern TGlobalResource<FVolumetricLightmapBrickAtlas> GVolumetricLightmapBrickAtlas;
```

`Insert()` 和 `Remove()` 方法管理 Atlas 的线性分配。当某个 Level 的数据被添加/移除时，可能触发数据搬迁 (`HandleDataMovementInAtlas`)，此时通过 Compute Shader 更新 Indirection Texture 中的偏移引用。

### FVolumetricLightmapSceneData

场景级别的 VLM 数据聚合器，定义在 `ScenePrivate.h` 中：

```cpp
// ScenePrivate.h
class FVolumetricLightmapInterpolation
{
public:
    FVector4f IndirectLightingSHCoefficients0[3];  // RGB L0+L1 SH
    FVector4f IndirectLightingSHCoefficients1[3];  // RGB L2 SH (前4个)
    FVector4f IndirectLightingSHCoefficients2;      // RGB L2 SH (第9个系数)
    FVector4f IndirectLightingSHSingleCoefficient;  // 简化的单系数版本
    FVector4f PointSkyBentNormal;                   // 天空遮蔽法线+强度
    float DirectionalLightShadowing;                // 方向光阴影因子
    uint32 LastUsedSceneFrameNumber;                // 帧号 (用于缓存淘汰)
};

class FVolumetricLightmapSceneData
{
public:
    FVolumetricLightmapSceneData(FScene* InScene);

    bool HasData() const;
    void AddLevelVolume(const FPrecomputedVolumetricLightmap* InVolume,
                        EShadingPath ShadingPath, bool bIsPersistentLevel);
    void RemoveLevelVolume(const FPrecomputedVolumetricLightmap* InVolume);
    const FPrecomputedVolumetricLightmap* GetLevelVolumetricLightmap() const;

    // CPU 采样缓存 (Mobile 路径)
    TMap<FVector, FVolumetricLightmapInterpolation> CPUInterpolationCache;

    FPrecomputedVolumetricLightmapData GlobalVolumetricLightmapData;

private:
    FScene* Scene;
    FPrecomputedVolumetricLightmap GlobalVolumetricLightmap;
    const FPrecomputedVolumetricLightmap* PersistentLevelVolumetricLightmap;
    TArray<const FPrecomputedVolumetricLightmap*> LevelVolumetricLightmaps;
};
```

`GlobalVolumetricLightmapData` 是合并所有 Level 数据后的运行时统一视图。`CPUInterpolationCache` 使用世界坐标 `FVector` 作为 key 进行哈希查找，并通过 `LastUsedSceneFrameNumber` 实现基于帧号的缓存淘汰。

---

## 8.13.3 内存布局与 GPU 数据组织

### Indirection Texture 间接寻址纹理

Indirection Texture 是一个低分辨率的 3D 纹理（格式 `PF_R8G8B8A8`），每个 texel 编码了指向 Brick Atlas 的寻址信息：

```
+--------------------------------------------------+
|            Indirection Texture Texel              |
|                                                    |
|  byte[0] = BrickOffsetX   (Atlas 中的 X 偏移)     |
|  byte[1] = BrickOffsetY   (Atlas 中的 Y 偏移)     |
|  byte[2] = BrickOffsetZ   (Atlas 中的 Z 偏移)     |
|  byte[3] = BrickSize/MipFactor (该区域的 mip 尺度) |
+--------------------------------------------------+
```

**寻址流程**：

```
世界坐标 (World Position)
    |
    v
UV = WorldPos * VolumetricLightmapWorldToUVScale + VolumetricLightmapWorldToUVAdd
    |
    v
TexelCoord = UV * IndirectionTextureSize
    |
    v
IndirectionTexture.Load(TexelCoord) --> (BrickOffset.xyz, BrickSize)
    |
    v
BrickAtlasUV = (BrickOffset * PaddedBrickSize
               + frac(TexelCoord / BrickSize) * BrickSize + 0.5)
               * BrickTexelSize
```

### Brick Atlas 布局

所有 Level 的 Brick 数据被紧密排列在一组 3D 纹理中（即 `FVolumetricLightmapBrickTextureSet`）。每个 Brick 的逻辑大小为 `BrickSize` (4)，但实际存储使用 `PaddedBrickSize` (5) 来提供 trilinear 过滤所需的边界 padding：

```
Brick Atlas 3D 纹理 (每层一个 Texture3D):
+===========+===========+===========+===========+
|           |           |           |           |
|  Brick 0  |  Brick 1  |  Brick 2  |  Brick 3  |
| (5x5x5)  | (5x5x5)  | (5x5x5)  | (5x5x5)  |
|  padded   |  padded   |  padded   |  padded   |
|           |           |           |           |
+===========+===========+===========+===========+
|           |           |           |           |
|  Brick 4  |  Brick 5  |  ...      |  ...      |
| Level 0   | Level 1   |           |           |
| persistent| sub-level |           |           |
+===========+===========+===========+===========+

BrickDataDimensions = (NumBricksX * PaddedBrickSize,
                       NumBricksY * PaddedBrickSize,
                       NumBricksZ * PaddedBrickSize)
```

**Atlas 分配管理**：

```cpp
// PrecomputedVolumetricLightmap.cpp - Brick Atlas 分配
void FVolumetricLightmapBrickAtlas::Insert(int32 Index, FPrecomputedVolumetricLightmapData* Data)
{
    // Allocations 数组按 StartOffset 排序
    // 新数据追加到末尾或插入指定位置
    // 如果引起重排，触发 FCopyResidentBricksCS 进行 GPU 数据搬迁
}

void FVolumetricLightmapBrickAtlas::Remove(FPrecomputedVolumetricLightmapData* Data)
{
    // 移除后不立即压缩，标记为空洞
    // 后续 Insert 可能复用空洞或触发 defragmentation
}
```

### 完整的 GPU 纹理资源集

场景渲染时，以下 3D 纹理被绑定到 View Uniform Buffer 中：

```
View.VolumetricLightmapIndirectionTexture  --> IndirectionTexture (Texture3D<uint4>)
View.VolumetricLightmapBrickAmbientVector  --> AmbientVector     (Texture3D, R11G11B10F)
View.VolumetricLightmapBrickSHCoefficients0 --> SHCoefficients[0] (Texture3D, R8G8B8A8)
View.VolumetricLightmapBrickSHCoefficients1 --> SHCoefficients[1] (Texture3D, R8G8B8A8)
View.VolumetricLightmapBrickSHCoefficients2 --> SHCoefficients[2] (Texture3D, R8G8B8A8)
View.VolumetricLightmapBrickSHCoefficients3 --> SHCoefficients[3] (Texture3D, R8G8B8A8)
View.VolumetricLightmapBrickSHCoefficients4 --> SHCoefficients[4] (Texture3D, R8G8B8A8)
View.VolumetricLightmapBrickSHCoefficients5 --> SHCoefficients[5] (Texture3D, R8G8B8A8)
View.SkyBentNormalBrickTexture             --> SkyBentNormal      (Texture3D, R8G8B8A8)
View.DirectionalLightShadowingBrickTexture --> DirLightShadowing  (Texture3D, G8)

View.VolumetricLightmapWorldToUVScale      --> 世界坐标到 UV 的缩放
View.VolumetricLightmapWorldToUVAdd        --> 世界坐标到 UV 的偏移
View.VolumetricLightmapIndirectionTextureSize --> Indirection 纹理尺寸
View.VolumetricLightmapBrickSize           --> Brick 逻辑尺寸 (4)
View.VolumetricLightmapBrickTexelSize      --> 1.0 / BrickDataDimensions
```

---

## 8.13.4 烘焙流程 (Lightmass)

### 自适应体素化

Lightmass 中的 `AdaptiveVolumetricLightmap.cpp` 实现了自适应体素化算法：

```
1. 确定世界空间包围盒 (Bounds)
2. 根据 DetailCellSize 计算最细 mip0 的网格分辨率
3. 初始化整个空间为 mip2 (最粗粒度)
4. 对每个 mip level:
   a. 检测静态几何体的 Surface 占据情况
   b. 检测 Stationary/Static 光源的影响范围
   c. 查询 AVolumetricLightmapDensityVolume 的 AllowedMipLevelRange
   d. 在需要更高精度的区域细分到更细的 mip level
5. 为每个被占据的 Brick 执行光线追踪：
   a. 从 Brick 中每个体素中心发射半球采样光线
   b. 收集直接光照和间接反弹光照
   c. 编码为 3 阶 SH 系数
   d. 计算 Sky Bent Normal (天空可见性方向)
   e. 计算 Directional Light Shadowing
```

### SH 系数归一化

烘焙后的 SH 系数经过归一化处理以适应 UNORM 8-bit 存储。在 `FIrradianceBrickData::SetFromVolumeLightingSample` 中：

```
SHCoefficient_normalized = SHCoefficient / (AmbientValue * DenormalizationScale) * 0.5 + 0.5
```

其中 `DenormalizationScale` 是基于 SH basis 函数的缩放因子：

```cpp
// Shader 端的逆归一化 (VolumetricLightmapShared.ush)
float4 SHDenormalizationScales0 = float4(
    0.488603f / 0.282095f,   // Y1 / Y0
    0.488603f / 0.282095f,   // Y2 / Y0
    0.488603f / 0.282095f,   // Y3 / Y0
    1.092548f / 0.282095f);  // Y4 / Y0

float4 SHDenormalizationScales1 = float4(
    1.092548f / 0.282095f,       // Y5 / Y0
    4.0 * 0.315392f / 0.282095f, // Y6 / Y0
    1.092548f / 0.282095f,       // Y7 / Y0
    2.0 * 0.546274f / 0.282095f); // Y8 / Y0
```

### AVolumetricLightmapDensityVolume 密度控制

```cpp
// VolumetricLightmapDensityVolume.h
UCLASS(hidecategories=(Collision, Brush, Attachment, Physics, Volume), MinimalAPI)
class AVolumetricLightmapDensityVolume : public AVolume
{
    // AllowedMipLevelRange 控制该 Volume 内允许的 mip 范围
    // [0, 3] = 默认行为 (Volume 不生效)
    // [1, 3] = 禁止 mip0，节省内存
    // [0, 0] = 强制最高精度 (警告：大面积使用会极大增加内存和构建时间)
    UPROPERTY(EditAnywhere)
    FInt32Interval AllowedMipLevelRange;
};
```

当多个 Volume 重叠时，取**最小值（最高密度）**作为最终结果。

---

## 8.13.5 GPU 采样流程

### Shader 入口 (VolumetricLightmapShared.ush)

GPU 采样的核心入口函数是 `ComputeVolumetricLightmapBrickTextureUVs()`：

```hlsl
// VolumetricLightmapShared.ush
float3 ComputeVolumetricLightmapBrickTextureUVs(float3 WorldPosition)
{
    // Step 1: 世界坐标 --> Indirection UV
    float3 IndirectionVolumeUVs = clamp(
        WorldPosition * View.VolumetricLightmapWorldToUVScale
        + View.VolumetricLightmapWorldToUVAdd,
        0.0f, 0.99f);

    // Step 2: UV --> Indirection Texture texel 坐标
    float3 IndirectionTextureTexelCoordinate =
        IndirectionVolumeUVs * View.VolumetricLightmapIndirectionTextureSize;

    // Step 3: 采样 Indirection Texture (point sampling, Load)
    float4 BrickOffsetAndSize =
        View.VolumetricLightmapIndirectionTexture.Load(
            int4(IndirectionTextureTexelCoordinate, 0));

    // Step 4: 计算 Brick Atlas 中的精确 UV
    float PaddedBrickSize = View.VolumetricLightmapBrickSize + 1;
    return (BrickOffsetAndSize.xyz * PaddedBrickSize
           + frac(IndirectionTextureTexelCoordinate / BrickOffsetAndSize.w)
             * View.VolumetricLightmapBrickSize
           + 0.5f)
           * View.VolumetricLightmapBrickTexelSize;
}
```

**采样流程解析**：

```
                    WorldPosition
                         |
         +---------------+---------------+
         |                               |
    WorldToUVScale/Add              (仿射变换)
         |
    IndirectionVolumeUVs (0~0.99)
         |
    * IndirectionTextureSize
         |
    IndirectionTextureTexelCoordinate
         |
    Texture.Load() (Point Sampling)
         |
    BrickOffsetAndSize (xyz=偏移, w=mip尺度)
         |
    +----+----+
    |         |
    | BrickOffset * PaddedBrickSize  (Brick 在 Atlas 中的起始位置)
    |         |
    | + frac(TexelCoord / BrickSize) * BrickSize  (Brick 内的局部坐标)
    |         |
    | + 0.5f  (半像素偏移，对齐纹素中心)
    |         |
    | * BrickTexelSize  (归一化到 0~1 Atlas UV)
    |
    BrickTextureUVs (用于采样所有数据层)
```

### 3 阶 SH 重建

```hlsl
// VolumetricLightmapShared.ush
FThreeBandSHVectorRGB GetVolumetricLightmapSH3(float3 BrickTextureUVs)
{
    // 1. 采样 AmbientVector (L0)
    float3 AmbientVector = GetVolumetricLightmapAmbient(BrickTextureUVs);

    // 2. 采样 SHCoefficients[0,2,4] (RGB L1 + L2 前半)
    float4 SHCoefficients0Red   = Sample(SHCoefficients0, BrickTextureUVs) * 2 - 1;
    float4 SHCoefficients0Green = Sample(SHCoefficients2, BrickTextureUVs) * 2 - 1;
    float4 SHCoefficients0Blue  = Sample(SHCoefficients4, BrickTextureUVs) * 2 - 1;

    // 3. 逆归一化: 乘以 AmbientVector 和 DenormalizationScales
    SHCoefficients0Red *= AmbientVector.x * SHDenormalizationScales0;
    // ... Green, Blue 类似

    // 4. 采样 SHCoefficients[1,3,5] (RGB L2 后半)
    float4 SHCoefficients1Red   = Sample(SHCoefficients1, BrickTextureUVs) * 2 - 1;
    // ... 同样逆归一化

    // 5. 组装完整 3 阶 SH
    FThreeBandSHVectorRGB IrradianceSH;
    IrradianceSH.R.V0 = float4(AmbientVector.x, SHCoefficients0Red.xyz);
    IrradianceSH.R.V1 = float4(SHCoefficients0Red.w, SHCoefficients1Red.xyz);
    IrradianceSH.R.V2 = SHCoefficients1Red.w;
    // ... G, B 通道类似
    return IrradianceSH;
}
```

### Sampler 绑定策略

```hlsl
// VolumetricLightmapShared.ush
#if SUPPORTS_INDEPENDENT_SAMPLERS
    // 桌面平台：所有数据层共用一个 BilinearClampedSampler
    #define PIVSharedAmbientSampler View.SharedBilinearClampedSampler
    #define PIVSharedSampler0       View.SharedBilinearClampedSampler
    // ... 共用同一个 sampler，节省 sampler slot
#else
    // 移动平台：每层独立 sampler
    #define PIVSharedAmbientSampler View.VolumetricLightmapBrickAmbientVectorSampler
    #define PIVSharedSampler0       View.VolumetricLightmapTextureSampler0
    // ...
#endif
```

### 辅助采样函数

```hlsl
// 获取天空遮蔽法线 (用于 Sky Light 遮蔽)
float3 GetVolumetricLightmapSkyBentNormal(float3 BrickTextureUVs)
{
    return Texture3DSampleLevel(View.SkyBentNormalBrickTexture,
        VLSkyBentNormalSharedSampler, BrickTextureUVs, 0).xyz * 2 - 1;
}

// 获取方向光阴影遮蔽
float GetVolumetricLightmapDirectionalLightShadowing(float3 BrickTextureUVs)
{
    return Texture3DSampleLevel(View.DirectionalLightShadowingBrickTexture,
        VLDirectionalLightShadowingSampler, BrickTextureUVs, 0).x;
}
```

---

## 8.13.6 CPU 采样路径 (Mobile)

### 采样流程

Mobile 平台 (Feature Level ES3.1) 使用 CPU 端三线性插值。整个流程定义在 `LightMapRendering.cpp` 中：

```cpp
// LightMapRendering.cpp
void InterpolateVolumetricLightmap(
    FVector LookupPosition,
    const FVolumetricLightmapSceneData& VolumetricLightmapSceneData,
    FVolumetricLightmapInterpolation& OutInterpolation)
{
    // 1. 计算 Indirection 坐标
    const FVector IndirectionCoord = ComputeIndirectionCoordinate(
        LookupPosition, Bounds, IndirectionTextureDimensions);

    // 2. 采样 Indirection Texture (支持 Sub-Level)
    FIntVector IndirectionBrickOffset;
    int32 IndirectionBrickSize, SubLevelIndex;
    SampleIndirectionTextureWithSubLevel(IndirectionCoord, ...,
        IndirectionBrickOffset, IndirectionBrickSize, SubLevelIndex);

    // 3. 根据 SubLevelIndex 选择正确的 BrickData
    const auto& VLMData = *GlobalData.CPUSubLevelBrickDataList[SubLevelIndex];

    // 4. 计算 Brick 内的纹理坐标
    const FVector BrickTexCoord = ComputeBrickTextureCoordinate(
        IndirectionCoord, IndirectionBrickOffset,
        IndirectionBrickSize, VLMData.BrickSize);

    // 5. 三线性插值采样 AmbientVector
    const FVector AmbientVector = FilteredVolumeLookup<FFloat3Packed>(
        BrickTexCoord, VLMData.BrickDataDimensions,
        (const FFloat3Packed*)VLMData.BrickData.AmbientVector.Data.GetData());

    // 6. 采样并逆归一化 SH 系数 (共 6 层)
    // ... ReadSHCoefficient lambda 实现与 Shader 一致的逆归一化逻辑

    // 7. 组装输出 (乘以 INV_PI)
    OutInterpolation.IndirectLightingSHCoefficients0[0] =
        FVector4f(LQSH.R.V[0..3]) * INV_PI;
    // ...
}
```

### FilteredVolumeLookup 模板函数

```cpp
// PrecomputedVolumetricLightmap.h
template<typename VoxelDataType>
FLinearColor FilteredVolumeLookup(
    FVector Coordinate, FIntVector DataDimensions, const VoxelDataType* Data)
{
    FVector Fraction(FMath::Frac(Coordinate.X/Y/Z));
    // 对每个轴判断是否需要双线性插值
    FIntVector NeighborSize(Fraction.X > 0.001f ? 2 : 1, ...);

    FLinearColor Result(0);
    // 三重循环：最多 2x2x2 = 8 个邻近体素
    for (Z = 0..NeighborSize.Z)
      for (Y = 0..NeighborSize.Y)
        for (X = 0..NeighborSize.X)
        {
            float Weight = FilterWeight.X * FilterWeight.Y * FilterWeight.Z;
            int32 LinearIndex = (Z * DimY + Y) * DimX + X;
            Result += ConvertToLinearColor(Data[LinearIndex]) * Weight;
        }
    return Result;
}
```

**GPointFilteringThreshold** (0.001f) 用于优化：当坐标的小数部分接近 0 时跳过该轴的插值，将 8 次查找减少到最少 1 次。

### CPU 缓存策略

```cpp
// LightMapRendering.cpp - GetIndirectLightingCacheParameters
FVolumetricLightmapInterpolation* Interpolation =
    VolumetricLightmapSceneData->CPUInterpolationCache.Find(LookupPosition);

if (!Interpolation)
{
    Interpolation = &VolumetricLightmapSceneData->CPUInterpolationCache.Add(LookupPosition);
    InterpolateVolumetricLightmap(LookupPosition, *VolumetricLightmapSceneData,
                                  *Interpolation);
}

Interpolation->LastUsedSceneFrameNumber = SceneFrameNumber;
```

缓存以世界坐标为 key，通过 `TMap<FVector, FVolumetricLightmapInterpolation>` 实现。`LastUsedSceneFrameNumber` 用于逐帧淘汰不再使用的缓存条目，避免内存无限增长。

---

## 8.13.7 Sub-Level Streaming 架构

### 概述

在 World Partition 场景中，VLM 数据按 Sub-Level 分块存储和流式加载。Persistent Level 拥有完整的 Indirection Texture 和低密度基础 Brick 数据，Sub-Level 则携带高密度的局部 Brick 数据，通过 Compute Shader 实现动态的 Atlas 插入/移除。

### 流式数据结构

```
+---------------------------------------------------------------+
|              Persistent Level VLM Data                        |
|                                                               |
|  IndirectionTexture (完整, 包含所有区域)                        |
|  BrickData (基础低密度 Brick)                                  |
|                                                               |
|  当 Sub-Level 加载时:                                          |
|   - Sub-Level Brick 追加到 Atlas                              |
|   - IndirectionTexture 被 Patch 更新                          |
|                                                               |
|  当 Sub-Level 卸载时:                                          |
|   - IndirectionTexture 恢复为 OriginalValues                  |
|   - Sub-Level Brick 从 Atlas 移除                             |
+---------------------------------------------------------------+
```

### Compute Shader 管线

UE5 定义了 4 个专用 Compute Shader 用于管理 VLM Streaming：

#### 1. FPatchIndirectionTextureCS - 加载 Sub-Level

当 Sub-Level 加载时，将其 Brick 位置写入 Indirection Texture：

```cpp
// PrecomputedVolumetricLightmap.h
class FPatchIndirectionTextureCS : public FGlobalShader
{
    BEGIN_SHADER_PARAMETER_STRUCT(FParameters, )
        SHADER_PARAMETER(uint32, NumBricks)
        SHADER_PARAMETER(uint32, StartPosInNewVolume)  // Atlas 中的新偏移
        SHADER_PARAMETER_SRV(Buffer<uint>, SubLevelBrickPositions)
        SHADER_PARAMETER_UAV(RWTexture3D<uint4>, IndirectionTexture)
    END_SHADER_PARAMETER_STRUCT()
};
// Dispatch: (NumBricks / 64, 1, 1)
```

#### 2. FRemoveSubLevelBricksCS - 卸载 Sub-Level

恢复 Indirection Texture 到 Sub-Level 加载前的状态：

```cpp
class FRemoveSubLevelBricksCS : public FGlobalShader
{
    BEGIN_SHADER_PARAMETER_STRUCT(FParameters, )
        SHADER_PARAMETER(uint32, NumBricks)
        SHADER_PARAMETER(uint32, PersistentLevelBrickDataBaseOffset)
        SHADER_PARAMETER_SRV(Buffer<uint>, SubLevelBrickPositions)
        SHADER_PARAMETER_SRV(Buffer<uint4>, IndirectionTextureOriginalValues)
        SHADER_PARAMETER_UAV(RWTexture3D<uint4>, IndirectionTexture)
    END_SHADER_PARAMETER_STRUCT()
};
```

`IndirectionTextureOriginalValues` 存储了每个被覆盖位置的原始 Indirection 值，卸载时逐一恢复。

#### 3. FCopyResidentBricksCS - Atlas 数据搬迁

当 Atlas 需要重新分配时（例如新 Level 插入导致偏移变化），通过 Compute Shader 搬迁已有 Brick 数据：

```cpp
class FCopyResidentBricksCS : public FGlobalShader
{
    class FHasSkyBentNormal : SHADER_PERMUTATION_BOOL("HAS_SKY_BENT_NORMAL");
    using FPermutationDomain = TShaderPermutationDomain<FHasSkyBentNormal>;

    BEGIN_SHADER_PARAMETER_STRUCT(FParameters, )
        SHADER_PARAMETER(uint32, StartPosInOldVolume)
        SHADER_PARAMETER(uint32, StartPosInNewVolume)
        SHADER_PARAMETER_TEXTURE(Texture3D, AmbientVector)
        SHADER_PARAMETER_TEXTURE(Texture3D, SkyBentNormal)
        SHADER_PARAMETER_TEXTURE(Texture3D, DirectionalLightShadowing)
        SHADER_PARAMETER_UAV(RWTexture3D<float3>, OutAmbientVector)
        SHADER_PARAMETER_UAV(RWTexture3D<float4>, OutSkyBentNormal)
        SHADER_PARAMETER_UAV(RWTexture3D<float>, OutDirectionalLightShadowing)
    END_SHADER_PARAMETER_STRUCT()
};
```

SH 系数层通过 `FCopyResidentBrickSHCoefficientsCS` 单独拷贝（每层一次 Dispatch）。`FHasSkyBentNormal` Permutation 控制是否需要拷贝 SkyBentNormal 层。

#### 4. FMoveWholeIndirectionTextureCS - 重定位 Indirection Texture

当 Persistent Level 的 Brick 在 Atlas 中的基础偏移发生变化时，整体更新 Indirection Texture 中所有条目的偏移引用：

```cpp
class FMoveWholeIndirectionTextureCS : public FGlobalShader
{
    BEGIN_SHADER_PARAMETER_STRUCT(FParameters, )
        SHADER_PARAMETER(uint32, NumBricks)
        SHADER_PARAMETER(uint32, StartPosInOldVolume)
        SHADER_PARAMETER(uint32, StartPosInNewVolume)
        SHADER_PARAMETER_TEXTURE(Texture3D<uint4>, OldIndirectionTexture)
        SHADER_PARAMETER_UAV(RWTexture3D<uint4>, IndirectionTexture)
    END_SHADER_PARAMETER_STRUCT()
};
// Dispatch: (DimX/4, DimY/4, DimZ/4)
```

### AddToSceneData 流程

```cpp
// PrecomputedVolumetricLightmap.cpp
void FPrecomputedVolumetricLightmapData::AddToSceneData(
    FPrecomputedVolumetricLightmapData* SceneData)
{
    // 区分 Persistent Level (有 IndirectionTexture) 和 Sub-Level (无 IndirectionTexture)
    if (IndirectionTextureDimensions.GetMax() > 0)
    {
        // Persistent Level 路径:
        // 1. 复制 Bounds, BrickSize 等参数到 SceneData
        // 2. 用 FMoveWholeIndirectionTextureCS 创建新 IndirectionTexture
        //    将旧偏移映射到新的 Atlas 偏移
        // 3. 非 Editor 模式下 "偷" IndirectionTexture 避免重复持有
    }
    else
    {
        // Sub-Level 路径:
        // 1. InitRHIForSubLevelResources() 创建 GPU Buffer
        // 2. 用 FPatchIndirectionTextureCS 将 Sub-Level Brick 位置
        //    写入 SceneData 的 IndirectionTexture
        // 3. 更新 CPU 端 Sub-Level 索引表
    }
}
```

### World Partition Grid

```cpp
// VolumetricLightmapGrid.h
struct FVolumetricLightMapGridDesc
{
    // 网格描述信息
};

struct FVolumetricLightMapGridCell
{
    // 每个 Cell 包含一组 Sub-Level Brick 数据
    // 通过 BulkData 流式存储
};
```

---

## 8.13.8 RHI 资源初始化与释放

### InitRHI 流程

```cpp
// PrecomputedVolumetricLightmap.cpp
void FPrecomputedVolumetricLightmapData::InitRHI(FRHICommandListBase& RHICmdList)
{
    if (GetFeatureLevel() >= ERHIFeatureLevel::SM5)
    {
        // 1. 创建 Indirection Texture (3D, ShaderResource | UAV)
        if (IndirectionTextureDimensions.GetMax() > 0)
            IndirectionTexture.CreateTexture(RHICmdList, IndirectionTextureDimensions);

        // 2. 创建所有 BrickData 层的 3D 纹理
        if (BrickDataDimensions.GetMax() > 0)
        {
            BrickData.AmbientVector.CreateTexture(RHICmdList, BrickDataDimensions);
            for (int i = 0; i < 6; i++)
                BrickData.SHCoefficients[i].CreateTexture(RHICmdList, BrickDataDimensions);
            if (BrickData.SkyBentNormal.Data.Num() > 0)
                BrickData.SkyBentNormal.CreateTexture(RHICmdList, BrickDataDimensions);
            BrickData.DirectionalLightShadowing.CreateTexture(RHICmdList, BrickDataDimensions);
        }

        // 3. 注册到全局 Atlas
        GVolumetricLightmapBrickAtlas.Insert(INT_MAX, this);

        // 4. 释放 CPU 端数据 (已上传到 GPU)
        BrickData.ReleaseRHI();
    }
}
```

### ReleaseRHI 流程

```cpp
void FPrecomputedVolumetricLightmapData::ReleaseRHI()
{
    if (GetFeatureLevel() >= ERHIFeatureLevel::SM5)
    {
        // 1. 从全局 Atlas 注销
        GVolumetricLightmapBrickAtlas.Remove(this);

        // 2. 释放所有 GPU 纹理
        IndirectionTexture.Texture.SafeRelease();
        IndirectionTexture.UAV.SafeRelease();
        BrickData.ReleaseRHI();
    }
}
```

### 序列化

```cpp
// PrecomputedVolumetricLightmap.cpp
FArchive& operator<<(FArchive& Ar, FPrecomputedVolumetricLightmapData& Volume)
{
    // 版本化序列化
    Ar.UsingCustomVersion(FMobileObjectVersion::GUID);
    Ar.UsingCustomVersion(FRenderingObjectVersion::GUID);
    Ar.UsingCustomVersion(FUE5MainStreamObjectVersion::GUID);

    Ar << Volume.Bounds;
    Ar << Volume.IndirectionTextureDimensions;
    Ar << Volume.IndirectionTexture;  // FVolumetricLightmapDataLayer 序列化
    Ar << Volume.BrickSize;
    Ar << Volume.BrickDataDimensions;

    // 序列化所有数据层
    Ar << Volume.BrickData.AmbientVector;
    for (int i = 0; i < 6; i++)
        Ar << Volume.BrickData.SHCoefficients[i];
    Ar << Volume.BrickData.SkyBentNormal;
    Ar << Volume.BrickData.DirectionalLightShadowing;

    // VolumetricLightmapStreaming 版本后添加 Sub-Level 数据
    if (Ar.CustomVer(...) >= VolumetricLightmapStreaming)
    {
        Ar << Volume.SubLevelBrickPositions;
        Ar << Volume.IndirectionTextureOriginalValues;
    }
}
```

数据层序列化时会自动处理 `BGRA -> RGBA` 格式转换 (`ConvertBGRA8ToRGBA8ForLayer`)，确保跨平台一致性。

---

## 8.13.9 与 Lumen 的集成

在 Lumen Global Illumination 激活的场景中，Volumetric Lightmap 扮演**回退 (Fallback)** 角色：

1. **Lumen 未覆盖区域**：距离摄像机较远的动态物体超出 Lumen 的有效追踪范围时，退回到 VLM 采样
2. **Lumen Probe 初始化**：Lumen 的 Radiance Cache 可以使用 VLM 数据作为初始猜测值，加速收敛
3. **静态场景基础**：当 Lumen 处于 Detail Tracing 阶段，VLM 提供低频间接光照基底
4. **Mobile 路径**：Lumen 不支持的平台完全依赖 VLM 提供间接光照

实际使用中，材质的 Indirect Lighting 模式决定采样源：
- `VLM_VolumetricLightmap`：直接采样 VLM
- `VLM_SparseVolumeLightingSamples`：旧版 ILC 路径
- Lumen 开启时覆盖上述设置

---

## 8.13.10 与 Indirect Lighting Cache 的对比

| 特性 | Volumetric Lightmap | Indirect Lighting Cache |
|------|---------------------|------------------------|
| **数据来源** | Lightmass 预烘焙 | 运行时动态生成 |
| **空间结构** | 自适应 Brick 稀疏八叉树 | 固定均匀网格 |
| **SH 阶数** | 3 阶 (9 系数) | 2 阶 (4 系数) 或 3 阶 |
| **数据精度** | AmbientVector: R11G11B10F, SH: UNORM8 | Float 或 Half |
| **Sky 遮蔽** | 独立 SkyBentNormal 层 | 无专用层 |
| **方向光阴影** | 独立 DirectionalLightShadowing 层 | 无专用层 |
| **Streaming** | 支持 World Partition Sub-Level | 不支持 |
| **GPU 采样** | Texture3D trilinear + Indirection | Texture3D 或 uniform |
| **CPU 采样** | FilteredVolumeLookup + 缓存 | 直接查表 |
| **内存效率** | 自适应密度，空旷区极低开销 | 均匀密度，浪费较多 |
| **构建时间** | 集成在 Lightmass 中，增量较小 | 运行时开销 |
| **适用场景** | 中大型场景，World Partition | 小型场景，动态 GI |

VLM 从 UE 4.18 开始取代 ILC 成为默认的动态物体间接光照方案。ILC 仍存在于代码中作为兼容选项。

---

## 8.13.11 Debug 可视化

### VisualizeVolumetricLightmap

`VisualizeVolumetricLightmap.cpp` 实现了 VLM 的可视化调试功能：

```cpp
// VisualizeVolumetricLightmap.cpp
void FDeferredShadingSceneRenderer::VisualizeVolumetricLightmap(
    FRDGBuilder& GraphBuilder,
    const FSceneTextures& SceneTextures)
{
    // 通过 ShowFlag VisualizeVolumetricLightmap 开启
    if (!ViewFamily.EngineShowFlags.VisualizeVolumetricLightmap) return;
    if (!Scene->VolumetricLightmapSceneData.HasData()) return;

    // 渲染方式：Instanced quad 绘制球体
    // 每个体素一个球体，颜色表示 SH 重建后的光照
    const uint32 NumQuads = DimX * DimY * DimZ * BrickSize^3;
    RHICmdList.DrawIndexedPrimitive(
        GVisualizeQuadIndexBuffer, 0, 0,
        4 * GQuadsPerVisualizeInstance, 0,
        2 * GQuadsPerVisualizeInstance,
        DivideAndRoundUp(NumQuads, GQuadsPerVisualizeInstance));
}
```

可视化着色器 (`VisualizeVolumetricLightmap.usf`) 对每个体素位置：
1. 根据 InstanceID 计算体素世界坐标
2. 调用 `ComputeVolumetricLightmapBrickTextureUVs()` 获取 BrickUV
3. 用 `GetVolumetricLightmapSH3()` 采样 SH
4. 用球体法线评估 SH，得到可视化颜色

---

## 8.13.12 关键 CVars

| CVar | 默认值 | 说明 |
|------|--------|------|
| `r.VolumetricLightmap.VisualizationRadiusScale` | 0.01 | 可视化球体半径缩放 |
| `r.VolumetricLightmap.VisualizationMinScreenFraction` | 0.001 | 可视化球体最小屏幕尺寸 |
| `r.VolumetricLightmapStreaming` | 1 | 启用/禁用 VLM Streaming |
| `r.VolumetricLightmap` | 1 | 全局启用/禁用 VLM |
| `r.VolumetricLightmap.BrickSize` | 4 | Brick 逻辑尺寸 |
| `r.VolumetricLightmap.DetailCellSize` | 200 | mip0 体素世界空间尺寸 (cm) |

**调试命令**：
- `ShowFlag.VisualizeVolumetricLightmap 1` - 开启可视化
- `stat MapBuildData` - 查看 VLM 内存统计 (`STAT_VolumetricLightmapBuildData`)

---

## 8.13.13 性能考量与最佳实践

### GPU 采样开销

- Indirection Texture `Load()` 操作：1 次 3D 纹理 point sample
- Brick Atlas 数据采样：最多 9 次 3D 纹理 trilinear sample（AmbientVector + 6 SH + SkyBentNormal + DirLightShadowing）
- 总计约 **10 次 3D 纹理采样** per pixel/object
- 硬件 trilinear 过滤确保 Brick 内部平滑过渡

### 内存优化策略

1. **自适应密度**：空旷区域使用 mip2（16x 粗粒度），仅几何体附近使用 mip0
2. **AVolumetricLightmapDensityVolume**：强制降低特定区域的密度，例如天空盒区域
3. **Sub-Level Streaming**：仅加载可见区域的高密度 Brick
4. **CPU 数据释放**：Desktop 路径上传 GPU 后即释放 CPU 端数据 (`Discard()`)
5. **Padded Brick**：使用 5x5x5 代替 4x4x4 以支持过滤，额外开销约 95%（(125-64)/64），但避免了 Brick 边界的接缝伪影

### 常见问题

- **光照接缝**：Brick 边界处如果 padding 不正确会产生明显接缝，引擎通过 PaddedBrickSize = BrickSize + 1 解决
- **Streaming 延迟**：Sub-Level 刚加载时 Indirection Texture 的 GPU 更新可能有 1-2 帧延迟
- **内存爆炸**：大面积使用 `AllowedMipLevelRange = [0,0]` 会导致 Brick 数量指数增长

---

## 8.13.14 源码文件索引

| 文件路径 | 主要内容 |
|----------|----------|
| `Engine/Source/Runtime/Engine/Public/PrecomputedVolumetricLightmap.h` | 核心数据结构定义：`FVolumetricLightmapDataLayer`, `FVolumetricLightmapBrickData`, `FPrecomputedVolumetricLightmapData`, `FPrecomputedVolumetricLightmap`, `FVolumetricLightmapBrickAtlas`, Compute Shader 声明, `FilteredVolumeLookup` 模板 |
| `Engine/Source/Runtime/Engine/Private/PrecomputedVolumetricLightmap.cpp` | RHI 初始化/释放, 序列化, Atlas 管理, Sub-Level 加载/卸载, Compute Shader Dispatch |
| `Engine/Source/Runtime/Engine/Public/PrecomputedVolumetricLightmapStreaming.h` | Streaming 相关声明 |
| `Engine/Source/Runtime/Engine/Private/PrecomputedVolumetricLightmapStreaming.cpp` | Streaming 加载/卸载实现 |
| `Engine/Source/Runtime/Engine/Public/WorldPartition/StaticLightingData/VolumetricLightmapGrid.h` | World Partition Grid 数据结构 |
| `Engine/Source/Runtime/Engine/Classes/Lightmass/VolumetricLightmapDensityVolume.h` | Density Volume Actor 定义, `AllowedMipLevelRange` |
| `Engine/Source/Programs/UnrealLightmass/Private/Lighting/AdaptiveVolumetricLightmap.cpp` | Lightmass 自适应体素化与光照烘焙 |
| `Engine/Source/Runtime/Renderer/Private/ScenePrivate.h` | `FVolumetricLightmapInterpolation`, `FVolumetricLightmapSceneData` |
| `Engine/Source/Runtime/Renderer/Private/LightMapRendering.h` | Indirect Lighting Cache 参数结构声明 |
| `Engine/Source/Runtime/Renderer/Private/LightMapRendering.cpp` | `InterpolateVolumetricLightmap()` CPU 采样, `GetIndirectLightingCacheParameters()` |
| `Engine/Source/Runtime/Renderer/Private/VisualizeVolumetricLightmap.cpp` | 可视化 Pass: `FVisualizeVolumetricLightmapVS/PS`, `VisualizeVolumetricLightmap()` |
| `Engine/Source/Runtime/Renderer/Private/RendererScene.cpp` | `FVolumetricLightmapSceneData::AddLevelVolume/RemoveLevelVolume` |
| `Engine/Shaders/Private/VolumetricLightmapShared.ush` | GPU 采样核心函数: `ComputeVolumetricLightmapBrickTextureUVs`, `GetVolumetricLightmapSH1/2/3`, SkyBentNormal/DirLightShadowing 采样 |
| `Engine/Shaders/Private/VolumetricLightmapStreaming.usf` | Streaming Compute Shader 实现: `FRemoveSubLevelBricksCS`, `FPatchIndirectionTextureCS`, `FCopyResidentBricksCS`, `FMoveWholeIndirectionTextureCS` |

---

## 8.13.15 总结

Volumetric Lightmap 系统是 UE5 预计算光照管线中的关键组件，其设计体现了以下工程理念：

1. **两级间接寻址架构**：Indirection Texture + Brick Atlas 的分离设计，使得稀疏数据的 GPU 采样效率与密集数据接近，同时大幅减少内存浪费。

2. **自适应精度分配**：通过 Lightmass 分析几何体分布自动确定体素密度，配合 `AVolumetricLightmapDensityVolume` 提供艺术家手动覆盖能力。

3. **流式友好**：Sub-Level 的 Brick 数据通过 Compute Shader 动态插入/移除全局 Atlas，Indirection Texture 的原子更新确保了无缝过渡。

4. **多平台统一**：同一套数据在 Desktop 走 GPU Texture3D 采样路径，在 Mobile 走 CPU `FilteredVolumeLookup` + 缓存路径，通过 `bNeedsCPUAccess` 标志控制数据保留策略。

5. **与现代 GI 协同**：作为 Lumen 的回退层，VLM 在 Lumen 不可用（距离过远、平台不支持）时提供一致的间接光照质量基线。
