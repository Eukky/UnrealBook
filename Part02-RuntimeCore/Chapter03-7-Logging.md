# 第3.7节 日志系统：UE_LOG、FOutputDevice

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Logging/LogMacros.h`
> - `Engine/Source/Runtime/Core/Public/Logging/LogVerbosity.h`
> - `Engine/Source/Runtime/Core/Public/Logging/LogCategory.h`
> - `Engine/Source/Runtime/Core/Public/Misc/OutputDevice.h`
> - `Engine/Source/Runtime/Core/Public/Misc/OutputDeviceRedirector.h`

## 3.7.1 概述

UE5 的日志系统围绕三个核心概念构建：

1. **UE_LOG 宏**：格式化日志输出的统一入口
2. **FLogCategory**：日志类别，用于分类过滤
3. **FOutputDevice**：输出设备接口，决定日志的去向

```
日志流向:
UE_LOG(Category, Verbosity, Format, ...)
    |
    v
FLogCategory 编译时/运行时过滤
    |
    v
GLog (FOutputDeviceRedirector)
    |
    +---> FOutputDeviceFile      (写入 .log 文件)
    +---> FOutputDeviceConsole   (控制台窗口)
    +---> FOutputDeviceDebug     (IDE 输出窗口)
    +---> FOutputDeviceMemory    (内存环形缓冲区)
    +---> 自定义 FOutputDevice    (用户扩展)
```

## 3.7.2 ELogVerbosity：日志级别

```cpp
namespace ELogVerbosity
{
    enum Type : uint8
    {
        NoLogging    = 0,  // 不输出
        Fatal,             // 致命错误 - 输出后立即崩溃
        Error,             // 错误 - 红色，commandlet 会报告
        Warning,           // 警告 - 黄色
        Display,           // 显示 - 输出到控制台和日志文件
        Log,               // 日志 - 仅输出到日志文件
        Verbose,           // 详细 - 需启用 Verbose 才输出
        VeryVerbose,       // 极详细 - 需启用 VeryVerbose 才输出

        // 特殊标志
        All            = VeryVerbose,
        NumVerbosity,
        VerbosityMask  = 0xf,
        SetColor       = 0x40,  // 设置输出颜色
        BreakOnLog     = 0x80,  // 输出时中断调试器
    };
}
```

### 级别过滤层次

```
编译时过滤               运行时过滤
(CompileTimeVerbosity)  (Verbosity / DefaultVerbosity)

  VeryVerbose ----+        VeryVerbose ----+
  Verbose --------+        Verbose --------+
  Log ------------+  -->   Log ------------+  --> 实际输出
  Display --------+        Display --------+
  Warning --------+        Warning --------+
  Error ----------+        Error ----------+
  Fatal ----------+        Fatal ----------+

编译时: 低于 CompileTimeVerbosity 的日志完全从代码中移除
运行时: 低于当前 Verbosity 的日志被抑制（代码仍存在）
```

## 3.7.3 FLogCategory：日志类别

### 声明日志类别

```cpp
// 在 .h 文件中声明（模块内共享）
DECLARE_LOG_CATEGORY_EXTERN(LogMyModule, Log, All);

// 在 .cpp 文件中定义
DEFINE_LOG_CATEGORY(LogMyModule);

// 仅在单个 .cpp 中使用的本地类别
DEFINE_LOG_CATEGORY_STATIC(LogMyLocalFeature, Log, All);
```

### 宏参数说明

```cpp
DECLARE_LOG_CATEGORY_EXTERN(
    CategoryName,           // 类别名称
    DefaultVerbosity,       // 运行时默认级别 (通常 Log)
    CompileTimeVerbosity    // 编译时最大级别 (通常 All)
);

// 示例：
// 发布版本中去除 Verbose 及以下的日志
DECLARE_LOG_CATEGORY_EXTERN(LogMyModule, Warning, Log);
```

### FLogCategoryBase 实现

```cpp
struct FLogCategoryBase
{
    ELogVerbosity::Type Verbosity;            // 当前运行时级别
    bool                DebugBreakOnLog;      // 是否在输出时中断
    uint8               DefaultVerbosity;     // 默认级别
    const ELogVerbosity::Type CompileTimeVerbosity; // 编译时最大级别
    FLogCategoryName    CategoryName;         // 类别名称 (FName)

