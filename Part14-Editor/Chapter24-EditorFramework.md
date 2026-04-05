# 第24章 编辑器框架

> **源码路径**：`Engine/Source/Editor/UnrealEd/`

UE5 编辑器本身是基于 Slate 和引擎框架构建的大型应用程序，提供资产编辑器、Details Panel、Editor Mode 和 Undo/Redo 等扩展基础设施。本章从 EditorEngine 启动流程出发，分析编辑器各子系统的设计与扩展方式。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 24.1 | [Chapter24-1-EditorEngine.md](Chapter24-1-EditorEngine.md) | UEditorEngine 启动流程 |
| 24.2 | [Chapter24-2-ModuleTab.md](Chapter24-2-ModuleTab.md) | 编辑器模块加载与 Tab 管理 |
| 24.3 | [Chapter24-3-AssetEditor.md](Chapter24-3-AssetEditor.md) | FAssetEditorToolkit 自定义资产编辑器 |
| 24.4 | [Chapter24-4-DetailsPanel.md](Chapter24-4-DetailsPanel.md) | Details Panel 属性自定义 |
| 24.5 | [Chapter24-5-EditorMode.md](Chapter24-5-EditorMode.md) | Editor Mode：FEdMode 与 Viewport 交互 |
| 24.6 | [Chapter24-6-EditorCommand.md](Chapter24-6-EditorCommand.md) | 编辑器命令 |
| 24.7 | [Chapter24-7-UndoRedo.md](Chapter24-7-UndoRedo.md) | Undo/Redo：FScopedTransaction |
