# 第20.7节 Derived Data Cache (DDC)

## 源码路径
```
Engine/Source/Developer/DerivedDataCache/Public/DerivedDataCacheInterface.h
Engine/Source/Developer/DerivedDataCache/Public/DerivedDataCache.h
Engine/Source/Developer/DerivedDataCache/Public/DerivedDataCacheKey.h
Engine/Source/Developer/DerivedDataCache/Private/DerivedDataCacheStore.h
```

## 概述

Derived Data Cache (DDC) 是 UE5 的派生数据缓存系统。许多资产在使用前需要经过耗时的转换过程（如纹理压缩、Shader 编译、Nanite 数据生成、物理碰撞烘焙），DDC 将这些转换结果缓存起来，避免重复计算。DDC 采用多层级缓存架构（Local → Shared → Cloud），支持团队级别的缓存共享，是大型项目开发效率的关键基础设施。

## 1. DDC 架构概览

```
+================================================================+
|                    DDC 层级架构                                   |
+================================================================+
|                                                                  |
|  请求方:                                                         |
|  ┌──────────────────────────────────────────┐                   |
|  │ 纹理压缩 / Shader 编译 / Nanite 构建     │                   |
|  │ Physics Cook / Audio 编码 / 碰撞烘焙     │                   |
|  └──────────────┬───────────────────────────┘                   |
|                 │ Get(Key)                                       |
|                 v                                                |
|  ┌──────────────────────────────────────────┐                   |
|  │ FDerivedDataCacheInterface (DDC 接口)     │                   |
|  └──────────────┬───────────────────────────┘                   |
|                 │                                                |
|  层级 1:         v                                                |
|  ┌──────────────────────────────────────────┐                   |
|  │ Local DDC (本地缓存)                      │                   |
|  │ 位置: {ProjectDir}/Saved/DerivedDataCache  │                   |
|  │ 速度: 最快 (本地 SSD)                     │                   |
|  │ 容量: 数 GB                               │                   |
|  └──────────────┬───────────────────────────┘                   |
|                 │ 未命中                                          |
|  层级 2:         v                                                |
|  ┌──────────────────────────────────────────┐                   |
|  │ Shared DDC (共享缓存)                     │                   |
|  │ 位置: 网络共享目录 (SMB/NFS)              │                   |
|  │ 速度: 中等 (局域网)                       │                   |
|  │ 容量: 数百 GB                             │                   |
|  │ 共享: 整个团队                            │                   |
|  └──────────────┬───────────────────────────┘                   |
|                 │ 未命中                                          |
|  层级 3:         v                                                |
|  ┌──────────────────────────────────────────┐                   |
|  │ Cloud DDC / Zen Server (远程缓存)         │                   |
|  │ 位置: HTTP 服务器 / Horde Storage         │                   |
|  │ 速度: 较慢 (互联网)                       │                   |
|  │ 容量: 无限制                              │                   |
|  │ 共享: 跨地域团队                          │                   |
|  └──────────────────────────────────────────┘                   |
|                 │ 全部未命中                                      |
|                 v                                                |
|  ┌──────────────────────────────────────────┐                   |
|  │ 重新计算 (Rebuild)                        │                   |
|  │ 耗时操作: 纹理压缩/Shader编译等           │                   |
|  │ 结果存入所有层级缓存                      │                   |
|  └──────────────────────────────────────────┘                   |
+================================================================+
```

## 2. FDerivedDataCacheInterface

```cpp
// Engine/Source/Developer/DerivedDataCache/Public/DerivedDataCacheInterface.h
class FDerivedDataCacheInterface
{
public:
    // ===== 同步获取 =====
    virtual bool GetSynchronous(
        FDerivedDataPluginInterface* DataDeriver,
        TArray<uint8>& OutData,
        bool* bDataWasBuilt = nullptr) = 0;
    // 1. 查找缓存 → 命中则返回
    // 2. 未命中 → 调用 DataDeriver 构建
    // 3. 构建结果存入缓存
    // 4. 返回数据

    // ===== 异步获取 =====
    virtual uint32 GetAsynchronous(
        FDerivedDataPluginInterface* DataDeriver) = 0;
    // 返回句柄，后台构建

    virtual bool PollAsynchronousCompletion(uint32 Handle) = 0;
    // 检查是否完成

    virtual void WaitAsynchronousCompletion(uint32 Handle) = 0;
    // 阻塞等待完成

    virtual bool GetAsynchronousResults(
        uint32 Handle, TArray<uint8>& OutData,
        bool* bDataWasBuilt = nullptr) = 0;
    // 获取异步结果

    // ===== 直接缓存操作 =====
    virtual bool CachedDataProbablyExists(const TCHAR* CacheKey) = 0;
    virtual bool GetCachedData(const TCHAR* CacheKey, TArray<uint8>& OutData) = 0;
    virtual void Put(const TCHAR* CacheKey, TArrayView<const uint8> Data) = 0;
};
```

