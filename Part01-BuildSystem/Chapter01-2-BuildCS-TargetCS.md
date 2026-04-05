# 第1.2节 .Build.cs 与 .Target.cs 文件解析

> **源码路径**: `Engine/Source/Programs/UnrealBuildTool/Configuration/Rules/`
> **核心文件**: `ModuleRules.cs`, `TargetRules.cs`, `RulesCompiler.cs`, `RulesAssembly.cs`

---

## 1. 概述

在 UE5 的构建体系中，每个模块必须提供一个 `.Build.cs` 文件，每个可执行目标必须提供一个 `.Target.cs` 文件。这两个文件都是 C# 源码，由 UBT 在构建过程中**动态编译**（DynamicCompilation）成程序集，然后通过反射实例化其中的类来读取构建规则。

```
┌──────────────────────────────────────────────────────────────┐
│                  构建规则文件体系                              │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  MyModule.Build.cs                                           │
│  ├── class MyModule : ModuleRules                            │
│  │   ├── PublicDependencyModuleNames                         │
│  │   ├── PrivateDependencyModuleNames                        │
│  │   ├── PCHUsage                                            │
│  │   └── PublicIncludePaths / PrivateIncludePaths            │
│  │                                                           │
│  MyGame.Target.cs                                            │
│  ├── class MyGameTarget : TargetRules                        │
│  │   ├── Type = TargetType.Game                              │
│  │   ├── DefaultBuildSettings                                │
│  │   ├── ExtraModuleNames                                    │
│  │   └── BuildEnvironment                                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. ModuleRules 类核心成员

`ModuleRules` 是所有 `.Build.cs` 文件的基类，定义在 `Configuration/Rules/ModuleRules.cs` 中。

### 2.1 模块类型 (ModuleType)

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/Rules/ModuleRules.cs
public partial class ModuleRules
{
    public enum ModuleType
    {
        CPlusPlus,   // C++ 模块，包含源码需要编译
        External,    // 外部模块，仅提供头文件和库路径
    }
}
```

### 2.2 PCH 使用模式

```csharp
public enum PCHUsageMode
{
    Default,                    // 引擎模块使用 Shared PCH，游戏模块不使用
    NoPCHs,                     // 完全不使用 PCH
    NoSharedPCHs,               // 不使用 Shared PCH，但可生成模块专用 PCH
    UseSharedPCHs,              // 使用 Shared PCH
    UseExplicitOrSharedPCHs,    // 使用显式 PCH 或 Shared PCH (5.0+ 默认)
}
```

### 2.3 代码优化设置

```csharp
public enum CodeOptimization
{
    Never,                // 永不优化 (用于调试)
    InNonDebugBuilds,     // 非 Debug 配置下优化
    InShippingBuildsOnly, // 仅 Shipping 配置优化
    Always,               // 始终优化
    Default,              // 游戏模块: InNonDebugBuilds, 其他: Always
}
```

### 2.4 关键成员字段

| 成员 | 类型 | 说明 |
|------|------|------|
| `Name` | `string` | 模块名称（自动从文件名推断） |
| `Type` | `ModuleType` | `CPlusPlus` 或 `External` |
| `PCHUsage` | `PCHUsageMode` | PCH 策略 |
| `PrivatePCHHeaderFile` | `string` | 显式指定的私有 PCH 头文件 |
| `SharedPCHHeaderFile` | `string` | 共享 PCH 头文件 |
| `PublicIncludePaths` | `List<string>` | 公开 include 路径 |
| `PrivateIncludePaths` | `List<string>` | 私有 include 路径 |
| `PublicDependencyModuleNames` | `List<string>` | 公开依赖的模块名 |
| `PrivateDependencyModuleNames` | `List<string>` | 私有依赖的模块名 |
| `PublicSystemLibraries` | `List<string>` | 公开的系统库 |
| `PublicFrameworks` | `List<string>` | 公开的 Framework (Apple 平台) |
| `DynamicallyLoadedModuleNames` | `List<string>` | 运行时动态加载的模块 |
| `OptimizeCode` | `CodeOptimization` | 代码优化级别 |
| `bEnableExceptions` | `bool` | 是否启用 C++ 异常 |
| `bEnableRTTI` | `bool` | 是否启用 RTTI |
| `bUseUnity` | `bool` | 是否使用 Unity Build |
| `CppStandard` | `CppStandardVersion` | C++ 标准版本 |
| `bRequiresImplementModule` | `bool` | 是否需要 IMPLEMENT_MODULE 宏 |

