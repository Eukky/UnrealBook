# 第29章 性能优化要点

> **源码路径**：`Engine/Source/Runtime/`

性能优化是 UE5 项目开发中的关键环节，涉及线程模型、GC 调优、内存管理和 CPU/GPU Profiling 等多个维度。本章从渲染线程与游戏线程的并行模型出发，系统梳理各层面的性能优化策略与分析方法。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 29.1 | [Chapter29-1-ThreadModel.md](Chapter29-1-ThreadModel.md) | 渲染线程与游戏线程的并行模型 |
| 29.2 | [Chapter29-2-GCOptimization.md](Chapter29-2-GCOptimization.md) | GC 优化 |
| 29.3 | [Chapter29-3-MemoryOptimization.md](Chapter29-3-MemoryOptimization.md) | 内存优化 |
| 29.4 | [Chapter29-4-CPUProfiling.md](Chapter29-4-CPUProfiling.md) | CPU Profiling |
| 29.5 | [Chapter29-5-GPUProfiling.md](Chapter29-5-GPUProfiling.md) | GPU Profiling |
| 29.6 | [Chapter29-6-PC-Profiling.md](Chapter29-6-PC-Profiling.md) | PC 端 Profile 技巧与优化实践 |
| 29.7 | [Chapter29-7-Mobile-Profiling.md](Chapter29-7-Mobile-Profiling.md) | 移动端 Profile 技巧与优化实践 |
