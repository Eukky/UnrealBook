# 第26章 平台抽象层与渲染路径

> **源码路径**：`Engine/Source/Runtime/Core/Public/HAL/` & `Engine/Source/Runtime/Renderer/Private/`

本章深入分析 UE5 的平台抽象层（HAL）设计，涵盖各平台的 RHI 后端选择机制、移动端渲染管线的完整流程，以及主机平台的特殊优化策略。通过统一的抽象接口与平台特化实现，UE5 实现了跨 Windows、Linux、macOS、iOS、Android、PlayStation、Xbox、Nintendo Switch 等平台的高效渲染。

---

## 章节目录

- [26.1 FPlatformProcess / FPlatformMemory / FPlatformMisc](Chapter26-1-HAL.md)
  HAL 平台抽象层核心接口：进程管理、内存管理、杂项功能、文件系统、时间、数学、原子操作，以及条件编译的平台特化实现模式。

- [26.2 各平台 RHI 后端选择](Chapter26-2-RHI-Backend.md)
  各平台默认与可选 RHI 后端映射表、运行时 RHI 动态创建机制、Feature Level（ES3_1 / SM5 / SM6）定义。

- [26.3 移动端渲染路径](Chapter26-3-MobileRendering.md)
  移动端渲染架构全面解析：FMobileSceneRenderer、前向渲染与延迟渲染管线、GBuffer 布局、Subpass 架构、光照策略、半透明渲染、后处理链、移动端特有优化（TBDR / Memoryless RT / 简化 GGX / HDR-LDR），以及不支持特性与关键 CVar。

- [26.4 主机平台特殊处理](Chapter26-4-Console.md)
  PlayStation（AGC/GNM）、Xbox（定制 D3D12）、Nintendo Switch（NVN/Vulkan）的专属优化，跨平台 Shader 交叉编译工具链，Variable Rate Shading（VRS）。
