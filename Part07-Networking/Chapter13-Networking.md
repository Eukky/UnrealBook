# 第13章 网络系统

> **源码路径**：`Engine/Source/Runtime/Net/` & `Engine/Source/Runtime/Engine/`

UE5 的网络系统基于 Client-Server 架构，提供 Actor 复制、RPC、网络预测和 Replication Graph 等核心功能。本章从网络架构总览出发，深入分析连接管理、属性复制、序列化和 Dedicated Server 等关键子系统。

## 目录

| 节 | 文件 | 标题 |
|----|------|------|
| 13.1 | [Chapter13-1-NetArchitecture.md](Chapter13-1-NetArchitecture.md) | 网络架构总览：C/S 模型 |
| 13.2 | [Chapter13-2-Connection.md](Chapter13-2-Connection.md) | 连接管理：UNetConnection、UChannel |
| 13.3 | [Chapter13-3-Replication.md](Chapter13-3-Replication.md) | Actor 复制 (Replication) |
| 13.4 | [Chapter13-4-NetSerialization.md](Chapter13-4-NetSerialization.md) | 网络序列化 |
| 13.5 | [Chapter13-5-Relevancy.md](Chapter13-5-Relevancy.md) | Actor 相关性与优先级 |
| 13.6 | [Chapter13-6-Prediction.md](Chapter13-6-Prediction.md) | 网络预测与回滚 |
| 13.7 | [Chapter13-7-ReplicationGraph.md](Chapter13-7-ReplicationGraph.md) | Iris Replication Graph |
| 13.8 | [Chapter13-8-DedicatedServer.md](Chapter13-8-DedicatedServer.md) | Dedicated Server 架构 |
