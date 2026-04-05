# 第1.1节 UBT 的职责与工作流程

> **源码路径**: `Engine/Source/Programs/UnrealBuildTool/`
> **主入口文件**: `UnrealBuildTool.cs` → `Main()`
> **构建模式**: `Modes/BuildMode.cs`

---

## 1. UBT 总体架构概述

UnrealBuildTool（UBT）是 Unreal Engine 5 的自定义构建系统，用 C# 编写，运行在 .NET 之上。它的职责是：

- **解析** `.Build.cs` 和 `.Target.cs` 描述模块和目标的构建规则
- **发现并注册** 所有平台的编译工具链（Platform / ToolChain）
- **构建依赖图**（ActionGraph）决定哪些文件需要编译和链接
- **调度执行** 编译 Action（通过本地并行、XGE、UnrealBuildAccelerator 等 Executor）
- **集成 UHT**（UnrealHeaderTool）在编译前完成反射代码生成

```
┌──────────────────────────────────────────────────────────────────┐
│                     UBT 总体架构                                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  命令行参数 ──> GlobalOptions 解析                                │
│        │                                                         │
│        ▼                                                         │
│  ToolMode 选择 (默认: BuildMode)                                 │
│        │                                                         │
│        ▼                                                         │
│  XmlConfig 读取 ──> Platform 注册                                │
│        │                                                         │
│        ▼                                                         │
│  TargetRules / ModuleRules 编译 (DynamicCompilation)             │
│        │                                                         │
│        ▼                                                         │
│  UEBuildTarget 创建 ──> 模块依赖图解析                            │
│        │                                                         │
│        ▼                                                         │
│  UHT 执行 (反射代码生成)                                         │
│        │                                                         │
│        ▼                                                         │
│  ActionGraph 构建 (Compile / Link Actions)                       │
│        │                                                         │
│        ▼                                                         │
│  Executor 调度执行 (Local / XGE / UBA)                           │
│        │                                                         │
│        ▼                                                         │
│  输出二进制文件 (.exe / .dll / .so)                               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 2. 关键源文件一览

| 文件路径 | 职责说明 |
|---------|---------|
| `UnrealBuildTool.cs` | 程序入口 `Main()`，解析 GlobalOptions，选择 ToolMode 并执行 |
| `GlobalOptions.cs` | 全局命令行参数定义（`-Verbose`, `-Mode=`, `-Log` 等） |
| `Modes/IToolMode.cs` | ToolMode 接口定义（`IToolMode<T>`），含 `ToolModeOptions` 枚举 |
| `Modes/BuildMode.cs` | 默认构建模式，实现完整的 Build 流程 |
| `Modes/CleanMode.cs` | 清理模式（`-Clean`） |
| `Modes/GenerateProjectFilesMode.cs` | 工程文件生成（`-ProjectFiles`） |
| `Configuration/Rules/TargetRules.cs` | `.Target.cs` 的基类 `TargetRules` |
| `Configuration/Rules/ModuleRules.cs` | `.Build.cs` 的基类 `ModuleRules` |
| `Configuration/Rules/RulesCompiler.cs` | 动态编译 `.Build.cs` / `.Target.cs` 文件 |
| `Actions/ActionGraph.cs` | Action 依赖图的链接与冲突检测 |
| `Executors/ExecutorFactory.cs` | 选择合适的 Action 执行器 |

---

## 3. Main() 入口函数详解

UBT 的入口位于 `UnrealBuildTool.cs` 中的静态类 `UnrealBuildTool`：

```csharp
// Engine/Source/Programs/UnrealBuildTool/UnrealBuildTool.cs
static class UnrealBuildTool
{
    private static int Main(string[] ArgumentsArray)
    {
        // 1. 初始化 Tracer / Timeline
        JsonTracer? Tracer = JsonTracer.TryRegisterAsGlobalTracer();
        IScope ubtScope = GlobalTracer.Instance.BuildSpan("UnrealBuildTool").StartActive();

        // 2. 合并环境变量 UBT_EXTRA_ARGS 中的额外参数
        ArgumentsArray = ArgumentsArray.Concat(GetExtraArgsFromEnvVar()).ToArray();

        // 3. 解析命令行参数
        CommandLineArguments Arguments = new CommandLineArguments(ArgumentsArray);
        GlobalOptions Options = new GlobalOptions(Arguments);

        // 4. 选择 ToolMode (默认为 BuildMode)
        ModeDescriptor? ModeDescriptor = new(typeof(BuildMode), BuildMode.Options);
        if (Options.Mode != null)
        {
            IReadOnlyDictionary<string, ModeDescriptor> ModeNameToDesciptor = GetModes();
            ModeNameToDesciptor.TryGetValue(Options.Mode, out ModeDescriptor);
        }

        // 5. 按 ToolModeOptions 初始化子系统
        //    - XmlConfig 读取
        //    - Platform 注册
        //    - 单实例互斥锁

        // 6. 创建 Mode 实例并执行
        IToolMode Mode = (IToolMode)Activator.CreateInstance(ModeDescriptor.ModeType)!;
        int Result = Mode.ExecuteAsync(Arguments, Logger).GetAwaiter().GetResult();
        return Result;
    }
}
```

关键点：
- `GetModes()` 通过反射扫描所有实现了 `IToolMode<T>` 的类型，收集可用的 Mode
- 默认 Mode 是 `BuildMode`（即直接编译），通过 `-Mode=Clean` / `-ProjectFiles` 等切换

---

## 4. ToolMode 体系与 ToolModeOptions

```csharp
// Engine/Source/Programs/UnrealBuildTool/Modes/IToolMode.cs
[Flags]
internal enum ToolModeOptions
{
    None                       = 0,
    StartPrefetchingEngine     = 1,    // 预取 Engine 目录元数据
    XmlConfig                  = 2,    // 读取 XML 配置
    BuildPlatforms             = 4,    // 注册所有平台
    BuildPlatformsHostOnly     = 8,    // 仅注册主机平台
    BuildPlatformsForValidation = 16,  // 注册平台用于验证
    SingleInstance             = 32,   // 单实例互斥
    ShowExecutionTime          = 64,   // 显示执行耗时
    UseStartupTraceListener    = 128,  // 捕获启动日志
}

