# 第17章 Niagara 粒子系统

> **源码路径**：`Engine/Plugins/FX/Niagara/`

Niagara 是 UE5 的新一代粒子系统，采用 System-Emitter-Module-Script 的分层架构，支持数据接口、GPU 模拟和流体模拟等高级特性。本章从架构设计出发，逐层分析 Niagara 的数据流、参数绑定和渲染集成。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 17.1 | [Chapter17-1-NiagaraArchitecture.md](Chapter17-1-NiagaraArchitecture.md) | Niagara 架构：System → Emitter → Module → Script |
| 17.2 | [Chapter17-2-DataInterface.md](Chapter17-2-DataInterface.md) | 数据接口 (NiagaraDataInterface) |
| 17.3 | [Chapter17-3-Parameters.md](Chapter17-3-Parameters.md) | 参数与绑定系统 |
| 17.4 | [Chapter17-4-GPUSimulation.md](Chapter17-4-GPUSimulation.md) | GPU 模拟与 GPU 粒子 |
| 17.5 | [Chapter17-5-RenderIntegration.md](Chapter17-5-RenderIntegration.md) | 与渲染管线的集成 |
| 17.6 | [Chapter17-6-NiagaraFluids.md](Chapter17-6-NiagaraFluids.md) | Niagara Fluids（流体模拟） |