### 2.5 一个典型的 .Build.cs 示例

```csharp
// Source/MyGame/MyGame.Build.cs
using UnrealBuildTool;

public class MyGame : ModuleRules
{
    public MyGame(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        PublicDependencyModuleNames.AddRange(new string[]
        {
            "Core",
            "CoreUObject",
            "Engine",
            "InputCore",
        });

        PrivateDependencyModuleNames.AddRange(new string[]
        {
            "Slate",
            "SlateCore",
            "UMG",
        });

        // 条件编译：仅在 Editor 目标下依赖
        if (Target.bBuildEditor)
        {
            PrivateDependencyModuleNames.Add("UnrealEd");
        }
    }
}
```

---

## 3. Public vs Private 依赖的语义

```
┌─────────────────────────────────────────────────────────────────┐
│  ModuleA (依赖方)                                               │
│                                                                 │
│  PublicDependencyModuleNames = { "ModuleB" }                    │
│  ├── ModuleB 的 Public 头文件路径对 ModuleA 的依赖方也可见       │
│  └── 传递性：依赖 ModuleA 的模块也能 #include ModuleB 的头文件   │
│                                                                 │
│  PrivateDependencyModuleNames = { "ModuleC" }                   │
│  ├── ModuleC 的 Public 头文件路径仅 ModuleA 自身可见            │
│  └── 非传递性：依赖 ModuleA 的模块无法访问 ModuleC 的头文件     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

ModuleX 依赖 ModuleA:
  ✓ 可 #include ModuleA/Public/...
  ✓ 可 #include ModuleB/Public/...   (因为 B 是 A 的 Public 依赖)
  ✗ 不可 #include ModuleC/Public/... (因为 C 是 A 的 Private 依赖)
```

---

## 4. TargetRules 类核心成员

`TargetRules` 定义在 `Configuration/Rules/TargetRules.cs` 中，是所有 `.Target.cs` 文件的基类。

### 4.1 TargetType 枚举

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/Rules/TargetRules.cs
public enum TargetType
{
    Game,     // 游戏可执行文件 (GameName.exe)，Cooked Monolithic
    Editor,   // 编辑器可执行文件 (UnrealEditor.exe)，Uncooked Modular
    Client,   // 游戏客户端 (GameNameClient.exe)，无服务器代码
    Server,   // 游戏服务器 (GameNameServer.exe)，无客户端代码
    Program,  // 独立程序 (如 ShaderCompileWorker)
}
```

### 4.2 链接类型

```csharp
public enum TargetLinkType
{
    Default,     // 根据 TargetType 自动选择
    Monolithic,  // 所有模块链接到单一二进制文件
    Modular,     // 每个模块编译为独立 DLL
}
```

对应关系：
- `Game` / `Client` / `Server` → 默认 `Monolithic`
- `Editor` → 默认 `Modular`（支持热重载）
- `Program` → 取决于具体程序

### 4.3 BuildEnvironment

```csharp
public enum TargetBuildEnvironment
{
    Shared,          // 使用引擎共享的二进制产物目录
    Unique,          // 使用目标专属的二进制产物目录
    UniqueIfNeeded,  // 需要时自动切换为 Unique
}
```

### 4.4 BuildSettingsVersion

```csharp
public enum BuildSettingsVersion
{
    V1,  // 4.23 及更早的默认设置
    V2,  // 4.24: PCHUsage=UseExplicitOrSharedPCHs, bLegacyPublicIncludePaths=false
    V3,  // 5.2:  bLegacyParentIncludePaths=false
    V4,  // 5.3:  CppStandard=Cpp20, bStrictConformanceMode=true
    V5,  // 5.4:  bValidateFormatStrings=true
    V6,  // 5.7:  bStrictInlineConformance=true
    V7,  // 5.8:  ReturnTypeWarningLevel=Error, DanglingWarningLevel=Error
    Latest = V7,
}
```

### 4.5 关键 TargetRules 成员

| 成员 | 类型 | 说明 |
|------|------|------|
| `Type` | `TargetType` | 目标类型 |
| `Platform` | `UnrealTargetPlatform` | 构建平台 |
| `Configuration` | `UnrealTargetConfiguration` | 构建配置 (Debug/Development/Shipping) |
| `LinkType` | `TargetLinkType` | 链接模式 |
| `DefaultBuildSettings` | `BuildSettingsVersion` | 默认构建设置版本 |
| `ExtraModuleNames` | `List<string>` | 额外包含的模块 |
| `bBuildEditor` | `bool` | 是否构建编辑器代码 |
| `bCompileAgainstEngine` | `bool` | 是否编译引擎代码 |
| `bUseUnityBuild` | `bool` | 是否全局启用 Unity Build |
| `bUsePCHFiles` | `bool` | 是否全局使用 PCH |
| `CppStandard` | `CppStandardVersion` | C++ 标准 |
| `WindowsPlatform` | `WindowsPlatformOptions` | Windows 平台特定选项 |
| `AndroidPlatform` | `AndroidPlatformOptions` | Android 平台特定选项 |
| `bWithLiveCoding` | `bool` | 是否启用 Live Coding |

### 4.6 一个典型的 .Target.cs 示例

```csharp
// Source/MyGame.Target.cs
using UnrealBuildTool;

