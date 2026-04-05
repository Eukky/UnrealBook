# 第18章 Landscape 系统

> **源码路径**：`Engine/Source/Runtime/Landscape/`

Landscape 系统是 UE5 的大规模地形解决方案，提供高度图管理、LOD 分级、地形材质混合、植被实例化和程序化内容生成等功能。本章从 LandscapeProxy 数据结构出发，逐层分析地形渲染和环境构建系统。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 18.1 | [Chapter18-1-LandscapeProxy.md](Chapter18-1-LandscapeProxy.md) | ALandscapeProxy 与高度图数据结构 |
| 18.2 | [Chapter18-2-LandscapeLOD.md](Chapter18-2-LandscapeLOD.md) | 地形 LOD 与分块渲染 |
| 18.3 | [Chapter18-3-LandscapeMaterial.md](Chapter18-3-LandscapeMaterial.md) | 地形材质与图层混合 |
| 18.4 | [Chapter18-4-Foliage.md](Chapter18-4-Foliage.md) | 植被系统 |
| 18.5 | [Chapter18-5-PCG.md](Chapter18-5-PCG.md) | 程序化内容生成 (PCG) |
