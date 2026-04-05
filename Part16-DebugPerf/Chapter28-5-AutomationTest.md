# 第28.5节 Automation Testing 框架

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Misc/AutomationTest.h`
> - `Engine/Source/Runtime/Core/Private/Misc/AutomationTest.cpp`
> - `Engine/Source/Programs/AutomationTool/Gauntlet/`

## 1. 概述

UE5 的 Automation Testing 框架是一个内置的自动化测试系统，支持从单元测试到完整的游戏流程测试。测试可以在编辑器的 Session Frontend 中运行，也可以通过命令行在 CI/CD 流水线中执行。框架支持多种测试类型，并通过 Gauntlet 扩展支持设备级的端到端测试。

## 2. 测试类型

```cpp
enum class EAutomationTestFlags
{
    // ===== 上下文 =====
    EditorContext     = 0x00000001,  // 在编辑器中运行
    ClientContext     = 0x00000002,  // 在客户端中运行
    ServerContext     = 0x00000004,  // 在服务端中运行
    CommandletContext  = 0x00000008,  // 在 Commandlet 中运行

    // ===== 功能要求 =====
    NonNullRHI        = 0x00000100,  // 需要图形设备
    RequiresUser      = 0x00000200,  // 需要用户交互

    // ===== 优先级 =====
    CriticalPriority  = 0x00100000,  // 关键优先级
    HighPriority      = 0x00200000,  // 高优先级
    MediumPriority    = 0x00400000,  // 中优先级
    LowPriority       = 0x00800000,  // 低优先级

    // ===== 测试类型 =====
    SmokeFilter       = 0x01000000,  // 冒烟测试（快速验证）
    EngineFilter      = 0x02000000,  // 引擎测试
    ProductFilter     = 0x04000000,  // 产品测试
    PerfFilter        = 0x08000000,  // 性能测试
    StressFilter      = 0x10000000,  // 压力测试
    NegativeFilter    = 0x20000000,  // 负面测试（预期失败）
};
```

## 3. FAutomationTestBase —— 测试基类

```cpp
class FAutomationTestBase
{
public:
    // 测试名称
    FString TestName;

    // 运行测试
    virtual bool RunTest(const FString& Parameters) = 0;

    // 获取测试标志
    virtual uint32 GetTestFlags() const = 0;

    // 获取所需角色数量
    virtual uint32 GetRequiredDeviceNum() const { return 1; }

    // ===== 断言方法 =====

    // 布尔断言
    bool TestTrue(const TCHAR* What, bool Value);
    bool TestFalse(const TCHAR* What, bool Value);

    // 相等断言
    bool TestEqual(const TCHAR* What, int32 Actual, int32 Expected);
    bool TestEqual(const TCHAR* What, float Actual, float Expected,
                   float Tolerance = KINDA_SMALL_NUMBER);
    bool TestEqual(const TCHAR* What, const FString& Actual,
                   const FString& Expected);

    // 空值断言
    bool TestNull(const TCHAR* What, const void* Pointer);
    bool TestNotNull(const TCHAR* What, const void* Pointer);

    // 有效性断言
    bool TestValid(const TCHAR* What, const TSharedPtr<void>& Ptr);
    bool TestInvalid(const TCHAR* What, const TSharedPtr<void>& Ptr);

    // 错误/警告管理
    void AddError(const FString& ErrorMessage);
    void AddWarning(const FString& WarningMessage);
    void AddInfo(const FString& InfoMessage);

    // 预期错误
    void AddExpectedError(const FString& ExpectedPattern,
        EAutomationExpectedErrorFlags::Type Flags = ...,
        int32 Occurrences = 1);
};
```

## 4. 测试声明宏

### 4.1 IMPLEMENT_SIMPLE_AUTOMATION_TEST

```cpp
// 最简单的测试声明 —— 单次执行，无参数
IMPLEMENT_SIMPLE_AUTOMATION_TEST(
    FMyMathTest,                    // 测试类名
    "MyGame.Core.MathTest",         // 测试路径（决定在 UI 中的层级）
    EAutomationTestFlags::EditorContext |
    EAutomationTestFlags::EngineFilter |
    EAutomationTestFlags::MediumPriority
)

bool FMyMathTest::RunTest(const FString& Parameters)
{
    TestEqual(TEXT("1 + 1 should equal 2"), 1 + 1, 2);
    TestTrue(TEXT("Pi > 3"), PI > 3.0f);
    TestEqual(TEXT("Vector length"),
        FVector(3, 4, 0).Size(), 5.0f, 0.001f);
    return true; // true = 测试通过 (如果没有添加 Error)
}
```

### 4.2 IMPLEMENT_COMPLEX_AUTOMATION_TEST

```cpp
// 复杂测试 —— 可参数化，多次执行
IMPLEMENT_COMPLEX_AUTOMATION_TEST(
    FMapLoadTest,
    "MyGame.Maps.LoadTest",
    EAutomationTestFlags::EditorContext |
    EAutomationTestFlags::ProductFilter |
    EAutomationTestFlags::HighPriority
)

// 获取测试参数列表
void FMapLoadTest::GetTests(
    TArray<FString>& OutBeautifiedNames,
    TArray<FString>& OutTestCommands) const
{
    // 为每张地图生成一个测试用例
    OutBeautifiedNames.Add(TEXT("MainMenu"));
    OutTestCommands.Add(TEXT("/Game/Maps/MainMenu"));

    OutBeautifiedNames.Add(TEXT("Level01"));
    OutTestCommands.Add(TEXT("/Game/Maps/Level01"));
}