## 3. DDC Key 计算

```
DDC Key 的构成：

  Key = Hash(输入数据描述 + 算法版本 + 平台参数)

  示例（纹理 DDC Key）：
  ┌──────────────────────────────────────────┐
  │ Key 输入:                                │
  │ ├─ 源纹理 Hash (像素数据的 SHA)          │
  │ ├─ 目标格式 (BC7 / ASTC_4x4)            │
  │ ├─ 压缩器版本 (v3.2)                    │
  │ ├─ 质量设置 (High)                       │
  │ ├─ Mip 设置 (生成 Mip Chain)             │
  │ └─ 平台参数 (Windows / Android)          │
  │                                          │
  │ Key = "TEXTURE_BC7_V32_HIGH_1A2B3C4D"    │
  └──────────────────────────────────────────┘

  关键特性：
  - 任何输入变化 → Key 变化 → 缓存失效
  - 算法版本升级 → 旧缓存自动失效
  - 相同输入 → 相同 Key → 缓存命中

  Key 字符限制:
  只允许: A-Z, a-z, 0-9, _, $
  其他字符会被转义
```

## 4. FDerivedDataPluginInterface

```cpp
// DDC 数据生产者接口
class FDerivedDataPluginInterface
{
public:
    // 获取缓存 Key
    virtual const TCHAR* GetPluginName() const = 0;
    virtual const TCHAR* GetVersionString() const = 0;
    virtual FString GetPluginSpecificCacheKeySuffix() const = 0;

    // 构建数据（缓存未命中时调用）
    virtual bool Build(TArray<uint8>& OutData) = 0;
    // 这是实际的耗时操作
    // 例如: 纹理压缩、Shader 编译等
};

// 使用模式:
// 1. DDC 计算 Key = PluginName + Version + Suffix
// 2. 查找缓存
// 3. 命中 → 返回缓存数据
// 4. 未命中 → 调用 Build() → 存入缓存
```

## 5. DDC 使用场景

```
DDC 缓存的常见派生数据：

  ┌───────────────────┬─────────────────────────────┐
  │ 数据类型           │ 说明                         │
  ├───────────────────┼─────────────────────────────┤
  │ 压缩纹理          │ BC7/ASTC/ETC2 压缩后的纹理   │
  │ 编译后 Shader     │ DXIL/SPIRV/Metal 字节码      │
  │ Nanite 数据       │ 虚拟化几何 Cluster 数据       │
  │ 距离场 (SDF)      │ Mesh Distance Field          │
  │ 碰撞数据          │ 烘焙后的碰撞几何              │
  │ Navigation Mesh   │ 导航网格                      │
  │ Audio 编码        │ 平台特定音频格式               │
  │ Physics Cook      │ Chaos 预计算碰撞数据          │
  │ 光照贴图          │ Lightmass 计算结果            │
  │ Virtual Texture   │ VT 页面数据                   │
  │ PSO Cache         │ Pipeline State Object 缓存   │
  └───────────────────┴─────────────────────────────┘
```

## 6. 缓存命中策略

```
DDC 查找流程：

  请求: Get("TEXTURE_BC7_V32_HIGH_1A2B3C4D")
       │
       v
  [Local DDC] ──命中──> 返回数据 (最快, < 1ms)
       │
       │ 未命中
       v
  [Shared DDC] ──命中──> 返回数据 + 写入 Local
       │                 (中等, ~10-100ms)
       │
       │ 未命中
       v
  [Cloud DDC] ──命中──> 返回数据 + 写入 Local + Shared
       │                (较慢, ~100ms-1s)
       │
       │ 未命中
       v
  [Build()] ──构建──> 返回数据 + 写入所有层级
                      (慢, 几秒到几分钟)

  命中率优化:
  - 首次编辑器启动: Local 命中率低
  - 日常开发: Local 命中率 > 90%
  - 新团队成员: Shared/Cloud 命中率高
  - 引擎升级后: 所有缓存失效，需要重建
```

