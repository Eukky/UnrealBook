# 第1.3节 模块机制与依赖管理

> **源码路径**: `Engine/Source/Programs/UnrealBuildTool/Configuration/`
> **核心文件**: `UEBuildModule.cs`, `UEBuildModuleCPP.cs`, `UEBuildModuleExternal.cs`
> **依赖排序**: `Engine/Source/Programs/UnrealBuildTool/System/TopologicalSorter.cs`

---

## 1. UEBuildModule 类层级结构

UBT 使用 `UEBuildModule` 作为模块的运行时表示（区别于 `ModuleRules` 是规则定义）。构建过程中 `ModuleRules` 被解析后，对应创建一个 `UEBuildModule` 实例来参与编译。

```
UEBuildModule (abstract)
  │
  ├── UEBuildModuleCPP         // C++ 模块，包含源文件需要编译
  │
  └── UEBuildModuleExternal    // 外部模块，仅提供头文件路径和链接库
```

### 1.1 UEBuildModule 基类核心字段

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/UEBuildModule.cs
abstract class UEBuildModule
{
    // ---- 基本标识 ----
    public readonly ModuleRules Rules;              // 原始规则定义
    public string Name => Rules.Name;               // 模块名称
    public DirectoryReference ModuleDirectory;      // 模块目录
    public FileReference RulesFile => Rules.File;   // .Build.cs 文件路径

    // ---- 中间产物 ----
    public readonly DirectoryReference IntermediateDirectory;       // 编译中间文件目录
    public readonly DirectoryReference IntermediateDirectoryNoArch; // 架构无关中间目录

    // ---- 链接目标 ----
    public UEBuildBinary Binary;  // 模块所属的二进制产物 (DLL / EXE)

    // ---- API 定义 ----
    protected readonly string ModuleApiDefine;             // MODULE_API 宏
    protected readonly string ModuleNonAttributedDefine;   // 非 attribute API 宏

    // ---- 公开定义与路径 ----
    public readonly HashSet<string> PublicDefinitions;
    public readonly HashSet<DirectoryReference> PublicIncludePaths;
    public readonly HashSet<DirectoryReference> PrivateIncludePaths;
    public readonly HashSet<DirectoryReference> InternalIncludePaths;
    public readonly HashSet<DirectoryReference> PublicSystemIncludePaths;

    // ---- 公开库与框架 ----
    public readonly HashSet<FileReference> PublicLibraries;
    public readonly HashSet<string> PublicSystemLibraries;
    public readonly HashSet<DirectoryReference> PublicSystemLibraryPaths;
    public readonly HashSet<string> PublicFrameworks;
    public readonly HashSet<string> PublicWeakFrameworks;

    // ---- 模块间依赖 ----
    public List<UEBuildModule>? PublicIncludePathModules;   // 仅头文件的公开依赖
    public List<UEBuildModule>? PublicDependencyModules;    // 公开依赖模块
    public List<UEBuildModule>? PrivateIncludePathModules;  // 仅头文件的私有依赖
    public List<UEBuildModule>? PrivateDependencyModules;   // 私有依赖模块
    public List<UEBuildModule>? DynamicallyLoadedModules;   // 运行时动态加载
    public HashSet<string> PublicDelayLoadDLLs;             // Delay Load DLL
}
```

### 1.2 UEBuildModuleCPP

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/UEBuildModuleCPP.cs
class UEBuildModuleCPP : UEBuildModule
{
    // 是否含有 UObject 相关代码（需要 UHT 处理）
    public bool bHasUObjects;

    // 生成代码目录 (UHT 输出 .generated.h / .gen.cpp)
    public readonly DirectoryReference? GeneratedCodeDirectory;
    public readonly DirectoryReference? GeneratedCodeDirectoryUHT;

    // 源文件集合
    public class InputFileCollection
    {
        public readonly List<FileItem> HeaderFiles;
        public readonly List<FileItem> CPPFiles;
        public readonly List<FileItem> CFiles;
        public readonly List<FileItem> CCFiles;
        public readonly List<FileItem> MFiles;   // Objective-C
        public readonly List<FileItem> MMFiles;   // Objective-C++
        public readonly List<FileItem> RCFiles;   // Windows 资源文件
        public readonly List<FileItem> ISPCFiles; // ISPC 文件
    }
}
```

