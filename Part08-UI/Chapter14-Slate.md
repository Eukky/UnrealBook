# 第14章 Slate 框架

> **源码路径**：`Engine/Source/Runtime/SlateCore/` & `Engine/Source/Runtime/Slate/`

Slate 是 UE5 的底层 UI 框架，采用声明式语法和即时模式渲染，支撑了编辑器和运行时 UI 的构建。本章从 Slate 的设计理念出发，分析 SWidget 层级、布局渲染流程、输入事件路由和样式系统。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 14.1 | [Chapter14-1-SlateDesign.md](Chapter14-1-SlateDesign.md) | Slate 设计理念 |
| 14.2 | [Chapter14-2-SWidget.md](Chapter14-2-SWidget.md) | SWidget 基类与 Widget 层级 |
| 14.3 | [Chapter14-3-DeclarativeSyntax.md](Chapter14-3-DeclarativeSyntax.md) | 声明式语法宏：SNew、SAssignNew |
| 14.4 | [Chapter14-4-Layout.md](Chapter14-4-Layout.md) | 布局系统 |
| 14.5 | [Chapter14-5-Rendering.md](Chapter14-5-Rendering.md) | 渲染流程 |
| 14.6 | [Chapter14-6-InputFocus.md](Chapter14-6-InputFocus.md) | 输入事件路由与 Focus 系统 |
| 14.7 | [Chapter14-7-Style.md](Chapter14-7-Style.md) | Slate 样式与主题 |
| 14.8 | [Chapter14-8-VirtualList.md](Chapter14-8-VirtualList.md) | 虚拟化列表：SListView / STreeView |
