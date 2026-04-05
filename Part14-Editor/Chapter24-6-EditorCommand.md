# 第24.6节 编辑器命令

## 源码位置

```
Engine/Source/Runtime/Core/Public/HAL/IConsoleManager.h
Engine/Source/Runtime/Core/Private/HAL/ConsoleManager.cpp
Engine/Source/Editor/UnrealEd/Public/Editor.h
Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp
```

## 概述

UE5 编辑器内置了强大的控制台命令系统，允许通过文本命令执行编辑器操作。命令系统基于 `IConsoleManager` 接口，支持命令注册、参数解析、自动补全。编辑器扩展可以注册自定义命令来暴露调试和工具功能。

## IConsoleManager：控制台管理器

```cpp
class IConsoleManager
{
public:
    // 获取单例
    static IConsoleManager& Get();

    // --- 注册命令 ---
    IConsoleCommand* RegisterConsoleCommand(
        const TCHAR* Name,
        const TCHAR* Help,
        const FConsoleCommandDelegate& Command,
        uint32 Flags = ECVF_Default);

    IConsoleCommand* RegisterConsoleCommand(
        const TCHAR* Name,
        const TCHAR* Help,
        const FConsoleCommandWithArgsDelegate& Command,
        uint32 Flags = ECVF_Default);

    IConsoleCommand* RegisterConsoleCommand(
        const TCHAR* Name,
        const TCHAR* Help,
        const FConsoleCommandWithWorldAndArgsDelegate& Command,
        uint32 Flags = ECVF_Default);

    // --- 注册变量 ---
    IConsoleVariable* RegisterConsoleVariable(
        const TCHAR* Name,
        int32 DefaultValue,
        const TCHAR* Help,
        uint32 Flags = ECVF_Default);

    IConsoleVariable* RegisterConsoleVariable(
        const TCHAR* Name,
        float DefaultValue,
        const TCHAR* Help,
        uint32 Flags = ECVF_Default);

    // --- 查找 ---
    IConsoleObject* FindConsoleObject(const TCHAR* Name) const;
    IConsoleVariable* FindConsoleVariable(const TCHAR* Name) const;

    // --- 执行 ---
    bool ProcessUserConsoleInput(const TCHAR* Input, FOutputDevice& Ar, UWorld* World);

    // --- 反注册 ---
    void UnregisterConsoleObject(IConsoleObject* Object);
};
```

## IConsoleCommand 接口

```cpp
class IConsoleCommand : public IConsoleObject
{
public:
    // 执行命令
    virtual bool Execute(const TArray<FString>& Args,
                          UWorld* InWorld,
                          FOutputDevice& Ar) = 0;
};
```

## 委托签名

```cpp
// 无参数命令
DECLARE_DELEGATE(FConsoleCommandDelegate);

// 带参数命令
DECLARE_DELEGATE_OneParam(FConsoleCommandWithArgsDelegate, const TArray<FString>&);

// 带世界和参数的命令
DECLARE_DELEGATE_TwoParams(FConsoleCommandWithWorldAndArgsDelegate,
                            const TArray<FString>&, UWorld*);

// 带输出设备的命令
DECLARE_DELEGATE_ThreeParams(FConsoleCommandWithWorldArgsAndOutputDeviceDelegate,
                              const TArray<FString>&, UWorld*, FOutputDevice&);
```

## 注册自定义命令

### 方式一：直接注册

```cpp
// 在模块启动时注册
void FMyModule::StartupModule()
{
    // 无参数命令
    IConsoleManager::Get().RegisterConsoleCommand(
        TEXT("MyEditor.DoSomething"),
        TEXT("Performs a custom editor action"),
        FConsoleCommandDelegate::CreateRaw(this, &FMyModule::ExecuteDoSomething),
        ECVF_Default);

    // 带参数命令
    IConsoleManager::Get().RegisterConsoleCommand(
        TEXT("MyEditor.SetValue"),
        TEXT("Sets a value. Usage: MyEditor.SetValue <int>"),
        FConsoleCommandWithArgsDelegate::CreateRaw(this, &FMyModule::ExecuteSetValue),
        ECVF_Default);
}

void FMyModule::ExecuteDoSomething()
{
    UE_LOG(LogTemp, Log, TEXT("DoSomething executed!"));
}

void FMyModule::ExecuteSetValue(const TArray<FString>& Args)
{
    if (Args.Num() > 0)
    {
        int32 Value = FCString::Atoi(*Args[0]);
        UE_LOG(LogTemp, Log, TEXT("Value set to: %d"), Value);
    }
}
```

### 方式二：使用静态变量（推荐）

```cpp
// .cpp 文件中
static FAutoConsoleCommand GMyCommand(
    TEXT("MyEditor.QuickAction"),
    TEXT("Performs a quick editor action"),
    FConsoleCommandDelegate::CreateStatic([]()
    {
        UE_LOG(LogTemp, Log, TEXT("Quick action executed!"));
    })
);

// 带参数版本
static FAutoConsoleCommand GMyCommandWithArgs(
    TEXT("MyEditor.SetName"),
    TEXT("Sets the name. Usage: MyEditor.SetName <string>"),
    FConsoleCommandWithArgsDelegate::CreateStatic(
        [](const TArray<FString>& Args)
        {
            if (Args.Num() > 0)
            {
                UE_LOG(LogTemp, Log, TEXT("Name: %s"), *Args[0]);
            }
        })
);
```