### 1.3 UEBuildModuleExternal

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/UEBuildModuleExternal.cs
class UEBuildModuleExternal : UEBuildModule
{
    // 外部模块不包含需要编译的源码
    // 仅将 include 路径和库路径聚合到依赖图中
    public UEBuildModuleExternal(
        ModuleRules Rules,
        DirectoryReference IntermediateDirectory,
        DirectoryReference IntermediateDirectoryNoArch,
        ILogger Logger)
        : base(Rules, IntermediateDirectory, IntermediateDirectoryNoArch, Logger)
    {
    }
}
```

---

## 2. 模块发现与注册流程

```
┌────────────────────────────────────────────────────────────────┐
│                    模块发现流程                                  │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  1. 扫描目录树查找 *.Build.cs 文件                              │
│     ├── Engine/Source/Runtime/      (引擎运行时模块)            │
│     ├── Engine/Source/Editor/       (编辑器模块)                │
│     ├── Engine/Source/Developer/    (开发者工具模块)            │
│     ├── Engine/Source/ThirdParty/   (第三方库模块)              │
│     ├── Engine/Plugins/             (引擎插件模块)              │
│     └── Project/Source/             (项目模块)                  │
│                                                                │
│  2. RulesCompiler 动态编译所有 .Build.cs 文件                   │
│                                                                │
│  3. 通过反射创建 ModuleRules 实例                               │
│                                                                │
│  4. 根据 ModuleRules.Type 创建对应的 UEBuildModule:            │
│     ├── CPlusPlus → UEBuildModuleCPP                           │
│     └── External  → UEBuildModuleExternal                      │
│                                                                │
│  5. 注册到 UEBuildTarget 的模块字典中                           │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 3. 依赖图构建

### 3.1 四种依赖关系

```
┌────────────────────────────────────────────────────────────────┐
│                    模块依赖关系类型                              │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  PublicDependencyModuleNames                                   │
│  ├── 编译时: 目标模块的 Public 头文件路径传播给所有下游         │
│  └── 链接时: 链接目标模块的符号                                │
│                                                                │
│  PrivateDependencyModuleNames                                  │
│  ├── 编译时: 目标模块的 Public 头文件路径仅本模块可用          │
│  └── 链接时: 链接目标模块的符号                                │
│                                                                │
│  PublicIncludePathModuleNames                                  │
│  ├── 编译时: 仅获取头文件路径 (不链接)                         │
│  └── 传播到下游                                                │
│                                                                │
│  PrivateIncludePathModuleNames                                 │
│  ├── 编译时: 仅获取头文件路径 (不链接)                         │
│  └── 不传播                                                    │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### 3.2 依赖解析算法

依赖解析发生在 `UEBuildTarget` 创建模块时。简化的流程：

```csharp
// 伪代码，展示依赖解析核心逻辑
void ResolveDependencies(UEBuildModule Module)
{
    // 1. 将字符串名称解析为 UEBuildModule 引用
    Module.PublicDependencyModules = ResolveModuleNames(
        Module.Rules.PublicDependencyModuleNames);
    Module.PrivateDependencyModules = ResolveModuleNames(
        Module.Rules.PrivateDependencyModuleNames);

    // 2. 递归收集传递性公开依赖
    //    A -> PublicDep(B) -> PublicDep(C)
    //    则 A 也能访问 C 的公开头文件
    CollectTransitivePublicDependencies(Module);

    // 3. 收集所有 include 路径
    CollectIncludePaths(Module);

    // 4. 收集所有链接库
    CollectLibraries(Module);
}
```

### 3.3 include 路径传播规则

```
ModuleA
├── PublicIncludePaths:  [A/Public]
├── PrivateIncludePaths: [A/Private]
│
├── Public 依赖 ModuleB
│   └── ModuleB.PublicIncludePaths → 传播给 ModuleA 的下游
│
└── Private 依赖 ModuleC
    └── ModuleC.PublicIncludePaths → 仅 ModuleA 可用

当 ModuleX 公开依赖 ModuleA 时:
  ModuleX 的 include 搜索路径 =
    + ModuleX/Public
    + ModuleX/Private
    + ModuleA/Public
    + ModuleB/Public        (A 的公开依赖 B 的公开路径)
    × ModuleC/Public 不可见 (A 的私有依赖 C 的公开路径)
```

---

## 4. 循环依赖检测

UBT 在构建 ActionGraph 时会检测循环依赖。模块间的循环依赖将导致编译失败。

```csharp
// Engine/Source/Programs/UnrealBuildTool/Actions/ActionGraph.cs
public static void Link(List<LinkedAction> Actions, ILogger Logger, bool Sort = true)
{
    // 构建 item -> producing action 的映射
    Dictionary<FileItem, LinkedAction> ItemToProducingAction = new();
    foreach (LinkedAction Action in Actions)
    {
        foreach (FileItem ProducedItem in Action.ProducedItems)
        {
            ItemToProducingAction[ProducedItem] = Action;
        }
    }

    // 检测循环
    DetectActionGraphCycles(Actions, ItemToProducingAction, Logger);

    // 建立 Action 间的前置依赖关系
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
}
```

TopologicalSorter（`System/TopologicalSorter.cs`）用于对模块进行拓扑排序，确保依赖顺序正确。

---

## 5. Public / Private / Internal Include 路径

UE5 的模块目录有标准化的布局：

```
Source/Runtime/Engine/
├── Public/                    ← PublicIncludePaths (对外可见)
│   ├── Engine.h
│   └── GameFramework/
│       └── Actor.h
├── Private/                   ← PrivateIncludePaths (仅本模块可见)
│   ├── EnginePrivate.h
│   └── Rendering/
│       └── InternalRenderer.h
├── Internal/                  ← InternalIncludePaths (受限可见)
│   └── EngineInternal.h
└── Engine.Build.cs
```

路径的自动推导逻辑：

```csharp
// UEBuildModuleCPP 会自动添加以下路径：
// 1. Module/Public/          → PublicIncludePaths
// 2. Module/Private/         → PrivateIncludePaths
// 3. Module/Internal/        → InternalIncludePaths
// 4. Module/Classes/         → PublicIncludePaths (legacy 兼容)

