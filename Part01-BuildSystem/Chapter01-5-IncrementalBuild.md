# 第1.5节 增量编译与 ActionGraph

> **源码路径**: `Engine/Source/Programs/UnrealBuildTool/Actions/`
> **增量编译缓存**: `Engine/Source/Programs/UnrealBuildTool/System/TargetMakefile.cs`
> **热重载**: `Engine/Source/Programs/UnrealBuildTool/System/HotReload.cs`

---

## 1. ActionGraph 概述

ActionGraph 是 UBT 构建系统的核心数据结构，描述了从源文件到最终二进制产物的所有编译/链接操作及其依赖关系。每个 Action 代表一次外部命令的执行（如 `cl.exe` 编译或 `link.exe` 链接）。

```
┌──────────────────────────────────────────────────────────────┐
│                     ActionGraph 结构                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  [.h files]─────────┐                                        │
│                      │                                        │
│  [.cpp files]──> [Compile Action] ──> [.obj files]           │
│                      │                      │                 │
│  [.generated.h]──────┘                      │                 │
│                                             │                 │
│  [.obj files]────────> [Link Action] ──> [.exe/.dll]         │
│                              │                                │
│  [.lib files]────────────────┘                                │
│                                                              │
│  Action 之间的边 = 文件依赖 (FileItem)                       │
│  ProducedItems 和 PrerequisiteItems 构成 DAG                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. Action 类型

```csharp
// Engine/Source/Programs/UnrealBuildTool/Actions/Action.cs
enum ActionType
{
    BuildProject,            // 构建工程
    GatherModuleDependencies,// 收集模块依赖 (C++20 Modules)
    CompileModuleInterface,  // 编译模块接口 (C++20 Modules)
    Compile,                 // 编译 C++ 源文件 → .obj
    CreateAppBundle,         // 创建 App Bundle (macOS/iOS)
    GenerateDebugInfo,       // 生成调试信息 (dsym 等)
    Link,                    // 链接 → .exe / .dll / .so
    WriteMetadata,           // 写入模块元数据
    PostBuildStep,           // 构建后步骤
    ParseTimingInfo,         // 解析编译耗时信息
}
```

---

## 3. IExternalAction 接口

每个 Action 实现 `IExternalAction` 接口，描述一次命令执行：

```csharp
// Engine/Source/Programs/UnrealBuildTool/Actions/Action.cs
interface IExternalAction
{
    // ---- 类型标识 ----
    ActionType ActionType { get; }

    // ---- 文件依赖 ----
    IEnumerable<FileItem> PrerequisiteItems { get; }  // 输入文件 (源码/头文件/库)
    IEnumerable<FileItem> ProducedItems { get; }      // 输出文件 (.obj/.exe)
    IEnumerable<FileItem> DeleteItems { get; }        // 执行前需删除的文件

    // ---- 依赖追踪 ----
    FileItem? DependencyListFile { get; }  // .d 依赖文件 (头文件变更追踪)

    // ---- 命令执行 ----
    DirectoryReference WorkingDirectory { get; }
    FileReference CommandPath { get; }         // 可执行文件 (cl.exe / clang)
    string CommandArguments { get; }           // 命令行参数
    string CommandVersion { get; }             // 命令版本 (用于缓存失效)

    // ---- 显示信息 ----
    string CommandDescription { get; }  // "Compile" / "Link"
    string StatusDescription { get; }   // 正在编译的文件名

