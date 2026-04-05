# 第25.5节 蓝图 Nativization

## 源码位置

```
Engine/Source/Editor/BlueprintNativeCodeGen/  (UE4 遗留)
Engine/Source/Developer/BlueprintNativeCodeGen/
Engine/Source/Editor/KismetCompiler/Private/KismetCompilerVMBackend.cpp
```

## 概述

蓝图 Nativization 是将蓝图编译为原生 C++ 代码的技术，旨在消除蓝图虚拟机（VM）的运行时解释开销。然而，从 UE5 开始，Epic 已将 Nativization 标记为废弃（Deprecated），不再推荐使用。本节分析其原理、局限性以及 UE5 中的替代方案。

## Nativization 的历史背景

```
UE4 时代:
  蓝图 → VM 字节码 → 解释执行 (有运行时开销)
  ↓
  Nativization 方案:
  蓝图 → 中间表示 → 生成 C++ 代码 → 编译为原生机器码

UE5 时代:
  Nativization 已废弃
  替代方案: 蓝图 VM 持续优化 + 手动 C++ 迁移
```

## C++ 代码生成流程

### 整体流程

```
UBlueprint
  └── UEdGraph[] (蓝图图表)
        └── UK2Node[] (节点)
              |
              v
        FKismetCompilerContext (编译上下文)
              |
              v
        FBlueprintCompiledStatement[] (中间表示)
              |
              v
        [标准路径]              [Nativization 路径]
        VM ByteCode              C++ Source Code
        (TArray<uint8>)          (.h + .cpp 文件)
              |                        |
              v                        v
        UFunction::Script         原生编译 (.dll/.so)
        (解释执行)                 (直接执行)
```

### 生成的 C++ 代码结构

```cpp
// 蓝图 Nativization 生成的代码示例
// (简化展示)

// MyBlueprint_Nativized.h
UCLASS(Blueprintable)
class UMyBlueprint_C : public AActor
{
    GENERATED_BODY()
public:
    UPROPERTY()
    float Health;

    UPROPERTY()
    float MaxHealth;

    UFUNCTION()
    void ReceiveBeginPlay();

    UFUNCTION()
    void OnDamage(float DamageAmount);
};

// MyBlueprint_Nativized.cpp
void UMyBlueprint_C::ReceiveBeginPlay()
{
    // 对应蓝图 Event BeginPlay 节点图
    Health = MaxHealth;
    UKismetSystemLibrary::PrintString(
        this, TEXT("Game Started"), true, true,
        FLinearColor::Green, 2.0f);
}

void UMyBlueprint_C::OnDamage(float DamageAmount)
{
    // 对应蓝图 OnDamage 事件
    Health = Health - DamageAmount;
    if (Health <= 0.0f)
    {
        Health = 0.0f;
        // 调用 Die 函数...
    }
}
```

## FNativizationSummary

记录 Nativization 的结果摘要：

```cpp
struct FNativizationSummary
{
    // 成功转换的蓝图列表
    TArray<FSoftObjectPath> ConvertedBlueprints;

    // 未能转换的蓝图和原因
    TMap<FSoftObjectPath, FString> UnconvertedBlueprints;

    // 生成的 C++ 文件列表
    TArray<FString> GeneratedFiles;

    // 统计信息
    int32 TotalBlueprints;
    int32 SuccessfulConversions;
    int32 FailedConversions;
    float EstimatedSpeedup;
};
```

## Nativization 的优势

### 1. 性能提升

```
蓝图 VM 解释执行:
  每条指令: 解码 → 分派 → 执行
  函数调用: 查找 UFunction → 参数序列化 → VM 调用

原生 C++ 执行:
  直接机器码执行
  编译器优化 (内联, 常量折叠, 循环展开)

典型性能对比:
  +-------------------+--------+-----------+
  | 操作              | 蓝图VM | Nativized |
  +-------------------+--------+-----------+
  | 简单数学运算      | 1x     | 5-10x     |
  | 函数调用          | 1x     | 2-3x      |
  | 属性访问          | 1x     | 3-5x      |
  | 循环              | 1x     | 10-20x    |
  +-------------------+--------+-----------+
  注: 实际提升取决于蓝图复杂度
```

### 2. 包体优化

Nativized 的代码不需要包含蓝图字节码，可以减小打包体积。

### 3. 代码保护

生成的 C++ 编译为原生代码后，比蓝图字节码更难反向工程。

## Nativization 的限制

### 1. 不支持的功能

