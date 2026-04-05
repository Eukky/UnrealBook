# 第1.4节 平台编译链抽象

> **源码路径**: `Engine/Source/Programs/UnrealBuildTool/Platform/`
> **工具链基类**: `Engine/Source/Programs/UnrealBuildTool/ToolChain/UEToolChain.cs`
> **平台注册**: `Engine/Source/Programs/UnrealBuildTool/Configuration/UEBuildPlatform.cs`

---

## 1. 平台抽象总体架构

UE5 的构建系统通过 `UEBuildPlatform` + `UEToolChain` 的二层抽象支持多平台编译。`UEBuildPlatform` 负责平台级别的配置和决策，`UEToolChain` 负责具体的编译器/链接器调用。

```
┌────────────────────────────────────────────────────────────────┐
│                 平台编译链层级结构                               │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  UEBuildPlatform (abstract)                                    │
│  ├── 平台注册与发现                                             │
│  ├── SDK 版本管理                                              │
│  ├── 架构配置 (UnrealArchitectureConfig)                       │
│  ├── 默认编译选项                                              │
│  └── CreateToolChain() → UEToolChain                           │
│                                                                │
│  UEToolChain (abstract)                                        │
│  ├── CompileCPPFiles()     → 生成编译 Action                   │
│  ├── CompileRCFiles()      → 编译 Windows 资源文件             │
│  ├── LinkFiles()           → 生成链接 Action                   │
│  ├── CreateArchive()       → 创建静态库                        │
│  └── SetEnvironmentVariables() → 设置编译环境变量              │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 2. 平台目录结构

```
Platform/
├── Windows/
│   ├── UEBuildWindows.cs          ← WindowsPlatform : UEBuildPlatform
│   ├── VCToolChain.cs             ← VCToolChain : ISPCToolChain
│   ├── VCEnvironment.cs           ← Visual Studio 环境检测
│   ├── VCCompileAction.cs         ← Windows 编译 Action 特化
│   ├── MicrosoftPlatformSDK.cs    ← Windows SDK 版本管理
│   └── WindowsExports.cs          ← 导出到 AutomationTool 的接口
│
├── Linux/
│   ├── UEBuildLinux.cs            ← LinuxPlatform : UEBuildPlatform
│   ├── LinuxToolChain.cs          ← LinuxToolChain : ClangToolChain
│   ├── LinuxPlatformSDK.cs        ← Linux SDK/交叉编译工具链
│   └── LinuxExports.cs
│
├── Android/
│   ├── UEBuildAndroid.cs          ← AndroidPlatform : UEBuildPlatform
│   ├── AndroidToolChain.cs        ← AndroidToolChain : ClangToolChain
│   ├── AndroidPlatformSDK.cs      ← NDK 版本管理
│   ├── UEDeployAndroid.cs         ← APK 部署逻辑
│   └── AndroidExports.cs
│
├── Apple/                         ← macOS / iOS / tvOS 共用基础
│   ├── AppleToolChain.cs
│   └── ...
│
├── IOS/
│   ├── UEBuildIOS.cs
│   ├── IOSToolChain.cs
│   └── ...
│
├── Mac/
│   ├── UEBuildMac.cs
│   ├── MacToolChain.cs
│   └── ...
│
├── Microsoft/                     ← Windows / Xbox 共用基础
│   ├── MicrosoftPlatformSDK.cs
│   └── ...
│
└── Clang/                         ← Clang 编译器共用基础
```

---

## 3. UEBuildPlatform 抽象类

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/UEBuildPlatform.cs
abstract class UEBuildPlatform
{
    // ---- 平台标识 ----
    public UnrealTargetPlatform Platform { get; }

    // ---- 架构配置 ----
    public UnrealArchitectureConfig ArchitectureConfig { get; }

    // ---- SDK 管理 ----
    public abstract UEBuildPlatformSDK SDK { get; }

    // ---- 工具链创建 ----
    public abstract UEToolChain CreateToolChain(ReadOnlyTargetRules Target);

    // ---- 平台注册 (静态方法) ----
    public static void RegisterPlatforms(
        bool bForValidation, bool bHostOnly, Type modeType,
        string[] args, ILogger logger);

    public static UEBuildPlatform GetBuildPlatform(UnrealTargetPlatform platform);

    public static bool TryGetBuildPlatform(
        UnrealTargetPlatform platform, out UEBuildPlatform? buildPlatform);

    // ---- 编译选项修改 ----
    public virtual void SetUpEnvironment(
        ReadOnlyTargetRules Target, CppCompileEnvironment CompileEnvironment,
        LinkEnvironment LinkEnvironment);

    // ---- 默认配置查询 ----
    public virtual UnrealTargetConfiguration GetDefaultConfiguration();
}
```

### 3.1 平台注册机制

平台注册通过 `UEBuildPlatformFactory` 实现：

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/UEBuildPlatformFactory.cs
abstract class UEBuildPlatformFactory
{
    // 该工厂创建的目标平台
    public abstract UnrealTargetPlatform TargetPlatform { get; }

