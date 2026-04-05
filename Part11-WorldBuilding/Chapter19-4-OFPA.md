# 第19.4节 One File Per Actor (OFPA)

## 源码路径
```
Engine/Source/Runtime/Engine/Public/WorldPartition/WorldPartitionActorDesc.h
Engine/Source/Runtime/Engine/Public/WorldPartition/WorldPartitionActorDescArchive.h
Engine/Source/Runtime/Engine/Public/WorldPartition/ActorDescContainer.h
Engine/Source/Runtime/CoreUObject/Public/UObject/LinkerLoad.h  - 外部化加载
```

## 概述

One File Per Actor (OFPA) 是 UE5 World Partition 的存储基础。在传统 UE 项目中，一个 Level(.umap) 包含该关卡的所有 Actor 数据，这导致多人同时编辑同一关卡时频繁产生文件冲突。OFPA 将每个 Actor 存储为独立的外部文件，从根本上解决了协作冲突问题，同时也是 World Partition 按需加载的技术前提。

## 1. OFPA 存储格式

```
传统存储 vs OFPA 存储：

传统模式：
  Content/Maps/
  └─ MyLevel.umap          ← 所有 Actor 在一个文件中
     内含: Actor1 + Actor2 + Actor3 + ...
     大小: 数百 MB
     协作: 只有一人能编辑此文件

OFPA 模式：
  Content/Maps/
  ├─ MyLevel.umap          ← 仅包含 Level 框架信息
  │   大小: 很小 (数 KB)
  │
  └─ __ExternalActors__/MyLevel/
     ├─ A/B/C/Actor1.uasset     ← Actor1 的独立文件
     ├─ D/E/F/Actor2.uasset     ← Actor2 的独立文件
     ├─ G/H/I/Actor3.uasset     ← Actor3 的独立文件
     └─ ...
     每个文件: 数 KB ~ 数 MB
     协作: 每人可以同时编辑不同 Actor
```

### 外部化路径结构

```
外部 Actor 文件路径规则：

  基础路径: __ExternalActors__/{LevelName}/
  子目录: 基于 Actor 的 GUID 生成哈希路径
  文件名: {ActorName}.uasset

  示例：
  __ExternalActors__/MyLevel/
  ├─ 0/
  │  ├─ A3/
  │  │  └─ 2F8B4C.uasset     ← StaticMeshActor_01
  │  └─ E7/
  │     └─ 9A1D3E.uasset     ← PointLight_03
  ├─ 1/
  │  └─ 5C/
  │     └─ D4F829.uasset     ← Landscape_StreamingProxy_2
  └─ ...

  使用哈希子目录的原因：
  - 避免单个目录下文件过多
  - 文件系统性能优化
  - 路径确定性（基于 GUID）
```

## 2. FWorldPartitionActorDesc —— Actor 元数据

```cpp
// Engine/Source/Runtime/Engine/Public/WorldPartition/WorldPartitionActorDesc.h
class FWorldPartitionActorDesc
{
    // ===== 核心标识 =====
    FGuid ActorGuid;           // Actor 唯一 GUID
    FTopLevelAssetPath ActorNativeClass; // Actor 原生类
    FName ActorName;           // Actor 名称
    FName ActorLabel;          // Actor 标签(显示名)

    // ===== 空间信息 =====
    FVector ActorBounds;       // Actor 包围盒
    FVector RuntimeGrid;       // 所属流送网格

    // ===== Data Layer =====
    TArray<FName> DataLayers;  // 关联的 Data Layer

    // ===== 引用关系 =====
    TArray<FGuid> References;  // 引用的其他 Actor GUID

    // ===== HLOD =====
    FName HLODLayer;           // 使用的 HLOD Layer

    // ===== 关键方法 =====
    FBox GetEditorBounds() const;
    bool GetIsSpatiallyLoaded() const;
    FName GetRuntimeGrid() const;

    // ===== 序列化 =====
    void Serialize(FArchive& Ar);
    // 从文件头快速读取元数据
    // 不需要加载完整 Actor 对象
};
```

### Actor 元数据的作用