bool FMapLoadTest::RunTest(const FString& Parameters)
{
    // Parameters = 地图路径
    UWorld* World = UEditorLoadingAndSavingUtils::LoadMap(Parameters);
    TestNotNull(TEXT("Map loaded successfully"), World);
    return true;
}
```

## 5. Latent Command —— 异步测试

```cpp
// 用于需要多帧完成的测试（如加载、网络等）

// 自定义 Latent Command
DEFINE_LATENT_AUTOMATION_COMMAND_ONE_PARAMETER(
    FWaitForMapLoad, FString, MapName);

bool FWaitForMapLoad::Update()
{
    // 每帧调用，返回 true 表示完成
    UWorld* World = GEngine->GetWorldContexts()[0].World();
    return World != nullptr && World->HasBegunPlay();
}

// 在测试中使用
bool FMyAsyncTest::RunTest(const FString& Parameters)
{
    // 加载地图
    ADD_LATENT_AUTOMATION_COMMAND(
        FLoadGameMapCommand(TEXT("/Game/Maps/TestMap")));

    // 等待地图加载完成
    ADD_LATENT_AUTOMATION_COMMAND(
        FWaitForMapLoad(TEXT("/Game/Maps/TestMap")));

    // 加载完成后执行检查
    ADD_LATENT_AUTOMATION_COMMAND(
        FExecStringLatentCommand(TEXT("stat fps")));

    return true;
}
```

## 6. 内置 Latent Commands

```cpp
// 等待指定时间
ADD_LATENT_AUTOMATION_COMMAND(FWaitLatentCommand(2.0f));

// 等待指定帧数
ADD_LATENT_AUTOMATION_COMMAND(FWaitForFramesLatentCommand(60));

// 加载地图
ADD_LATENT_AUTOMATION_COMMAND(FLoadGameMapCommand(MapPath));

// 执行控制台命令
ADD_LATENT_AUTOMATION_COMMAND(
    FExecStringLatentCommand(TEXT("stat unit")));

// 截图对比
ADD_LATENT_AUTOMATION_COMMAND(
    FAutomationScreenshotCommand(ScreenshotName));
```

## 7. 测试运行方式

### 7.1 编辑器内运行

```
Window → Developer Tools → Session Frontend → Automation Tab
├─ 测试列表（按路径层级显示）
├─ 过滤器（Smoke/Engine/Product/Perf）
├─ 全选/单选运行
└─ 结果报告（Pass/Fail/Error/Warning）
```

### 7.2 命令行运行

```bash
# 运行所有测试
UE5Editor.exe ProjectName -ExecCmds="Automation RunAll"

# 运行特定测试
UE5Editor.exe ProjectName \
    -ExecCmds="Automation RunTests MyGame.Core"

# 输出 JUnit XML 报告（CI 集成）
UE5Editor.exe ProjectName \
    -ExecCmds="Automation RunAll" \
    -TestExit="Automation Test Queue Empty" \
    -ReportExportPath="TestResults/"
```

## 8. Gauntlet —— 端到端测试框架

```
Gauntlet 架构:
┌─────────────────────────────────────────────────┐
│ RunUAT RunUnreal                                │
│ ├─ 构建游戏                                     │
│ ├─ 部署到目标设备                                │
│ ├─ 启动游戏 + 测试参数                          │
│ ├─ 监控输出日志                                  │
│ ├─ 收集测试结果                                  │
│ └─ 生成报告                                      │
└─────────────────────────────────────────────────┘

Gauntlet 测试类型:
├─ EditorTest      - 编辑器功能测试
├─ BootTest        - 启动测试（能否正常启动）
├─ ScreenshotTest  - 截图回归测试
├─ PerfTest        - 性能基准测试
└─ CustomTest      - 自定义测试流程
```

## 9. Functional Testing

```cpp
// Functional Test Actor —— 放置在关卡中的测试执行者
UCLASS()
class AFunctionalTest : public AActor
{
    // 准备测试
    virtual void PrepareTest();

    // 开始测试
    virtual void StartTest();

    // 结束测试
    void FinishTest(EFunctionalTestResult Result, const FString& Message);

    // 测试超时
    UPROPERTY()
    float TimeLimit;
};

// 在关卡中放置 FunctionalTest Actor
// 运行: FunctionalTest RunAll
// 每个 Test Actor 按顺序执行
```

## 10. CI/CD 集成模式

```
CI/CD Pipeline (Jenkins / GitHub Actions / Horde)
│
├─ [1] 代码提交触发
│
├─ [2] 构建
│   └─ RunUAT BuildCookRun
│
├─ [3] 冒烟测试（快速反馈）
│   └─ Automation RunTests Filter:Smoke
│
├─ [4] 单元测试
│   └─ Automation RunTests Filter:Engine
│
├─ [5] 集成测试
│   └─ Automation RunTests Filter:Product
│
├─ [6] 性能测试（定期）
│   └─ Gauntlet PerfTest
│
├─ [7] 截图回归测试
│   └─ Gauntlet ScreenshotTest
│
└─ [8] 报告
    ├─ JUnit XML → CI 面板
    ├─ HTML 报告 → 团队邮件
    └─ 性能趋势图 → Dashboard
```

## 11. 小结

UE5 的 Automation Testing 框架提供了完整的测试基础设施：

1. **简单声明** —— `IMPLEMENT_SIMPLE_AUTOMATION_TEST` 一行宏声明测试
2. **丰富断言** —— `TestTrue`/`TestEqual`/`TestNotNull` 等覆盖常见场景
3. **异步支持** —— Latent Command 处理多帧异步测试
4. **Gauntlet 集成** —— 支持设备级端到端测试
5. **CI/CD 友好** —— 命令行运行 + JUnit XML 输出
