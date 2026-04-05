# 第25.1节 蓝图编译器流程

## 源码位置

```
Engine/Source/Editor/KismetCompiler/Public/KismetCompiler.h
Engine/Source/Editor/KismetCompiler/Private/KismetCompiler.cpp
Engine/Source/Editor/KismetCompiler/Private/KismetCompilerVMBackend.cpp
Engine/Source/Editor/Kismet/Public/BlueprintCompilationManager.h
Engine/Source/Editor/BlueprintGraph/Classes/EdGraphSchema_K2.h
```

## 概述

蓝图编译器是 UE5 中将可视化节点图转换为可执行字节码的核心系统。编译过程分为多个阶段：从蓝图图表中提取节点图、生成中间表示（FBlueprintCompiledStatement）、最终生成 VM 字节码。整个流程由 `FKismetCompilerContext` 协调管理。

## 编译总览

```
UBlueprint (蓝图资产)
  └── UEdGraph[] (节点图)
        └── UK2Node[] (蓝图节点)
              └── UEdGraphPin[] (引脚)

              编译流程
              ========

  [Phase 1] Skeleton Compile (骨架编译)
        └── 生成 Skeleton Class (仅函数签名)

  [Phase 2] Full Compile (完整编译)
        ├── 节点展开 (ExpandNode)
        ├── 生成 FKismetFunctionContext[]
        ├── 节点 -> FBlueprintCompiledStatement (中间表示)
        └── FBlueprintCompiledStatement -> Bytecode (字节码)

  [Phase 3] Link & Finalize
        └── 绑定字节码到 UFunction
              └── 生成最终 UClass
```

## 编译阶段详解

### Phase 1: Skeleton Compile（骨架编译）

骨架编译生成一个仅包含函数签名和变量声明的 UClass，不包含函数体实现：

```
输入: UBlueprint
输出: Skeleton UClass

目的:
  - 允许其他蓝图引用此蓝图的函数和变量
  - 解决循环依赖问题
  - 快速提供类型信息

内容:
  class USkelClass : public UParentClass
  {
      // 变量声明（有类型，无初始值）
      UPROPERTY() float Health;
      UPROPERTY() int32 Score;

      // 函数声明（有签名，无实现）
      UFUNCTION() void OnDamage(float Amount);
      UFUNCTION() void CalculateScore();
  };
```

### Phase 2: Full Compile（完整编译）

完整编译将节点图转换为可执行的字节码：

```
Step 1: CreateFunctionList()
  └── 为每个事件图和自定义函数创建 FKismetFunctionContext

Step 2: ExpandNodes()
  └── 对每个 UK2Node 调用 ExpandNode()
        └── 宏节点展开为基础节点
        └── 高级节点分解为低级操作

Step 3: ProcessFunctionGraph()
  ├── CreateLocalsAndParameters()     // 创建局部变量和参数
  ├── RegisterNets()                  // 注册所有数据流
  ├── PruneIsolatedNodes()           // 剪除未连接的节点
  ├── ValidateNodes()                 // 验证节点有效性
  └── CreateExecutionSchedule()       // 创建执行顺序

Step 4: CompileFunction()
  ├── GenerateStatements()            // 节点 -> FBlueprintCompiledStatement
  └── GenerateCodeForStatement()      // Statement -> Bytecode

Step 5: FinishCompilingFunction()
  └── 绑定字节码到 UFunction
```

### Phase 3: ByteCode Generation（字节码生成）

```
FBlueprintCompiledStatement (中间表示)
  |
  v
FKismetCompilerVMBackend::GenerateCodeForStatement()
  |
  v
TArray<uint8> Script (字节码)
  |
  v
绑定到 UFunction::Script
```

## 节点到字节码的转换示例

### 简单函数调用

```
蓝图节点:
  [Event BeginPlay] --> [Print String "Hello"]

中间表示:
  Statement 0: KCST_CallFunction(UKismetSystemLibrary::PrintString)
    RHS[0]: "Hello" (字面量)

字节码:
  EX_CallFunction    // 调用函数指令
  UFunction* ptr     // 指向 PrintString
  EX_StringConst     // 字符串常量
  "Hello\0"          // 字符串数据
  EX_EndFunctionParms
```

### If-Then-Else 分支

```
蓝图节点:
  [Branch] --True--> [Node A]
           --False-> [Node B]

中间表示:
  Statement 0: KCST_GotoIfNot(Label_False)
    Condition: 条件表达式
  Statement 1: [Node A 的 Statements]
  Statement 2: KCST_UnconditionalGoto(Label_End)
  Label_False:
  Statement 3: [Node B 的 Statements]
  Label_End:

字节码:
  EX_JumpIfNot       // 条件跳转
  <code offset>      // 跳转目标
  [条件表达式字节码]
  [Node A 字节码]
  EX_Jump            // 无条件跳转
  <code offset>
  [Node B 字节码]
```