```
Actor 元数据 (ActorDesc) 的核心价值：

  问题：World Partition 管理数十万个 Actor
  不可能全部加载到内存

  解决：只加载元数据 (ActorDesc)，需要时再加载 Actor

  ┌──────────────────────────────────────────┐
  │ 编辑器启动时                               │
  │                                            │
  │ 1. 扫描 __ExternalActors__ 目录            │
  │ 2. 读取每个文件的 ActorDesc (几 KB/个)     │
  │ 3. 构建空间索引和 Data Layer 映射          │
  │                                            │
  │ 内存占用: ~100 bytes/Actor * 100K Actor    │
  │         = ~10 MB (可接受)                  │
  │                                            │
  │ 用户操作时:                                 │
  │ 4. 用户进入某区域                           │
  │ 5. 根据 ActorDesc 的位置信息加载对应 Actor  │
  │ 6. 用户离开时卸载不需要的 Actor             │
  └──────────────────────────────────────────┘
```

## 3. Actor 外部化机制

```cpp
// Actor 外部化的技术实现
// 基于 UObject 的外部化(Externalization)机制

// 外部化条件:
// 1. Level 启用了 World Partition
// 2. Actor 设置为可外部化 (bCanBeInPartitionedLevel)
// 3. 不是 Level 的固有 Actor (如 WorldSettings)

// 外部化过程 (保存时):
void SaveExternalActor(AActor* Actor)
{
    // 1. 为 Actor 创建独立的 Package
    FString ExternalPath = GetExternalActorPath(Actor);
    UPackage* ExtPackage = CreatePackage(ExternalPath);

    // 2. 将 Actor 从 Level Package 移动到外部 Package
    Actor->Rename(*Actor->GetName(), ExtPackage);

    // 3. 保存外部 Package
    SavePackage(ExtPackage);

    // 4. 更新 Level 中的引用
    // Level 只保留 ActorDesc 元数据
}

// 加载过程:
void LoadExternalActor(const FWorldPartitionActorDesc& ActorDesc)
{
    // 1. 根据 ActorDesc 的路径加载 Package
    UPackage* Pkg = LoadPackage(ActorDesc.GetActorSoftPath());

    // 2. 从 Package 中获取 Actor
    AActor* Actor = FindObject<AActor>(Pkg, ...);

    // 3. 将 Actor 添加到当前 Level
    Level->AddLoadedActor(Actor);
}
```

## 4. 多人协作优势

```
OFPA 的协作优势：

  场景：3 名关卡设计师同时工作

  传统模式 (单文件 Level):
  ┌──────────────────────────────┐
  │ MyLevel.umap                 │
  │ 设计师 A: 锁定文件编辑       │ ← 独占锁
  │ 设计师 B: 等待...            │ ← 阻塞
  │ 设计师 C: 等待...            │ ← 阻塞
  └──────────────────────────────┘

  OFPA 模式:
  ┌──────────────────────────────────────────┐
  │ 设计师 A: 编辑 Building_01.uasset        │ ✓ 无冲突
  │ 设计师 B: 编辑 Landscape_Proxy_3.uasset  │ ✓ 无冲突
  │ 设计师 C: 编辑 PointLight_07.uasset      │ ✓ 无冲突
  └──────────────────────────────────────────┘

  冲突概率:
  传统: 任何人编辑任何 Actor → 冲突
  OFPA: 仅当两人编辑同一 Actor → 冲突
  在大世界项目中冲突概率降低 99%+
```

## 5. 与源码控制集成

```
OFPA 与源码控制 (Perforce/Git):

  ISourceControlHelper 接口:
  ┌──────────────────────────────────────────┐
  │ virtual bool Checkout(UPackage* Package); │
  │ virtual bool Add(UPackage* Package);      │
  │ virtual bool Delete(const FString& Path); │
  │ virtual bool Save(UPackage* Package);     │
  └──────────────────────────────────────────┘

  Perforce 工作流:
  1. 设计师移动一个 Actor
     → 仅 Checkout 该 Actor 的 .uasset
     → 其他人不受影响

  2. 设计师删除一个 Actor
     → 标记该 .uasset 为 Delete
     → Changelist 中只有一个文件

  3. 设计师新建一个 Actor
     → 创建新的 .uasset 文件
     → Add to source control

  4. 提交
     → 仅提交修改/新增/删除的 Actor 文件
     → 不影响其他人正在编辑的文件
```

## 6. Actor 引用处理