// BuildSettingsVersion.V2+ 不再自动添加嵌套子目录
// 即 Module/Public/SubDir/ 不会自动加入 include 路径
// 需要使用完整的相对路径: #include "SubDir/MyHeader.h"
```

---

## 6. 模块的 API 宏机制

每个模块在 Modular Build 中都有一个自动生成的 API 宏：

```csharp
// UEBuildModule 构造函数中生成
protected readonly string ModuleApiDefine;  // 例: "ENGINE_API"
```

在编译时根据上下文自动定义为 `DLLEXPORT` 或 `DLLIMPORT`：

```cpp
// 编译 Engine 模块自身时:
#define ENGINE_API DLLEXPORT

// 编译依赖 Engine 模块的其他模块时:
#define ENGINE_API DLLIMPORT
```

这使得模块间的符号导出/导入完全自动化，开发者只需在头文件中使用：

```cpp
class ENGINE_API AActor : public UObject
{
    // ...
};
```

---

## 7. 插件模块

插件（Plugin）本质上也是一组模块，只是多了一个 `.uplugin` 描述文件：

```
┌────────────────────────────────────────────────────────────────┐
│  Plugin 结构                                                    │
│                                                                │
│  MyPlugin/                                                     │
│  ├── MyPlugin.uplugin          ← 插件描述（JSON）              │
│  └── Source/                                                   │
│      └── MyPlugin/                                             │
│          ├── MyPlugin.Build.cs ← 和普通模块完全一样             │
│          ├── Public/                                            │
│          └── Private/                                           │
└────────────────────────────────────────────────────────────────┘
```

`.uplugin` 中的 `Modules` 数组描述了插件包含哪些模块及其加载时机：

```json
{
    "Modules": [
        {
            "Name": "MyPlugin",
            "Type": "Runtime",
            "LoadingPhase": "Default"
        },
        {
            "Name": "MyPluginEditor",
            "Type": "Editor",
            "LoadingPhase": "Default"
        }
    ]
}
```

`UEBuildPlugin`（`Configuration/UEBuildPlugin.cs`）在构建时被解析，其中的模块与普通模块完全相同地参与依赖解析。

---

## 8. 关键源文件索引

| 文件路径 | 职责 |
|---------|------|
| `Configuration/UEBuildModule.cs` | 模块基类，定义依赖字段和 include 路径收集 |
| `Configuration/UEBuildModuleCPP.cs` | C++ 模块，管理源文件集合和 UHT 生成代码 |
| `Configuration/UEBuildModuleExternal.cs` | 外部模块（第三方库包装） |
| `Configuration/UEBuildPlugin.cs` | 插件定义与模块注册 |
| `Configuration/UEBuildBinary.cs` | 二进制产物，绑定模块列表 |
| `Configuration/Rules/ModuleRules.cs` | `.Build.cs` 基类，声明依赖规则 |
| `Configuration/Rules/RulesAssembly.cs` | 管理编译后的规则程序集 |
| `Configuration/Rules/RulesScope.cs` | 规则作用域层级 |
| `System/TopologicalSorter.cs` | 模块拓扑排序 |
| `System/Plugins.cs` | 插件发现与过滤 |

---

## 9. 依赖解析时序图

```
UEBuildTarget.CreateTarget()
  │
  ├── 1. 编译所有 .Build.cs → RulesAssembly
  │
  ├── 2. 确定根模块 (从 Target.ExtraModuleNames)
  │
  ├── 3. 递归创建 UEBuildModule
  │      │
  │      ├── 按名称查找 ModuleRules
  │      ├── 根据 Type 创建 UEBuildModuleCPP 或 UEBuildModuleExternal
  │      └── 递归处理 PublicDependencyModuleNames
  │          └── 递归处理 PrivateDependencyModuleNames
  │
  ├── 4. 绑定模块到 UEBuildBinary
  │      ├── Monolithic: 所有模块绑定到一个 Binary
  │      └── Modular: 每个模块一个 Binary (DLL)
  │
  └── 5. 收集所有 include 路径和链接库
         └── 传播公开依赖的路径
```