    // 创建并注册平台实例
    public abstract void RegisterBuildPlatforms(ILogger Logger);
}
```

在 `UEBuildPlatform.RegisterPlatforms()` 中，UBT 通过反射扫描所有继承 `UEBuildPlatformFactory` 的类型，逐一调用 `RegisterBuildPlatforms()` 完成注册：

```
┌──────────────────────────────────────────────────┐
│          平台注册时序                              │
├──────────────────────────────────────────────────┤
│                                                  │
│  UBT Main()                                      │
│   └── RegisterPlatforms()                        │
│        ├── 反射扫描 UEBuildPlatformFactory 子类   │
│        ├── WindowsPlatformFactory.Register()      │
│        │    └── 创建 WindowsPlatform 实例         │
│        ├── LinuxPlatformFactory.Register()        │
│        │    └── 创建 LinuxPlatform 实例           │
│        ├── AndroidPlatformFactory.Register()      │
│        │    └── 创建 AndroidPlatform 实例         │
│        └── ...                                   │
│                                                  │
│  注册后可通过以下方式获取:                         │
│  UEBuildPlatform.GetBuildPlatform(platform)      │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

## 4. UEToolChain 基类

```csharp
// Engine/Source/Programs/UnrealBuildTool/ToolChain/UEToolChain.cs
abstract class UEToolChain
{
    protected readonly ILogger Logger;

    // ---- 环境设置 ----
    public virtual void SetEnvironmentVariables() { }
    public virtual void GetVersionInfo(List<string> Lines) { }

    // ---- 编译操作 ----
    // 子类必须实现以下方法来生成构建 Action

    // 编译 C++ 文件 → 生成 .obj
    public abstract CPPOutput CompileCPPFiles(
        CppCompileEnvironment CompileEnvironment,
        List<FileItem> InputFiles,
        DirectoryReference OutputDir,
        string ModuleName,
        IActionGraphBuilder Graph);

    // 链接目标文件 → 生成 .exe / .dll / .so
    public abstract FileItem LinkFiles(
        LinkEnvironment LinkEnvironment,
        bool bBuildImportLibraryOnly,
        IActionGraphBuilder Graph);

    // 创建静态库
    public virtual FileItem? CreateArchive(
        LinkEnvironment LinkEnvironment,
        IActionGraphBuilder Graph) => null;

    // ---- 路径规范化 ----
    protected static string NormalizeCommandLinePath(FileSystemReference Reference);
}
```

---

## 5. Windows 平台 (VCToolChain) 详解

### 5.1 VCToolChain 类层级

```
UEToolChain
  └── ISPCToolChain        (支持 ISPC 编译器)
       └── VCToolChain     (Visual C++ 工具链)
```

### 5.2 VCToolChain 初始化

```csharp
// Engine/Source/Programs/UnrealBuildTool/Platform/Windows/VCToolChain.cs
class VCToolChain : ISPCToolChain
{
    protected ReadOnlyTargetRules Target;
    protected VCEnvironment EnvVars;  // VS 环境变量 (编译器/链接器路径)

    public VCToolChain(ReadOnlyTargetRules Target, ILogger Logger) : base(Logger)
    {
        this.Target = Target;
        EnvVars = Target.WindowsPlatform.Environment!;

        // 日志输出工具链路径
        Logger.LogDebug("Compiler: {Path}", EnvVars.CompilerPath);
        Logger.LogDebug("Linker: {Path}", EnvVars.LinkerPath);
        Logger.LogDebug("Library Manager: {Path}", EnvVars.LibraryManagerPath);
        Logger.LogDebug("Resource Compiler: {Path}", EnvVars.ResourceCompilerPath);
    }
}
```

### 5.3 VCEnvironment

`VCEnvironment` 封装了 Visual Studio 编译环境的检测：

| 属性 | 说明 |
|------|------|
| `CompilerPath` | `cl.exe` 路径 |
| `LinkerPath` | `link.exe` 路径 |
| `LibraryManagerPath` | `lib.exe` 路径 |
| `ResourceCompilerPath` | `rc.exe` 路径 |
| `IncludePaths` | VC++ include 搜索路径 |
| `LibraryPaths` | 库搜索路径 |
| `CompilerVersion` | 编译器版本号 |

### 5.4 Windows 架构支持

```csharp
// Engine/Source/Programs/UnrealBuildTool/Platform/Windows/UEBuildWindows.cs
// UnrealArch 对 Windows 的扩展
private static readonly IReadOnlyDictionary<UnrealArch, WindowsArchInfo>
    WindowsToolchainArchitectures = new Dictionary<UnrealArch, WindowsArchInfo>()
{
    { UnrealArch.Arm64,   new("arm64", "arm64", "arm64") },
    { UnrealArch.Arm64ec, new("arm64", "x64",   "arm64") },  // EC = Emulation Compatible
    { UnrealArch.X64,     new("x64",   "x64",   "x64") },
};
```

---

## 6. Linux 平台 (LinuxToolChain)

```
UEToolChain
  └── ClangToolChain       (Clang 编译器共用逻辑)
       └── LinuxToolChain  (Linux 特化)
```

关键源文件：

