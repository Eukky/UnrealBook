# 第25.2节 UK2Node 节点类型系统

## 源码位置

```
Engine/Source/Editor/BlueprintGraph/Classes/K2Node.h
Engine/Source/Editor/BlueprintGraph/Private/K2Node.cpp
Engine/Source/Editor/BlueprintGraph/Classes/K2Node_CallFunction.h
Engine/Source/Editor/BlueprintGraph/Classes/K2Node_IfThenElse.h
Engine/Source/Editor/BlueprintGraph/Classes/K2Node_MacroInstance.h
Engine/Source/Runtime/Engine/Classes/EdGraph/EdGraphNode.h
Engine/Source/Runtime/Engine/Classes/EdGraph/EdGraphPin.h
```

## 概述

`UK2Node` 是蓝图图表中所有节点的基类（"K2"是 Kismet 2 的缩写，即第二代可视化脚本系统）。每个蓝图节点负责定义自己的引脚（Pin）、编译逻辑和可视化外观。UK2Node 继承自 `UEdGraphNode`，是蓝图编辑器与编译器之间的桥梁。

## 类继承层次

```
UObject
  └── UEdGraphNode (图表节点基类)
        └── UK2Node (蓝图节点基类)
              ├── UK2Node_CallFunction          // 函数调用
              ├── UK2Node_IfThenElse            // 分支
              ├── UK2Node_MacroInstance          // 宏实例
              ├── UK2Node_Event                  // 事件
              ├── UK2Node_CustomEvent            // 自定义事件
              ├── UK2Node_FunctionEntry          // 函数入口
              ├── UK2Node_FunctionResult         // 函数返回
              ├── UK2Node_VariableGet            // 获取变量
              ├── UK2Node_VariableSet            // 设置变量
              ├── UK2Node_ExecutionSequence      // 执行序列
              ├── UK2Node_Timeline               // Timeline
              ├── UK2Node_SpawnActor             // 生成 Actor
              ├── UK2Node_Select                 // Select
              ├── UK2Node_Switch*                // Switch 系列
              ├── UK2Node_DynamicCast            // 动态转换
              ├── UK2Node_BaseAsyncTask          // 异步任务
              └── ... (数十种内置节点)
```

## UK2Node 基类核心接口

```cpp
// K2Node.h
UCLASS(abstract, MinimalAPI)
class UK2Node : public UEdGraphNode
{
    GENERATED_UCLASS_BODY()

public:
    // --- 引脚管理 ---
    virtual void AllocateDefaultPins();     // 创建默认引脚
    virtual void ReallocatePinsDuringReconstruction(TArray<UEdGraphPin*>& OldPins);

    // --- 编译支持 ---
    virtual bool IsNodePure() const { return false; }  // 是否为纯函数
    virtual bool IsNodeSafeToIgnore() const;
    virtual void ExpandNode(FKismetCompilerContext& CompilerContext,
                             UEdGraph* SourceGraph);     // 编译时展开
    virtual FNodeHandlingFunctor* CreateNodeHandler(
        FKismetCompilerContext& CompilerContext) const;   // 创建编译处理器
    virtual void ValidateNodeDuringCompilation(
        FCompilerResultsLog& MessageLog) const;           // 编译期验证

    // --- 可视化 ---
    virtual FLinearColor GetNodeTitleColor() const;
    virtual FText GetNodeTitle(ENodeTitleType::Type TitleType) const;
    virtual FText GetTooltipText() const;
    virtual FText GetToolTipHeading() const;
    virtual bool ShouldDrawCompact() const { return false; }
    virtual bool DrawNodeAsEntry() const { return false; }
    virtual bool DrawNodeAsExit() const { return false; }

    // --- 调试 ---
    virtual bool CanPlaceBreakpoints() const;

    // --- 连接 ---
    virtual void AutowireNewNode(UEdGraphPin* FromPin);
    virtual void NotifyPinConnectionListChanged(UEdGraphPin* Pin);
    virtual UEdGraphPin* GetPassThroughPin(const UEdGraphPin* FromPin) const;
};
```

## UEdGraphPin：引脚系统

引脚是节点之间数据和执行流的连接点：

