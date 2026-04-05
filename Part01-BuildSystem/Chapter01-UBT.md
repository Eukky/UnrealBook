# 第1章 UnrealBuildTool (UBT)

> **源码路径**：`Engine/Source/Programs/UnrealBuildTool/`

UBT（Unreal Build Tool）是 UE5 的核心构建工具，负责管理 C++ 项目的编译、链接和模块依赖。本章从 UBT 的工作流程出发，深入分析模块机制、平台编译链和增量编译系统。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 1.1 | [Chapter01-1-UBT-Workflow.md](Chapter01-1-UBT-Workflow.md) | UBT 的职责与工作流程 |
| 1.2 | [Chapter01-2-BuildCS-TargetCS.md](Chapter01-2-BuildCS-TargetCS.md) | .Build.cs 与 .Target.cs 文件解析 |
| 1.3 | [Chapter01-3-Module-Dependency.md](Chapter01-3-Module-Dependency.md) | 模块机制与依赖管理 |
| 1.4 | [Chapter01-4-PlatformToolchain.md](Chapter01-4-PlatformToolchain.md) | 平台编译链抽象 |
| 1.5 | [Chapter01-5-IncrementalBuild.md](Chapter01-5-IncrementalBuild.md) | 增量编译与 ActionGraph |
