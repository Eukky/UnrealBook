# 第3.13节 平台抽象层 (HAL)

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/HAL/PlatformFileManager.h`
> - `Engine/Source/Runtime/Core/Public/GenericPlatform/GenericPlatformFile.h`
> - `Engine/Source/Runtime/Core/Public/GenericPlatform/GenericPlatformProcess.h`
> - `Engine/Source/Runtime/Core/Public/GenericPlatform/GenericPlatformTime.h`
> - `Engine/Source/Runtime/Core/Public/GenericPlatform/GenericPlatformMisc.h`
> - `Engine/Source/Runtime/Core/Public/Misc/Paths.h`
> - `Engine/Source/Runtime/Core/Public/HAL/FileManager.h`

## 3.13.1 概述

HAL（Hardware Abstraction Layer）是 UE5 的平台抽象层，将操作系统和硬件的差异隔离在统一接口之后。核心模式是：`FGenericPlatformXxx` 定义通用接口和默认实现，各平台派生类（如 `FWindowsPlatformXxx`）提供特定实现，引擎通过 `typedef` 暴露当前平台的版本。

```
平台抽象层架构:

+------------------------------------------+
|          应用层代码                        |
|  FPlatformFileManager::Get()              |
|  FPlatformProcess::CreateProc()           |
|  FPlatformTime::Seconds()                 |
|  FPaths::ProjectDir()                     |
+------------------------------------------+
              |
              v
+------------------------------------------+
|          HAL 接口层 (typedef)              |
|  FPlatformFile    = FWindowsPlatformFile  |
|  FPlatformProcess = FWindowsPlatformProcess|
|  FPlatformTime    = FWindowsPlatformTime  |
|  FPlatformMisc    = FWindowsPlatformMisc  |
+------------------------------------------+
              |
              v
+------------------------------------------+
|          GenericPlatform 基类              |
|  FGenericPlatformFile                     |
|  FGenericPlatformProcess                  |
|  FGenericPlatformTime                     |
|  FGenericPlatformMisc                     |
+------------------------------------------+
              |
              v
+------------------------------------------+
|          操作系统 API                      |
|  Win32 API / POSIX / Darwin / ...         |
+------------------------------------------+
```

## 3.13.2 FPlatformFileManager 与 IPlatformFile

### IPlatformFile 接口

IPlatformFile 定义了文件系统的抽象接口：

```cpp
class IPlatformFile
{
public:
    // 文件操作
    virtual bool   FileExists(const TCHAR* Filename) = 0;
    virtual int64  FileSize(const TCHAR* Filename) = 0;
    virtual bool   DeleteFile(const TCHAR* Filename) = 0;
    virtual bool   MoveFile(const TCHAR* To, const TCHAR* From) = 0;
    virtual bool   CopyFile(const TCHAR* To, const TCHAR* From, ...) = 0;
    virtual bool   SetReadOnly(const TCHAR* Filename, bool bNewReadOnlyValue) = 0;

    // 目录操作
    virtual bool   DirectoryExists(const TCHAR* Directory) = 0;
    virtual bool   CreateDirectory(const TCHAR* Directory) = 0;
    virtual bool   DeleteDirectory(const TCHAR* Directory) = 0;
    virtual bool   CreateDirectoryTree(const TCHAR* Directory) = 0;

    // 文件句柄
    virtual IFileHandle* OpenRead(const TCHAR* Filename, bool bAllowWrite = false) = 0;
    virtual IFileHandle* OpenWrite(const TCHAR* Filename, bool bAppend = false, bool bAllowRead = false) = 0;

    // 目录遍历
    virtual bool IterateDirectory(const TCHAR* Directory, FDirectoryVisitor& Visitor) = 0;
    virtual bool IterateDirectoryRecursively(const TCHAR* Directory, FDirectoryVisitor& Visitor) = 0;

    // 时间戳
    virtual FDateTime GetTimeStamp(const TCHAR* Filename) = 0;
    virtual void      SetTimeStamp(const TCHAR* Filename, FDateTime DateTime) = 0;
    virtual FDateTime GetAccessTimeStamp(const TCHAR* Filename) = 0;

    // 链式文件系统
    virtual IPlatformFile* GetLowerLevel() = 0;
    virtual const TCHAR*   GetName() const = 0;
};
```

### 文件系统链

UE5 支持**链式文件系统**，多个 IPlatformFile 实现可以堆叠：

```
FPlatformFileManager::GetPlatformFile()
    |
    v
