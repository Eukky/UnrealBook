# 第3.6节 模块管理器：FModuleManager

> **源码路径**：
> - `Engine/Source/Runtime/Core/Public/Modules/ModuleManager.h`
> - `Engine/Source/Runtime/Core/Public/Modules/ModuleInterface.h`
> - `Engine/Source/Runtime/Core/Public/Modules/Boilerplate/ModuleBoilerplate.h`
> - `Engine/Source/Runtime/Core/Private/Modules/ModuleManager.cpp`

## 3.6.1 概述

FModuleManager 是 UE5 的模块加载与管理中枢。引擎的所有功能都组织为**模块**（Module），每个模块是一个独立的编译单元（.dll / .so / 静态库），FModuleManager 负责模块的发现、加载、初始化和卸载。

```
UE5 模块系统架构
+-------------------------------------------------------+
|                  FModuleManager (单例)                  |
|   +-- TMap<FName, ModuleInfo> Modules                 |
|   +-- 模块加载/卸载 API                                |
|   +-- 模块变更通知回调                                  |
+-------------------------------------------------------+
        |           |           |           |
        v           v           v           v
  +---------+ +---------+ +---------+ +-----------+
  | Core    | | Engine  | | Renderer| | MyPlugin  |
  | Module  | | Module  | | Module  | | Module    |
  +---------+ +---------+ +---------+ +-----------+
  (静态模块)  (静态模块)  (静态模块)  (动态模块)
```

## 3.6.2 IModuleInterface 接口

每个模块必须实现 `IModuleInterface` 接口：

```cpp
class IModuleInterface
{
public:
    virtual ~IModuleInterface() = default;

    // 模块加载后调用 - 初始化
    virtual void StartupModule() {}

    // 模块卸载前调用 - 预清理（引擎关闭时在 ShutdownModule 之前调用）
    virtual void PreUnloadCallback() {}

    // 模块重新加载后调用（热重载场景）
    virtual void PostLoadCallback() {}

    // 模块即将卸载 - 清理资源
    virtual void ShutdownModule() {}

    // 是否支持动态重载
    virtual bool SupportsDynamicReloading() { return true; }

    // 是否支持 AutoRTFM
    virtual bool SupportsAutomaticShutdown() { return true; }
};
```

### 生命周期回调时序

```
引擎启动:
  StartupModule()  ✓
  PostLoadCallback() ✗ (仅首次加载时不调用)

引擎关闭:
  PreUnloadCallback() ✓ (所有模块先执行此回调)
  ShutdownModule()    ✓ (然后按反序执行此回调)

热重载:
  PreUnloadCallback() ✓ (旧模块)
  ShutdownModule()    ✓ (旧模块)
  StartupModule()     ✓ (新模块)
  PostLoadCallback()  ✓ (新模块)

显式加载 (LoadModuleWithCallback):
  StartupModule()     ✓
  PostLoadCallback()  ✓
```

## 3.6.3 IMPLEMENT_MODULE 宏

每个模块的 `.cpp` 文件中必须使用此宏注册模块实现：

```cpp
// MyModule.cpp
#include "MyModule.h"

class FMyModule : public IModuleInterface
{
public:
    virtual void StartupModule() override
    {
        // 初始化模块资源
        UE_LOG(LogMyModule, Log, TEXT("MyModule started"));
    }

    virtual void ShutdownModule() override
    {
        // 清理模块资源
        UE_LOG(LogMyModule, Log, TEXT("MyModule shutdown"));
    }
};

IMPLEMENT_MODULE(FMyModule, MyModule)
```

### 宏展开分析

```cpp
// IMPLEMENT_MODULE 宏展开为:
// 1. 定义模块实例化函数
IModuleInterface* InstantiateModule_MyModule()
{
    return new FMyModule();
}

// 2. 对于动态模块(.dll)，还会导出 C 函数:
extern "C" DLLEXPORT IModuleInterface* InitializeModule()
{
    return InstantiateModule_MyModule();
}

// 3. 对于静态模块，注册到全局模块表:
static FStaticallyLinkedModuleInitializer StaticModule_MyModule(
    TEXT("MyModule"),
    &InstantiateModule_MyModule
);
```

## 3.6.4 FModuleManager 核心 API

### 获取单例

```cpp
FModuleManager& ModuleManager = FModuleManager::Get();
```

### 加载模块

```cpp
// 加载模块（如果失败返回 nullptr）
IModuleInterface* Module = FModuleManager::Get().LoadModule(TEXT("MyModule"));

// 加载模块（如果失败断言崩溃）
IModuleInterface& Module = FModuleManager::Get().LoadModuleChecked<IMyModuleInterface>(TEXT("MyModule"));

// 加载模块（返回智能指针，加载失败返回空）
TSharedPtr<IModuleInterface> Module = FModuleManager::Get().LoadModulePtr<IMyModuleInterface>(TEXT("MyModule"));

// 带回调的加载
EModuleLoadResult Result;
IModuleInterface* Module = FModuleManager::Get().LoadModuleWithFailureReason(TEXT("MyModule"), Result);
switch (Result)
{
    case EModuleLoadResult::Success:           break;
    case EModuleLoadResult::FileNotFound:      break;
    case EModuleLoadResult::FileIncompatible:  break;
    case EModuleLoadResult::CouldNotBeLoadedByOS: break;
    case EModuleLoadResult::FailedToInitialize:   break;
}
```

### 卸载模块

```cpp
// 卸载模块
FModuleManager::Get().UnloadModule(TEXT("MyModule"));

// 卸载或放弃模块（带回调）
FModuleManager::Get().UnloadOrAbandonModuleWithCallback(TEXT("MyModule"), Ar);
```

