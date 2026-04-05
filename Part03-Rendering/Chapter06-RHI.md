# 第6章 RHI 模块

> **源码路径**：`Engine/Source/Runtime/RHI/`

RHI（Render Hardware Interface）是 UE5 对底层图形 API 的统一抽象层，屏蔽 D3D11/D3D12/Vulkan/Metal/OpenGL 的差异。本章分析 RHI 的设计理念、各平台实现、命令提交、GPU 资源管理和 Shader 编译管线。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 6.1 | [Chapter06-1-RHI-Design.md](Chapter06-1-RHI-Design.md) | RHI 抽象层设计 |
| 6.2 | [Chapter06-2-RHI-Platforms.md](Chapter06-2-RHI-Platforms.md) | 各平台实现：D3D11、D3D12、Vulkan、Metal、OpenGL |
| 6.3 | [Chapter06-3-CommandList.md](Chapter06-3-CommandList.md) | FRHICommandList 与渲染命令提交 |
| 6.4 | [Chapter06-4-GPUResources.md](Chapter06-4-GPUResources.md) | GPU 资源管理 |
| 6.5 | [Chapter06-5-ShaderCompilation.md](Chapter06-5-ShaderCompilation.md) | Shader 编译管线 |
| 6.6 | [Chapter06-6-PSO.md](Chapter06-6-PSO.md) | Pipeline State Object (PSO) 缓存 |