+------------------------+
| IPlatformFilePakWrapper|  Pak 文件系统 (打包资产)
+------------------------+
    |  GetLowerLevel()
    v
+------------------------+
| IPlatformFileSandbox   |  沙盒文件系统 (开发模式)
+------------------------+
    |  GetLowerLevel()
    v
+------------------------+
| FPhysicalPlatformFile  |  物理文件系统 (实际磁盘 IO)
+------------------------+
```

### FPlatformFileManager

```cpp
class FPlatformFileManager
{
    IPlatformFile* TopmostPlatformFile;    // 当前活跃的（最顶层）
    IPlatformFile* PhysicalPlatformFile;   // 物理文件系统

public:
    // 获取当前活跃的文件系统
    IPlatformFile& GetPlatformFile();

    // 获取物理文件系统（绕过 Pak 等包装）
    IPlatformFile& GetPlatformPhysical();

    // 设置当前文件系统
    void SetPlatformFile(IPlatformFile& NewTopmostPlatformFile);

    // 查找特定名称的文件系统层
    IPlatformFile* FindPlatformFile(const TCHAR* Name);
};

// 全局访问
IPlatformFile& PlatformFile = FPlatformFileManager::Get().GetPlatformFile();
```

### IFileHandle

```cpp
// 文件句柄接口
class IFileHandle
{
public:
    virtual int64  Tell() = 0;               // 当前位置
    virtual bool   Seek(int64 NewPosition) = 0;
    virtual bool   SeekFromEnd(int64 NewPositionRelativeToEnd = 0) = 0;
    virtual bool   Read(uint8* Destination, int64 BytesToRead) = 0;
    virtual bool   Write(const uint8* Source, int64 BytesToWrite) = 0;
    virtual bool   Flush(bool bFullFlush = false) = 0;
    virtual bool   Truncate(int64 NewSize) = 0;
    virtual int64  Size() = 0;
};

// 使用示例
TUniquePtr<IFileHandle> Handle(
    PlatformFile.OpenRead(TEXT("/Game/Data/Config.bin")));
if (Handle)
{
    TArray<uint8> Buffer;
    Buffer.SetNumUninitialized(Handle->Size());
    Handle->Read(Buffer.GetData(), Buffer.Num());
}
```

## 3.13.3 FPlatformProcess：进程与 DLL

```cpp
struct FGenericPlatformProcess
{
    // 进程创建
    static FProcHandle CreateProc(
        const TCHAR* URL,           // 可执行文件路径
        const TCHAR* Params,        // 命令行参数
        bool bLaunchDetached,       // 是否分离
        bool bLaunchHidden,         // 是否隐藏窗口
        bool bLaunchReallyHidden,
        uint32* OutProcessID,       // 输出进程 ID
        int32 PriorityModifier,     // 优先级
        const TCHAR* OptionalWorkingDirectory,
        void* PipeWriteChild,       // 管道
        void* PipeReadChild
    );

    // 等待进程结束
    static bool GetProcReturnCode(FProcHandle& ProcHandle, int32* ReturnCode);
    static void WaitForProc(FProcHandle& ProcHandle);
    static void TerminateProc(FProcHandle& ProcHandle, bool bKillTree = false);
    static bool IsProcRunning(FProcHandle& ProcHandle);

    // DLL 管理
    static void* GetDllHandle(const TCHAR* Filename);
    static void  FreeDllHandle(void* DllHandle);
    static void* GetDllExport(void* DllHandle, const TCHAR* ProcName);

    // 进程信息
    static uint32 GetCurrentProcessId();
    static const TCHAR* ExecutableName(bool bRemoveExtension = true);
    static FString GetCurrentWorkingDirectory();

    // 线程
    static void Sleep(float Seconds);
    static void SleepNoStats(float Seconds);
    static void YieldThread();
    static void SetThreadAffinityMask(uint64 AffinityMask);

    // 事件池
    static FEvent* GetSynchEventFromPool(bool bIsManualReset = false);
    static void    ReturnSynchEventToPool(FEvent* Event);

    // 管道通信
    static bool CreatePipe(void*& ReadPipe, void*& WritePipe, bool bWritePipeLocal = true);
    static FString ReadPipe(void* ReadPipe);
    static bool WritePipe(void* WritePipe, const FString& Message);
    static void ClosePipe(void* ReadPipe, void* WritePipe);
};
```

## 3.13.4 FPlatformTime：高精度计时

```cpp
struct FGenericPlatformTime
{
    // 高精度计时
    static double InitTiming();           // 初始化计时器

