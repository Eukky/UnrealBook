# 第4.9节 蓝图虚拟机

> **源码路径**：`Engine/Source/Runtime/CoreUObject/Private/UObject/ScriptCore.cpp`
> **辅助文件**：`Script.h`、`Stack.h`、`Class.h`

## 4.9.1 概述

蓝图 (Blueprint) 是 UE5 的可视化脚本系统。蓝图节点图在编译后会生成 **字节码 (Bytecode)**，由蓝图虚拟机 (Blueprint VM) 在运行时解释执行。蓝图VM是一个基于栈的解释器，其核心位于 CoreUObject 模块中。

## 4.9.2 蓝图编译到字节码

```
蓝图节点图 (Visual Graph)
       │
       ▼
 蓝图编译器 (FKismetCompilerContext)
       │
       ├── 语义分析
       ├── 中间表示 (IR) 生成
       ├── 字节码生成
       │
       ▼
 UFunction::Script (TArray<uint8>)
   蓝图字节码存储在UFunction的Script数组中
```

## 4.9.3 EExprToken 枚举：字节码操作码

```cpp
// Script.h
enum EExprToken : uint8
{
    // ========== 变量访问 ==========
    EX_LocalVariable            = 0x00,  // 局部变量引用
    EX_InstanceVariable         = 0x01,  // 实例成员变量
    EX_DefaultVariable          = 0x02,  // 默认值变量
    EX_LocalOutVariable         = 0x48,  // 局部Out参数

    // ========== 控制流 ==========
    EX_Return                   = 0x04,  // 函数返回
    EX_Jump                     = 0x06,  // 无条件跳转
    EX_JumpIfNot                = 0x07,  // 条件跳转（if-false）
    EX_Assert                   = 0x09,  // 断言
    EX_Nothing                  = 0x0B,  // 空操作 (NOP)
    EX_Let                      = 0x0F,  // 赋值
    EX_LetBool                  = 0x14,  // Bool赋值
    EX_LetObj                   = 0x16,  // UObject*赋值
    EX_EndOfScript              = 0x53,  // 脚本结束标记

    // ========== 常量 ==========
    EX_IntConst                 = 0x1D,  // int32常量
    EX_FloatConst               = 0x1E,  // float常量
    EX_StringConst              = 0x1F,  // 字符串常量
    EX_True                     = 0x27,  // true
    EX_False                    = 0x28,  // false
    EX_NoObject                 = 0x2A,  // nullptr
    EX_NameConst                = 0x3C,  // FName常量
    EX_TextConst                = 0x3D,  // FText常量
    EX_Int64Const               = 0x54,  // int64常量
    EX_DoubleConst              = 0x55,  // double常量

    // ========== 函数调用 ==========
    EX_Self                     = 0x17,  // Self引用
    EX_Context                  = 0x19,  // 上下文切换（OtherActor.Function）
    EX_VirtualFunction          = 0x1B,  // 虚函数调用（按名称）
    EX_FinalFunction            = 0x1C,  // 非虚函数调用（直接指针）
    EX_CallMath                 = 0x68,  // 数学/纯函数调用

    // ========== 数组/容器 ==========
    EX_ArrayConst               = 0x63,  // 数组常量
    EX_SetArray                 = 0x64,  // 设置数组
    EX_MapConst                 = 0x65,  // Map常量
    EX_SetConst                 = 0x66,  // Set常量

    // ========== 类型转换 ==========
    EX_DynamicCast              = 0x46,  // 动态类型转换
    EX_PrimitiveCast            = 0x38,  // 基本类型转换
    EX_ObjToInterfaceCast       = 0x50,  // 对象→接口转换
    EX_InterfaceToObjCast       = 0x4D,  // 接口→对象转换

    // ========== 其他 ==========
    EX_StructMemberContext      = 0x35,  // 结构体成员访问
    EX_LetDelegate              = 0x44,  // 委托赋值
    EX_LetMulticastDelegate     = 0x45,  // 多播委托赋值
    EX_ComputedJump             = 0x60,  // 计算跳转（Switch节点）
    EX_Breakpoint               = 0x5A,  // 调试断点
    EX_Tracepoint               = 0x5F,  // 追踪点
    EX_InstrumentationEvent     = 0x5D,  // 性能检测事件
};
```

## 4.9.4 FFrame：脚本执行栈帧

```cpp
// Stack.h
struct FFrame : public FOutputDevice
{
    /** 当前执行的函数 */
    UFunction* Node;

    /** 执行该函数的对象 */
    UObject* Object;

    /** 字节码指针（当前执行位置） */
    uint8* Code;

    /** 局部变量存储区（在栈上分配） */
    uint8* Locals;

    /** 最近的属性引用地址 */
    FProperty* MostRecentProperty;
    uint8* MostRecentPropertyAddress;

    /** 上一个栈帧（形成调用链） */
    FFrame* PreviousFrame;

    /** 流控制栈 (FlowStack) */
    TArray<uint8*> FlowStack;

    // 关键方法
    void Step(UObject* Context, RESULT_DECL);
    void StepExplicitProperty(void* Result, FProperty* Property);

    // 读取字节码的辅助方法
    int32 ReadInt();
    float ReadFloat();
    FName ReadName();
    UObject* ReadObject();
};
```

