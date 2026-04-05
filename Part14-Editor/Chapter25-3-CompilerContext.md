# 第25.3节 FKismetCompilerContext 编译上下文

## 源码位置

```
Engine/Source/Editor/KismetCompiler/Public/KismetCompiler.h
Engine/Source/Editor/KismetCompiler/Private/KismetCompiler.cpp
Engine/Source/Editor/KismetCompiler/Public/KismetCompilerMisc.h
Engine/Source/Editor/KismetCompiler/Public/BlueprintCompiledStatement.h
Engine/Source/Editor/KismetCompiler/Public/BPTerminal.h
```

## 概述

`FKismetCompilerContext` 是蓝图编译过程中的核心上下文对象，贯穿编译的所有阶段。它持有编译输入（UBlueprint、UEdGraph）、编译输出（UBlueprintGeneratedClass、UFunction）、中间数据（FKismetFunctionContext）和编译消息日志（FCompilerResultsLog）。理解这个上下文是深入理解蓝图编译流程的关键。

## FKismetCompilerContext 核心成员

```cpp
class FKismetCompilerContext
{
public:
    // --- 输入 ---
    UBlueprint* Blueprint;                        // 被编译的蓝图
    UEdGraphSchema_K2* Schema;                    // K2 Schema（类型和连接规则）

    // --- 输出 ---
    UBlueprintGeneratedClass* NewClass;           // 生成的类
    UObject* OldCDO;                              // 旧的 CDO（用于数据迁移）

    // --- 函数上下文列表 ---
    TArray<FKismetFunctionContext*> FunctionList;  // 每个函数/事件的编译上下文

    // --- 编译消息 ---
    FCompilerResultsLog& MessageLog;              // 编译消息日志

    // --- 编译选项 ---
    EKismetCompileType CompileType;               // 编译类型
    bool bIsFullCompile;                          // 是否完整编译

    // --- 核心方法 ---
    void Compile();                                // 执行编译
    void CleanAndSanitizeClass(UBlueprintGeneratedClass* ClassToClean);
    void CreateFunctionList();                     // 创建函数列表
    void PrecompileFunction(FKismetFunctionContext& Context);
    void CompileFunction(FKismetFunctionContext& Context);
    void PostcompileFunction(FKismetFunctionContext& Context);
    void FinishCompilingClass(UClass* Class);
};
```

## FKismetFunctionContext：函数编译上下文

每个蓝图函数（包括事件图表）都有一个独立的函数编译上下文：

```cpp
struct FKismetFunctionContext
{
    // --- 关联的图表 ---
    UEdGraph* SourceGraph;                   // 源图表
    UEdGraph* EntryPoint;                    // 函数入口节点所在的图表

    // --- 生成的函数 ---
    UFunction* Function;                     // 编译输出的 UFunction
    FName FunctionName;                      // 函数名

    // --- 节点和 Statement ---
    TArray<UEdGraphNode*> LinearExecutionList;     // 线性化的执行顺序
    TMap<UEdGraphNode*, TArray<FBlueprintCompiledStatement*>> StatementsPerNode; // 每节点的 Statement
    TArray<FBlueprintCompiledStatement> AllGeneratedStatements;  // 所有 Statement

    // --- 变量和终端 ---
    TMap<UEdGraphPin*, FBPTerminal*> NetMap;        // Pin 到终端的映射
    TArray<FBPTerminal> Parameters;                  // 函数参数
    TArray<FBPTerminal> Results;                     // 函数返回值
    TArray<FBPTerminal> Locals;                      // 局部变量
    TArray<FBPTerminal> EventGraphLocals;            // 事件图局部变量

    // --- 状态标志 ---
    bool bIsUbergraph;                              // 是否为 Ubergraph（事件图）
    bool bCannotBeCalledFromOtherKismet;            // 是否不可从其他蓝图调用
    bool bIsSimpleStubGraphWithNoParams;            // 是否为无参数的简单桩

    // --- 编译日志 ---
    FCompilerResultsLog& MessageLog;

    // --- 核心方法 ---
    void CreateLocalVariablesForFunction();
    void ResolveStatements();
    FBlueprintCompiledStatement& PrependStatementForNode(UEdGraphNode* Node);
    FBlueprintCompiledStatement& AppendStatementForNode(UEdGraphNode* Node);
};
```

## FCompilerResultsLog：编译消息日志

```cpp
class FCompilerResultsLog
{
public:
    // --- 消息输出 ---
    void Error(const UEdGraphNode* Node, const FString& Message);
    void Warning(const UEdGraphNode* Node, const FString& Message);
    void Note(const UEdGraphNode* Node, const FString& Message);

    // --- 消息查询 ---
    int32 NumErrors;
    int32 NumWarnings;
    bool bLogDetailedResults;

    // --- 消息列表 ---
    TArray<TSharedRef<FTokenizedMessage>> Messages;

    // --- 节点关联 ---
    // 消息可以关联到特定节点，在编辑器中点击消息跳转到对应节点
    TMultiMap<UEdGraphNode*, TSharedRef<FTokenizedMessage>> NodeToMessagesMap;
};
```

### 编译消息示例

```
编译 MyBlueprint:
  Error: [Node: Set Health] - 'Health' is not a member of 'MyActor'
  Warning: [Node: Branch] - Condition pin is not connected, always evaluating to false
  Note: [Node: Print String] - Consider using a format string for better performance
```

## FBlueprintCompiledStatement：中间表示详解