```
不支持 Nativization 的蓝图功能:
  ├── 蓝图接口的复杂调用
  ├── 某些动态委托用法
  ├── 部分 Latent Action
  ├── 依赖于蓝图 VM 特性的宏
  ├── 使用了特定反射特性的代码
  └── 跨模块的某些蓝图引用
```

### 2. 调试困难

```
Nativized 代码的调试挑战:
  - 生成的 C++ 代码可读性差
  - 变量名使用内部标识符
  - 堆栈跟踪难以映射回蓝图节点
  - 断点设置在生成代码上，而非蓝图图表
```

### 3. 编译时间增加

```
Nativization 增加的工作:
  蓝图编译 -> C++ 代码生成 -> C++ 编译 -> 链接

  对于大型项目，可能增加数十分钟的编译时间
```

### 4. 维护负担

```
每次蓝图修改:
  1. 修改蓝图
  2. 重新生成 C++ 代码
  3. 重新编译 C++ 代码
  4. 测试 Nativized 版本是否行为一致

  这大大增加了迭代周期
```

## UE5 中的状态：已废弃

### 废弃原因

1. **VM 持续优化**：UE5 的蓝图 VM 经过大量优化，性能差距缩小
2. **维护成本高**：Nativization 代码生成器需要跟进每个引擎版本的变化
3. **覆盖率不完整**：并非所有蓝图功能都能被 Nativize
4. **开发工作流影响**：增加编译时间，降低迭代效率
5. **替代方案成熟**：性能关键路径建议直接使用 C++

### 替代方案

```
UE5 推荐的性能优化策略:

1. 混合开发模式:
   └── 原型阶段使用蓝图
       性能关键路径迁移到 C++
       使用 BlueprintImplementableEvent 保持蓝图可扩展性

2. 蓝图 VM 优化:
   └── UE5 持续优化 VM 解释器性能
       减少蓝图与原生代码的性能差距

3. C++ 与蓝图混合:
   └── C++ 基类实现核心逻辑
       蓝图子类实现配置和扩展
       关键计算使用 BlueprintCallable C++ 函数

4. Verse 语言 (未来方向):
   └── Epic 开发的新脚本语言
       原生编译性能
       比蓝图更适合复杂逻辑
```

## 蓝图性能最佳实践（替代 Nativization）

```
1. 避免蓝图 Tick:
   ├── 使用 Timer 替代 Tick
   └── 使用事件驱动替代轮询

2. 减少蓝图节点数:
   ├── 复杂计算移入 C++ 函数
   └── 使用 BlueprintCallable 暴露

3. 优化蓝图间调用:
   ├── 减少 Interface 调用
   └── 缓存引用避免重复 Cast

4. 数据结构优化:
   ├── 避免蓝图中的大数组操作
   └── 使用 C++ 实现批量操作

5. 性能分析:
   ├── Unreal Insights 分析蓝图执行
   ├── stat ScriptTime 查看脚本开销
   └── 识别热点并迁移到 C++
```

## 蓝图到 C++ 迁移策略

```
渐进式迁移:

Phase 1: 保持蓝图架构
  class AMyCharacter : public ACharacter  (C++)
  └── BP_MyCharacter (蓝图子类，所有逻辑在蓝图中)

Phase 2: 提取热点函数
  class AMyCharacter : public ACharacter  (C++)
  {
      UFUNCTION(BlueprintCallable)
      float CalculateDamage(...);  // 从蓝图迁移到 C++

      UFUNCTION(BlueprintImplementableEvent)
      void OnDamageCalculated();   // 蓝图仍可扩展
  };

Phase 3: 核心逻辑 C++ 化
  class AMyCharacter : public ACharacter  (C++)
  {
      // 大部分逻辑在 C++ 中
      // 蓝图仅用于配置和事件响应
  };
```

## 小结

蓝图 Nativization 作为一项性能优化技术经历了完整的生命周期：

1. **原理**：将蓝图中间表示转换为 C++ 源码，编译为原生机器码
2. **优势**：5-20 倍的计算性能提升，包体优化，代码保护
3. **限制**：功能覆盖不完整，调试困难，编译时间增加，维护成本高
4. **UE5 状态**：已废弃，不再推荐使用
5. **替代方案**：蓝图 VM 持续优化 + C++ 混合开发模式 + 渐进式迁移策略
6. **未来方向**：Epic 的 Verse 语言有望在脚本易用性和原生性能之间取得更好的平衡