internal interface IToolMode<TToolMode> : IToolMode
    where TToolMode : IToolMode<TToolMode>, new()
{
    static abstract string Name { get; }
    static abstract ToolModeOptions Options { get; }
}
```

**所有可用 Mode 列表**（来源于 `Modes/` 目录）：

| Mode 名称 | 类型 | 说明 |
|-----------|------|------|
| `Build` | `BuildMode` | 默认构建模式（编译+链接） |
| `Clean` | `CleanMode` | 清理构建产物 |
| `GenerateProjectFiles` | `GenerateProjectFilesMode` | 生成 IDE 工程文件 |
| `JsonExport` | `JsonExportMode` | 导出构建信息为 JSON |
| `Execute` | `ExecuteMode` | 执行单个 Action |
| `IWYU` | `IWYUMode` | Include-What-You-Use 分析 |
| `QueryTargets` | `QueryTargetsMode` | 查询可用的构建目标 |
| `WriteDocumentation` | `WriteDocumentationMode` | 生成文档 |
| `WriteMetadata` | `WriteMetadataMode` | 写入模块元数据 |
| `Deploy` | `DeployMode` | 部署构建产物 |

---

## 5. BuildMode 核心执行流程

`BuildMode` 是最核心的 Mode，其 `ExecuteAsync()` 的简化流程如下：

```csharp
// Engine/Source/Programs/UnrealBuildTool/Modes/BuildMode.cs
internal sealed class BuildMode : IToolMode<BuildMode>
{
    public static string Name => "Build";
    public static ToolModeOptions Options =>
        ToolModeOptions.XmlConfig |
        ToolModeOptions.BuildPlatforms |
        ToolModeOptions.SingleInstance |
        ToolModeOptions.StartPrefetchingEngine |
        ToolModeOptions.ShowExecutionTime |
        ToolModeOptions.UseStartupTraceListener;

    public async Task<int> ExecuteAsync(CommandLineArguments Arguments, ILogger Logger)
    {
        // 阶段 1: 解析目标描述符 (TargetDescriptor)
        List<TargetDescriptor> TargetDescriptors =
            TargetDescriptor.ParseCommandLine(Arguments, Logger);

        // 阶段 2: 尝试从缓存加载 Makefile，否则创建新的
        //         这里会执行 DynamicCompilation 编译 .Build.cs / .Target.cs

        // 阶段 3: 创建 UEBuildTarget，解析模块依赖关系

        // 阶段 4: 执行 UHT (如果有 UObject 模块)
        //         调用 ExternalExecution.ExecuteHeaderToolIfNecessary()

        // 阶段 5: 构建 ActionGraph
        //         对每个模块调用 ToolChain.CompileCPPFiles() 等生成 Action

        // 阶段 6: 选择 Executor 并执行 Action
        //         ExecutorFactory.CreateExecutor() -> XGE / UBA / Local

        // 阶段 7: 输出构建结果
    }
}
```

---

## 6. 与 MSBuild / Make 的关系

UBT 并**不**直接使用 MSBuild 或 Make 来驱动编译。它的设计目标是跨平台、独立于任何特定构建系统的抽象层：

```
┌─────────────────────────────────────────────────┐
│           IDE (Visual Studio / Rider)            │
│  .sln / .vcxproj 仅用于代码浏览和调试           │
└───────────────┬─────────────────────────────────┘
                │ 调用
                ▼