```cpp
UCLASS()
class UEdGraphPin : public UObject
{
    GENERATED_BODY()

public:
    // 所属节点
    UPROPERTY()
    TObjectPtr<UEdGraphNode> OwningNode;

    // 引脚名称
    UPROPERTY()
    FName PinName;

    // 显示名称
    UPROPERTY()
    FText PinFriendlyName;

    // 引脚方向
    UPROPERTY()
    TEnumAsByte<EEdGraphPinDirection> Direction;  // EGPD_Input / EGPD_Output

    // 引脚类型
    UPROPERTY()
    FEdGraphPinType PinType;

    // 默认值
    UPROPERTY()
    FString DefaultValue;
    UPROPERTY()
    TObjectPtr<UObject> DefaultObject;
    UPROPERTY()
    FText DefaultTextValue;

    // 连接的引脚列表
    UPROPERTY()
    TArray<TObjectPtr<UEdGraphPin>> LinkedTo;

    // 是否隐藏
    UPROPERTY()
    bool bHidden;
};
```

### 引脚类型

```cpp
USTRUCT()
struct FEdGraphPinType
{
    // 主类型类别
    FName PinCategory;      // "exec", "bool", "int", "float", "string",
                            // "object", "struct", "interface", etc.

    // 子类别（如对象类型的具体类）
    FName PinSubCategory;

    // 子类别对象（UClass*, UScriptStruct* 等）
    TWeakObjectPtr<UObject> PinSubCategoryObject;

    // 容器类型
    EPinContainerType ContainerType;  // None, Array, Set, Map

    // 是否为引用
    bool bIsReference;

    // 是否为常量
    bool bIsConst;
};
```

### 引脚类型示意

```
执行引脚 (Exec):
  PinCategory = "exec"
  Direction = Input/Output
  无数据值，仅控制执行流
  ────> (白色三角)

数据引脚:
  bool    -> 红色
  int32   -> 青色
  float   -> 绿色
  FString -> 粉色
  FVector -> 金色
  Object  -> 蓝色
  Struct  -> 深蓝色
```

## 核心节点类型

### UK2Node_CallFunction

蓝图中最常见的节点——函数调用：

```cpp
UCLASS()
class UK2Node_CallFunction : public UK2Node
{
    GENERATED_UCLASS_BODY()

    // 被调用的函数
    UPROPERTY()
    FMemberReference FunctionReference;

    // 是否为纯函数（没有执行引脚）
    UPROPERTY()
    bool bIsPureFunc;

    // 创建引脚（根据函数签名）
    virtual void AllocateDefaultPins() override;

    // 编译处理
    virtual FNodeHandlingFunctor* CreateNodeHandler(
        FKismetCompilerContext& CompilerContext) const override;
};
```

```
函数调用节点示意:

纯函数（无 Exec 引脚）:
  +--[GetActorLocation]--+
  | Target ○──        ──○ Return Value |
  +----------------------+

非纯函数（有 Exec 引脚）:
  +--[SetActorLocation]--+
  | ▷ Exec       Exec ▷  |
  | Target ○──            |
  | New Location ○──      |
  +----------------------+
```

### UK2Node_IfThenElse

分支节点：

```cpp
UCLASS()
class UK2Node_IfThenElse : public UK2Node
{
    GENERATED_UCLASS_BODY()

    virtual void AllocateDefaultPins() override
    {
        // Exec 输入
        CreatePin(EGPD_Input, UEdGraphSchema_K2::PC_Exec, TEXT("Execute"));
        // 条件输入
        CreatePin(EGPD_Input, UEdGraphSchema_K2::PC_Boolean, TEXT("Condition"));
        // True 输出
        CreatePin(EGPD_Output, UEdGraphSchema_K2::PC_Exec, TEXT("Then"));
        // False 输出
        CreatePin(EGPD_Output, UEdGraphSchema_K2::PC_Exec, TEXT("Else"));
    }
};
```

```
  ▷───+--[Branch]--+───▷ Then
       | Condition ○|
       +───────────+───▷ Else
```

### UK2Node_MacroInstance

宏实例节点——在编译时展开为底层节点：

```cpp
UCLASS()
class UK2Node_MacroInstance : public UK2Node
{
    GENERATED_UCLASS_BODY()

    // 引用的宏图表
    UPROPERTY()
    TObjectPtr<UEdGraph> MacroGraph;

    // 编译时展开宏
    virtual void ExpandNode(FKismetCompilerContext& CompilerContext,
                             UEdGraph* SourceGraph) override;
};
```

