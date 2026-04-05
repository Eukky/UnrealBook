# 第26章 平台抽象层与渲染路径

> **源码路径**：`Engine/Source/Runtime/Core/Public/HAL/` & `Engine/Source/Runtime/Renderer/Private/`

本章深入分析 UE5 的平台抽象层（HAL）设计，涵盖各平台的 RHI 后端选择机制、移动端渲染管线的完整流程，以及主机平台的特殊优化策略。通过统一的抽象接口与平台特化实现，UE5 实现了跨 Windows、Linux、macOS、iOS、Android、PlayStation、Xbox、Nintendo Switch 等平台的高效渲染。

---

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 26.1 | [Chapter26-1-HAL.md](Chapter26-1-HAL.md) | FPlatformProcess / FPlatformMemory / FPlatformMisc |
| 26.2 | [Chapter26-2-RHI-Backend.md](Chapter26-2-RHI-Backend.md) | 各平台 RHI 后端选择 |
| 26.3 | [Chapter26-3-MobileRendering.md](Chapter26-3-MobileRendering.md) | 移动端渲染路径 |
| 26.4 | [Chapter26-4-Console.md](Chapter26-4-Console.md) | 主机平台特殊处理 |