    // ---- 调度选项 ----
    bool bCanExecuteRemotely { get; }   // 是否可远程执行 (XGE/UBA)
    bool bCanExecuteRemotelyWithSNDBS { get; }  // SN-DBS 兼容
}
```

---

## 4. ActionGraph 的构建过程

### 4.1 IActionGraphBuilder 接口

```csharp
// Engine/Source/Programs/UnrealBuildTool/Actions/ActionGraphBuilder.cs
interface IActionGraphBuilder
{
    void AddAction(IExternalAction Action);
    void CreateIntermediateTextFile(FileItem Location, string Contents,
                                    bool AllowAsync = true);
    void AddFileToWorkingSet(FileItem File);
    void AddSourceDir(DirectoryItem SourceDir);
    void AddSourceFiles(DirectoryItem SourceDir, FileItem[] SourceFiles);
    void SetOutputItemsForModule(string ModuleName, FileItem[] OutputItems);
}
```

`TargetMakefileBuilder` 实现了此接口，将所有 Action 收集到 `TargetMakefile` 中。

### 4.2 Action 生成流程

```
UEBuildTarget.Build()
  │
  ├── 对每个 UEBuildModuleCPP:
  │    │
  │    ├── 准备 CppCompileEnvironment
  │    │    ├── 收集 Definitions
  │    │    ├── 收集 IncludePaths
  │    │    └── 配置 PCH
  │    │
  │    ├── toolChain.CompileCPPFiles(env, sourceFiles, graph)
  │    │    │
  │    │    ├── 对每个 .cpp 文件创建一个 Compile Action:
  │    │    │   ├── CommandPath = cl.exe / clang++
  │    │    │   ├── CommandArguments = /c /Fo... 源文件路径
  │    │    │   ├── PrerequisiteItems = [源文件, PCH, ...]
  │    │    │   └── ProducedItems = [.obj 文件]
  │    │    │
  │    │    └── Unity Build 模式下多个 .cpp 合并为一个编译单元
  │    │
  │    └── graph.AddAction(compileAction)
  │
  └── 链接阶段:
       ├── 准备 LinkEnvironment
       │    ├── InputFiles = 所有 .obj
       │    └── InputLibraries = 所有 .lib / .a
       │
       └── toolChain.LinkFiles(linkEnv, graph)
            ├── CommandPath = link.exe / ld
            ├── PrerequisiteItems = [所有 .obj 文件]
            └── ProducedItems = [.exe / .dll]
```

---

## 5. ActionGraph 链接与排序

```csharp
// Engine/Source/Programs/UnrealBuildTool/Actions/ActionGraph.cs
internal static class ActionGraph
{
    public static void Link(List<LinkedAction> Actions, ILogger Logger,
                            bool Sort = true)
    {
        // Step 1: 构建 FileItem → ProducingAction 映射
        Dictionary<FileItem, LinkedAction> ItemToProducingAction = new();
        foreach (LinkedAction Action in Actions)
        {
            foreach (FileItem ProducedItem in Action.ProducedItems)
            {
                ItemToProducingAction[ProducedItem] = Action;
            }
        }

        // Step 2: 检测循环依赖
        DetectActionGraphCycles(Actions, ItemToProducingAction, Logger);

        // Step 3: 建立 Action 间的前置关系
        foreach (LinkedAction Action in Actions)
        {
            Action.PrerequisiteActions = new HashSet<LinkedAction>();
            foreach (FileItem PrerequisiteItem in Action.PrerequisiteItems)
            {
                if (ItemToProducingAction.TryGetValue(
                    PrerequisiteItem, out LinkedAction? PrerequisiteAction))
                {
                    Action.PrerequisiteActions.Add(PrerequisiteAction);
                }
            }
        }

        // Step 4: 拓扑排序
        if (Sort)
        {
            SortActionList(Actions);
        }
    }

    // 冲突检测：同一个输出文件不应被多个 Action 产生
    public static void CheckForConflicts(
        IEnumerable<IExternalAction> Actions, ILogger Logger);
}
```

---

## 6. 增量编译 (TargetMakefile)

UBT 使用 `TargetMakefile` 缓存上一次构建的 Action 信息，实现增量编译。

### 6.1 TargetMakefile 结构

```csharp
// Engine/Source/Programs/UnrealBuildTool/System/TargetMakefile.cs
class TargetMakefile
{
    // ---- 缓存的 Action 列表 ----
    public List<IExternalAction> Actions;