### 栈帧调用链

```
蓝图函数A调用蓝图函数B:

FFrame (函数B)
  ├── Node = UFunction_B
  ├── Object = TargetActor
  ├── Code = 函数B字节码当前位置
  ├── Locals = 函数B局部变量
  └── PreviousFrame ──→ FFrame (函数A)
                          ├── Node = UFunction_A
                          ├── Object = SelfActor
                          ├── Code = 函数A字节码（调用点之后）
                          └── PreviousFrame ──→ nullptr
```

## 4.9.5 ProcessEvent 调用链

`ProcessEvent` 是蓝图函数调用的入口：

```
UObject::ProcessEvent(UFunction* Function, void* Parms)
│
├── 1. 验证检查
│     ├── 函数是否属于该对象的类
│     ├── 对象是否有效（非PendingKill）
│     └── 检查执行权限
│
├── 2. 判断函数类型
│     ├── Native函数 (FUNC_Native)
│     │   └── 直接调用 Function->Func (C++函数指针)
│     │
│     └── 蓝图函数 (有Script字节码)
│         └── 进入蓝图VM执行
│
├── 3. 蓝图VM执行
│     ├── 分配栈帧
│     │   FFrame Stack(this, Function, ...);
│     │   Stack.Locals = (uint8*)FMemory_Alloca(Function->PropertiesSize);
│     │
│     ├── 复制输入参数到Locals
│     │   for (FProperty* Prop : 参数属性)
│     │       Prop->CopyCompleteValue(Stack.Locals + Prop->Offset, Parms + Prop->Offset);
│     │
│     ├── 执行字节码
│     │   ProcessLocalScriptFunction(Stack, RESULT_PARAM);
│     │
│     └── 复制输出参数回Parms
│
└── 4. 返回
```

## 4.9.6 ProcessLocalScriptFunction：主执行循环

```cpp
// ScriptCore.cpp (简化)
void UObject::ProcessLocalScriptFunction(FFrame& Stack, RESULT_DECL)
{
    // 主解释循环
    while (*Stack.Code != EX_Return)
    {
        // 读取操作码并分发
        Stack.Step(Stack.Object, RESULT_PARAM);
    }

    // 处理返回值
    Stack.Code++;  // 跳过 EX_Return
    Stack.Step(Stack.Object, RESULT_PARAM);  // 执行返回表达式
}
```

### Step 函数：操作码分发

```cpp
void FFrame::Step(UObject* Context, RESULT_DECL)
{
    // 读取当前操作码
    int32 ExprToken = *Code++;

    // 分发到对应处理函数
    // UE5 使用函数指针表实现快速分发
    (Context->*GNatives[ExprToken])(*this, RESULT_PARAM);
}
```

### GNatives 分发表

```cpp
// 全局原生函数分发表（256个条目，对应uint8范围）
FNativeFuncPtr GNatives[256];

// 注册示例
GNatives[EX_LocalVariable]   = &UObject::execLocalVariable;
GNatives[EX_Let]             = &UObject::execLet;
GNatives[EX_Jump]            = &UObject::execJump;
GNatives[EX_JumpIfNot]       = &UObject::execJumpIfNot;
GNatives[EX_FinalFunction]   = &UObject::execFinalFunction;
GNatives[EX_VirtualFunction] = &UObject::execVirtualFunction;
GNatives[EX_IntConst]        = &UObject::execIntConst;
// ...
```

## 4.9.7 典型操作码执行示例

### 赋值操作 (EX_Let)

```cpp
void UObject::execLet(FFrame& Stack, RESULT_DECL)
{
    // 读取目标属性
    Stack.MostRecentProperty = nullptr;
    Stack.Step(Stack.Object, nullptr);  // 获取左值地址
    FProperty* LocalProp = Stack.MostRecentProperty;
    uint8* LocalAddr = Stack.MostRecentPropertyAddress;

    // 计算右值
    Stack.Step(Stack.Object, LocalAddr);  // 将结果写入左值
}
```

### 条件跳转 (EX_JumpIfNot)

```cpp
void UObject::execJumpIfNot(FFrame& Stack, RESULT_DECL)
{
    // 读取跳转目标偏移量
    CodeSkipSizeType Offset = Stack.ReadCodeSkipCount();

    // 计算条件表达式
    bool Value = false;
    Stack.Step(Stack.Object, &Value);

    // 如果条件为false，跳转
    if (!Value)
    {
        Stack.Code = &Stack.Node->Script[Offset];
    }
}
```