    static double Seconds();              // 自程序启动的秒数（高精度）

    static uint32 Cycles();               // CPU 周期计数
    static uint64 Cycles64();             // 64位 CPU 周期计数

    static double GetSecondsPerCycle();   // 每个周期的秒数
    static double GetSecondsPerCycle64(); // 64位版本

    // 系统时间
    static void SystemTime(
        int32& Year, int32& Month, int32& DayOfWeek,
        int32& Day, int32& Hour, int32& Min, int32& Sec, int32& MSec);

    static void UtcTime(
        int32& Year, int32& Month, int32& DayOfWeek,
        int32& Day, int32& Hour, int32& Min, int32& Sec, int32& MSec);

    // CPU 使用率
    static FCPUTime GetCPUTime();
};

// 常见用法

// 计时
double Start = FPlatformTime::Seconds();
DoExpensiveWork();
double Elapsed = FPlatformTime::Seconds() - Start;
UE_LOG(LogTemp, Log, TEXT("Took %.3f ms"), Elapsed * 1000.0);

// Cycle 计数（更精确，用于性能剖析）
uint64 StartCycles = FPlatformTime::Cycles64();
// ... work ...
uint64 EndCycles = FPlatformTime::Cycles64();
double ElapsedMs = FPlatformTime::ToMilliseconds64(EndCycles - StartCycles);
```

## 3.13.5 FPaths：路径工具

FPaths 提供静态方法管理引擎和项目的各种路径：

```cpp
class FPaths
{
public:
    // === 项目路径 ===
    static FString ProjectDir();           // 项目根目录
    static FString ProjectContentDir();    // Content/ 目录
    static FString ProjectConfigDir();     // Config/ 目录
    static FString ProjectSavedDir();      // Saved/ 目录
    static FString ProjectLogDir();        // Saved/Logs/
    static FString ProjectUserDir();       // 用户项目目录

    // === 引擎路径 ===
    static FString EngineDir();            // 引擎根目录
    static FString EngineContentDir();     // 引擎 Content/
    static FString EngineConfigDir();      // 引擎 Config/
    static FString EnginePluginsDir();     // 引擎 Plugins/

    // === 路径操作 ===
    static FString GetExtension(const FString& Path, bool bIncludeDot = false);
    static FString GetBaseFilename(const FString& Path, bool bRemovePath = true);
    static FString GetPath(const FString& Path);
    static FString ChangeExtension(const FString& Path, const FString& NewExt);

    // 组合路径
    static FString Combine(const FString& PathA, const FString& PathB);

    // 规范化
    static void NormalizeFilename(FString& Path);
    static void NormalizeDirectoryName(FString& Path);
    static bool CollapseRelativeDirectories(FString& Path);

    // 验证
    static bool ValidatePath(const FString& Path, FText* OutReason = nullptr);
    static bool FileExists(const FString& Path);
    static bool DirectoryExists(const FString& Path);

    // 转换
    static FString ConvertRelativePathToFull(const FString& Path);
    static bool MakePathRelativeTo(FString& Path, const TCHAR* RelativeTo);
};

// 使用示例
FString ConfigFile = FPaths::Combine(
    FPaths::ProjectConfigDir(),
    TEXT("DefaultGame.ini")
);

FString Extension = FPaths::GetExtension(TEXT("/Game/Maps/Level01.umap"));
// Extension == "umap"
```

## 3.13.6 FPlatformMisc：杂项平台功能

```cpp
struct FGenericPlatformMisc
{
    // GUID 生成
    static FGuid GetMachineId();
    static void CreateGuid(FGuid& Result);

    // 环境变量
    static FString GetEnvironmentVariable(const TCHAR* VariableName);
    static void SetEnvironmentVariable(const TCHAR* VariableName, const TCHAR* Value);

    // 系统信息
    static const TCHAR* GetPlatformFeaturesModuleName();
    static int32 NumberOfCores();
    static int32 NumberOfCoresIncludingHyperthreads();
    static int32 NumberOfWorkerThreadsToSpawn();

    // 设备信息
    static FString GetDeviceId();
    static FString GetOperatingSystemId();
    static FString GetOSVersion();
    static bool GetDiskTotalAndFreeSpace(const FString& Path, uint64& TotalBytes, uint64& FreeBytes);