    // ---- 源文件信息 ----
    public Dictionary<FileItem, TargetMakefileSourceFileInfo> SourceFileInfos;

    // ---- 外部依赖 ----
    public HashSet<FileItem> ExternalDependencies;

    // ---- 模块输出映射 ----
    public Dictionary<string, FileItem[]> ModuleOutputItems;
}

class TargetMakefileSourceFileInfo
{
    public FileItem? SourceFileItem;
    public int InlineGenCppHash;  // gen.cpp 内联文件的哈希
}
```

### 6.2 增量编译判断流程

```
BuildMode.ExecuteAsync()
  │
  ├── 尝试加载 TargetMakefile 缓存
  │    │
  │    ├── 缓存不存在 → 全量构建
  │    │
  │    └── 缓存存在 → 验证有效性:
  │         ├── UBT 版本是否变化?
  │         ├── .Build.cs / .Target.cs 是否变化?
  │         ├── 编译器版本是否变化?
  │         └── 任何外部依赖是否变化?
  │              │
  │              ├── 有效 → 增量构建
  │              │    ├── 检查每个 Action 的 PrerequisiteItems 时间戳
  │              │    ├── 比较与 ProducedItems 的时间戳
  │              │    ├── 检查 .d 依赖文件列出的头文件
  │              │    └── 仅执行过期的 Action
  │              │
  │              └── 无效 → 重新生成 Makefile → 全量构建
  │
  └── 构建完成后保存 TargetMakefile 缓存
```

### 6.3 依赖追踪机制

UBT 使用两种方式追踪头文件依赖：

1. **编译器生成的依赖文件** (`.d` 文件)：编译器输出每个 `.cpp` 实际 include 的所有头文件列表
2. **CppDependencyCache**：UBT 自己的缓存，存储解析过的 `#include` 关系

```csharp
// Engine/Source/Programs/UnrealBuildTool/System/CppDependencyCache.cs
// 缓存头文件依赖关系，避免重复扫描
class CppDependencyCache
{
    // 从编译器的 .d 文件读取依赖
    // 如果 .d 文件比对应的 .cpp 新，则复用缓存
}
```

---

## 7. 热重载 (Hot Reload) 机制

### 7.1 HotReloadMode

```csharp
// Engine/Source/Programs/UnrealBuildTool/System/HotReload.cs
enum HotReloadMode
{
    Default,                // 由构建系统决定
    Disabled,               // 禁用热重载
    FromIDE,                // 从 IDE 触发的热重载
    FromEditor,             // 从编辑器触发的热重载
    LiveCoding,             // Live Coding 模式
    LiveCodingPassThrough,  // Live Coding 透传模式
}
```

### 7.2 Hot Reload 工作原理

传统 Hot Reload 的核心思路是在不关闭编辑器的情况下替换 DLL：

```
┌─────────────────────────────────────────────────────────────┐
│                    Hot Reload 流程                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 编辑器检测到 .cpp 修改，触发 UBT                        │
│                                                             │
│  2. UBT 编译变更的模块，但输出文件名带后缀:                  │
│     MyModule.dll → MyModule_001.dll                         │
│                                                             │
│  3. HotReloadState 跟踪原始文件到热重载文件的映射:           │
│     OriginalFileToHotReloadFile:                            │
│       MyModule.dll → MyModule_001.dll                       │
│                                                             │
│  4. 编辑器加载新 DLL，旧 DLL 在进程中标记为废弃             │
│                                                             │
│  5. 对象序列化/反序列化以迁移到新的类布局                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 7.3 HotReloadState

```csharp
// Engine/Source/Programs/UnrealBuildTool/System/HotReload.cs
class HotReloadState
{
    public int NextSuffix { get; set; } = 1;

    // 原始文件 → 热重载文件的映射
    public Dictionary<FileReference, FileReference>
        OriginalFileToHotReloadFile { get; set; } = [];

    // 所有临时文件集合 (用于清理)
    public HashSet<FileReference> TemporaryFiles { get; set; } = [];

