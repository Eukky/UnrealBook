# 第2.1节 UHT 的作用：从 UCLASS/UPROPERTY 到 .generated.h

> **源码路径（新版 UHT）**: `Engine/Source/Programs/Shared/EpicGames.UHT/`
> **UBT 中的 UHT 集成**: `Engine/Source/Programs/UnrealBuildTool/System/UHTExecution.cs`
> **UHT Mode**: `Engine/Source/Programs/UnrealBuildTool/Modes/UnrealHeaderToolMode.cs`

---

## 1. UHT 在构建流程中的位置

UnrealHeaderTool（UHT）是 UE5 构建流程中的一个**预处理阶段**，在 C++ 编译器（cl.exe/clang）执行之前运行。它的职责是扫描带有特殊宏标记的头文件，生成反射（Reflection）和序列化所需的 C++ 代码。

```
┌────────────────────────────────────────────────────────────────┐
│                UHT 在构建流程中的位置                            │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  UBT 启动                                                      │
│   │                                                            │
│   ├── 1. 解析 .Build.cs / .Target.cs                           │
│   ├── 2. 创建 UEBuildTarget，解析模块依赖                      │
│   │                                                            │
│   ├── 3. ★ 执行 UHT ★                                         │
│   │    ├── 扫描所有含有 UObject 宏的头文件                      │
│   │    ├── 解析 UCLASS, USTRUCT, UENUM, UPROPERTY, UFUNCTION  │
│   │    └── 输出 .generated.h 和 .gen.cpp 文件                  │
│   │                                                            │
│   ├── 4. 构建 ActionGraph                                      │
│   └── 5. 执行编译和链接                                        │
│        (此时 .generated.h 已就绪，编译器可正常处理)             │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 2. 输入与输出

### 2.1 输入：带有 UObject 宏的头文件

```cpp
// Source/MyGame/Public/MyActor.h
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MyActor.generated.h"  // ← 必须包含的生成头文件

UCLASS(BlueprintType, Blueprintable)
class MYGAME_API AMyActor : public AActor
{
    GENERATED_BODY()

public:
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Stats")
    float Health = 100.0f;

    UPROPERTY(VisibleAnywhere, Category="Components")
    TObjectPtr<USceneComponent> RootComp;

    UFUNCTION(BlueprintCallable, Category="Actions")
    void TakeDamage(float Amount);

    UFUNCTION(BlueprintImplementableEvent)
    void OnDeath();
};
```

### 2.2 输出

UHT 为每个包含 UObject 宏的头文件生成两个文件：

| 输出文件 | 路径示例 | 内容 |
|---------|---------|------|
| `.generated.h` | `Intermediate/Build/.../MyActor.generated.h` | 类声明内部的宏展开（构造函数、StaticClass 等） |
| `.gen.cpp` | `Intermediate/Build/.../MyActor.gen.cpp` | 反射数据注册代码（Z_Construct 函数、属性/函数元数据） |

---

## 3. 五大 UObject 宏详解

### 3.1 UCLASS()

标记一个 C++ 类为 UObject 反射类型。

```cpp
UCLASS(BlueprintType, Blueprintable, meta=(DisplayName="My Actor"))
class MYGAME_API AMyActor : public AActor
```

| 常用 Specifier | 说明 |
|---------------|------|
| `BlueprintType` | 可作为蓝图变量类型 |
| `Blueprintable` | 可被蓝图继承 |
| `Abstract` | 抽象类，不可实例化 |
| `Transient` | 不序列化 |
| `NotBlueprintable` | 禁止蓝图继承 |
| `MinimalAPI` | 仅导出 `StaticClass()` |
| `Within=OuterClass` | 必须作为指定外部类的子对象 |
| `Config=ConfigName` | 关联配置文件 |

### 3.2 USTRUCT()

标记一个 C++ 结构体为反射结构体。

```cpp
USTRUCT(BlueprintType)
struct FMyStruct
{
    GENERATED_BODY()

    UPROPERTY(EditAnywhere)
    int32 Value;
};
```

### 3.3 UENUM()

标记一个枚举为反射枚举。

```cpp
UENUM(BlueprintType)
enum class EMyEnum : uint8
{
    None        UMETA(DisplayName="No Value"),
    TypeA       UMETA(DisplayName="Type Alpha"),
    TypeB       UMETA(DisplayName="Type Beta"),
};
```

### 3.4 UPROPERTY()

标记一个成员变量为反射属性。

```cpp
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Stats",
          meta=(ClampMin=0, ClampMax=100))
float Health = 100.0f;
```

| 常用 Specifier | 说明 |
|---------------|------|
| `EditAnywhere` | 可在编辑器中任意编辑 |
| `VisibleAnywhere` | 在编辑器中可见但只读 |
| `BlueprintReadWrite` | 蓝图可读写 |
| `BlueprintReadOnly` | 蓝图只读 |
| `Transient` | 不序列化 |
| `Replicated` | 网络复制 |
| `Category="..."` | 编辑器分类 |
| `meta=(...)` | 额外元数据 |

### 3.5 UFUNCTION()

标记一个成员函数为反射函数。

```cpp
UFUNCTION(BlueprintCallable, Category="Combat")
void Attack(float Damage);

UFUNCTION(BlueprintImplementableEvent)
void OnHit();

