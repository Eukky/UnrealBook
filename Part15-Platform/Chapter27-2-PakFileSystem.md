# 第27.2节 Pak 文件系统

> **源码路径**：
> - `Engine/Source/Runtime/PakFile/Public/IPlatformFilePak.h`
> - `Engine/Source/Runtime/PakFile/Private/IPlatformFilePak.cpp`
> - `Engine/Source/Runtime/Core/Public/GenericPlatform/GenericPlatformFile.h`

## 1. 概述

Pak 文件系统是 UE5 将所有 Cooked 资产打包为单一或多个归档文件（.pak）的运行时文件系统层。`FPakPlatformFile` 实现了 `IPlatformFile` 接口，挂载在平台文件系统链中，提供透明的 Pak 文件访问能力。UE5 同时引入了 IoStore（.ucas/.utoc）作为新一代容器格式，与 Pak 文件共存。

## 2. Pak 文件格式

```
┌──────────────────────────────────────────────────────┐
│                    .pak 文件结构                       │
├──────────────────────────────────────────────────────┤
│                                                      │
│  ┌──────────────────────────────────────────────┐    │
│  │ 数据区 (Data)                                 │    │
│  │ ├─ Entry 0: /Game/Maps/MainLevel.umap (压缩)  │    │
│  │ ├─ Entry 1: /Game/Textures/T_Grass.uasset     │    │
│  │ ├─ Entry 2: /Game/Meshes/SM_Rock.uasset       │    │
│  │ └─ ...                                        │    │
│  └──────────────────────────────────────────────┘    │
│                                                      │
│  ┌──────────────────────────────────────────────┐    │
│  │ 索引区 (Index)                                │    │
│  │ ├─ MountPoint: "../../../ProjectName/"        │    │
│  │ ├─ Entry Record 0: {Offset, Size, Hash, ...} │    │
│  │ ├─ Entry Record 1: {Offset, Size, Hash, ...} │    │
│  │ └─ ...                                        │    │
│  └──────────────────────────────────────────────┘    │
│                                                      │
│  ┌──────────────────────────────────────────────┐    │
│  │ 尾部信息 (Info / Footer)                      │    │
│  │ ├─ Magic Number (0x5A6F12E1)                  │    │
│  │ ├─ Version                                    │    │
│  │ ├─ IndexOffset                                │    │
│  │ ├─ IndexSize                                  │    │
│  │ ├─ IndexHash (SHA1)                           │    │
│  │ ├─ bEncryptedIndex                            │    │
│  │ └─ EncryptionKeyGuid                          │    │
│  └──────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────┘
```

## 3. FPakEntry —— 条目记录

```cpp
struct FPakEntry
{
    // 数据在 Pak 文件中的偏移量
    int64 Offset;

    // 压缩前的原始大小
    int64 UncompressedSize;

    // 压缩后的大小（未压缩时等于 UncompressedSize）
    int64 Size;

    // 压缩方法
    FName CompressionMethodName; // None/Zlib/Oodle/LZ4

    // SHA1 哈希（用于完整性验证）
    uint8 Hash[20];

    // 压缩块信息（分块压缩）
    TArray<FPakCompressedBlock> CompressionBlocks;

    // 压缩块对齐
    uint32 CompressionBlockSize;

    // 标志
    uint8 Flags; // Encrypted / Deleted
};
```

## 4. IPlatformFile 链

UE5 使用责任链模式（Chain of Responsibility）组织文件系统层：

```
应用层请求: FPlatformFileManager::Get().GetPlatformFile()
│
├─ FPakPlatformFile (Pak 文件层)
│   ├─ 检查请求路径是否在 Pak 中
│   ├─ 命中 → 从 Pak 文件读取
│   └─ 未命中 → 传递给下层
│       │
│       ├─ FPlatformFileOpenLog (日志层, 可选)
│       │   │
│       │   └─ FPhysicalPlatformFile (物理文件系统)
│       │       └─ 直接访问磁盘文件
│       │
│       └─ FSandboxPlatformFile (沙箱层, 编辑器/开发用)
│           └─ 重定向到 Saved/Cooked 目录

Pak 文件挂载示例:
FPakPlatformFile::Mount("/path/game.pak", 0, "/Game/")
  → 挂载优先级 0
  → 所有 /Game/ 开头的路径优先从此 Pak 查找
```

## 5. Pak 挂载顺序与优先级

```
挂载优先级（数字越大越优先）:
┌────────────────────────────────────────────────────┐
│ 优先级 4: Patch_001.pak (最新补丁)                  │
│ 优先级 3: DLC_Expansion.pak (DLC 内容)              │
│ 优先级 2: Content.pak (主内容包)                    │
│ 优先级 1: Engine.pak (引擎内容)                     │
│ 优先级 0: Startup.pak (启动必需)                    │
└────────────────────────────────────────────────────┘

文件查找规则:
1. 按优先级从高到低遍历已挂载的 Pak
2. 第一个包含目标文件的 Pak 返回结果
3. 高优先级的 Pak 可以覆盖低优先级的同名文件

这使得补丁 Pak 可以替换基础包中的资产，
无需修改原始 Pak 文件。
```