    // 消息对话框
    static EAppReturnType::Type MessageBoxExt(
        EAppMsgType::Type MsgType,
        const TCHAR* Text,
        const TCHAR* Caption
    );

    // 命令行
    static const TCHAR* GetCommandLine();

    // 崩溃处理
    static void RequestExit(bool bForce);
    static void RequestExitWithStatus(bool bForce, uint8 ReturnCode);

    // 剪贴板
    static void ClipboardCopy(const TCHAR* Str);
    static void ClipboardPaste(FString& Dest);

    // 内存
    static FPlatformMemoryStats GetMemoryStats();
    static FString GetPrimaryGPUBrand();
    static FString GetCPUBrand();
    static FString GetCPUVendor();
};
```

## 3.13.7 平台特化模式

```
每个 GenericPlatform 类都有平台特化版本:

GenericPlatformFile.h
    +-- Windows/WindowsPlatformFile.h
    +-- Unix/UnixPlatformFile.h
    +-- Apple/ApplePlatformFile.h
    +-- Android/AndroidPlatformFile.h

在平台头文件中通过 typedef 选择:
// WindowsPlatform.h
typedef FWindowsPlatformFile    FPlatformFile;
typedef FWindowsPlatformProcess FPlatformProcess;
typedef FWindowsPlatformTime    FPlatformTime;
typedef FWindowsPlatformMisc    FPlatformMisc;

应用代码只使用 FPlatformXxx 别名
编译器根据目标平台选择正确的实现
```

## 3.13.8 IFileManager：高级文件管理器

```cpp
// IFileManager 提供了比 IPlatformFile 更高级的接口
class IFileManager
{
public:
    static IFileManager& Get();

    // 高级文件操作
    virtual FArchive* CreateFileReader(const TCHAR* Filename, uint32 ReadFlags = 0) = 0;
    virtual FArchive* CreateFileWriter(const TCHAR* Filename, uint32 WriteFlags = 0) = 0;

    // 便捷方法
    virtual bool Copy(const TCHAR* Dest, const TCHAR* Src, bool bReplace = true, ...) = 0;
    virtual bool MakeDirectory(const TCHAR* Path, bool Tree = false) = 0;
    virtual bool DeleteDirectory(const TCHAR* Path, bool RequireExists = false, bool Tree = false) = 0;

    // 文件查找（支持通配符）
    virtual void FindFiles(TArray<FString>& FileNames, const TCHAR* Filename, bool bFiles, bool bDirectories) = 0;
    virtual void FindFilesRecursive(TArray<FString>& FileNames, const TCHAR* StartDirectory,
        const TCHAR* Filename, bool bFiles, bool bDirectories, bool bClearFileNames = true) = 0;
};

// 使用示例
TUniquePtr<FArchive> Reader(IFileManager::Get().CreateFileReader(TEXT("Data.bin")));
if (Reader)
{
    int32 Value;
    *Reader << Value;
}
```

## 3.13.9 实际使用模式

### 跨平台文件操作

```cpp
// 创建目录树
IPlatformFile& PlatformFile = FPlatformFileManager::Get().GetPlatformFile();
FString OutputDir = FPaths::Combine(FPaths::ProjectSavedDir(), TEXT("Export"));
PlatformFile.CreateDirectoryTree(*OutputDir);

// 写入文件
FString FilePath = FPaths::Combine(OutputDir, TEXT("data.json"));
FFileHelper::SaveStringToFile(JsonString, *FilePath);

// 读取文件
FString Content;
FFileHelper::LoadFileToString(Content, *FilePath);

// 遍历目录
TArray<FString> Files;
IFileManager::Get().FindFilesRecursive(
    Files,
    *FPaths::ProjectContentDir(),
    TEXT("*.uasset"),
    true,   // bFiles
    false   // bDirectories
);
```

## 3.13.10 小结

UE5 的 HAL 层通过 `FGenericPlatformXxx` + 平台特化 `typedef` 的模式，实现了完整的平台抽象。IPlatformFile 提供了可链式堆叠的文件系统抽象（物理文件 -> Sandbox -> Pak），FPlatformProcess 封装了进程和 DLL 管理，FPlatformTime 提供高精度计时，FPaths 统一了路径管理，FPlatformMisc 汇集了各种平台杂项功能。这套抽象层使得上层引擎代码可以跨越 Windows、Linux、macOS、iOS、Android 等平台无缝运行。
