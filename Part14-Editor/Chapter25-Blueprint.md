# 第25章 蓝图系统

> **源码路径**：`Engine/Source/Editor/BlueprintGraph/` & `Engine/Source/Editor/Kismet/`

蓝图系统是 UE5 的可视化脚本框架，通过节点图编译生成字节码在蓝图虚拟机中执行。本章从蓝图编译器流程出发，分析 K2Node 节点系统、编译上下文、调试支持和 Nativization 优化。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 25.1 | [Chapter25-1-Compiler.md](Chapter25-1-Compiler.md) | 蓝图编译器流程 |
| 25.2 | [Chapter25-2-K2Node.md](Chapter25-2-K2Node.md) | UK2Node 节点类型系统 |
| 25.3 | [Chapter25-3-CompilerContext.md](Chapter25-3-CompilerContext.md) | FKismetCompilerContext 编译上下文 |
| 25.4 | [Chapter25-4-Debugging.md](Chapter25-4-Debugging.md) | 蓝图调试 |
| 25.5 | [Chapter25-5-Nativization.md](Chapter25-5-Nativization.md) | 蓝图 Nativization |