### 函数调用 (EX_FinalFunction)

```cpp
void UObject::execFinalFunction(FFrame& Stack, RESULT_DECL)
{
    // 读取目标函数指针
    UFunction* Function = (UFunction*)Stack.ReadObject();

    // 调用函数
    Stack.Object->CallFunction(Stack, RESULT_PARAM, Function);
}
```

## 4.9.8 Native 函数调用路径

C++ 中用 `UFUNCTION(BlueprintCallable)` 标记的函数会生成 Native 包装：

```cpp
// 用户代码
UFUNCTION(BlueprintCallable)
void AMyActor::Heal(int32 Amount)
{
    Health += Amount;
}

// UHT生成的exec函数
DEFINE_FUNCTION(AMyActor::execHeal)
{
    // 从蓝图栈中读取参数
    P_GET_PROPERTY(FIntProperty, Z_Param_Amount);
    P_FINISH;  // 标记参数读取完毕

    // 调用实际C++函数
    P_THIS->Heal(Z_Param_Amount);
}

// P_GET_PROPERTY 宏展开（简化）
#define P_GET_PROPERTY(PropType, ParamName) \
    PropType::TCppType ParamName; \
    Stack.StepCompiledIn<PropType>(&ParamName);
```

### 调用路径对比

```
蓝图调用蓝图函数:
  ProcessEvent → FFrame::Step → 字节码解释执行

蓝图调用C++函数:
  ProcessEvent → FFrame::Step → EX_FinalFunction
    → UFunction::Func (exec包装函数)
      → 实际C++函数

C++调用蓝图函数:
  UObject::ProcessEvent(BlueprintFunc, Params)
    → FFrame 解释执行蓝图字节码

C++调用C++函数:
  直接函数调用（不经过VM）
```

## 4.9.9 蓝图调试支持

```cpp
// EX_Breakpoint 操作码
void UObject::execBreakpoint(FFrame& Stack, RESULT_DECL)
{
    // 检查是否有调试器连接
    if (GIsEditor && FKismetDebugUtilities::IsSingleStepping())
    {
        // 暂停执行，通知编辑器
        FKismetDebugUtilities::RequestBreakpointHit(
            Stack.Object, Stack.Node, Stack.Code - 1);
    }
    // 调试断点不产生值，继续执行下一条指令
}

// EX_Tracepoint 操作码
void UObject::execTracepoint(FFrame& Stack, RESULT_DECL)
{
    // 记录执行路径（用于蓝图调试中的"执行线"高亮）
    FKismetDebugUtilities::NotifyTracepoint(
        Stack.Object, Stack.Node, Stack.Code - 1);
}
```

## 4.9.10 字节码示例分析

以一个简单的蓝图函数为例：

```
// 蓝图逻辑：if (Health > 0) { Heal(10); }

字节码（伪代码）:
  [00] EX_InstanceVariable    Health         // 读取 Health
  [05] EX_IntConst            0              // 常量 0
  [0A] EX_CallMath            GreaterThan    // Health > 0
  [10] EX_JumpIfNot           Offset=0x20    // 条件跳转
  [15] EX_Self                               // this 引用
  [16] EX_FinalFunction       &Heal          // 调用 Heal
  [1B] EX_IntConst            10             // 参数 10
  [20] EX_EndOfScript                        // 函数结束

执行流:
  Health=50 → GreaterThan(50,0)=true → 不跳转 → Heal(10) → 结束
  Health=0  → GreaterThan(0,0)=false → 跳转到0x20 → 结束
```

## 4.9.11 性能考量

```
蓝图VM vs C++原生代码:
┌─────────────────────────────────────────────────────┐
│ 操作               │ C++原生    │ 蓝图VM      │ 比率 │
├────────────────────┼───────────┼────────────┼──────┤
│ 整数加法            │  ~1ns     │  ~50ns     │ ~50x │
│ 函数调用            │  ~2ns     │  ~200ns    │ ~100x│
│ 属性访问            │  ~1ns     │  ~80ns     │ ~80x │
│ 虚函数调用          │  ~3ns     │  ~300ns    │ ~100x│
└─────────────────────────────────────────────────────┘

优化策略:
- 性能关键路径用 C++ 实现（UFUNCTION(BlueprintCallable)）
- 游戏逻辑用蓝图，底层系统用 C++
- Nativize Blueprint: 蓝图编译为C++（UE4功能，UE5中改进）
```

## 4.9.12 小结

蓝图虚拟机是一个基于栈的字节码解释器。蓝图节点图编译为 `EExprToken` 操作码序列，存储在 `UFunction::Script` 中。`ProcessEvent` 是入口，`FFrame` 维护执行状态，`GNatives` 分发表实现操作码到处理函数的映射。Native 函数通过 `exec` 包装函数与蓝图 VM 衔接。理解这一机制有助于优化蓝图与 C++ 的交互、调试蓝图执行问题。
