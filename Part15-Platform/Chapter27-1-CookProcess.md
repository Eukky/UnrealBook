# 第27.1节 Cook 流程详解

> **源码路径**：
> - `Engine/Source/Editor/UnrealEd/Private/CookOnTheFlyServer.cpp`
> - `Engine/Source/Editor/UnrealEd/Public/CookOnTheFlyServer.h`
> - `Engine/Source/Editor/UnrealEd/Private/Cooker/`
> - `Engine/Source/Programs/AutomationTool/BuildCookRun/`

## 1. 概述

Cook 是 UE5 将编辑器资产转换为目标平台运行时格式的过程。`UCookOnTheFlyServer`（简称 COTFS）是 Cook 系统的核心驱动类，它管理资产发现、依赖分析、序列化和平台转换的完整流水线。UE5 的 Cook 系统支持迭代 Cook、增量 Cook 和按需 Cook（Cook on the Fly）三种模式。

## 2. Cook 流程总览

```
RunUAT BuildCookRun
│
├─ [1] 资产发现 (Asset Discovery)
│   ├─ 扫描 AssetRegistry
│   ├─ 收集引用的主资产 (Primary Assets)
│   ├─ 展开依赖图 (Dependency Graph)
│   └─ 输出: 需要 Cook 的资产列表
│
├─ [2] 依赖分析 (Dependency Resolution)
│   ├─ 软引用/硬引用解析
│   ├─ 循环依赖检测
│   └─ Cook 优先级排序
│
├─ [3] 资产序列化 (Serialization)
│   ├─ 调用 UObject::Serialize() 写入平台特定数据
│   ├─ 执行 FObjectWriter（内存 Archive）
│   └─ 输出: 序列化后的二进制数据
│
├─ [4] 平台转换 (Platform Conversion)
│   ├─ 纹理: 压缩格式转换 (BC/ASTC/ETC2)
│   ├─ Shader: 交叉编译 (HLSL → SPIR-V/Metal)
│   ├─ 音频: 格式转换 (Opus/ADPCM)
│   ├─ 动画: 压缩 (ACL)
│   └─ Mesh: LOD 生成 + 格式优化
│
├─ [5] 写入 Pak (Packaging)
│   ├─ 生成 Pak 文件
│   ├─ IoStore 容器（UE5 新格式）
│   └─ 生成 AssetRegistry.bin
│
└─ [6] 验证与报告
    ├─ 完整性校验
    ├─ 大小报告
    └─ Cook 日志
```

## 3. UCookOnTheFlyServer 核心架构

```cpp
UCLASS()
class UCookOnTheFlyServer : public UObject
{
    // Cook 模式
    enum ECookMode
    {
        CookByTheBook,       // 完整 Cook（发布用）
        CookOnTheFly,        // 按需 Cook（开发迭代）
        CookWorker           // 分布式 Cook Worker
    };

    // 核心状态
    ECookMode CurrentCookMode;

    // 平台管理器
    TArray<const ITargetPlatform*> PlatformsToCook;

    // 包队列
    TArray<FPackageData*> CookRequests;

    // DDC 缓存
    IDerivedDataCache* DerivedDataCache;
};
```

## 4. 资产发现与依赖分析

```
AssetRegistry 扫描
│
├─ 收集根资产
│   ├─ 地图资产 (UWorld)
│   ├─ Primary Assets (由 AssetManager 管理)
│   ├─ 始终 Cook 的资产 (AlwaysCook 列表)
│   └─ 命令行指定的资产
│
├─ 展开依赖图
│   ├─ 硬引用 (Hard Reference)
│   │   └─ Import Table 中直接引用的资产
│   │
│   ├─ 软引用 (Soft Reference)
│   │   └─ TSoftObjectPtr / FSoftObjectPath
│   │
│   └─ 编辑器专用引用 (仅 Cook 时排除)
│
└─ 输出: FPackageData 列表
    每个 FPackageData 包含:
    ├─ PackageName
    ├─ FileName (磁盘路径)
    ├─ Dependencies[]
    ├─ Platforms[] (目标平台列表)
    └─ CookState (Pending/InProgress/Cooked)
```

## 5. Cook 管线的并行架构

```
      ┌─────────────────────────────────────┐
      │       UCookOnTheFlyServer           │
      │  (主线程 - 调度与管理)               │
      └──────────┬──────────────────────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
    ▼            ▼            ▼
┌────────┐ ┌────────┐ ┌────────┐
│ Worker │ │ Worker │ │ Worker │
│ Thread │ │ Thread │ │ Thread │
│  1     │ │  2     │ │  3     │
├────────┤ ├────────┤ ├────────┤
│Load    │ │Cook    │ │Save    │
│Package │ │Asset   │ │Package │
└────────┘ └────────┘ └────────┘
    │            │            │
    └────────────┴────────────┘
                 │
                 ▼
         ┌──────────────┐
         │  DDC Cache   │
         │  (缓存层)    │
         └──────────────┘
```