## 6. Pak 文件压缩

```
支持的压缩算法:
├─ None       - 无压缩（快速加载，大体积）
├─ Zlib       - 通用压缩（良好平衡）
├─ Oodle      - Epic 推荐（高压缩率 + 快速解压）
│   ├─ Kraken  - 最高压缩率
│   ├─ Mermaid - 平衡
│   └─ Selkie  - 最快解压
└─ LZ4        - 极快解压（较低压缩率）

分块压缩:
┌─────────────────────────────────────────────┐
│ 一个大文件 (如 100MB 纹理) 分为多个压缩块:  │
│                                             │
│ Block 0: [64KB raw → 32KB compressed]       │
│ Block 1: [64KB raw → 28KB compressed]       │
│ Block 2: [64KB raw → 35KB compressed]       │
│ ...                                         │
│                                             │
│ 好处: 随机访问只需解压单个块                 │
│       减少内存峰值                           │
└─────────────────────────────────────────────┘
```

## 7. IoStore（.ucas/.utoc）—— 新一代容器

UE5 引入了 IoStore 作为 Pak 的高性能替代：

```
IoStore 文件组:
├─ .utoc (Table of Contents) - 目录索引
│   ├─ Chunk ID → 偏移量映射
│   ├─ 压缩信息
│   └─ 目录结构
│
├─ .ucas (Content Archive Store) - 数据存储
│   └─ 按 Chunk ID 排列的数据块
│
└─ .uptn (可选, Partition 信息)

IoStore vs Pak:
┌──────────────────┬───────────────────┐
│     Pak          │     IoStore       │
├──────────────────┼───────────────────┤
│ 文件路径索引     │ Chunk ID 索引     │
│ 字符串查找       │ 整数查找（更快）  │
│ 单文件           │ 多文件分区        │
│ 较慢的随机访问   │ 优化的 I/O 模式   │
│ 传统格式         │ UE5 原生格式      │
└──────────────────┴───────────────────┘
```

## 8. 加密与签名

```cpp
// Pak 文件支持 AES-256 加密
struct FPakEncryptionKey
{
    FAES::FAESKey Key;    // 256-bit AES 密钥
    FGuid Guid;           // 密钥标识符
};

// 签名验证（防篡改）
// 使用 RSA 签名每个 Chunk 的哈希值
struct FPakChunkSignatureCheckFailedData
{
    FString PakFilename;
    int32 ChunkIndex;
    TPakChunkHash ExpectedHash;
    TPakChunkHash ReceivedHash;
};
```

## 9. 运行时 Pak 操作 API

```cpp
// 挂载 Pak 文件
FCoreDelegates::MountPak.Execute(PakFilePath, PakOrder);

// 动态挂载（DLC / 热更新）
FPakPlatformFile* PakFile = (FPakPlatformFile*)
    FPlatformFileManager::Get().FindPlatformFile(TEXT("PakFile"));
PakFile->Mount(*PakFilePath, PakOrder, *MountPoint);

// 卸载 Pak 文件
PakFile->Unmount(*PakFilePath);

// 获取 Pak 中的文件列表
TArray<FString> FileList;
PakFile->GetPrunedFilenamesInChunk(ChunkId, FileList);
```

## 10. Chunk 系统

Pak 文件可以按 Chunk ID 分组，支持按需下载：

```
Chunk 分配:
├─ Chunk 0: 启动内容（始终安装）
│   ├─ Engine 核心
│   └─ 启动地图
│
├─ Chunk 1: 主线关卡
│   ├─ Level_01
│   └─ Level_02
│
├─ Chunk 2: DLC 关卡
│   └─ Level_DLC_01
│
└─ Chunk 3: 高分辨率纹理包
    └─ 4K 纹理资产

通过 FChunkInstall 接口管理 Chunk 的安装/卸载状态
```

## 11. 小结

UE5 的 Pak 文件系统提供了完整的资产打包和分发方案：

1. **IPlatformFile 链** —— 透明的文件系统抽象，上层代码无需感知 Pak 的存在
2. **优先级挂载** —— 高优先级 Pak 覆盖低优先级，支持热更新
3. **分块压缩** —— 支持随机访问，减少内存峰值
4. **加密签名** —— 保护资产不被篡改和盗用
5. **IoStore** —— 新一代容器格式，更快的 I/O 和更小的索引开销
6. **Chunk 分组** —— 支持按需下载和 DLC 分发