## 7. DDC 配置

```
DDC 配置 (DefaultEngine.ini):

  [DerivedDataBackendGraph]

  // 本地缓存
  Local=(Type=FileSystem,
         ReadOnly=false,
         Clean=false,
         Flush=false,
         PurgeTransient=true,
         DeleteUnused=true,
         UnusedFileAge=17,
         FoldersToClean=-1,
         MaxFileChecksPerSec=1,
         Path=%GAMEDIR%/Saved/DerivedDataCache)

  // 共享缓存 (团队网络路径)
  Shared=(Type=FileSystem,
          ReadOnly=false,
          Path=\\Server\SharedDDC)

  // Zen 服务器 (HTTP)
  Zen=(Type=Zen,
       Host=http://ddc-server.company.com:8558)

  // S3 云缓存
  S3=(Type=S3,
      Region=us-east-1,
      BucketName=my-project-ddc,
      CachePrefix=DDC/)
```

## 8. Zen Server (Jupiter/Horde)

```
UE5 Zen DDC 服务器：

  Zen 是 Epic 开发的高性能 DDC 后端
  替代传统的文件共享方式

  架构：
  ┌──────────────────────────────────┐
  │ 开发者机器                        │
  │ ├─ Local DDC (SSD)               │
  │ └─ HTTP Client ──┐               │
  └──────────────────│───────────────┘
                     │ HTTP
                     v
  ┌──────────────────────────────────┐
  │ Zen Server                        │
  │ ├─ 内存缓存 (热数据)              │
  │ ├─ 本地 SSD (温数据)              │
  │ └─ 对象存储 (冷数据, S3/Azure)    │
  └──────────────────────────────────┘

  优势:
  - 比 SMB 文件共享更快
  - 支持内容寻址 (Content-Addressable)
  - 支持去重 (Deduplication)
  - 支持 CI/CD 集成（构建服务器填充缓存）
```

## 9. DDC 性能监控

```
DDC 性能监控命令：

  控制台:
    DDC.Stats          显示 DDC 统计
    DDC.Summary        显示摘要
    DDC.Flush          清除本地缓存

  统计信息:
  ┌──────────────────────────────────────┐
  │ DDC Statistics                        │
  │                                      │
  │ Total Gets:          12345           │
  │ Cache Hits:          11000 (89.1%)   │
  │ Cache Misses:        1345  (10.9%)   │
  │                                      │
  │ Total Get Time:      45.2s           │
  │ Average Hit Time:    0.2ms           │
  │ Average Miss Time:   8.5s            │
  │                                      │
  │ Data Built:          1345 items      │
  │ Data Build Time:     11430s          │
  │                                      │
  │ Local Hits:          10500 (85.1%)   │
  │ Shared Hits:         500   (4.1%)    │
  │ Remote Hits:         0     (0.0%)    │
  │ Rebuilds:            1345  (10.9%)   │
  └──────────────────────────────────────┘
```

## 10. DDC 最佳实践

```
DDC 部署最佳实践：

  团队环境:
  1. 部署 Shared DDC
     ├─ 小团队: 网络文件共享 (SMB)
     ├─ 中团队: Zen Server (本地服务器)
     └─ 大团队: Zen + S3 (多地域)

  2. CI/CD 集成
     ├─ 构建服务器填充 DDC
     ├─ 每次合并到 main 后 Cook
     └─ 开发者首次启动时大部分缓存命中

  3. 本地缓存管理
     ├─ 定期清理过旧数据 (UnusedFileAge)
     ├─ 放在 SSD 上
     └─ 足够的磁盘空间 (10-50 GB)

  4. 引擎升级策略
     ├─ 升级后 DDC Key 变化
     ├─ 提前在 CI 上预热新缓存
     └─ 通知团队首次启动可能较慢

  5. 问题排查
     ├─ DDC.Stats 检查命中率
     ├─ 命中率 < 80% → 检查 Shared DDC 连通性
     └─ 构建时间过长 → 检查是否有不必要的全量重建
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `FDerivedDataCacheInterface` | DDC 主接口（同步/异步获取） |
| `FDerivedDataPluginInterface` | 数据生产者接口（Key+Build） |
| `FDerivedDataCacheStore` | 缓存存储后端（文件系统/HTTP） |
| `FDerivedDataCacheKey` | 缓存 Key 类型 |
| `FDerivedDataCacheUsageStats` | 使用统计 |