    // 过滤检查
    bool IsSuppressed(ELogVerbosity::Type VerbosityLevel) const
    {
        return !((VerbosityLevel & ELogVerbosity::VerbosityMask) <= Verbosity);
    }
};
```

## 3.7.4 UE_LOG 宏展开

```cpp
// 基本用法
UE_LOG(LogMyModule, Warning, TEXT("Health dropped to %f"), CurrentHealth);

// 宏展开（简化）:
{
    static FLogRecord LogRecord(__FILE__, __LINE__, ...);
    if (!LogMyModule.IsSuppressed(ELogVerbosity::Warning))
    {
        FMsg::Logf_Internal(
            __FILE__, __LINE__,
            LogMyModule.GetCategoryName(),
            ELogVerbosity::Warning,
            TEXT("Health dropped to %f"),
            CurrentHealth
        );
    }
}
```

### 关键优化点

1. **编译时消除**：如果 VerbosityLevel > CompileTimeVerbosity，整个 UE_LOG 在编译时被消除
2. **静态 LogRecord**：每个 UE_LOG 调用点生成一个 `static` 的日志记录结构，仅初始化一次
3. **IsSuppressed 内联**：过滤检查是内联的位运算，几乎零开销

### UE_CLOG：条件日志

```cpp
// 仅当条件为真时输出
UE_CLOG(bShowDebug, LogMyModule, Verbose, TEXT("Debug info: %s"), *DebugStr);

// 等价于:
if (bShowDebug)
{
    UE_LOG(LogMyModule, Verbose, TEXT("Debug info: %s"), *DebugStr);
}
```

## 3.7.5 FOutputDevice 接口

所有日志输出目标都实现此接口：

```cpp
class FOutputDevice
{
public:
    virtual ~FOutputDevice() = default;

    // 核心输出方法
    virtual void Serialize(const TCHAR* V, ELogVerbosity::Type Verbosity, const FName& Category) = 0;

    // 格式化输出（Printf 风格）
    void Logf(ELogVerbosity::Type Verbosity, const TCHAR* Fmt, ...);

    // 刷新缓冲
    virtual void Flush() {}

    // 关闭设备
    virtual void TearDown() {}

    // 是否可以在非 GameThread 使用
    virtual bool CanBeUsedOnAnyThread() const { return false; }

    // 是否可以在崩溃时使用
    virtual bool CanBeUsedOnPanicThread() const { return false; }
};
```

### 内置输出设备

```
+-------------------------------+----------------------------------+
| FOutputDeviceFile             | 写入磁盘 .log 文件                |
| FOutputDeviceConsole          | 控制台窗口输出                    |
| FOutputDeviceDebug            | 调试器输出 (OutputDebugString)    |
| FOutputDeviceMemory           | 内存环形缓冲区 (崩溃时转储)       |
| FOutputDeviceAnsiError        | stderr 输出                     |
| FOutputDeviceError            | 错误收集设备                     |
+-------------------------------+----------------------------------+
```

## 3.7.6 GLog：全局输出设备重定向器

```cpp
// GLog 是 FOutputDeviceRedirector 的全局实例
// 它将日志消息分发到所有注册的 FOutputDevice

class FOutputDeviceRedirector : public FOutputDevice
{
    TArray<FOutputDevice*> OutputDevices;  // 注册的输出设备列表
    FCriticalSection       Mutex;          // 线程安全锁

    virtual void Serialize(const TCHAR* V, ELogVerbosity::Type Verbosity, const FName& Category) override
    {
        FScopeLock Lock(&Mutex);
        for (FOutputDevice* Device : OutputDevices)
        {
            Device->Serialize(V, Verbosity, Category);
        }
    }
};

