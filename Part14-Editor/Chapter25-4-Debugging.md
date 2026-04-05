# 第25.4节 蓝图调试

## 源码位置

```
Engine/Source/Editor/UnrealEd/Public/Kismet2/KismetDebugUtilities.h
Engine/Source/Editor/UnrealEd/Private/Kismet2/KismetDebugUtilities.cpp
Engine/Source/Editor/UnrealEd/Public/Kismet2/Breakpoint.h
Engine/Source/Editor/Kismet/Public/Debugging/SKismetDebugTreeView.h
Engine/Source/Editor/Kismet/Public/CallStackViewer.h
```

## 概述

UE5 提供了完整的蓝图调试工具链，包括断点设置、变量监视（Watch）、调用栈查看和执行追踪。这些功能通过 `FKismetDebugUtilities` 工具类实现，与编辑器的蓝图图表紧密集成，允许开发者在 PIE 运行时逐步调试蓝图逻辑。

## FBlueprintBreakpoint：蓝图断点

```cpp
// Breakpoint.h
USTRUCT()
struct FBlueprintBreakpoint
{
    GENERATED_BODY()

private:
    // 断点是否启用
    UPROPERTY()
    uint8 bEnabled : 1;

    // 断点所在节点
    UPROPERTY()
    TSoftObjectPtr<UEdGraphNode> Node;

    // 是否为单步断点（命中后自动移除）
    UPROPERTY()
    uint8 bStepOnce : 1;

    // 单步断点的前一状态
    UPROPERTY()
    uint8 bStepOnce_WasPreviouslyDisabled : 1;

    // 命中后是否移除
    UPROPERTY()
    uint8 bStepOnce_RemoveAfterHit : 1;

public:
    // 获取断点位置
    UEdGraphNode* GetLocation() const { return Node.Get(); }

    // 断点是否启用
    bool IsEnabled() const { return bEnabled; }

    // 用户是否启用了此断点
    bool IsEnabledByUser() const
    {
        return bEnabled && !(bStepOnce && bStepOnce_WasPreviouslyDisabled);
    }
};
```

### 断点工作原理

```
编译时:
  蓝图编译器在断点节点位置插入 KCST_WireTraceSite Statement
  -> 生成 EX_Tracing 字节码指令

运行时:
  VM 执行到 EX_Tracing 指令
    ├── 检查是否有断点
    ├── 如有且启用 -> 暂停执行
    │     ├── 通知编辑器 (FKismetDebugUtilities::OnScriptException)
    │     ├── 高亮当前节点
    │     └── 更新 Watch 变量
    └── 无断点 -> 继续执行
```

## FKismetDebugUtilities：调试工具类

```cpp
class FKismetDebugUtilities
{
public:
    // --- 断点管理 ---
    static void SetBreakpointEnabled(
        FBlueprintBreakpoint& Breakpoint, bool bEnabled);
    static void SetBreakpointLocation(
        FBlueprintBreakpoint& Breakpoint, UEdGraphNode* Node);
    static void RemoveBreakpoint(UBlueprint* Blueprint,
                                  FBlueprintBreakpoint& Breakpoint);
    static bool HasDebuggingData(const UBlueprint* Blueprint);

    // --- 单步调试 ---
    static void RequestSingleStepping();     // Step Into
    static void RequestStepOver();           // Step Over
    static void RequestStepOut();            // Step Out

    // --- Watch 变量 ---
    static void AddPinWatch(UBlueprint* Blueprint, const FBlueprintWatchedPin& WatchedPin);
    static void RemovePinWatch(UBlueprint* Blueprint, const FBlueprintWatchedPin& WatchedPin);
    static const TArray<FBlueprintWatchedPin>& GetWatchedPins(const UBlueprint* Blueprint);

    // --- 执行追踪 ---
    static void GetTraceCallStack(TArray<const UEdGraphNode*>& CallStack);

    // --- 调试信息 ---
    static void GetDebugInfo(
        TSharedPtr<FPropertyInstanceInfo>& OutDebugInfo,
        FProperty* Property, const void* Data);

    // --- 脚本异常处理 ---
    static void OnScriptException(
        const UObject* ActiveObject,
        const FFrame& StackFrame,
        const FBlueprintExceptionInfo& Info);
};
```

## 调试流程

### 设置断点

```
1. 用户在蓝图编辑器中右键节点 -> "Add Breakpoint"
2. FKismetDebugUtilities::SetBreakpointLocation(BP, Node)
3. 断点信息保存到 UBlueprint::Breakpoints 数组
4. 节点上显示红色断点标记

蓝图编辑器中的断点可视化:
  +--[Print String]--+
  | ▷ Exec    Exec ▷ |   红色圆点 = 断点
  | In String ○      |   ● 已启用
  +--[●]-----------+   ○ 已禁用
```

### PIE 中命中断点

```
PIE 运行中:
  VM 执行 EX_Tracing
    |
    v
  FKismetDebugUtilities::OnScriptException()
    |
    v
  暂停游戏线程
    |
    v
  通知蓝图编辑器:
    ├── 高亮当前执行节点（黄色箭头）
    ├── 更新 Watch 变量值
    ├── 更新 Call Stack 视图
    └── 等待用户操作:
          ├── Continue (F5)   -> 恢复执行
          ├── Step Into (F11) -> 进入函数
          ├── Step Over (F10) -> 跳过当前行
          └── Step Out        -> 跳出当前函数
```

