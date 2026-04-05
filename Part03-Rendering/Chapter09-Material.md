# 第9章 材质系统

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Materials/`

材质系统是 UE5 渲染管线的重要组成部分，提供从材质资产到 GPU Shader 的完整编译和管理流程。本章分析材质类层级、材质编译、ShaderMap 管理、参数集合以及 PBR Shading Model 的实现。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 9.1 | [Chapter09-1-MaterialHierarchy.md](Chapter09-1-MaterialHierarchy.md) | UMaterial / UMaterialInstance / UMaterialInterface 层级 |
| 9.2 | [Chapter09-2-MaterialCompilation.md](Chapter09-2-MaterialCompilation.md) | 材质表达式节点图与编译流程 |
| 9.3 | [Chapter09-3-ShaderMap.md](Chapter09-3-ShaderMap.md) | FMaterialShaderMap 与 Shader 排列组合 |
| 9.4 | [Chapter09-4-MaterialParameterCollection.md](Chapter09-4-MaterialParameterCollection.md) | 材质参数集合 (MaterialParameterCollection) |
| 9.5 | [Chapter09-5-PBR-ShadingModel.md](Chapter09-5-PBR-ShadingModel.md) | 基于物理的渲染 (PBR) Shading Model 解析 |