```cpp
struct FBlueprintCompiledStatement
{
    // 语句类型
    EKismetCompiledStatementType Type;

    // 左值终端（赋值目标/返回值）
    FBPTerminal* LHS;

    // 右值终端列表（操作数/参数）
    TArray<FBPTerminal*> RHS;

    // 跳转目标（分支/循环）
    FBlueprintCompiledStatement* TargetLabel;

    // 源节点（调试用）
    const UEdGraphNode* SourceNode;

    // 调用的函数（KCST_CallFunction 时使用）
    UFunction* FunctionToCall;

    // 表达式上下文
    UStruct* ExpressionContext;

    // 注释（KCST_Comment）
    FString Comment;

    // 是否在调试中禁用
    bool bIsJumpTarget;
};
```

### 语句生成示例

以 "Set Actor Location" 节点为例：

```
蓝图节点:
  ▷──[Set Actor Location]──▷
      Target: Self
      New Location: (100, 200, 300)

生成的 FBlueprintCompiledStatement:
  {
    Type: KCST_CallFunction,
    FunctionToCall: AActor::K2_SetActorLocation,
    LHS: nullptr,  // 无返回值
    RHS: [
      FBPTerminal(Self),                    // Target
      FBPTerminal(FVector(100, 200, 300)),  // NewLocation
      FBPTerminal(false),                   // bSweep
      FBPTerminal(nullptr),                 // SweepHitResult
      FBPTerminal(false),                   // bTeleport
    ],
    SourceNode: <UK2Node_CallFunction*>
  }
```

## FBPTerminal：终端（操作数）

```cpp
struct FBPTerminal
{
    // 终端类型
    enum ETerminalSpecification
    {
        TS_Unspecified,
        TS_Literal,           // 字面量
        TS_ForcedShared,      // 强制共享
    };

    ETerminalSpecification Type;

    // 名称
    FString Name;

    // 关联的属性
    FProperty* AssociatedVarProperty;

    // 对应的 Net（图表中的数据流）
    FEdGraphPinReference Net;

    // 上下文（访问路径）
    FBPTerminal* Context;

    // 字面量值（根据类型使用不同字段）
    FString TextLiteral;
    UObject* ObjectLiteral;

    // 类型信息
    FEdGraphPinType PinType;

    // 是否为局部变量
    bool bIsLocal;
};
```

## 编译流程中的上下文传递

```
FKismetCompilerContext::Compile()
  |
  |-- 1. CleanAndSanitizeClass()
  |       └── 清理旧的生成类
  |
  |-- 2. CreateFunctionList()
  |       └── 为每个图表创建 FKismetFunctionContext
  |             ├── EventGraph -> FunctionContext(bIsUbergraph=true)
  |             ├── MyFunction -> FunctionContext
  |             └── MyEvent -> FunctionContext
  |
  |-- 3. For each FunctionContext:
  |       PrecompileFunction(Context)
  |         ├── ExpandNodes()              // 展开宏和高级节点
  |         ├── CreateLocalsAndParameters() // 创建局部变量
  |         ├── RegisterNets()             // 注册数据流
  |         ├── PruneIsolatedNodes()       // 剪除孤立节点
  |         └── CreateExecutionSchedule()  // 线性化执行顺序
  |
  |-- 4. For each FunctionContext:
  |       CompileFunction(Context)
  |         ├── GenerateStatementsForNode() // 每个节点生成 Statement
  |         └── ResolveStatements()         // 解析跳转目标等
  |
  |-- 5. For each FunctionContext:
  |       PostcompileFunction(Context)
  |         ├── FKismetCompilerVMBackend    // 字节码后端
  |         │     └── GenerateCodeFromStatements()
  |         │           └── Statement -> TArray<uint8> Script
  |         └── 绑定 Script 到 UFunction
  |
  |-- 6. FinishCompilingClass()
  |       ├── 创建 CDO
  |       ├── 绑定属性
  |       └── 验证最终类
  |
  └-- 7. 输出编译结果到 MessageLog
```

## Ubergraph（事件图）

蓝图的 EventGraph 被编译为一个特殊的函数（Ubergraph）：

```cpp
// Ubergraph 特征:
// - 所有事件节点（BeginPlay, Tick 等）编译到同一个大函数中
// - 每个事件对应一个入口偏移量
// - 使用 Goto 在不同事件处理之间跳转

// Ubergraph 函数签名:
void ExecuteUbergraph_MyBlueprint(int32 EntryPoint)
{
    switch(EntryPoint)
    {
    case 0: // BeginPlay
        // BeginPlay 的逻辑...
        break;
    case 42: // OnDamage
        // OnDamage 的逻辑...
        break;
    }
}
```

## 编译优化

```
FKismetCompilerContext 中的优化:

  1. 孤立节点剪除 (PruneIsolatedNodes)
     - 移除没有执行连接的节点
     - 减少无效的 Statement 生成

  2. 执行路径线性化 (CreateExecutionSchedule)
     - 拓扑排序确定节点执行顺序
     - 优化跳转距离

  3. 纯函数内联
     - 无副作用的纯函数可能被内联
     - 减少函数调用开销

  4. 常量折叠
     - 编译期可确定的常量直接替换
     - 减少运行时计算
```

## 小结

`FKismetCompilerContext` 是蓝图编译的中央协调器：

1. **编译上下文层次**：`FKismetCompilerContext`（全局）-> `FKismetFunctionContext`（每函数）
2. **中间表示**：`FBlueprintCompiledStatement`（语句）+ `FBPTerminal`（操作数）
3. **编译消息**：`FCompilerResultsLog` 收集错误/警告/提示，关联到源节点
4. **Ubergraph 机制**：事件图编译为包含所有事件处理的单一函数
5. **六步编译流程**：清理 -> 创建函数列表 -> 预编译 -> 编译 -> 后编译 -> 完成类