UFUNCTION(Server, Reliable)
void ServerRPC_Fire();
```

| 常用 Specifier | 说明 |
|---------------|------|
| `BlueprintCallable` | 可在蓝图中调用 |
| `BlueprintPure` | 蓝图纯函数（无副作用） |
| `BlueprintImplementableEvent` | 由蓝图实现的事件 |
| `BlueprintNativeEvent` | C++ 提供默认实现，蓝图可覆盖 |
| `Server` / `Client` / `NetMulticast` | RPC 函数 |
| `Reliable` / `Unreliable` | RPC 可靠性 |
| `Exec` | 控制台命令 |

---

## 4. UHT 模块类型分类

UHT 需要知道每个模块的类型以正确设置包标志（PKG_flags）：

```csharp
// Engine/Source/Programs/UnrealBuildTool/System/UHTExecution.cs
// ModuleHostType → UHTModuleType 映射

// Engine 模块:
//   Runtime → UHTModuleType.EngineRuntime
//   Editor  → UHTModuleType.EngineEditor
//   Developer → UHTModuleType.EngineDeveloper

// Game 模块:
//   Runtime → UHTModuleType.GameRuntime
//   Editor  → UHTModuleType.GameEditor
//   Developer → UHTModuleType.GameDeveloper
```

---

## 5. UHT 在 UBT 中的触发流程

```csharp
// 简化的 UHT 执行流程
// Engine/Source/Programs/UnrealBuildTool/System/UHTExecution.cs

static class ExternalExecution
{
    static bool ExecuteHeaderToolIfNecessary(
        UEBuildTarget Target,
        ILogger Logger)
    {
        // 1. 收集所有有 UObject 标记的模块
        List<UEBuildModuleCPP> UObjectModules = ...;

        // 2. 检查是否需要重新运行 UHT
        //    (任何头文件变更都需要重新运行)

        // 3. 生成 UHT Manifest 文件
        //    包含所有需要处理的头文件路径和模块信息

        // 4. 调用 UHT
        //    新版 UHT 直接在 UBT 进程内通过 C# 库执行
        //    (EpicGames.UHT 库)

        // 5. UHT 输出 .generated.h 和 .gen.cpp 到
        //    各模块的 Intermediate/Build/ 目录
    }
}
```

---

## 6. .generated.h 文件必须包含的位置

每个使用 UObject 宏的头文件**必须**在最后一个 `#include` 位置包含对应的 `.generated.h`：

```cpp
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "MyActor.generated.h"  // ← 必须是最后一个 #include

UCLASS()
class AMyActor : public AActor
{
    GENERATED_BODY()  // ← 必须在类体的第一行
    // ...
};
```

规则：
- `#include "FileName.generated.h"` 必须是该头文件中**最后**一个 `#include` 指令
- `GENERATED_BODY()` 必须是类/结构体声明中的**第一个**成员声明
- 文件名必须与类名对应（UHT 通过文件名建立关联）

---

## 7. UHT 处理的类型总览

```
┌────────────────────────────────────────────────────────────────┐
│                UHT 处理的 C++ 类型                              │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  UhtEngineType (来源: EpicGames.UHT/Types/UhtType.cs)          │
│                                                                │
│  Package          ← UhtPackage (模块/包)                       │
│  Class            ← UhtClass   (UCLASS)                       │
│  Interface        ← UhtClass   (UINTERFACE)                   │
│  NativeInterface  ← UhtClass   (IInterface 原生接口)           │
│  ScriptStruct     ← UhtScriptStruct (USTRUCT)                 │
│  Enum             ← UhtEnum   (UENUM)                         │
│  Function         ← UhtFunction (UFUNCTION)                   │
│  Delegate         ← UhtFunction (委托)                         │
│  Property         ← UhtProperty (UPROPERTY)                   │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## 8. 关键源文件索引

| 文件路径 | 职责 |
|---------|------|
| `Shared/EpicGames.UHT/Types/UhtType.cs` | UHT 类型基类，`UhtEngineType` 枚举 |
| `Shared/EpicGames.UHT/Types/UhtClass.cs` | UCLASS 的 UHT 表示 |
| `Shared/EpicGames.UHT/Types/UhtScriptStruct.cs` | USTRUCT 的 UHT 表示 |
| `Shared/EpicGames.UHT/Types/UhtEnum.cs` | UENUM 的 UHT 表示 |
| `Shared/EpicGames.UHT/Types/UhtFunction.cs` | UFUNCTION 的 UHT 表示 |
| `Shared/EpicGames.UHT/Types/UhtProperty.cs` | UPROPERTY 的 UHT 表示 |
| `Shared/EpicGames.UHT/Types/UhtHeaderFile.cs` | 头文件的 UHT 表示 |
| `Shared/EpicGames.UHT/Types/UhtModule.cs` | 模块的 UHT 表示 |
| `Shared/EpicGames.UHT/Parsers/UhtHeaderFileParser.cs` | 头文件解析入口 |
| `Shared/EpicGames.UHT/Parsers/UhtClassParser.cs` | UCLASS 解析器 |
| `Shared/EpicGames.UHT/Exporters/CodeGen/UhtCodeGenerator.cs` | 代码生成入口 |
| `UnrealBuildTool/System/UHTExecution.cs` | UBT 中触发 UHT 的逻辑 |
| `UnrealBuildTool/Modes/UnrealHeaderToolMode.cs` | UHT 独立运行模式 |