## Watch 变量

Watch 允许在断点处查看特定引脚/变量的实时值：

```cpp
USTRUCT()
struct FBlueprintWatchedPin
{
    GENERATED_BODY()

    // 被监视的引脚
    UPROPERTY()
    TSoftObjectPtr<UEdGraphPin> Pin;

    // 所属蓝图
    TWeakObjectPtr<UBlueprint> Blueprint;
};
```

### Watch 使用流程

```
1. 用户在蓝图编辑器中右键引脚 -> "Watch this value"
2. FKismetDebugUtilities::AddPinWatch(BP, Pin)
3. 断点命中时，调试器读取引脚对应的运行时值
4. 值显示在:
   a. 引脚上方的浮动提示
   b. Watch 窗口列表中

Watch 窗口:
+----------------------------------------------+
| Name              | Value                     |
+-------------------+---------------------------+
| Health            | 75.0                      |
| Location          | (100.0, 200.0, 50.0)      |
| IsAlive           | true                      |
| EnemyRef          | BP_Enemy_C_0              |
+-------------------+---------------------------+
```

## CallStack 追踪

蓝图调试器提供了类似 C++ 调试器的调用栈视图：

```cpp
// 获取当前调用栈
TArray<const UEdGraphNode*> CallStack;
FKismetDebugUtilities::GetTraceCallStack(CallStack);
```

### 调用栈示例

```
Call Stack:
  > MyBlueprint::OnDamage()          [Line: SetHealth Node]      <- 当前位置
    MyBlueprint::TakeDamage()        [Line: Call OnDamage]
    CombatManager::ApplyDamage()     [Line: Call TakeDamage]
    EventGraph::OnActorHit()         [Line: Call ApplyDamage]
```

## FKismetTraceSample：执行追踪

蓝图运行时记录执行追踪数据，用于显示"执行线"（蓝色脉冲）：

```cpp
struct FKismetTraceSample
{
    TWeakObjectPtr<UObject> Context;   // 执行上下文对象
    TWeakObjectPtr<UFunction> Function; // 执行的函数
    int32 Offset;                       // 字节码偏移
    double ObservationTime;             // 观察时间戳
};
```

### 执行追踪可视化

```
蓝图编辑器中 PIE 运行时:

  [BeginPlay] ═══▷ [Set Health] ═══▷ [Print String]
                                         |
  蓝色脉冲线 ═══════════════════════════

  刚执行过的连线显示蓝色脉冲动画
  未执行的连线保持默认白色
```

## EBlueprintBreakpointReloadMethod

控制蓝图重新加载时如何处理断点：

```cpp
UENUM()
enum class EBlueprintBreakpointReloadMethod
{
    RestoreAll,              // 恢复所有断点，保持启用/禁用状态
    RestoreAllAndDisable,    // 恢复但全部禁用
    DiscardAll               // 丢弃所有断点
};
```

## 调试编译支持

蓝图编译器在调试模式下插入额外的追踪指令：

```cpp
// 编译器生成调试 Statement
if (bGenerateDebuggingInfo)
{
    // 在每个可调试节点前插入追踪点
    FBlueprintCompiledStatement& TraceStatement =
        Context.PrependStatementForNode(Node);
    TraceStatement.Type = KCST_WireTraceSite;

    // 如果该节点有断点
    if (HasBreakpoint(Node))
    {
        FBlueprintCompiledStatement& BreakStatement =
            Context.PrependStatementForNode(Node);
        BreakStatement.Type = KCST_InstrumentedEvent;
    }
}
```

### 调试字节码开销

```
Release 编译:
  [CallFunction bytecode]
  (无额外指令)

Debug 编译:
  [EX_InstrumentationEvent]     // 仪表化事件
  [EX_Tracing]                  // 追踪指令
  [CallFunction bytecode]       // 原始指令
  [EX_InstrumentationEvent]     // 仪表化事件

代价: Debug 编译增加约 15-30% 的字节码大小和执行开销
```

## 调试器 UI 组件

```
蓝图编辑器调试面板:
+---------------------------------------------------+
| [Continue] [Step Into] [Step Over] [Step Out]     |
+---------------------------------------------------+
| Call Stack:                                        |
|   > MyBP::OnDamage() [SetHealth]                  |
|     MyBP::TakeDamage() [CallOnDamage]             |
+---------------------------------------------------+
| Watch Variables:                                   |
|   Health: 75.0                                     |
|   Damage: 25.0                                     |
|   IsAlive: true                                    |
+---------------------------------------------------+
| Breakpoints:                                       |
|   ● MyBP - SetHealth Node (Enabled)               |
|   ○ MyBP - Branch Node (Disabled)                  |
+---------------------------------------------------+
```

## 小结

UE5 的蓝图调试系统提供了完整的交互式调试体验：

1. **FBlueprintBreakpoint**：支持启用/禁用、单步断点，保存在蓝图资产中
2. **FKismetDebugUtilities**：集中管理断点、Watch、单步执行和调用栈
3. **Watch 变量**：监视引脚的实时值，在断点处自动更新
4. **CallStack 追踪**：蓝图级别的调用栈，支持跳转到对应节点
5. **执行追踪可视化**：通过蓝色脉冲线实时显示代码执行路径
6. **编译器集成**：调试模式下自动插入追踪指令，支持断点命中
