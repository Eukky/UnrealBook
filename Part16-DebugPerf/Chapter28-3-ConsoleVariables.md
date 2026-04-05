# 第28.3节 控制台变量系统

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/HAL/IConsoleManager.h`
> - `Engine/Source/Runtime/Core/Private/HAL/ConsoleManager.cpp`

## 1. 概述

控制台变量（Console Variable, CVar）系统是 UE5 中用于运行时参数调优的核心基础设施。通过 CVar，开发者可以在不重新编译的情况下修改引擎和游戏的行为参数。CVar 在渲染优化、调试、性能调优中扮演着不可替代的角色。

## 2. IConsoleVariable 接口层级

```
IConsoleObject (基类)
├─ IConsoleVariable (变量接口)
│   ├─ FConsoleVariable<int32>     // int 类型
│   ├─ FConsoleVariable<float>     // float 类型
│   ├─ FConsoleVariable<FString>   // string 类型
│   └─ FConsoleVariable<bool>      // bool 类型 (UE5.4+)
│
├─ IConsoleCommand (命令接口)
│   └─ 无返回值的可执行命令
│
└─ IConsoleManager (管理器单例)
    └─ 注册、查找、迭代所有 CVar
```

## 3. CVar 声明方式

### 3.1 TAutoConsoleVariable（自包含变量）

```cpp
// 最常用的声明方式 —— 变量值存储在 CVar 内部
static TAutoConsoleVariable<int32> CVarMaxDrawCalls(
    TEXT("r.MaxDrawCalls"),          // CVar 名称
    1000,                            // 默认值
    TEXT("Maximum draw calls per frame"), // 帮助文本
    ECVF_Scalability | ECVF_RenderThreadSafe // 标志
);

// 读取值
int32 MaxDrawCalls = CVarMaxDrawCalls.GetValueOnGameThread();
int32 MaxDrawCalls_RT = CVarMaxDrawCalls.GetValueOnRenderThread();
```

### 3.2 FAutoConsoleVariableRef（引用外部变量）

```cpp
// 变量值存储在外部变量中，CVar 持有引用
static int32 GMaxParticles = 5000;
static FAutoConsoleVariableRef CVarMaxParticles(
    TEXT("fx.MaxParticles"),
    GMaxParticles,                   // 引用外部变量
    TEXT("Maximum active particle count"),
    ECVF_Default
);

// 直接使用外部变量（无需通过 CVar 访问）
if (ActiveParticles > GMaxParticles) { ... }
```

### 3.3 FAutoConsoleCommand（控制台命令）

```cpp
static FAutoConsoleCommand CVarReloadShaders(
    TEXT("r.ReloadShaders"),
    TEXT("Reload all shaders"),
    FConsoleCommandDelegate::CreateStatic([]()
    {
        // 执行 Shader 重载逻辑
        RecompileAllShaders();
    })
);

// 带参数的命令
static FAutoConsoleCommand CVarSetLOD(
    TEXT("r.ForceLOD"),
    TEXT("Force specific LOD level (-1 to disable)"),
    FConsoleCommandWithArgsDelegate::CreateStatic(
        [](const TArray<FString>& Args)
        {
            if (Args.Num() > 0)
            {
                int32 LOD = FCString::Atoi(*Args[0]);
                // 应用 LOD
            }
        })
);
```

## 4. CVar 标志 (EConsoleVariableFlags)

```cpp
enum EConsoleVariableFlags
{
    ECVF_Default          = 0x0,     // 默认（无特殊行为）
    ECVF_Cheat            = 0x1,     // 作弊变量（Shipping 隐藏）
    ECVF_ReadOnly         = 0x4,     // 只读（不可从控制台修改）
    ECVF_Unregistered     = 0x8,     // 已注销
    ECVF_CreatedFromIni   = 0x10,    // 从 INI 创建
    ECVF_RenderThreadSafe = 0x20,    // 渲染线程安全
    ECVF_Scalability      = 0x40,    // 可伸缩性相关
    ECVF_Preview          = 0x80,    // Preview 可修改

    // SetBy 掩码（记录谁设置了这个值）
    ECVF_SetByConstructor   = 0x00000000,
    ECVF_SetByScalability   = 0x01000000,
    ECVF_SetByGameSetting   = 0x02000000,
    ECVF_SetByProjectSetting= 0x03000000,
    ECVF_SetBySystemSettingsIni = 0x04000000,
    ECVF_SetByDeviceProfile = 0x05000000,
    ECVF_SetByConsoleVariablesIni = 0x06000000,
    ECVF_SetByCommandline   = 0x07000000,
    ECVF_SetByCode          = 0x08000000,
    ECVF_SetByConsole       = 0x09000000,
};
```

### SetBy 优先级

```
优先级（从低到高）:
Constructor < Scalability < GameSetting < ProjectSetting
  < SystemSettingsIni < DeviceProfile < ConsoleVariablesIni
    < Commandline < Code < Console