## 编译阶段枚举

```cpp
enum class EKismetCompileType : uint8
{
    SkeletonOnly,    // 仅骨架编译
    Full,            // 完整编译
    BytecodeOnly,    // 仅字节码（已有中间表示时）
    CppBackend       // C++ 后端（Nativization）
};
```

## FBlueprintCompiledStatement：中间表示

```cpp
struct FBlueprintCompiledStatement
{
    // 语句类型
    EKismetCompiledStatementType Type;

    // 左值（赋值目标）
    FBPTerminal* LHS;

    // 右值列表（参数/操作数）
    TArray<FBPTerminal*> RHS;

    // 跳转目标（用于分支/循环）
    FBlueprintCompiledStatement* TargetLabel;

    // 关联的节点（用于调试）
    UEdGraphNode* SourceNode;
};
```

### 语句类型

```cpp
enum EKismetCompiledStatementType
{
    KCST_Nop,                      // 空操作
    KCST_CallFunction,             // 调用函数
    KCST_Assignment,               // 赋值
    KCST_CompileError,             // 编译错误
    KCST_UnconditionalGoto,        // 无条件跳转
    KCST_PushState,                // 压入状态
    KCST_GotoIfNot,                // 条件跳转（非）
    KCST_Return,                   // 返回
    KCST_EndOfThread,              // 线程结束
    KCST_Comment,                  // 注释
    KCST_ComputedGoto,             // 计算跳转
    KCST_EndOfThreadIfNot,         // 条件线程结束
    KCST_CastObjToInterface,       // 接口转换
    KCST_DynamicCast,              // 动态转换
    KCST_ObjectToBool,             // 对象转布尔
    KCST_AddMulticastDelegate,     // 添加多播委托
    KCST_ClearMulticastDelegate,   // 清除多播委托
    KCST_WireTraceSite,            // 调试追踪点
    KCST_BindDelegate,             // 绑定委托
    KCST_RemoveMulticastDelegate,  // 移除多播委托
    KCST_CallDelegate,             // 调用委托
    KCST_CreateArray,              // 创建数组
    KCST_CrossInterfaceCast,       // 跨接口转换
    KCST_MetaCast,                 // 元类转换
    KCST_ArrayGetByRef,            // 数组引用获取
    KCST_GotoReturn,               // 跳转到返回
    KCST_GotoReturnIfNot,          // 条件跳转到返回
    KCST_SwitchValue,              // Switch 值
    KCST_InstrumentedEvent,        // 仪表化事件
};
```

## FBPTerminal：操作数

```cpp
struct FBPTerminal
{
    // 终端类型
    ETerminalSpecification Type;

    // 关联的属性（变量/参数）
    FProperty* AssociatedVarProperty;

    // 字面量值
    FString StringLiteral;
    int32 IntLiteral;
    float FloatLiteral;
    bool BoolLiteral;

    // 对象引用
    UObject* ObjectLiteral;

    // 关联的 Pin
    UEdGraphPin* SourcePin;
};
```

## BlueprintCompilationManager

`FBlueprintCompilationManager` 管理蓝图的批量编译和依赖解析：

```cpp
class FBlueprintCompilationManager
{
public:
    // 批量编译蓝图（处理依赖关系）
    static void CompileSynchronously(const FBPCompileRequest& Request);

    // 刷新所有待编译的蓝图
    static void FlushCompilationQueue(
        TArray<UBlueprint*>* BlueprintsCompiled = nullptr);

    // 标记蓝图需要编译
    static void NotifyBlueprintLoaded(UBlueprint* Blueprint);
};
```

### 依赖编译顺序

```
Blueprint A (依赖 B, C)
Blueprint B (依赖 C)
Blueprint C (无依赖)

编译顺序:
  1. Skeleton: C -> B -> A    (先编译被依赖的)
  2. Full:    C -> B -> A    (相同顺序)
  3. Link:    C -> B -> A    (绑定字节码)
```

## 编译结果存储

```
编译完成后:
  UBlueprint
    └── GeneratedClass (UBlueprintGeneratedClass)
          ├── Functions[] (UFunction)
          │     └── Script (TArray<uint8>) -- 字节码
          ├── Properties[] (FProperty)     -- 变量
          ├── DefaultObject (CDO)          -- 默认值
          └── Super (父类)
```

## 小结

蓝图编译器实现了从可视化图表到可执行字节码的完整转换：

1. **三阶段编译**：Skeleton（骨架）-> Full（完整）-> ByteCode（字节码），解决循环依赖
2. **节点展开**：高级节点（宏、自定义节点）在编译时展开为基础操作
3. **中间表示**：`FBlueprintCompiledStatement` 作为节点图与字节码之间的桥梁
4. **字节码生成**：VM 后端将中间表示转换为 UE5 虚拟机可执行的字节码
5. **依赖管理**：`FBlueprintCompilationManager` 按依赖关系确定编译顺序