### 查询模块状态

```cpp
// 检查模块是否已加载
bool bLoaded = FModuleManager::Get().IsModuleLoaded(TEXT("MyModule"));

// 获取已加载的模块
IModuleInterface* Module = FModuleManager::Get().GetModule(TEXT("MyModule"));

// 获取已加载的模块（带类型转换）
IMyModuleInterface& Module = FModuleManager::Get().GetModuleChecked<IMyModuleInterface>(TEXT("MyModule"));
```

### 模块变更通知

```cpp
// 注册模块加载/卸载回调
FModuleManager::Get().OnModulesChanged().AddLambda(
    [](FName ModuleName, EModuleChangeReason Reason)
    {
        switch (Reason)
        {
            case EModuleChangeReason::ModuleLoaded:
                UE_LOG(LogTemp, Log, TEXT("Module loaded: %s"), *ModuleName.ToString());
                break;
            case EModuleChangeReason::ModuleUnloaded:
                UE_LOG(LogTemp, Log, TEXT("Module unloaded: %s"), *ModuleName.ToString());
                break;
        }
    }
);
```

## 3.6.5 模块加载流程

```
FModuleManager::LoadModule("MyModule")
    |
    v
1. 检查是否已加载 (Modules Map 查找)
    |  已加载 -> 返回现有实例
    v  未加载 -> 继续
2. 查找模块文件
    |  静态链接 -> 从全局注册表查找 InstantiateModule 函数
    |  动态链接 -> 查找 .dll/.so 文件路径
    v
3. 加载模块
    |  静态 -> 调用 InstantiateModule_XXX()
    |  动态 -> FPlatformProcess::GetDllHandle() 加载 DLL
    |       -> dlsym() / GetProcAddress() 获取 InitializeModule
    |       -> 调用 InitializeModule() 创建实例
    v
4. 注册到 Modules Map
    |
    v
5. 调用 StartupModule()
    |
    v
6. 返回 IModuleInterface*
```

## 3.6.6 动态模块 vs 静态模块

```
+-------------------+--------------------------------+
| 静态模块           | 动态模块                        |
+-------------------+--------------------------------+
| 编译时链接         | 运行时动态加载 (.dll/.so)        |
| 不可卸载           | 可卸载/重载                     |
| 启动速度快         | 首次加载有 IO 开销              |
| Shipping 构建默认  | 编辑器/开发构建常用              |
| monolithic build  | modular build                  |
+-------------------+--------------------------------+

// .Build.cs 中配置
public class MyModule : ModuleRules
{
    public MyModule(ReadOnlyTargetRules Target) : base(Target)
    {
        // 模块类型
        Type = ModuleType.Runtime;

        // 动态加载类型
        // Runtime: 引擎启动时加载
        // Developer: 仅开发构建
        // Editor: 仅编辑器
        // PostConfigInit: 配置加载后
    }
}
```

## 3.6.7 模块依赖与加载顺序

模块的依赖关系在 `.Build.cs` 中声明：

```cpp
// MyModule.Build.cs
PublicDependencyModuleNames.AddRange(new string[] {
    "Core",
    "CoreUObject",
    "Engine"
});

PrivateDependencyModuleNames.AddRange(new string[] {
    "InputCore",
    "Slate",
    "SlateCore"
});
```

### 加载顺序

```
模块加载顺序 (简化):

1. Core               (最底层，无依赖)
2. CoreUObject        (依赖 Core)
3. Engine             (依赖 Core, CoreUObject)
4. Renderer           (依赖 Engine, RHI, ...)
5. 项目/插件模块       (依赖上层模块)

关闭顺序: 加载顺序的逆序
PreUnloadCallback: 所有模块逆序执行
ShutdownModule:    所有模块逆序执行

这保证了:
- StartupModule 中 LoadModuleChecked 的依赖在 ShutdownModule 中仍然有效
```

## 3.6.8 FModuleManager 内部数据结构

```cpp
class FModuleManager
{
    // 模块注册表 - 键为模块名，值为模块信息
    TMap<FName, TUniquePtr<FModuleInfo>> Modules;

    // 模块变更委托
    FModulesChangedEvent ModulesChangedEvent;

    // 线程安全锁
    mutable FRWLock ModulesCriticalSection;
};

struct FModuleInfo
{
    FName ModuleName;                         // 模块名称
    TUniquePtr<IModuleInterface> Module;      // 模块实例
    void* Handle;                             // DLL 句柄 (动态模块)
    FString Filename;                         // 模块文件路径
    bool bIsLoaded;                           // 是否已加载
};
```

## 3.6.9 常见使用模式

### 延迟加载模块

```cpp
void FMyFeature::Initialize()
{
    // 只在需要时才加载可选模块
    if (IModuleInterface* Module = FModuleManager::Get().LoadModule(TEXT("OptionalModule")))
    {
        IOptionalModuleInterface& OptModule =
            static_cast<IOptionalModuleInterface&>(*Module);
        OptModule.DoOptionalWork();
    }
}
```

### 模块化单例模式

```cpp
// 在模块接口中提供静态访问
class IMyModule : public IModuleInterface
{
public:
    static IMyModule& Get()
    {
        return FModuleManager::Get().GetModuleChecked<IMyModule>(TEXT("MyModule"));
    }

    virtual void DoWork() = 0;
};

// 调用方无需知道实现细节
IMyModule::Get().DoWork();
```

## 3.6.10 小结

FModuleManager 是 UE5 模块化架构的核心。它管理着数百个模块的生命周期，处理依赖关系和加载顺序，支持动态模块的热重载，并提供统一的模块发现与查询接口。理解模块系统的工作原理，对于开发插件、组织大型项目代码结构至关重要。