高优先级的设置会覆盖低优先级的设置。
例如: 命令行参数会覆盖 INI 文件中的值。
```

## 5. IConsoleManager —— 管理器

```cpp
class IConsoleManager
{
public:
    // 获取单例
    static IConsoleManager& Get();

    // 注册变量
    IConsoleVariable* RegisterConsoleVariable(
        const TCHAR* Name,
        int32 DefaultValue,
        const TCHAR* Help,
        uint32 Flags);

    // 查找变量
    IConsoleVariable* FindConsoleVariable(
        const TCHAR* Name, bool bTrackFrequentCalls = true);

    // 注册命令
    IConsoleObject* RegisterConsoleCommand(
        const TCHAR* Name,
        const TCHAR* Help,
        const FConsoleCommandDelegate& Command);

    // 遍历所有变量
    void ForEachConsoleObjectThatStartsWith(
        const FConsoleObjectVisitor& Visitor,
        const TCHAR* Prefix);

    // 处理控制台输入
    bool ProcessUserConsoleInput(
        const TCHAR* Input,
        FOutputDevice& Ar,
        UWorld* World);
};
```

## 6. CVar 值变化回调

```cpp
// 监听 CVar 值变化
static TAutoConsoleVariable<float> CVarGamma(
    TEXT("r.Gamma"), 2.2f, TEXT("Display gamma"));

// 注册回调
CVarGamma->SetOnChangedCallback(
    FConsoleVariableDelegate::CreateLambda(
        [](IConsoleVariable* Var)
        {
            float NewGamma = Var->GetFloat();
            ApplyGammaCorrection(NewGamma);
        }
    )
);

// 或者使用 Sink（延迟回调，每帧一次）
static FConsoleVariableSinkHandle GammaSink =
    IConsoleManager::Get().RegisterConsoleVariableSink_Handle(
        FConsoleCommandDelegate::CreateStatic(&OnCVarChanged));
```

## 7. CVar 配置文件集成

```ini
; ConsoleVariables.ini (开发期覆盖)
[ConsoleVariables]
r.MaxDrawCalls=2000
r.ScreenPercentage=80
r.Gamma=2.4

; DeviceProfiles.ini (设备特定)
[Android DeviceProfile]
+CVars=r.MobileContentScaleFactor=1.0
+CVars=r.MaxAnisotropy=2

; Scalability.ini (质量等级)
[ShadowQuality@0]
r.ShadowQuality=0
r.Shadow.CSM.MaxCascades=1
```

## 8. 渲染线程安全

```cpp
// ECVF_RenderThreadSafe 的作用:
// 维护一个影子拷贝（Shadow Copy）给渲染线程

// Game Thread:
int32 Value_GameThread = CVar->GetValueOnGameThread();

// Render Thread:
int32 Value_RenderThread = CVar->GetValueOnRenderThread();

// 当值在 Game Thread 改变时:
// 1. 立即更新 Game Thread 的值
// 2. 发送渲染命令更新 Render Thread 的影子拷贝
// 确保渲染线程看到的值是一致的
```

## 9. 常用引擎 CVar 分类

```
渲染:
├─ r.ScreenPercentage          // 渲染分辨率百分比
├─ r.MaxAnisotropy             // 最大各向异性过滤
├─ r.DefaultFeature.AntiAliasing // 默认 AA 方式
├─ r.Shadow.CSM.MaxCascades    // CSM 级联数
└─ r.Lumen.DiffuseIndirect.Allow // Lumen GI 开关

性能:
├─ t.MaxFPS                    // 最大帧率限制
├─ gc.TimeBetweenPurgingPendingKillObjects // GC 频率
├─ tick.AllowAsyncComponentTicks // 异步 Tick
└─ s.AsyncLoadingThreadEnabled // 异步加载线程

调试:
├─ p.VisualizeWorldQueries     // 可视化物理查询
├─ ai.debug.nav                // 导航网格调试
├─ net.PacketSimulationSettings // 网络模拟
└─ anim.DebugDrawPose          // 动画姿势调试
```

## 10. 小结

CVar 系统是 UE5 运行时配置的基石：

1. **声明简便** —— `TAutoConsoleVariable` / `FAutoConsoleVariableRef` 一行代码声明
2. **多层配置** —— INI / Device Profile / Scalability / 命令行 / 代码
3. **优先级模型** —— SetBy 机制确保高优先级设置不被低优先级覆盖
4. **线程安全** —— `ECVF_RenderThreadSafe` 提供渲染线程安全访问
5. **零 Shipping 开销** —— Cheat 变量在发行版中不可访问