┌─────────────────────────────────────────────────┐
│            UnrealBuildTool (UBT)                 │
│  真正的构建编排层，管理模块、依赖、Action        │
└───────────────┬─────────────────────────────────┘
                │ 直接调用
                ▼
┌─────────────────────────────────────────────────┐
│      编译器 / 链接器 (cl.exe / clang / ld)       │
│  UBT 直接构造命令行参数并调用                    │
└─────────────────────────────────────────────────┘
```

- Visual Studio 中的 `.vcxproj` 文件由 `GenerateProjectFilesMode` 生成，其 Build 目标实际上只是调用 UBT
- MSBuild 在此场景中仅作为 "启动器"，真正的编译逻辑全在 UBT 中
- `-FromMsBuild` 参数用于让 UBT 输出 MSBuild 格式的错误/警告消息

---

## 7. 命令行参数解析机制

UBT 使用 `[CommandLine]` attribute 来声明命令行参数，通过反射自动映射：

```csharp
// Engine/Source/Programs/UnrealBuildTool/GlobalOptions.cs
internal record GlobalOptions
{
    [CommandLine(Prefix = "-Help")]
    public bool GetHelp = false;

    [CommandLine(Prefix = "-Verbose", Value = "Verbose")]
    public LogEventType LogOutputLevel = LogEventType.Log;

    [CommandLine("-Mode=", Description = "Tool mode to select")]
    [CommandLine("-Clean", Value = "Clean")]
    [CommandLine("-ProjectFiles", Value = "GenerateProjectFiles")]
    public string? Mode { get; set; } = null;

    // 环境变量 UBT_EXTRA_ARGS 可以追加额外参数
}
```

常用命令行参数示例：

| 参数 | 说明 |
|------|------|
| `MyGame Win64 Development` | 构建 MyGame 的 Win64 Development 配置 |
| `-Mode=Clean` 或 `-Clean` | 清理构建产物 |
| `-Mode=GenerateProjectFiles` | 生成工程文件 |
| `-Verbose` / `-VeryVerbose` | 增加日志详细度 |
| `-NoMutex` | 允许多实例运行 |
| `-WaitMutex` | 等待其他 UBT 实例完成 |
| `-FromMsBuild` | MSBuild 格式输出 |
| `-Log=<path>` | 指定日志文件路径 |
| `-Progress` | 输出可解析的进度信息 |

---

## 8. Executor 调度体系

ActionGraph 构建完成后，UBT 需要选择一个 Executor 来并行执行所有 Action：

| Executor | 源文件 | 说明 |
|----------|--------|------|
| Local (ParallelExecutor) | `Executors/` | 本地多线程并行执行 |
| XGE | `Executors/XGE.cs` | IncrediBuild 分布式编译 |
| UBA | `Executors/UnrealBuildAccelerator/` | Epic 自研分布式编译加速器 |
| SNDBS | `Executors/SNDBS.cs` | SN-DBS 分布式编译（PlayStation 平台） |

`ExecutorFactory.CreateExecutor()` 根据配置和可用性自动选择最优的 Executor。

---

## 9. 构建流程时序总结

```
Main()
 ├── 解析 GlobalOptions
 ├── 选择 ToolMode (默认 BuildMode)
 ├── 读取 XmlConfig
 ├── 注册 BuildPlatforms
 ├── 获取单实例互斥锁
 └── BuildMode.ExecuteAsync()
      ├── 解析 TargetDescriptor (平台/配置/目标名)
      ├── DynamicCompilation 编译 .Build.cs / .Target.cs
      ├── 创建 UEBuildTarget
      │    ├── 发现所有模块
      │    ├── 解析模块依赖图
      │    └── 配置编译环境 (CppCompileEnvironment)
      ├── 执行 UHT (生成 .generated.h / .gen.cpp)
      ├── 构建 ActionGraph
      │    ├── 对每个模块生成 Compile Action
      │    ├── 生成 Link Action
      │    └── 链接 Action 间的依赖关系
      ├── 增量编译判断 (TargetMakefile 缓存)
      ├── Executor 调度执行
      └── 输出 TargetReceipt
```