public class MyGameTarget : TargetRules
{
    public MyGameTarget(TargetInfo Target) : base(Target)
    {
        Type = TargetType.Game;
        DefaultBuildSettings = BuildSettingsVersion.Latest;
        IncludeOrderVersion = EngineIncludeOrderVersion.Latest;

        ExtraModuleNames.Add("MyGame");

        // Shipping 配置下的优化
        if (Configuration == UnrealTargetConfiguration.Shipping)
        {
            bUseLoggingInShipping = false;
        }
    }
}

// Source/MyGameEditor.Target.cs
public class MyGameEditorTarget : TargetRules
{
    public MyGameEditorTarget(TargetInfo Target) : base(Target)
    {
        Type = TargetType.Editor;
        DefaultBuildSettings = BuildSettingsVersion.Latest;
        ExtraModuleNames.Add("MyGame");
    }
}
```

---

## 5. 动态编译机制 (DynamicCompilation)

UBT 在构建时需要将所有 `.Build.cs` 和 `.Target.cs` 编译为 .NET 程序集，然后通过反射实例化：

```
┌───────────────────────────────────────────────────┐
│            DynamicCompilation 流程                  │
├───────────────────────────────────────────────────┤
│                                                    │
│  1. RulesCompiler 扫描所有 .Build.cs / .Target.cs  │
│                                                    │
│  2. 按 RulesScope 分组:                            │
│     ├── Engine 范围                                │
│     ├── Plugin 范围                                │
│     └── Project 范围                               │
│                                                    │
│  3. 调用 Roslyn 编译器编译为内存程序集              │
│     (使用 Microsoft.CodeAnalysis)                  │
│                                                    │
│  4. 创建 RulesAssembly 封装编译结果                │
│                                                    │
│  5. 通过反射创建 ModuleRules / TargetRules 实例    │
│                                                    │
└───────────────────────────────────────────────────┘
```

关键源文件：

| 文件 | 职责 |
|------|------|
| `RulesCompiler.cs` | 发现和编译 `.Build.cs` / `.Target.cs` |
| `RulesAssembly.cs` | 封装编译后的程序集，提供按名称查找 ModuleRules 的能力 |
| `RulesScope.cs` | 定义规则文件的作用域层级 |
| `ModuleRulesContext.cs` | 传递给 ModuleRules 构造函数的上下文信息 |

---

## 6. ReadOnlyTargetRules 包装

`ModuleRules` 的构造函数接收的是 `ReadOnlyTargetRules` 而非 `TargetRules`，这是一个只读包装：

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/Rules/ReadOnlyTargetRules.cs
public class ReadOnlyTargetRules
{
    private readonly TargetRules Inner;

    public TargetType Type => Inner.Type;
    public UnrealTargetPlatform Platform => Inner.Platform;
    public UnrealTargetConfiguration Configuration => Inner.Configuration;
    public bool bBuildEditor => Inner.Type == TargetType.Editor;
    // ... 大量只读属性
}
```

这确保了模块规则无法意外修改目标配置，维护了构建系统的一致性。

---

## 7. 配置文件层级关系总结

```
MyGame.Target.cs (TargetRules)
  │
  ├── 定义目标级别设置: Type, LinkType, Platform, Configuration
  ├── 定义全局编译选项: bUseUnityBuild, CppStandard
  ├── 引用模块: ExtraModuleNames
  │
  └── MyModule.Build.cs (ModuleRules)
       ├── 模块级别设置: PCHUsage, OptimizeCode
       ├── 依赖声明: PublicDependencyModuleNames, PrivateDependencyModuleNames
       ├── 头文件路径: PublicIncludePaths, PrivateIncludePaths
       └── 库链接: PublicSystemLibraries, PublicAdditionalLibraries
```