```
OFPA 模式下的 Actor 间引用：

  问题：Actor_A 引用 Actor_B
  但两者在不同文件中

  解决方案：使用 GUID 软引用
  ┌──────────────────────────────────┐
  │ Actor_A.uasset                   │
  │ ├─ Property: TargetActor         │
  │ │   Value: GUID_of_Actor_B       │ ← 不是硬指针
  │ └─ ActorDesc.References:         │
  │     [GUID_of_Actor_B]            │
  └──────────────────────────────────┘

  运行时解析：
  1. Actor_A 加载后
  2. 根据 GUID 查找 Actor_B
  3. 如果 Actor_B 已加载 → 直接绑定
  4. 如果 Actor_B 未加载 → 等待加载或触发加载

  ActorDesc.References 的作用：
  确保引用的 Actor 在源 Actor 加载时也被加载
  避免悬空引用
```

## 7. 性能考虑

```
OFPA 性能特性：

  编辑器启动时间:
  ├─ 扫描外部文件目录: O(N) N=文件数
  ├─ 读取 ActorDesc: 每个几 KB
  ├─ 大世界(100K+ Actor): 可能需要几十秒
  └─ 优化: 缓存 ActorDesc 到 .umap 文件

  磁盘空间:
  ├─ 每个 Actor 独立文件开销: ~1-10 KB overhead
  ├─ 大世界可能有数十万个小文件
  └─ SSD 推荐 (HDD 上小文件读写慢)

  版本控制:
  ├─ 大量小文件对 Git 不太友好
  ├─ Perforce 处理大量文件更高效
  └─ Git LFS 可缓解部分问题

  Cook 时:
  ├─ Cook 过程自动合并外部 Actor
  ├─ 最终发布包不使用 OFPA 格式
  └─ 打包后每个 Cell 一个文件
```

## 8. 不可外部化的 Actor

```
某些 Actor 不使用 OFPA:

  不可外部化的 Actor:
  ├─ AWorldSettings          (Level 设置)
  ├─ AWorldDataLayers        (Data Layer 配置)
  ├─ ALevelScriptActor       (Level 蓝图)
  └─ 其他 Level 固有 Actor

  这些 Actor 仍然存储在 .umap 文件中
  因为它们是 Level 的基础设施，不能独立存在

  判断条件:
  bool CanChangeIsSpatiallyLoadedFlag() const;
  bool ShouldUseExternalPackaging() const;
```

## 9. OFPA 与 Cook

```
Cook 过程中的 OFPA 处理：

  编辑器数据 (OFPA):
  ├─ MyLevel.umap
  └─ __ExternalActors__/
     ├─ Actor1.uasset
     ├─ Actor2.uasset
     └─ ...

  Cook 过程:
  1. WorldPartition 遍历所有 ActorDesc
  2. 按运行时 Cell 分组 Actor
  3. 每个 Cell 生成一个打包文件
  4. 包含该 Cell 内所有 Actor 的序列化数据

  Cook 后 (打包数据):
  ├─ MyLevel.umap           (框架)
  ├─ Cell_0_0.uasset        (Cell 0,0 的所有 Actor)
  ├─ Cell_1_0.uasset        (Cell 1,0 的所有 Actor)
  ├─ Cell_0_1.uasset        (Cell 0,1 的所有 Actor)
  └─ ...

  运行时不再使用 OFPA
  而是加载整个 Cell 文件
```

## 10. 迁移策略

```
从传统 Level 迁移到 OFPA:

  自动迁移:
  1. 打开传统 Level
  2. 启用 World Partition
  3. 引擎自动将 Actor 外部化
     每个 Actor → 独立 .uasset 文件

  注意事项:
  ├─ Level Blueprint 中的 Actor 引用需要更新
  ├─ Sub-Level 需要合并到主 Level
  ├─ 自定义 Actor 需要检查 OFPA 兼容性
  ├─ 大量文件需要添加到版本控制
  └─ 建议在新 Branch 上进行迁移

  回退:
  如果需要从 OFPA 回退到传统模式
  可以使用 "Internalize" 操作将外部 Actor 合并回 .umap
```

## 关键类总结

| 类 | 职责 |
|---|------|
| `FWorldPartitionActorDesc` | Actor 元数据描述（不加载 Actor 本身） |
| `UActorDescContainer` | ActorDesc 容器（管理所有元数据） |
| `FWorldPartitionActorDescArchive` | ActorDesc 序列化归档 |
| `ISourceControlHelper` | 源码控制集成接口 |
| `FExternalPackageHelper` | 外部包辅助工具 |
