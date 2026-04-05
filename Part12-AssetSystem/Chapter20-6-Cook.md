# 第20.6节 Cook 与打包流程

## 源码路径
```
Engine/Source/Editor/UnrealEd/Classes/CookOnTheSide/CookOnTheFlyServer.h
Engine/Source/Editor/UnrealEd/Private/Cooker/
Engine/Source/Runtime/CoreUObject/Public/UObject/SavePackage.h
Engine/Source/Runtime/PakFile/Public/IPlatformFilePak.h
```

## 概述

Cook 是 UE5 将编辑器格式的资产转换为目标平台运行时格式的过程。`UCookOnTheFlyServer`（COTFS）是 Cook 系统的核心类，负责遍历资产依赖、执行平台特定转换（如纹理压缩格式、Shader 编译）并生成最终的打包文件。理解 Cook 流程对于优化打包时间、控制包体大小和排查运行时资产问题至关重要。

## 1. Cook 流程总览

```
Cook 完整流程：

  编辑器资产 (.uasset)
       │
       v
  ┌──────────────────────────────────────┐
  │ 1. 资产发现 (Asset Discovery)         │
  │    从根资产开始，遍历依赖关系          │
  │    确定需要 Cook 的完整资产列表        │
  └──────────────────┬───────────────────┘
                     │
                     v
  ┌──────────────────────────────────────┐
  │ 2. 平台转换 (Platform Conversion)    │
  │    纹理: 压缩为目标格式 (BC7/ASTC/ETC)│
  │    Shader: 编译为目标 API (D3D12/Vulkan)│
  │    网格: Nanite 数据生成              │
  │    音频: 编码为目标格式               │
  └──────────────────┬───────────────────┘
                     │
                     v
  ┌──────────────────────────────────────┐
  │ 3. 序列化 (Serialization)            │
  │    将转换后的数据写入 Cooked Package   │
  │    去除编辑器专用数据                  │
  │    应用平台特定的序列化选项            │
  └──────────────────┬───────────────────┘
                     │
                     v
  ┌──────────────────────────────────────┐
  │ 4. 打包 (Packaging)                  │
  │    合并为 IoStore (.utoc/.ucas)       │
  │    或传统 Pak (.pak)                  │
  │    压缩/加密                          │
  └──────────────────────────────────────┘
       │
       v
  运行时资产 (Cooked Packages)
```

## 2. UCookOnTheFlyServer (COTFS)

```cpp
// Engine/Source/Editor/UnrealEd/Classes/CookOnTheSide/CookOnTheFlyServer.h
UCLASS()
class UCookOnTheFlyServer : public UObject
{
    // ===== Cook 模式 =====
    // CookByTheBook: 完整 Cook（打包时）
    // CookOnTheFly: 实时 Cook（PIE/预览时）
    // CookByTheBookFromTheEditor: 编辑器内 Cook

    // ===== 核心方法 =====
    void StartCookByTheBook(const FCookByTheBookStartupOptions& Options);
    // 开始 CookByTheBook 流程

    void CookRequestedPackage(const FName& PackageName);
    // Cook 单个请求的包

    // ===== 平台管理 =====
    TArray<const ITargetPlatform*> TargetPlatforms;
    // Cook 目标平台列表

    // ===== 资产依赖 =====
    // 使用 AssetRegistry 追踪依赖
    // 确保所有引用的资产都被 Cook
};
```

## 3. 资产依赖分析

```
Cook 时的依赖分析：

  根资产确定:
  ├─ 地图文件 (MapsToCook 配置)
  ├─ AlwaysCook 资产列表
  ├─ PrimaryAsset 规则
  └─ 蓝图引用的资产

  依赖遍历:
  ┌──────────────────────────────────────┐
  │ Cook 请求: /Game/Maps/Level_01       │
  │                                      │
  │ 依赖分析:                            │
  │ Level_01                             │
  │ ├─ BP_Player (硬引用)                │
  │ │  ├─ SK_PlayerBody (硬引用)          │
  │ │  │  ├─ T_Body_D (硬引用)           │
  │ │  │  └─ M_Skin (硬引用)             │
  │ │  └─ Anim_Idle (硬引用)             │
  │ ├─ SM_Building_01 (硬引用)           │
  │ └─ M_Ground (硬引用)                 │
  │    └─ T_Ground_D (硬引用)            │
  │                                      │
  │ 软引用不自动 Cook!                    │
  │ 需要通过 AssetManager 规则或          │
  │ AlwaysCook 列表显式包含               │
  └──────────────────────────────────────┘
```

## 4. 平台特定 Cook

```
不同平台的 Cook 差异：

  ┌──────────┬────────────┬──────────────┬─────────────┐
  │ 资产类型  │ Windows    │ Android      │ iOS/macOS   │
  ├──────────┼────────────┼──────────────┼─────────────┤
  │ 纹理格式  │ BC7/DXT    │ ASTC/ETC2    │ ASTC        │
  │ Shader   │ DXIL(SM6)  │ SPIRV(Vulkan)│ Metal IR    │
  │ 音频     │ OGG/OPUS   │ OGG          │ ADPCM       │
  │ 网格     │ Nanite     │ 传统LOD      │ Nanite(M1+) │
  │ Mip 级别  │ 全部       │ 部分(内存限制)│ 部分        │
  └──────────┴────────────┴──────────────┴─────────────┘

  Cook 时每种资产调用 ITargetPlatform 获取平台配置:
  ITargetPlatform::GetTextureFormatSettings()
  ITargetPlatform::GetAudioCompressionSettings()
  ITargetPlatform::GetShaderPlatform()
```

## 5. Cook vs Editor 数据