    // 捕获执行的 Action，记录文件映射
    public void CaptureActions(
        IEnumerable<LinkedAction> ActionsToExecute,
        Dictionary<FileReference, FileReference> OldLocationToNewLocation)
    {
        // 维护 Original → HotReload 文件的多次迭代映射
        // MyModule.dll → MyModule_001.dll → MyModule_002.dll → ...
    }
}
```

---

## 8. Live Coding 集成

Live Coding 是 UE5 推荐的替代 Hot Reload 的方案，基于增量 PDB 补丁：

```
┌─────────────────────────────────────────────────────────────┐
│                    Live Coding 流程                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 编辑器启动时加载 Live Coding Console                    │
│                                                             │
│  2. 修改 .cpp 文件后按 Ctrl+Alt+F11                        │
│                                                             │
│  3. Live Coding 仅编译变更的 .obj 文件                      │
│     (不重新链接整个 DLL)                                    │
│                                                             │
│  4. 使用 Patch 机制将新 .obj 直接注入运行中的进程           │
│     ├── 修改函数跳转表 (JMP patching)                       │
│     └── 新旧代码共存于同一进程地址空间                       │
│                                                             │
│  5. 无需序列化/反序列化对象                                  │
│     (但不支持修改类布局/添加新的 UPROPERTY)                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

在 UBT 中，Live Coding 通过 `HotReloadMode.LiveCoding` 标识，构建时 UBT 会：
- 跳过链接步骤（仅编译变更的 .obj）
- 输出 .obj 到 Live Coding 专用目录
- 由 Live Coding Console 负责注入

---

## 9. Artifact 缓存

UE5.4+ 引入了 Action 级别的 Artifact 缓存，可以跨构建复用编译产物：

```csharp
// Engine/Source/Programs/UnrealBuildTool/Actions/Action.cs
[Flags]
enum ArtifactMode : byte
{
    None           = 0,
    Enabled        = 1 << 0,  // 启用缓存
    AbsolutePath   = 1 << 1,  // 使用绝对路径作为缓存键
    PropagateInputs = 1 << 2, // 将输入传播给下游 Action
}
```

---

## 10. 关键源文件索引

| 文件路径 | 职责 |
|---------|------|
| `Actions/Action.cs` | Action 类型定义、`IExternalAction` 接口 |
| `Actions/ActionGraph.cs` | Action 图的链接、排序、冲突检测 |
| `Actions/ActionGraphBuilder.cs` | `IActionGraphBuilder` 接口，收集 Action |
| `Actions/ActionExecutor.cs` | Action 执行基类 |
| `Actions/ActionHistory.cs` | Action 历史记录 (用于增量判断) |
| `System/TargetMakefile.cs` | 构建缓存，增量编译的核心 |
| `System/CppDependencyCache.cs` | 头文件依赖缓存 |
| `System/HotReload.cs` | 热重载状态管理 |
| `Executors/XGE.cs` | IncrediBuild 分布式执行器 |
| `Executors/UnrealBuildAccelerator/` | UBA 分布式执行器 |

---

## 11. 增量编译判断总结流程图

```
源文件修改
  │
  ├── .Build.cs / .Target.cs 变化?
  │    └── 是 → 重新生成整个 Makefile → 全量检查
  │
  ├── 加载 TargetMakefile 缓存
  │
  ├── 对每个 Action:
  │    ├── 检查 ProducedItems 是否存在
  │    │    └── 不存在 → 标记为需要执行
  │    │
  │    ├── 比较 PrerequisiteItems 时间戳
  │    │    └── 任一输入比输出新 → 标记为需要执行
  │    │
  │    └── 解析 .d 依赖文件
  │         └── 任一头文件比输出新 → 标记为需要执行
  │
  ├── 收集所有需要执行的 Action
  │    └── 包括依赖链上游被标记的 Action 的下游
  │
  └── 仅执行标记的 Action 子集
       └── 保存更新后的 TargetMakefile
```
