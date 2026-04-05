# 第20章 资产管线

> **源码路径**：`Engine/Source/Runtime/AssetRegistry/` & `Engine/Source/Runtime/CoreUObject/`

资产管线是 UE5 内容流转的核心基础设施，涵盖资产注册、文件格式、引用管理、异步加载、Cook 打包和 Shader 编译缓存等关键环节。本章从 AssetManager 出发，全面分析资产从编辑器到运行时的完整生命周期。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 20.1 | [Chapter20-1-AssetManager.md](Chapter20-1-AssetManager.md) | UAssetManager 与 FAssetRegistry |
| 20.2 | [Chapter20-2-FileFormat.md](Chapter20-2-FileFormat.md) | .uasset / .umap 文件格式 |
| 20.3 | [Chapter20-3-AssetReference.md](Chapter20-3-AssetReference.md) | 资产引用：硬引用 vs 软引用 |
| 20.4 | [Chapter20-4-AsyncLoading.md](Chapter20-4-AsyncLoading.md) | 异步资产加载 |
| 20.5 | [Chapter20-5-PackageName.md](Chapter20-5-PackageName.md) | FPackageName 路径解析 |
| 20.6 | [Chapter20-6-Cook.md](Chapter20-6-Cook.md) | Cook 与打包流程 |
| 20.7 | [Chapter20-7-DDC.md](Chapter20-7-DDC.md) | Derived Data Cache (DDC) |
| 20.8 | [Chapter20-8-ShaderPSO.md](Chapter20-8-ShaderPSO.md) | Shader Compilation 与 PSO 缓存 |
