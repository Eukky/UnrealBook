# 第7章 RenderCore 模块

> **源码路径**：`Engine/Source/Runtime/RenderCore/`

RenderCore 模块提供渲染线程与游戏线程之间的通信机制，以及 Render Dependency Graph (RDG)、全局 Shader 和 Uniform Buffer 等渲染基础设施。本章分析渲染线程模型、帧同步和 RDG 的设计与实现。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 7.1 | [Chapter07-1-RenderThread.md](Chapter07-1-RenderThread.md) | 渲染线程与游戏线程通信模型 |
| 7.2 | [Chapter07-2-FrameSync.md](Chapter07-2-FrameSync.md) | FRenderCommandFence 与帧同步 |
| 7.3 | [Chapter07-3-RDG.md](Chapter07-3-RDG.md) | FRDGBuilder：Render Dependency Graph (RDG) |
| 7.4 | [Chapter07-4-GlobalShaders.md](Chapter07-4-GlobalShaders.md) | 全局 Shader 类型与 Shader Permutation |
| 7.5 | [Chapter07-5-UniformBuffer.md](Chapter07-5-UniformBuffer.md) | Uniform Buffer 声明宏与自动绑定 |
