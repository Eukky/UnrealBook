# 第2.4节 新版基于 C# 的 UHT

> **源码路径**: `Engine/Source/Programs/Shared/EpicGames.UHT/`
> **工程文件**: `EpicGames.UHT.csproj`
> **UBT 集成入口**: `Engine/Source/Programs/UnrealBuildTool/Modes/UnrealHeaderToolMode.cs`

---

## 1. UHT 的演进历史

| 版本 | 时期 | 实现语言 | 说明 |
|------|------|---------|------|
| 旧版 UHT | UE4 早期 ~ UE4.26 | C++ | 独立可执行文件 `UnrealHeaderTool.exe` |
| 新版 UHT | UE5.0+ | C# | 作为 `EpicGames.UHT` 库集成到 UBT 进程内 |

在 UE4 时代，UHT 是一个用 C++ 编写的独立程序，作为单独的进程启动。从 UE5 开始，Epic Games 将 UHT 完全用 C# 重写，直接嵌入到 UBT（同样是 C# 编写）的进程中执行。

---

## 2. 为什么从 C++ 迁移到 C#

### 2.1 旧版 C++ UHT 的问题

```
┌─────────────────────────────────────────────────────────────┐
│              旧版 UHT (C++) 的问题                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 启动开销                                                │
│     ├── 独立进程启动需要加载大量引擎库                       │
│     ├── UHT 本身依赖 CoreUObject 等引擎模块                 │
│     └── 进程间通信 (Manifest 文件) 增加 I/O 开销            │
│                                                             │
│  2. 开发维护困难                                             │
│     ├── UHT 的 C++ 解析器逻辑复杂且脆弱                     │
│     ├── 手写的递归下降解析器难以扩展                         │
│     └── 与 UBT 之间需要通过文件交换数据                      │
│                                                             │
│  3. 并行度受限                                               │
│     ├── 旧版 UHT 的解析是单线程的                            │
│     └── 文件 I/O 密集型操作无法充分利用多核                  │
│                                                             │
│  4. 编译 UHT 自身耗时长                                     │
│     └── UHT 作为 C++ 项目，自身编译就需要较长时间           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 新版 C# UHT 的优势

```
┌─────────────────────────────────────────────────────────────┐
│              新版 UHT (C#) 的优势                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 进程内执行                                               │
│     ├── 直接在 UBT 进程中以库的形式调用                      │
│     ├── 无进程启动开销                                       │
│     └── 数据直接在内存中传递，无需文件序列化                  │
│                                                             │
│  2. 高度并行                                                 │
│     ├── 头文件解析可并行执行 (Task Parallel)                 │
│     ├── 代码生成可并行执行                                   │
│     └── 充分利用 .NET 的 async/await 和 Task                 │
│                                                             │
│  3. 更好的可维护性                                           │
│     ├── C# 的字符串处理和集合操作更简洁                      │
│     ├── 反射 API 可用于动态注册解析器                        │
│     └── 异常处理比 C++ 更安全                                │
│                                                             │
│  4. 快速编译                                                 │
│     └── C# 编译极快，修改 UHT 后重新编译只需数秒             │
│                                                             │
│  5. 性能改进                                                 │
│     ├── 新 UHT 比旧版快约 3-5 倍                            │
│     ├── 主要得益于并行解析和减少 I/O                         │
│     └── StringBuilderCache 减少内存分配                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 新版 UHT 的工程结构

```
Engine/Source/Programs/Shared/EpicGames.UHT/
├── EpicGames.UHT.csproj          ← 项目文件
│
├── Parsers/                       ← 解析器
│   ├── UhtHeaderFileParser.cs     ← 头文件解析入口
│   ├── UhtClassParser.cs          ← UCLASS 解析
│   ├── UhtInterfaceClassParser.cs ← UINTERFACE 解析
│   ├── UhtScriptStructParser.cs   ← USTRUCT 解析
│   ├── UhtEnumParser.cs           ← UENUM 解析
│   ├── UhtFunctionParser.cs       ← UFUNCTION 解析
│   ├── UhtPropertyParser.cs       ← UPROPERTY 解析
│   ├── UhtSpecifierParser.cs      ← Specifier 解析
│   ├── UhtPartialParser.cs        ← Partial class 解析
│   ├── UhtNamespaceParser.cs      ← Namespace 处理
│   └── UhtParserHelpers.cs        ← 解析辅助函数
│
├── Types/                         ← UHT 类型系统
│   ├── UhtType.cs                 ← 所有类型的基类
│   ├── UhtObject.cs               ← UObject 基类表示
│   ├── UhtField.cs                ← 字段基类
│   ├── UhtStruct.cs               ← 结构体基类
│   ├── UhtClass.cs                ← UCLASS 表示
│   ├── UhtScriptStruct.cs         ← USTRUCT 表示
│   ├── UhtEnum.cs                 ← UENUM 表示
│   ├── UhtFunction.cs             ← UFUNCTION 表示
│   ├── UhtProperty.cs             ← UPROPERTY 表示
│   ├── UhtHeaderFile.cs           ← 头文件表示
│   ├── UhtModule.cs               ← 模块表示
│   ├── UhtPackage.cs              ← 包表示
│   ├── UhtPartial.cs              ← Partial class 表示
│   ├── UhtSourceFile.cs           ← 源文件表示
│   ├── UhtMetaData.cs             ← 元数据容器
│   ├── UhtManifestFile.cs         ← Manifest 文件
│   └── Properties/                ← 各类型属性的细分
│
├── Tokenizer/                     ← 词法分析器
│   └── (Token 类型定义和 Tokenizer 实现)
│
├── Specifiers/                    ← Specifier 定义
│   └── (UCLASS/UPROPERTY 等的 Specifier 枚举)
│
├── Tables/                        ← 查找表
│   └── (关键字表、Specifier 表、类型映射表)
│
├── Exporters/                     ← 代码导出/生成器
│   ├── CodeGen/                   ← C++ 代码生成
│   │   ├── UhtCodeGenerator.cs              ← 总控
│   │   ├── UhtHeaderCodeGenerator.cs        ← 头文件生成基类
│   │   ├── UhtHeaderCodeGeneratorHFile.cs   ← .generated.h 生成
│   │   ├── UhtHeaderCodeGeneratorCppFile.cs ← .gen.cpp 生成
│   │   ├── UhtPackageCodeGenerator.cs       ← 包级别生成
│   │   ├── UhtPackageCodeGeneratorHFile.cs  ← 包级别 .h 生成
│   │   ├── UhtPackageCodeGeneratorCppFile.cs← 包级别 .cpp 生成
│   │   ├── UhtStaticsEmitter.cs             ← 静态数据表
│   │   ├── UhtMacroCreator.cs               ← 宏创建器
│   │   ├── UhtMacroBlockEmitter.cs          ← 宏块发射器
│   │   ├── UhtCodeGenExpressions.cs         ← 代码生成表达式
│   │   └── UhtUsedDefineScopes.cs           ← #if 作用域跟踪
│   ├── Json/                      ← JSON 格式导出
│   └── Stats/                     ← 统计信息导出
│
└── Utils/                         ← 工具类
    └── (UhtSession, IUhtConfig, 日志等)
```

---

## 4. 新版 UHT 的核心架构

```
┌────────────────────────────────────────────────────────────────┐
│                    新版 UHT 架构                                │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  UhtSession (会话管理器)                                       │
│  ├── 管理整个 UHT 运行生命周期                                 │
│  ├── 持有所有 Module / Package / HeaderFile                    │
│  └── 协调解析和代码生成的并行执行                              │
│                                                                │
│       ┌────────────┐    ┌────────────┐    ┌────────────┐       │
│       │ Parser #1  │    │ Parser #2  │    │ Parser #N  │       │
│       │ (Thread)   │    │ (Thread)   │    │ (Thread)   │       │
│       └─────┬──────┘    └─────┬──────┘    └─────┬──────┘       │
│             │                 │                 │               │
│             ▼                 ▼                 ▼               │
│       ┌─────────────────────────────────────────────┐          │
│       │            UHT 类型树 (共享)                 │          │
│       │  UhtPackage → UhtHeaderFile → UhtClass → ...│          │
│       └─────────────────────┬───────────────────────┘          │
│                             │                                  │
│       ┌────────────┐    ┌────────────┐    ┌────────────┐       │
│       │ CodeGen #1 │    │ CodeGen #2 │    │ CodeGen #N │       │
│       │ (Thread)   │    │ (Thread)   │    │ (Thread)   │       │
│       └─────┬──────┘    └─────┬──────┘    └─────┬──────┘       │
│             │                 │                 │               │
│             ▼                 ▼                 ▼               │
│       .generated.h     .generated.h     .generated.h           │
│       .gen.cpp          .gen.cpp          .gen.cpp              │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 5. UhtSession - 会话管理器

`UhtSession` 是新版 UHT 的核心协调器：

```csharp
// Engine/Source/Programs/Shared/EpicGames.UHT/Utils/UhtSession.cs (概念)
class UhtSession
{
    // ---- 配置 ----
    public IUhtConfig Config;        // 来自 UBT 的配置
    public UhtManifestFile Manifest; // 输入清单

    // ---- 类型注册表 ----
    public List<UhtModule> Modules;
    public List<UhtPackage> Packages;
    public List<UhtHeaderFile> HeaderFiles;

    // ---- 核心流程 ----
    public void Run()
    {
        // Phase 1: 解析所有头文件 (并行)
        Parallel.ForEach(HeaderFiles, headerFile =>
        {
            UhtHeaderFileParser parser = new(headerFile);
            parser.Parse();
        });

        // Phase 2: 解析完成后的验证和交叉引用
        Resolve();

        // Phase 3: 代码生成 (并行)
        Parallel.ForEach(Modules, module =>
        {
            UhtCodeGenerator generator = new(this, module);
            generator.Generate();
        });

        // Phase 4: 写入输出文件
        WriteOutputFiles();
    }
}
```

---

## 6. Table-Driven 解析架构

新版 UHT 使用 **Table-Driven** 的设计模式，通过查找表将关键字映射到解析处理函数：

```csharp
// Engine/Source/Programs/Shared/EpicGames.UHT/Tables/
// 关键字表和 Specifier 表通过 Attribute 自动注册

// 示例：注册一个关键字处理器
[UhtKeyword(Extends = UhtTableNames.Class)]
class UhtClassParser
{
    [UhtKeyword(Keyword = "UCLASS")]
    public static UhtParseResult HandleUClass(UhtParsingScope scope,
                                               UhtToken token)
    {
        // 解析 UCLASS(...) 声明
        return UhtParseResult.Handled;
    }
}
```

这种设计使得添加新的宏或 Specifier 只需在代码中添加相应的 Attribute 标记，无需修改核心解析逻辑。

---

## 7. 新版解析器 vs 旧版解析器

| 方面 | 旧版 UHT (C++) | 新版 UHT (C#) |
|------|---------------|---------------|
| 解析方式 | 手写递归下降，硬编码分支 | Table-Driven，Attribute 注册 |
| 并行度 | 单线程解析 | 头文件级别并行解析 |
| Tokenizer | 自定义 C++ Tokenizer | 自定义 C# Tokenizer，更好的 UTF-8 支持 |
| 错误处理 | 宏调用异常 | 结构化异常 + 日志 |
| Specifier 扩展 | 需要修改核心代码 | 添加 Attribute 即可 |
| 预处理器 | 有限的 `#if` 理解 | 完整的 `#if` 嵌套追踪 |
| 进程模型 | 独立进程 | UBT 进程内库调用 |
| 输出方式 | 文件写入后 UBT 读取 | 直接内存传递 |

---

## 8. IUhtConfig - UBT 向 UHT 的配置传递

```csharp
// Engine/Source/Programs/UnrealBuildTool/Modes/UnrealHeaderToolMode.cs
public class UhtConfigImpl : IUhtConfig
{
    private readonly ConfigHierarchy _ini;

    // 类型重定向映射 (旧名称 → 新名称)
    private readonly Dictionary<StringView, StringView> _typeRedirectMap;

    // 元数据重定向映射
    private readonly Dictionary<string, string> _metaDataRedirectMap;

    // 支持的计量单位
    private readonly HashSet<StringView> _units;

    // 不需要前缀的特殊结构体名
    private readonly HashSet<StringView> _structsWithNoPrefix;

    // 使用 'T' 前缀的结构体名 (如 TArray, TMap)
    private readonly HashSet<StringView> _structsWithTPrefix;

    // 委托参数计数字符串
    private readonly List<StringView> _delegateParameterCountStrings;
}
```

这使得 UHT 可以从 UBT 的配置系统中获取项目特定的设置，如类型重定向、命名约定等。

---

## 9. 代码生成的 Define Scope 追踪

新版 UHT 的一个重要改进是对 `#if` / `#endif` 预处理指令作用域的精确追踪：

```csharp
// Engine/Source/Programs/Shared/EpicGames.UHT/Exporters/CodeGen/UhtUsedDefineScopes.cs
// 追踪每个类型声明所处的预处理器作用域

// 例如:
// #if WITH_EDITOR
// UCLASS()
// class UMyEditorClass { ... };
// #endif

// UHT 会记录 UMyEditorClass 处于 WITH_EDITOR 作用域
// 在 .gen.cpp 中生成的注册代码也会被相同的 #if WITH_EDITOR 包裹
```

```csharp
// UhtUsedDefineScopes<T> 用于收集并去重
class UhtUsedDefineScopes<T>
{
    // 将类型按其 define scope 分组
    // 相同 scope 下的类型共享一个 #if 块
}
```

这确保了生成的代码在条件编译时与原始声明保持一致，避免了旧版 UHT 中常见的条件编译不匹配问题。

---

## 10. 性能数据对比

以大型项目（数千个头文件）为基准的近似性能对比：

```
┌─────────────────────────────────────────────────────────┐
│          UHT 性能对比 (近似)                              │
├──────────────────┬──────────────┬───────────────────────┤
│ 指标              │ 旧版 (C++)   │ 新版 (C#)             │
├──────────────────┼──────────────┼───────────────────────┤
│ 启动时间          │ ~2-3 秒      │ ~0 秒 (进程内)        │
│ 解析 (1000 文件) │ ~8-12 秒     │ ~2-4 秒 (并行)        │
│ 代码生成          │ ~3-5 秒      │ ~1-2 秒 (并行)        │
│ 文件 I/O          │ 大量 (进程间) │ 最小 (仅输出)         │
│ 总计              │ ~15-20 秒    │ ~3-6 秒               │
│ 内存峰值          │ ~500MB       │ ~300MB                │
│ UHT 自身编译     │ ~30-60 秒    │ ~2-3 秒               │
└──────────────────┴──────────────┴───────────────────────┘
```

---

## 11. 关键源文件索引

| 文件路径 | 职责 |
|---------|------|
| `EpicGames.UHT.csproj` | 项目文件，依赖 EpicGames.Build 和 EpicGames.Core |
| `Utils/UhtSession.cs` | UHT 会话管理器（核心协调器） |
| `Parsers/UhtHeaderFileParser.cs` | 头文件解析入口 |
| `Parsers/UhtClassParser.cs` | UCLASS 解析器 |
| `Parsers/UhtPropertyParser.cs` | UPROPERTY 解析器（最复杂的解析器之一） |
| `Types/UhtType.cs` | 类型基类，定义 `UhtEngineType` |
| `Types/UhtClass.cs` | UCLASS 类型，`UhtClassExportFlags` |
| `Tokenizer/` | Token 类型和词法分析器 |
| `Tables/` | 关键字/Specifier 查找表 |
| `Exporters/CodeGen/UhtCodeGenerator.cs` | 代码生成总控 |
| `Exporters/CodeGen/UhtHeaderCodeGeneratorHFile.cs` | .generated.h 生成 |
| `Exporters/CodeGen/UhtHeaderCodeGeneratorCppFile.cs` | .gen.cpp 生成 |
| `Exporters/CodeGen/UhtUsedDefineScopes.cs` | 预处理器作用域追踪 |
| `Specifiers/` | Specifier 枚举和验证 |
| `UnrealBuildTool/Modes/UnrealHeaderToolMode.cs` | UBT 中的 UHT 模式入口 |

---

## 12. 总结

新版 C# UHT 的设计体现了 Epic Games 的工程决策：

1. **统一技术栈**：UBT 和 UHT 都使用 C#，共享基础设施
2. **进程内集成**：消除进程间通信开销
3. **并行优先**：利用现代 CPU 的多核能力
4. **可扩展架构**：Table-Driven 设计简化了新功能的添加
5. **快速迭代**：C# 的编译速度使得 UHT 自身的开发迭代更快

旧版 C++ UHT 的源码（`Engine/Source/Programs/UnrealHeaderTool/`）在 UE5 中已被移除或保留为空目录，所有功能已完全由新版 C# UHT 接管。
