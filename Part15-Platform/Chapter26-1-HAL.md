# 第26.1节 FPlatformProcess / FPlatformMemory / FPlatformMisc

> **源码路径**：`Engine/Source/Runtime/Core/Public/HAL/`

---

### 26.1.1 平台抽象层概述

UE5 通过 HAL（Hardware Abstraction Layer）提供统一的平台接口，核心位于 `Runtime/Core/Public/HAL/`：

| 类 | 文件 | 职责 |
|----|------|------|
| `FPlatformProcess` | `PlatformProcess.h` | 进程管理：启动/终止进程、DLL 加载、信号量、事件 |
| `FPlatformMemory` | `PlatformMemory.h` | 内存管理：物理/虚拟内存统计、大页分配、OOM 处理 |
| `FPlatformMisc` | `PlatformMisc.h` | 杂项：GUID 生成、环境变量、平台信息查询 |
| `FPlatformFileManager` | `PlatformFileManager.h` | 文件系统：路径解析、目录遍历、文件读写 |
| `FPlatformTime` | `PlatformTime.h` | 时间：高精度计时器、Cycle 计数 |
| `FPlatformMath` | `PlatformMath.h` | 数学：平台特定 SIMD 优化、快速三角函数 |
| `FPlatformAtomics` | `PlatformAtomics.h` | 原子操作：CAS、原子加减、内存屏障 |

### 26.1.2 平台实现模式

每个平台在对应的 `Platform/XXX/` 目录下提供特化实现：

```
Core/Public/HAL/
├── Platform.h                    // 平台检测宏定义
├── PlatformProcess.h             // 通用接口
├── PlatformMemory.h
├── ...
│
Core/Private/
├── Windows/WindowsPlatformProcess.cpp
├── Linux/LinuxPlatformProcess.cpp
├── Mac/MacPlatformProcess.cpp
├── Android/AndroidPlatformProcess.cpp
├── IOS/IOSPlatformProcess.cpp
└── ...
```

**条件编译模式**：

```cpp
// FPlatformProcess 选择机制
#if PLATFORM_WINDOWS
    typedef FWindowsPlatformProcess FPlatformProcess;
#elif PLATFORM_LINUX
    typedef FLinuxPlatformProcess FPlatformProcess;
#elif PLATFORM_ANDROID
    typedef FAndroidPlatformProcess FPlatformProcess;
// ...
#endif
```