```
宏展开:
  编译前: [ForEachLoop 宏节点]
  编译后: [Branch] + [GetArrayItem] + [Increment] + [Goto] (底层节点组合)
```

### UK2Node_Event / UK2Node_CustomEvent

事件节点——图表的执行入口：

```cpp
UCLASS()
class UK2Node_Event : public UK2Node_FunctionEntry
{
    // 事件关联的委托签名
    UPROPERTY()
    FMemberReference EventReference;

    // 蓝图可重写事件
    UPROPERTY()
    TObjectPtr<UFunction> EventSignatureFunction;
};
```

## ExpandNode：节点展开

高级节点在编译时展开为基础操作：

```
ExpandNode 示例 - ForEachLoop:

展开前:
  [ForEachLoop] ──Array──> [Loop Body]

展开后:
  [GetArrayNum] ──> [Branch (Index < Num)]
       ▷ True  ──> [GetArrayItem(Index)]
                    ──> [Loop Body]
                    ──> [Increment Index]
                    ──> [Goto Branch]
       ▷ False ──> [Loop Complete]
```

## NodeHandler：编译处理器

每种节点类型对应一个编译处理器，负责将节点转换为 `FBlueprintCompiledStatement`：

```cpp
class FNodeHandlingFunctor
{
public:
    virtual void Compile(FKismetFunctionContext& Context,
                          UEdGraphNode* Node);

    // 生成一个 Statement
    FBlueprintCompiledStatement& GenerateSimpleStatement(
        FKismetFunctionContext& Context,
        UEdGraphNode& Node,
        EKismetCompiledStatementType Type);
};

// 示例：函数调用处理器
class FKCHandler_CallFunction : public FNodeHandlingFunctor
{
    virtual void Compile(FKismetFunctionContext& Context,
                          UEdGraphNode* Node) override
    {
        // 1. 获取函数引用
        // 2. 创建 KCST_CallFunction Statement
        // 3. 绑定参数引脚到 Statement 的 RHS
        // 4. 绑定返回值到 Statement 的 LHS
    }
};
```

## 引脚连接验证

```cpp
// EdGraphSchema_K2 负责验证引脚连接的合法性
class UEdGraphSchema_K2 : public UEdGraphSchema
{
public:
    // 检查两个引脚是否可以连接
    virtual const FPinConnectionResponse CanCreateConnection(
        const UEdGraphPin* A, const UEdGraphPin* B) const override;

    // 引脚类型兼容性检查
    virtual bool ArePinsCompatible(
        const UEdGraphPin* PinA, const UEdGraphPin* PinB,
        const UClass* CallingContext = nullptr,
        bool bIgnoreArray = false) const;

    // 自动类型转换
    virtual bool CreateAutomaticConversionNodeAndConnections(
        UEdGraphPin* PinA, UEdGraphPin* PinB) const;
};
```

### 连接规则

```
+--------------------+------------------------------------------+
| 规则               | 说明                                     |
+--------------------+------------------------------------------+
| 方向匹配           | Input 只能连 Output                      |
| 类型兼容           | 相同类型或存在隐式转换                   |
| 执行引脚对执行引脚 | Exec 只能连 Exec                         |
| 数据引脚对数据引脚 | 数据不能连 Exec                          |
| 无环检测           | 执行流不能形成无限循环                   |
| 单一执行源         | Exec 输入只能有一个连接                  |
| 多数据源           | 数据输出可以连接多个输入                 |
+--------------------+------------------------------------------+
```

## 小结

UK2Node 节点类型系统是蓝图可视化脚本的基石：

1. **UK2Node 基类**：定义了引脚分配、编译展开、可视化等核心接口
2. **UEdGraphPin**：类型化的连接点，支持执行流和多种数据类型
3. **丰富的内置节点**：CallFunction、IfThenElse、Event、MacroInstance 等数十种
4. **ExpandNode 机制**：高级节点在编译时展开为基础操作，保持图表简洁
5. **NodeHandler**：每种节点的编译处理器，负责生成中间表示（Statement）
6. **Schema 验证**：`UEdGraphSchema_K2` 确保引脚连接的类型安全性
