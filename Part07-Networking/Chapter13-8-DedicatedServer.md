# 第13.8节 Dedicated Server 架构

> **源码路径**：`Engine/Source/Runtime/Engine/`
> **核心概念**：Headless 模式、服务器优化、NullRHI

---

## 1. Dedicated Server 概述

Dedicated Server（专用服务器）是一个无图形界面的 UE5 实例，专门用于托管多人游戏的服务器端逻辑。

```
Dedicated Server 特征:
    ├── 无渲染 (NullRHI)
    ├── 无音频
    ├── 无输入设备
    ├── 无 Viewport / Window
    ├── 减少的 Asset 加载（仅逻辑相关）
    └── 优化的 Tick 频率
```

---

## 2. 启动方式

```bash
# 命令行启动 Dedicated Server
MyGame.exe MapName -server -log -port=7777

# 常用参数
-server              # 启用服务器模式
-dedicated           # 无头专用服务器
-log                 # 输出日志
-port=7777           # 监听端口
-MaxPlayers=64       # 最大玩家数
-nosteam             # 禁用 Steam 集成
-nullrhi             # 显式使用空 RHI
```

---

## 3. NullRHI — 空渲染后端

```
正常客户端:
    Renderer → D3D12/Vulkan → GPU → 屏幕输出

Dedicated Server:
    Renderer → NullRHI → 所有调用直接返回空操作
    ├── 无 GPU 内存分配
    ├── 无 Shader 编译
    ├── 无纹理加载
    └── Draw Call 为空操作
```

通过编译宏控制：

```cpp
#if UE_SERVER
    // 服务器构建中排除渲染代码
    #define ShouldExecuteOnRenderThread() false
    // 许多渲染资源不加载
#endif
```

---

## 4. 服务器优化策略

### 4.1 Asset 裁剪

```
Client 加载:                    Server 加载:
    ├── 纹理 (Texture)         ├── (跳过)
    ├── 材质 (Material)        ├── (跳过)
    ├── 骨骼网格 (SkeletalMesh)├── 碰撞数据 + 骨骼 (部分)
    ├── 音频 (Sound)           ├── (跳过)
    ├── 粒子 (Particle)        ├── (跳过)
    ├── 蓝图逻辑               ├── 蓝图逻辑
    ├── 碰撞数据               ├── 碰撞数据
    └── 导航网格               └── 导航网格

Server 内存: 比 Client 少 50-80%
```

### 4.2 组件裁剪

```cpp
// 许多组件在 Server 上不创建/不 Tick
class UParticleSystemComponent
{
    // 服务器上不 Tick
    virtual bool ShouldCreatePhysicsState() const override
    {
        return !IsRunningDedicatedServer();
    }
};

// 音频组件在 Server 上为空操作
class UAudioComponent
{
    virtual void Activate(bool bReset = false) override
    {
        if (IsRunningDedicatedServer()) return;
        // ...
    }
};
```

### 4.3 Tick 优化

```
Server Tick 配置:
    - 固定 Tick Rate (通常 30-60 Hz)
    - 无 V-Sync / 帧率限制
    - 无渲染线程开销
    - 可开启 UseFixedFrameRate

// DefaultEngine.ini
[/Script/Engine.GameNetworkManager]
TotalNetBandwidth=32000         // 总带宽上限
MaxDynamicBandwidth=7000        // 每连接动态带宽
MinDynamicBandwidth=1000        // 每连接最低带宽

// Server Tick Rate
[/Script/OnlineSubsystemUtils.IpNetDriver]
NetServerMaxTickRate=60         // 每秒最大 Tick 次数
```

---

## 5. 服务器 Tick 循环

```
Dedicated Server 主循环:
    while (bRunning)
    {
        // 1. 时间管理
        DeltaTime = CalculateDeltaTime();

        // 2. 网络接收
        NetDriver->TickDispatch(DeltaTime);
        //   解析所有客户端发来的数据包

        // 3. 世界 Tick
        World->Tick(DeltaTime);
        //   ├── Actor Tick
        //   ├── 物理模拟
        //   ├── AI 更新
        //   ├── 动画更新 (仅 Root Motion 等逻辑相关)
        //   └── 定时器触发

        // 4. 网络发送
        NetDriver->TickFlush(DeltaTime);
        //   ├── 收集需要复制的 Actor
        //   ├── 序列化属性变化
        //   └── 发送到所有客户端

        // 5. GC 和清理
        CollectGarbage();

        // 6. 帧率控制
        SleepIfNeeded();
    }
```

---

## 6. 多实例部署

```
物理服务器 (32 核 / 128 GB RAM)
    │
    ├── DS Instance 1 (Port 7777) - Map: BattleRoyale_Main
    │       └── 100 Players
    │
    ├── DS Instance 2 (Port 7778) - Map: BattleRoyale_Main
    │       └── 100 Players
    │
    ├── DS Instance 3 (Port 7779) - Map: Arena_5v5
    │       └── 10 Players
    │
    └── DS Instance 4 (Port 7780) - Map: Arena_5v5
            └── 10 Players

每个实例约使用:
    CPU: 1-4 核
    RAM: 1-4 GB (取决于地图和玩家数)
```

---

## 7. 服务器端反作弊

```
Server 权威验证:
    │
    ├── 移动验证
    │   ├── 速度上限检查
    │   ├── 位移合理性 (不能穿墙)
    │   └── 时间戳一致性
    │
    ├── 射击验证
    │   ├── 射击频率限制
    │   ├── 弹药数量检查
    │   └── 射线验证 (Server-Side Rewind)
    │
    ├── 能力/物品验证
    │   ├── 冷却时间检查
    │   ├── 物品持有验证
    │   └── 资源数量验证
    │
    └── RPC 频率限制
        ├── 防止 RPC 洪泛
        └── 异常行为检测
```

---

## 8. 健康监控

```cpp
// 服务器性能监控
stat Net                    // 网络统计
stat ServerCPU              // 服务器 CPU 使用
stat Game                   // 游戏逻辑开销

// 关键指标
TotalNetBandwidthUsed       // 总带宽使用
ServerTickTime              // 每 Tick 耗时
NumConnections              // 活跃连接数
PacketLoss                  // 丢包率
```

---

## 9. 小结

Dedicated Server 通过 NullRHI、Asset 裁剪、组件裁剪等策略大幅减少了非逻辑相关的开销。固定 Tick Rate 和优化的网络循环确保了稳定的服务器性能。多实例部署模式允许在单台物理机上运行多个游戏实例。服务器端权威验证是多人游戏反作弊的第一道防线。
