# 第3章 Core 模块

> **源码路径**：`Engine/Source/Runtime/Core/`

Core 模块是 UE5 最底层的基础设施，提供类型系统、容器、内存管理、多线程、数学库等核心功能。本章逐一深入分析各子系统的设计与实现。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 3.1 | [Chapter03-1-StringTypes.md](Chapter03-1-StringTypes.md) | 基础类型系统：FString、FName、FText |
| 3.2 | [Chapter03-2-Containers.md](Chapter03-2-Containers.md) | 容器：TArray、TMap、TSet、TSparseArray |
| 3.3 | [Chapter03-3-SmartPointers.md](Chapter03-3-SmartPointers.md) | 智能指针：TSharedPtr、TWeakPtr、TUniquePtr |
| 3.4 | [Chapter03-4-Delegates.md](Chapter03-4-Delegates.md) | 委托系统 |
| 3.5 | [Chapter03-5-MemoryAllocator.md](Chapter03-5-MemoryAllocator.md) | 内存分配器：FMalloc 层级结构 |
| 3.6 | [Chapter03-6-ModuleManager.md](Chapter03-6-ModuleManager.md) | 模块管理器：FModuleManager |
| 3.7 | [Chapter03-7-Logging.md](Chapter03-7-Logging.md) | 日志系统：UE_LOG、FOutputDevice |
| 3.8 | [Chapter03-8-Threading.md](Chapter03-8-Threading.md) | 多线程基础：FRunnable、FThread、FQueuedThreadPool |
| 3.9 | [Chapter03-9-AsyncTask.md](Chapter03-9-AsyncTask.md) | 异步任务框架：FAsyncTask |
| 3.10 | [Chapter03-10-TaskGraph.md](Chapter03-10-TaskGraph.md) | TaskGraph 并行调度系统 |
| 3.11 | [Chapter03-11-Math.md](Chapter03-11-Math.md) | 数学库 |
| 3.12 | [Chapter03-12-Serialization.md](Chapter03-12-Serialization.md) | 序列化：FArchive |
| 3.13 | [Chapter03-13-HAL.md](Chapter03-13-HAL.md) | 平台抽象层 (HAL) |