```
Cook 时去除的编辑器数据：

  编辑器专用数据 (不Cook):
  ├─ UPROPERTY(EditorOnly) 标记的属性
  ├─ #if WITH_EDITORONLY_DATA 中的数据
  ├─ 缩略图 (Thumbnail)
  ├─ 编辑器元数据
  ├─ 导入后的原始源数据
  └─ 调试符号/注释

  Cook 后的包结构:
  ┌───────────────────────────────────┐
  │ Cooked Package                    │
  │ ├─ 简化的 Summary                │
  │ ├─ 运行时 NameMap                │
  │ ├─ 运行时 ImportMap              │
  │ ├─ 运行时 ExportMap              │
  │ └─ 运行时序列化数据              │
  │    (去除了所有 EditorOnly 数据)    │
  └───────────────────────────────────┘

  典型大小对比:
  编辑器 .uasset: 10 MB
  Cook 后: 3 MB (去除编辑器数据 + 压缩)
```

## 6. Iterative Cook（增量 Cook）

```
增量 Cook 机制：

  首次 Cook:
    Cook 所有资产，记录每个资产的 Hash
    耗时: 数十分钟到数小时

  后续 Cook:
    1. 检查每个资产的 Hash 是否变化
    2. 只重新 Cook 变化的资产及其依赖
    3. 其他资产使用缓存结果

  Hash 计算:
    AssetHash = Hash(源数据 + Cook 设置 + 平台参数)
    任何输入变化 → Hash 不同 → 需要重新 Cook

  Cook 缓存位置:
    {ProjectDir}/Saved/Cooked/{Platform}/
    保存 Cook 后的资产文件

  clean Cook:
    删除缓存目录后的完整 Cook
    当怀疑缓存损坏时使用
```

## 7. Cook Commandlet

```
Cook 的命令行执行：

  CookByTheBook (最常用):
  UnrealEditor.exe {ProjectPath}
    -run=Cook
    -TargetPlatform=Windows
    -Map=/Game/Maps/Level_01
    -iterate          (增量 Cook)
    -compressed       (压缩输出)

  CookOnTheFly (实时 Cook):
  用于移动设备预览
  编辑器作为 Cook 服务器
  设备请求时实时 Cook 并推送

  Cook 日志关键信息:
  ├─ Cooked packages: N      (Cook 的包数量)
  ├─ Skipped packages: M     (跳过的包数量)
  ├─ Cook time: X seconds    (总耗时)
  └─ Cook errors: K          (错误数量)
```

## 8. 打包格式

```
打包输出格式：

  IoStore 格式 (UE5 默认):
  ┌──────────────────────────────────────┐
  │ .utoc (Table of Contents)            │
  │   所有包的目录索引                    │
  │   快速查找 PackageName → Offset      │
  ├──────────────────────────────────────┤
  │ .ucas (Container Archive Store)      │
  │   连续排列的包数据                    │
  │   Oodle 压缩                         │
  │   可选 AES 加密                      │
  └──────────────────────────────────────┘

  传统 Pak 格式:
  ┌──────────────────────────────────────┐
  │ .pak                                 │
  │   类似 ZIP 的归档格式                 │
  │   所有资产文件打包在一起              │
  │   支持压缩和加密                      │
  └──────────────────────────────────────┘

  Chunk 分组:
  ├─ Chunk 0: 必需资产 (启动/核心)
  ├─ Chunk 1: 第一关内容
  ├─ Chunk 2: 第二关内容
  └─ Chunk N: DLC 内容

  下载优化:
  玩家可以先下载 Chunk 0 开始游戏
  后续 Chunk 在后台下载
```

## 9. Cook 性能优化

```
Cook 性能优化策略：

  1. 并行 Cook
     多线程 Cook 不同资产
     Shader 编译并行度配置
     纹理压缩并行处理

  2. DDC (Derived Data Cache)
     Shader/纹理 Cook 结果缓存在 DDC
     相同输入直接返回缓存结果
     团队共享 DDC → 大幅减少重复 Cook

  3. 减少 Cook 内容
     排除未使用的资产
     排除仅开发用的资产
     使用 Asset Manager 规则精确控制

  4. 增量 Cook
     只 Cook 变化的资产
     配合 CI/CD 使用

  5. 分布式 Cook
     Unreal Build Accelerator (UBA)
     多台机器分布式 Cook/编译
```

## 10. Cook 问题排查

```
常见 Cook 问题及排查：

  问题 1: 运行时找不到资产
    原因: 资产未被 Cook（只有软引用，未配置 Cook 规则）
    排查: 检查 CookLog 中是否有该资产
    解决: 添加到 AlwaysCook 或 PrimaryAsset 规则

  问题 2: Cook 后的资产与编辑器不一致
    原因: 平台特定转换（纹理格式/Shader 变体）
    排查: 对比编辑器和 Cooked 资产
    解决: 检查平台特定设置

  问题 3: Cook 时间过长
    排查: 查看 Cook 日志中每个阶段耗时
    重点: Shader 编译通常最耗时
    解决: 使用 DDC 缓存 + 增量 Cook

  问题 4: 包体大小过大
    工具: Asset Audit + Size Map
    检查: 不必要的高分辨率纹理
    检查: 未使用但被硬引用的资产
    解决: 优化引用链 + 纹理压缩设置
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `UCookOnTheFlyServer` | Cook 核心服务器（依赖分析/调度/执行） |
| `ITargetPlatform` | 目标平台接口（格式/设置） |
| `FAssetRegistryGenerator` | Cook 时资产注册表生成 |
| `FSavePackageContext` | 保存上下文（序列化选项） |
| `FIoStoreWriter` | IoStore 格式写入器 |
| `FPakFileWriter` | Pak 格式写入器 |