## 6. 迭代 Cook (Iterative Cook)

```
首次 Cook:
├─ 全量扫描 + 全量 Cook
├─ 记录每个资产的 Cook 结果哈希
└─ 输出: CookedAssets + CookManifest

后续 Cook (迭代):
├─ 比较 AssetRegistry 变化
├─ 检测修改的资产:
│   ├─ 文件时间戳变化
│   ├─ 依赖资产变化
│   └─ Cook 设置变化
│
├─ 仅 Re-Cook 变化的资产
│   ├─ 直接修改的资产
│   └─ 依赖链上受影响的资产
│
└─ 输出: 增量更新

迭代 Cook 的加速比通常为 10-100x（全量 30 分钟 → 增量 20 秒）
```

## 7. 资产序列化与平台转换

```cpp
// Cook 单个 Package 的核心流程
void UCookOnTheFlyServer::CookPackage(FPackageData& PackageData)
{
    // 1. 加载 Package
    UPackage* Package = LoadPackage(PackageData.FileName);

    // 2. 对每个目标平台
    for (const ITargetPlatform* Platform : PackageData.Platforms)
    {
        // 3. 开始序列化
        // 通过 FArchive::SetCookingTarget(Platform) 设置目标平台
        // UObject::Serialize() 会根据平台做不同的处理

        // 4. 平台特定资产处理
        // UTexture2D → 转换纹理格式
        // UMaterialInstance → 编译 Shader
        // UAnimSequence → 压缩动画
        // USoundWave → 转换音频格式

        // 5. 计算 DDC Key 并查询缓存
        // 缓存命中 → 直接使用缓存数据
        // 缓存未命中 → 执行转换并存入缓存

        // 6. 写入 Cooked 文件
        SavePackage(Package, Platform);
    }
}
```

## 8. DDC (Derived Data Cache) 在 Cook 中的角色

```
DDC 层级结构:
┌────────────────────────────────────┐
│ L1: 内存缓存 (进程内)              │
│     最快，但容量有限                │
├────────────────────────────────────┤
│ L2: 本地文件缓存                   │
│     DerivedDataCache/ 目录          │
├────────────────────────────────────┤
│ L3: 共享网络缓存                   │
│     团队共享，减少重复 Cook 工作    │
├────────────────────────────────────┤
│ L4: 远程 DDC (Horde/Jupiter)       │
│     云端缓存，CI/CD 集成           │
└────────────────────────────────────┘

DDC Key 构成:
Key = Hash(
    AssetTypeVersion,      // 资产类型版本
    SourceDataHash,        // 原始数据哈希
    BuildSettings,         // 构建设置
    TargetPlatform,        // 目标平台
    CodecVersion           // 编解码器版本
)
```

## 9. Cook On The Fly

开发阶段的按需 Cook 模式，支持 Play-In-Editor 和设备流送：

```
编辑器 (COTFS Server)          目标设备 (Client)
┌────────────────┐             ┌────────────────┐
│ 监听资产请求    │<── 网络 ──>│ 请求资产        │
│                │             │                │
│ 收到请求后:    │             │ 等待响应...     │
│ 1. 检查缓存   │             │                │
│ 2. 按需 Cook  │             │ 收到 Cooked    │
│ 3. 发送数据   │────────────>│ 资产数据        │
└────────────────┘             └────────────────┘
```

## 10. Cook 日志与诊断

```
常用 Cook 诊断命令:
├─ -CookStats              // 输出 Cook 统计
├─ -DumpAssetRegistry      // 导出 AssetRegistry
├─ -DumpCookedDependencies  // 导出依赖关系
├─ -IterateSharedBuild     // 迭代共享构建
└─ CookDiagnostics         // 详细诊断日志

Cook 性能指标:
├─ TotalCookTime           // 总 Cook 时间
├─ PackagesCooked          // Cook 的包数量
├─ DDCHitRate              // DDC 缓存命中率
├─ ShaderCompileTime       // Shader 编译耗时
└─ TextureCompressTime     // 纹理压缩耗时
```

## 11. 小结

UE5 的 Cook 系统是一个高度优化的资产转换管线：

1. **依赖感知** —— 自动追踪资产依赖，确保完整性
2. **平台抽象** —— 通过 `ITargetPlatform` 接口支持多平台
3. **多级缓存** —— DDC 避免重复工作，迭代 Cook 提速 10-100x
4. **并行处理** —— 多 Worker 线程并行 Cook 不同资产
5. **按需模式** —— Cook On The Fly 支持开发阶段的快速迭代