| 文件 | 职责 |
|------|------|
| `Platform/Linux/UEBuildLinux.cs` | Linux 平台定义，SDK 路径 |
| `Platform/Linux/LinuxToolChain.cs` | Clang 编译参数，交叉编译支持 |
| `Platform/Linux/LinuxPlatformSDK.cs` | 交叉编译工具链检测 |

Linux 平台支持两种编译方式：
1. **原生编译**：在 Linux 主机上直接编译
2. **交叉编译**：在 Windows 上使用 clang 交叉编译到 Linux

---

## 7. Android 平台 (AndroidToolChain)

```
UEToolChain
  └── ClangToolChain          (Clang 共用逻辑)
       └── AndroidToolChain   (Android NDK 特化)
```

关键源文件：

| 文件 | 职责 |
|------|------|
| `Platform/Android/UEBuildAndroid.cs` | Android 平台配置 |
| `Platform/Android/AndroidToolChain.cs` | NDK clang 调用 |
| `Platform/Android/AndroidPlatformSDK.cs` | NDK 版本检测 |
| `Platform/Android/UEDeployAndroid.cs` | APK/AAB 打包部署 |

---

## 8. 编译环境数据结构

### 8.1 CppCompileEnvironment

`CppCompileEnvironment` 描述了编译一组 C++ 文件所需的所有配置：

```csharp
// Engine/Source/Programs/UnrealBuildTool/System/CppCompileEnvironment.cs
class CppCompileEnvironment
{
    // ---- 基本配置 ----
    public UnrealTargetPlatform Platform;
    public UnrealTargetConfiguration Configuration;
    public UnrealArch Architecture;
    public CppStandardVersion CppStandard;

    // ---- 预处理器定义 ----
    public List<string> Definitions;

    // ---- 头文件搜索路径 ----
    public HashSet<DirectoryReference> UserIncludePaths;
    public HashSet<DirectoryReference> SystemIncludePaths;

    // ---- PCH 设置 ----
    public FileItem? PrecompiledHeaderIncludeFilename;
    public FileItem? PrecompiledHeaderFile;

    // ---- 编译选项 ----
    public bool bEnableExceptions;
    public bool bEnableRTTI;
    public bool bUseUnity;
    public bool bCreateDebugInfo;
    public OptimizationMode OptimizationLevel;

    // ---- 其他 ----
    public List<FileItem> ForceIncludeFiles;
    public List<string> AdditionalArguments;
}
```

### 8.2 LinkEnvironment

```csharp
// Engine/Source/Programs/UnrealBuildTool/System/LinkEnvironment.cs
class LinkEnvironment
{
    public UnrealTargetPlatform Platform;
    public UnrealTargetConfiguration Configuration;
    public UnrealArch Architecture;

    // 输入文件
    public List<FileItem> InputFiles;
    public List<FileReference> InputLibraries;

    // 输出文件
    public FileReference? OutputFilePath;

    // 链接选项
    public bool bIsBuildingDLL;
    public bool bIsBuildingLibrary;
    public List<string> AdditionalArguments;
    public List<DirectoryReference> LibraryPaths;
    public List<string> AdditionalLibraries;
}
```

---

## 9. UnrealArchitectureConfig

多架构支持通过 `UnrealArchitectureConfig` 来管理：

```csharp
// Engine/Source/Programs/UnrealBuildTool/Configuration/UEBuildPlatform.cs
public enum UnrealArchitectureMode
{
    SingleArchitecture,          // 仅单架构 (PC、主机)
    OneTargetPerArchitecture,    // 每架构一个目标 (并行编译两套)
    SingleTargetCompileSeparately, // 单目标，逐架构编译
    SingleTargetLinkSeparately,  // 单目标，逐架构编译+链接，最后合并
}

public class UnrealArchitectureConfig
{
    public UnrealArchitectureMode Mode { get; }
    public UnrealArchitectures AllSupportedArchitectures { get; }

    public virtual UnrealArchitectures ActiveArchitectures(
        FileReference? ProjectFile, string? TargetName);

    public virtual UnrealArchitectures DistributionArchitectures(
        FileReference? ProjectFile, string? TargetName);
}
```

---

## 10. 编译流程中平台工具链的调用点

```
BuildMode.ExecuteAsync()
  │
  ├── UEBuildTarget.Create()
  │    └── UEBuildPlatform.GetBuildPlatform(Platform)
  │         └── platform.CreateToolChain(TargetRules) → UEToolChain
  │
  ├── 对每个 UEBuildModuleCPP:
  │    ├── 创建 CppCompileEnvironment
  │    │    └── platform.SetUpEnvironment(Target, CompileEnv, LinkEnv)
  │    │
  │    ├── toolChain.CompileCPPFiles(CompileEnv, SourceFiles, ...)
  │    │    └── 生成 N 个 Compile Action (每个调用 cl.exe/clang)
  │    │
  │    └── toolChain.CompileRCFiles(...) // Windows only
  │
  └── 链接阶段:
       └── toolChain.LinkFiles(LinkEnv, ...)
            └── 生成 1 个 Link Action (调用 link.exe/ld/lld)
```