// 注册自定义输出设备
GLog->AddOutputDevice(MyCustomDevice);
GLog->RemoveOutputDevice(MyCustomDevice);
```

## 3.7.7 运行时日志过滤

### 命令行控制

```
# 设置特定类别的级别
-LogCmds="LogMyModule Verbose"
-LogCmds="LogTemp off, LogMyModule VeryVerbose"

# 全局日志级别
-Verbose
-VeryVerbose
```

### 控制台命令

```
# 运行时修改日志级别
Log LogMyModule Verbose
Log LogMyModule off
Log LogMyModule Warning

# 查看所有日志类别
Log List
```

### 编程控制

```cpp
// 运行时修改类别级别
LogMyModule.SetVerbosity(ELogVerbosity::Verbose);

// 使用作用域覆盖
{
    FLogScopedVerbosityOverride Override(LogMyModule, ELogVerbosity::VeryVerbose);
    // 此作用域内 LogMyModule 输出 VeryVerbose 级别
    UE_LOG(LogMyModule, VeryVerbose, TEXT("Detailed debug info..."));
}
// 离开作用域后恢复原级别
```

## 3.7.8 日志文件位置

```
项目日志文件:
{ProjectDir}/Saved/Logs/{ProjectName}.log

引擎日志:
{EngineDir}/Programs/{App}/Saved/Logs/{App}.log

崩溃日志:
{ProjectDir}/Saved/Crashes/{CrashGUID}/{ProjectName}.log
```

## 3.7.9 FOutputDeviceFile 实现细节

```cpp
class FOutputDeviceFile : public FOutputDevice
{
    // 异步写入线程
    FAsyncWriter*   AsyncWriter;

    // 写入策略:
    // 1. 日志消息先写入内存缓冲区
    // 2. 异步线程定期刷新到磁盘
    // 3. 崩溃时强制同步刷新

    virtual void Serialize(const TCHAR* Data, ELogVerbosity::Type Verbosity,
                          const FName& Category) override
    {
        // 格式: [2024.01.15-10.30.45:123][  0]LogMyModule: Warning: Message
        // 包含时间戳、帧号、类别名、级别、消息内容
        FString Line = FString::Printf(
            TEXT("[%s][%3d]%s: %s: %s%s"),
            *FDateTime::Now().ToString(),
            GFrameCounter % 1000,
            *Category.ToString(),
            ToString(Verbosity),
            Data,
            LINE_TERMINATOR
        );
        AsyncWriter->Serialize(Line);
    }
};
```

## 3.7.10 Structured Log（结构化日志）

UE5 引入了结构化日志支持：

```cpp
// Engine/Source/Runtime/Core/Public/Logging/StructuredLog.h

// 结构化日志允许以键值对形式输出
// 便于日志分析工具解析
UE_LOGFMT(LogMyModule, Warning, "Player {Name} took {Damage} damage",
    ("Name", PlayerName), ("Damage", DamageAmount));
```

## 3.7.11 自定义输出设备示例

```cpp
class FMyWebSocketLogDevice : public FOutputDevice
{
    FWebSocket* Socket;

public:
    virtual void Serialize(const TCHAR* V, ELogVerbosity::Type Verbosity,
                          const FName& Category) override
    {
        if (Verbosity <= ELogVerbosity::Warning)
        {
            FString Json = FString::Printf(
                TEXT("{\"category\":\"%s\",\"level\":\"%s\",\"msg\":\"%s\"}"),
                *Category.ToString(), ToString(Verbosity), V
            );
            Socket->Send(*Json);
        }
    }

    virtual bool CanBeUsedOnAnyThread() const override { return true; }
};

// 注册
FMyWebSocketLogDevice* Device = new FMyWebSocketLogDevice(Socket);
GLog->AddOutputDevice(Device);
```

## 3.7.12 小结

UE5 的日志系统通过 UE_LOG 宏提供了便捷的日志输出接口，通过 FLogCategory 实现编译时和运行时的两级过滤，通过 FOutputDevice 抽象层支持多种输出目标。GLog 重定向器将日志消息扇出到所有注册的设备。整个系统在保持高效（内联过滤、异步文件写入）的同时，提供了灵活的扩展能力。
