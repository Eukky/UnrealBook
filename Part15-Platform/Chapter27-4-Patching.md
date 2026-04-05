# 第27.4节 热修复与 Patching

> **源码路径**：
> - `Engine/Source/Runtime/PakFile/Public/IPlatformFilePak.h`
> - `Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp`
> - `Engine/Source/Programs/AutomationTool/Turnkey/TurnkeyUtils.cs`
> - `Engine/Source/Runtime/Online/HTTP/Public/`

## 1. 概述

UE5 的 Patching（补丁系统）允许在不重新下载完整安装包的情况下更新游戏内容。通过 Chunk-based 打包、差异 Pak 文件和 HTTP 热修复，开发者可以高效地向玩家推送内容更新和 Bug 修复。

## 2. Patching 整体架构

```
开发端                              分发端                   客户端
┌──────────────┐   ┌──────────────────┐   ┌──────────────────────┐
│ Cook & Stage │   │ CDN / Patch      │   │ 运行时 Patch 流程     │
│              │   │ Server           │   │                      │
│ Base Build   │──>│ base.pak         │──>│ 安装 base.pak        │
│  v1.0        │   │                  │   │                      │
│              │   │                  │   │                      │
│ Patch Build  │──>│ patch_001.pak    │──>│ 下载 patch_001.pak   │
│  v1.1        │   │ (差异内容)       │   │ 挂载到高优先级       │
│              │   │                  │   │ 自动覆盖旧资产       │
│              │   │ manifest.json    │──>│ 检查更新清单         │
└──────────────┘   └──────────────────┘   └──────────────────────┘
```

## 3. Chunk-Based 打包

UE5 使用 Chunk ID 将内容分组，每个 Chunk 可以独立更新：

```cpp
// Chunk 分配配置
// 在 DefaultGame.ini 或 AssetManager 中配置

// Primary Asset Rules
// 指定哪些资产属于哪个 Chunk
UPROPERTY()
TArray<FPrimaryAssetRules> Rules;

struct FPrimaryAssetRules
{
    FPrimaryAssetId AssetId;    // 资产 ID
    int32 ChunkId;              // Chunk 归属
    EPrimaryAssetCookRule CookRule; // Cook 规则
};
```

### Chunk 布局示例

```
Chunk 0: 引擎核心 + 启动内容
  ├─ /Engine/ 核心资产
  └─ /Game/Maps/MainMenu

Chunk 1: 第一章内容
  ├─ /Game/Maps/Chapter01/
  ├─ /Game/Characters/Chapter01/
  └─ /Game/Audio/Chapter01/

Chunk 2: 第二章内容
  └─ /Game/Maps/Chapter02/ ...

Chunk 100: DLC 内容
  └─ /Game/DLC/Expansion01/ ...
```

## 4. 补丁 Pak 文件生成

```
生成补丁的流程:
┌────────────────────────────────────────────────────────┐
│ 1. 基础版本 Cook                                       │
│    Cook v1.0 → base_pakchunk0.pak, base_pakchunk1.pak │
│    记录: 文件清单 + 各文件哈希                         │
│                                                        │
│ 2. 补丁版本 Cook                                       │
│    Cook v1.1 → 全部资产                                │
│                                                        │
│ 3. 差异计算                                            │
│    比较 v1.0 和 v1.1 的每个文件:                       │
│    ├─ 未变化 → 跳过                                    │
│    ├─ 新增   → 加入补丁 Pak                            │
│    ├─ 修改   → 加入补丁 Pak                            │
│    └─ 删除   → 加入删除清单                            │
│                                                        │
│ 4. 生成补丁 Pak                                        │
│    patch_pakchunk0.pak (仅包含变化的内容)               │
│    patch_pakchunk1.pak                                 │
│                                                        │
│ 5. 生成更新清单                                        │
│    manifest.json: 文件列表 + 哈希 + 大小               │
└────────────────────────────────────────────────────────┘
```

### UAT 命令

```bash
# 生成基础版本
RunUAT BuildCookRun -project=MyGame -platform=Win64 \
    -cook -stage -pak -package \
    -basedOnReleaseVersion=1.0 \
    -createReleaseVersion=1.0

# 生成补丁
RunUAT BuildCookRun -project=MyGame -platform=Win64 \
    -cook -stage -pak -package \
    -basedOnReleaseVersion=1.0 \
    -createReleaseVersion=1.1 \
    -generatepatch
```

## 5. Pak 优先级覆盖机制

```
运行时文件查找:
FPakPlatformFile::FindFileInPakFiles("/Game/Maps/Level01.umap")
│
├─ [优先级 4] patch_v1.1_pakchunk1.pak
│   └─ 找到 → 返回补丁版本 ✓
│
├─ [优先级 2] base_pakchunk1.pak
│   └─ 包含旧版本（被覆盖）
│
└─ [优先级 0] startup.pak
    └─ 不包含
```