## Console Variable（控制台变量）

```cpp
// 注册 CVar
static TAutoConsoleVariable<int32> CVarMyFeature(
    TEXT("MyEditor.FeatureEnabled"),
    0,
    TEXT("Enable/disable my custom feature.\n")
    TEXT("  0: Disabled (default)\n")
    TEXT("  1: Enabled"),
    ECVF_Default);

// 使用 CVar
if (CVarMyFeature.GetValueOnGameThread() > 0)
{
    // Feature enabled
}

// 在代码中读取任意 CVar
IConsoleVariable* CVar = IConsoleManager::Get().FindConsoleVariable(TEXT("r.VSync"));
if (CVar)
{
    int32 Value = CVar->GetInt();
}
```

## 编辑器控制台

编辑器提供了多种执行控制台命令的入口：

```
1. Output Log 窗口底部的命令行
   > MyEditor.DoSomething

2. 按 ~ 键打开控制台（需在 Viewport 中）

3. C++ 代码中执行
   GEditor->Exec(GetWorld(), TEXT("MyEditor.DoSomething"));

4. 蓝图中执行
   Execute Console Command 节点
```

## 自动补全

控制台支持自动补全功能：

```cpp
// 自动补全通过 IConsoleObject 的名称匹配实现
// 输入 "MyEditor." 后按 Tab 会列出所有以 "MyEditor." 开头的命令

// 自定义自动补全（通过 ConsoleCommandAutoCompleteProvider）
IConsoleManager::Get().RegisterConsoleCommand(
    TEXT("MyEditor.Load"),
    TEXT("Load an asset by path"),
    FConsoleCommandWithArgsDelegate::CreateStatic(...),
    ECVF_Default)
    ->SetAutoCompleteVisitByDefault(true);  // 在自动补全列表中显示
```

### 自动补全流程

```
用户输入: "MyEd"
     |
     v
IConsoleManager 搜索所有注册对象
     |
     v
匹配结果:
  MyEditor.DoSomething    - Performs a custom editor action
  MyEditor.SetValue       - Sets a value
  MyEditor.QuickAction    - Performs a quick action
  MyEditor.FeatureEnabled - Enable/disable my custom feature
```

## 命令标志（Flags）

```cpp
enum EConsoleVariableFlags
{
    ECVF_Default          = 0x0,       // 默认
    ECVF_Cheat            = 0x1,       // 作弊命令（Shipping 版本不可用）
    ECVF_ReadOnly         = 0x4,       // 只读
    ECVF_Unregistered     = 0x8,       // 未注册
    ECVF_RenderThreadSafe = 0x10,      // 渲染线程安全
    ECVF_Scalability      = 0x20,      // 可缩放性设置
    ECVF_ScalabilityGroup = 0x40,      // 可缩放性组
    ECVF_SetByConstructor     = 0x00000000,
    ECVF_SetByScalability     = 0x01000000,
    ECVF_SetByGameSetting     = 0x02000000,
    ECVF_SetByProjectSetting  = 0x03000000,
    ECVF_SetByDeviceProfile   = 0x04000000,
    ECVF_SetByConsoleVariablesIni = 0x05000000,
    ECVF_SetByCommandline     = 0x06000000,
    ECVF_SetByCode            = 0x07000000,
    ECVF_SetByConsole         = 0x08000000,
};
```

## Exec 命令处理链

```
用户输入命令
  |
  v
UEditorEngine::Exec()
  ├── IConsoleManager::ProcessUserConsoleInput()
  │     └── 查找并执行注册的命令
  ├── UEngine::Exec()
  │     └── 处理引擎级命令
  ├── UWorld::Exec()
  │     └── 处理世界级命令
  └── 编辑器特定命令处理
```

## 常用编辑器内置命令

```
命令                          说明
-----------------------------------------------
stat fps                      显示 FPS
stat unit                     显示帧时间分解
stat engine                   显示引擎统计
showflag.wireframe            切换线框模式
r.VSync 0/1                   开关垂直同步
t.MaxFPS 60                   限制帧率
obj gc                        强制垃圾回收
obj list                      列出所有对象
slateDebugger.Start           启动 Slate 调试器
showdebug enhancedinput       显示增强输入调试
```

## 小结

编辑器命令系统提供了灵活的控制台交互能力：

1. **IConsoleManager**：单例管理器，注册和执行命令/变量
2. **多种委托签名**：无参数、带参数、带 World、带 OutputDevice 等
3. **FAutoConsoleCommand**：静态变量方式注册，生命周期自动管理
4. **Console Variable**：可动态修改的配置值，支持多种数据类型
5. **自动补全**：通过名称前缀匹配提供输入建议
6. **Exec 处理链**：命令经过多级处理（ConsoleManager -> Engine -> World）
