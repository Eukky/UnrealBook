# 第13.1节 网络架构总览

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Engine/NetDriver.h`
> **核心类**：`UNetDriver`、`UWorld`、`UGameInstance`

---

## 1. C/S 架构模型

UE5 网络采用经典的 Client/Server (C/S) 架构：

```
        ┌─────────────────────────┐
        │     Server (权威)       │
        │  ┌───────────────────┐  │
        │  │ 完整游戏状态      │  │
        │  │ 所有 Actor        │  │
        │  │ 权威物理/逻辑     │  │
        │  └───────────────────┘  │
        └──────┬──────┬──────┬────┘
               │      │      │    Replication
        ┌──────▼──┐ ┌─▼────┐ ┌▼──────┐
        │ Client 1│ │Client2│ │Client3│
        │ (代理)  │ │(代理) │ │(代理) │
        └─────────┘ └──────┘ └───────┘
```

- **Server** 持有权威（Authoritative）游戏状态
- **Client** 持有服务器复制过来的代理（Proxy）状态
- 所有重要决策在 Server 上执行

---

## 2. UNetDriver — 网络驱动

```cpp
// Engine/Source/Runtime/Engine/Classes/Engine/NetDriver.h
UCLASS(Abstract, transient, config=Engine)
class UNetDriver : public UObject
{
public:
    // 服务器端：所有客户端连接
    UPROPERTY()
    TArray<TObjectPtr<UNetConnection>> ClientConnections;

    // 客户端：到服务器的连接
    UPROPERTY()
    TObjectPtr<UNetConnection> ServerConnection;

    // 网络角色
    FName NetDriverName;

    // Tick: 接收/发送数据包
    virtual void TickDispatch(float DeltaTime);
    virtual void TickFlush(float DeltaTime);

    // 连接管理
    virtual bool InitConnect(FNetworkNotify* InNotify,
                              const FURL& ConnectURL,
                              FString& Error);
    virtual bool InitListen(FNetworkNotify* InNotify,
                             FURL& ListenURL,
                             bool bReuseAddressAndPort,
                             FString& Error);
};
```

### NetDriver 类型

```
+---------------------+----------------------------------+
| NetDriver           | 用途                              |
+---------------------+----------------------------------+
| UIpNetDriver        | 标准 UDP 游戏网络                |
| UDemoNetDriver      | 录像/回放系统                    |
| UBeaconNetDriver    | Beacon (大厅/匹配)               |
+---------------------+----------------------------------+
```

---

## 3. 网络初始化流程

### Server 启动

```
UEngine::LoadMap()
    │
    ├── UWorld::Listen()
    │       ├── 创建 UNetDriver (UIpNetDriver)
    │       ├── UNetDriver::InitListen(URL)
    │       │       └── 绑定 UDP Socket
    │       └── 设置 World->NetDriver
    │
    └── 服务器就绪，等待客户端连接
```

### Client 连接

```
UEngine::Browse()
    │
    ├── 创建 PendingNetGame
    │
    ├── UNetDriver::InitConnect(ServerURL)
    │       ├── 创建 UDP Socket
    │       ├── 发起 Handshake
    │       └── 建立 UNetConnection
    │
    ├── Handshake 完成
    │       ├── 接收 Server 地图信息
    │       ├── 加载地图
    │       └── 创建 PlayerController
    │
    └── 客户端连接就绪
```

---

## 4. Listen Server vs Dedicated Server

```
Listen Server:
    ┌──────────────────────────────┐
    │ Server + Local Client (Host) │
    │ ┌────────────┐ ┌──────────┐ │
    │ │ 服务器逻辑 │ │ 本地渲染 │ │
    │ │ 权威状态   │ │ 输入处理 │ │
    │ └────────────┘ └──────────┘ │
    └──────────┬───────────────────┘
               │
    ┌──────────▼──────────┐
    │ Remote Client       │
    └─────────────────────┘

    特点: Host 既是 Server 又是 Client
    适用: 小规模 (2-8人) 游戏

Dedicated Server:
    ┌──────────────────────────────┐
    │ Server Only (无渲染)         │
    │ ┌────────────────────────┐   │
    │ │ 服务器逻辑             │   │
    │ │ 权威状态               │   │
    │ │ 无 Viewport/无音频     │   │
    │ └────────────────────────┘   │
    └──────────┬───────────────────┘
              ╱│╲
    ┌────────▼─┐ ┌─▼────────┐ ┌─▼────────┐
    │ Client 1 │ │ Client 2 │ │ Client 3 │
    └──────────┘ └──────────┘ └──────────┘

    特点: Server 无渲染开销，纯逻辑
    适用: 大规模 (16-100人) 竞技/MMO
```

---

## 5. 网络 Tick 流程

```
每帧 Server Tick:
    │
    ├── TickDispatch()
    │       ├── 接收所有客户端数据包
    │       ├── 解析 Bunch 数据
    │       └── 处理 RPC 调用
    │
    ├── 游戏逻辑 Tick
    │       ├── Actor Tick
    │       ├── 物理模拟
    │       └── AI 更新
    │
    └── TickFlush()
            ├── 收集需要复制的 Actor
            ├── 序列化属性变化
            ├── 构建 Bunch 数据
            └── 发送到所有客户端
```

---

## 6. 网络角色 (ENetRole)

```cpp
enum ENetRole
{
    ROLE_None,              // 无网络角色
    ROLE_SimulatedProxy,    // 模拟代理 (其他客户端的 Actor)
    ROLE_AutonomousProxy,   // 自主代理 (本地控制的 Actor)
    ROLE_Authority,         // 权威 (服务器上的 Actor)
};
```

```
Server:
    Player1_Character → ROLE_Authority
    Player2_Character → ROLE_Authority
    Enemy_AI          → ROLE_Authority

Client 1 (Player1):
    Player1_Character → ROLE_AutonomousProxy  (本地控制)
    Player2_Character → ROLE_SimulatedProxy   (远端复制)
    Enemy_AI          → ROLE_SimulatedProxy   (远端复制)

Client 2 (Player2):
    Player1_Character → ROLE_SimulatedProxy
    Player2_Character → ROLE_AutonomousProxy
    Enemy_AI          → ROLE_SimulatedProxy
```

---

## 7. 数据包结构

```
UDP 数据包:
┌────────────────────────────────────────────┐
│ Packet Header                              │
│ ├── Sequence Number                        │
│ ├── Ack Sequence                           │
│ └── Packet Flags                           │
├────────────────────────────────────────────┤
│ Bunch 1 (Channel 0: Control)               │
│ ├── Channel ID + Flags                     │
│ └── Payload                                │
├────────────────────────────────────────────┤
│ Bunch 2 (Channel 5: Actor Replication)     │
│ ├── Channel ID + Flags                     │
│ └── Serialized Properties + RPCs           │
├────────────────────────────────────────────┤
│ Bunch 3 ...                                │
└────────────────────────────────────────────┘
```

---

## 8. 小结

UE5 网络架构以 C/S 模型为基础，通过 `UNetDriver` 管理连接和数据包收发。Listen Server 和 Dedicated Server 两种模式适应不同规模的游戏需求。ENetRole 枚举清晰定义了 Actor 在不同端的角色。整个网络系统通过每帧的 TickDispatch/TickFlush 循环驱动数据同步。