## 6. HTTP 热修复

UE5 支持通过 HTTP 从服务器下载补丁 Pak：

```
HTTP 热修复流程:
┌──────────────────────────────────────────┐
│ 1. 启动时检查更新                         │
│    GET https://cdn.game.com/manifest.json │
│    比较本地版本与服务器版本                │
│                                          │
│ 2. 下载差异文件                           │
│    GET https://cdn.game.com/patches/      │
│        patch_v1.1_chunk0.pak             │
│    显示下载进度                           │
│    校验哈希                               │
│                                          │
│ 3. 安装补丁                              │
│    将下载的 Pak 文件放入指定目录           │
│    更新本地版本记录                       │
│                                          │
│ 4. 挂载补丁 Pak                          │
│    FPakPlatformFile::Mount(PatchPak,     │
│        HighPriority)                     │
│    补丁内容自动覆盖旧内容                │
└──────────────────────────────────────────┘
```

### 热修复代码框架

```cpp
// 检查更新
void FPatchManager::CheckForUpdates()
{
    FHttpModule::Get().CreateRequest();
    Request->SetURL(ManifestURL);
    Request->OnProcessRequestComplete()
        .BindRaw(this, &FPatchManager::OnManifestReceived);
    Request->ProcessRequest();
}

// 下载并安装
void FPatchManager::DownloadPatch(const FPatchInfo& PatchInfo)
{
    // 使用 FHttpModule 下载
    // 下载到 Saved/Paks/Patches/ 目录
    // 校验 SHA256 哈希
    // 调用 FCoreDelegates::MountPak 挂载
}
```

## 7. Content Patching 流程

```
完整的 Content Patching 工作流:

[开发阶段]
├─ 修改内容（地图/材质/蓝图等）
├─ Cook 增量变化
├─ 生成补丁 Pak
├─ 上传到 CDN

[服务端]
├─ 更新 manifest.json
│   {
│     "version": "1.1",
│     "patches": [
│       {
│         "file": "patch_001_chunk0.pak",
│         "size": 52428800,
│         "hash": "sha256:abc123...",
│         "url": "https://cdn.game.com/patches/..."
│       }
│     ]
│   }

[客户端]
├─ 启动 / 进入大厅时检查更新
├─ 比较 manifest 版本
├─ 增量下载变化的 Chunk
├─ 验证完整性
├─ 挂载新 Pak
└─ 重载受影响的资产（或提示重启）
```

## 8. 平台特定 Patching

| 平台 | 补丁机制 | 说明 |
|------|---------|------|
| **PC (Steam)** | Steam Workshop / Depot | Steam 自动处理差异下载 |
| **PC (Epic)** | Binary Patch | Epic Launcher 生成二进制差异 |
| **PlayStation** | FSDP | PS5 的文件系统差异补丁 |
| **Xbox** | Intelligent Delivery | 按需内容下载 |
| **Mobile** | OBB + Expansion | Google Play Asset Delivery |
| **自发行** | HTTP 热修复 | 自建 CDN + Pak 补丁 |

## 9. 热修复安全性

```
安全措施:
├─ Pak 签名验证
│   └─ RSA 签名确保 Pak 来源可信
│
├─ 内容加密
│   └─ AES-256 加密防止数据篡改
│
├─ 哈希校验
│   └─ SHA256 验证下载完整性
│
├─ 版本锁定
│   └─ 客户端/服务器版本匹配检查
│
└─ 证书固定 (Certificate Pinning)
    └─ 防止中间人攻击
```

## 10. 常见问题与最佳实践

```
最佳实践:
├─ 使用 Chunk 隔离频繁更新的内容
├─ 保持 Chunk 粒度适中（太细增加管理复杂度）
├─ 基础包包含尽可能多的不变内容
├─ 测试补丁在所有基础版本上的兼容性
├─ 实现回滚机制（保留最近 N 个版本的 Pak）
└─ 监控 CDN 带宽和下载成功率
```

## 11. 小结

UE5 的 Patching 系统基于 Pak 文件优先级覆盖机制，提供了灵活高效的内容更新方案：

1. **Chunk-Based** —— 按内容分组，支持独立更新
2. **差异补丁** —— 仅分发变化的内容，最小化下载量
3. **优先级覆盖** —— 高优先级 Pak 自动覆盖旧内容
4. **HTTP 热修复** —— 运行时从 CDN 下载并安装补丁
5. **平台集成** —— 适配各主机/PC 平台的原生更新机制
