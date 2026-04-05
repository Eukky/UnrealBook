# 第13.2节 连接管理：UNetConnection、UChannel

> **源码路径**：
> - `Engine/Source/Runtime/Engine/Classes/Engine/NetConnection.h`
> - `Engine/Source/Runtime/Engine/Classes/Engine/Channel.h`
> **核心类**：`UNetConnection`、`UChannel`、`UActorChannel`、`UControlChannel`

---

## 1. UNetConnection — 网络连接

每个 `UNetConnection` 代表服务器与一个客户端之间的连接：

```cpp
UCLASS(transient, config=Engine)
class UNetConnection : public UPlayer
{
public:
    // 所属 NetDriver
    UPROPERTY()
    TObjectPtr<UNetDriver> Driver;

    // Channel 列表
    TArray<UChannel*> OpenChannels;
    TMap<int32, UChannel*> ChannelsByChId;

    // 网络统计
    float InBytesPerSecond;
    float OutBytesPerSecond;
    float AvgLag;  // 平均延迟

    // 发送/接收
    virtual void SendRawBunch(FOutBunch& Bunch, bool InAllowMerge);
    virtual void ReceivedRawBunch(FInBunch& Bunch);

    // Flush 所有待发送数据
    virtual void FlushNet(bool bIgnoreSimulation = false);

    // Actor Channel 映射
    FActorChannelMap ActorChannelMap;

    // 获取指定 Actor 的 Channel
    UActorChannel* FindActorChannelRef(const TWeakObjectPtr<AActor>& Actor);
};
```

---

## 2. UChannel — 通道

Channel 是 Connection 内的逻辑数据通道，不同类型的数据通过不同 Channel 传输：

```cpp
UCLASS(transient)
class UChannel : public UObject
{
public:
    // 所属连接
    UPROPERTY()
    TObjectPtr<UNetConnection> Connection;

    // 通道 ID
    int32 ChIndex;

    // 通道名称/类型
    FName ChName;

    // 通道状态
    EChannelCloseReason CloseReason;

    // 发送 Bunch
    virtual FPacketIdRange SendBunch(FOutBunch* Bunch, bool Merge);

    // 接收 Bunch
    virtual void ReceivedBunch(FInBunch& Bunch) = 0;

    // 可靠性管理
    TArray<FOutBunch*> OutRec;    // 未确认的可靠 Bunch
    int32 NumOutRec;              // 未确认数量
};
```

---

## 3. Channel 类型

```
UChannel (基类)
    │
    ├── UControlChannel (Ch 0)
    │       ├── 连接控制消息
    │       ├── 地图加载通知
    │       └── 连接关闭
    │
    ├── UActorChannel (Ch 1+)
    │       ├── Actor 复制数据
    │       ├── 属性同步
    │       ├── RPC 调用
    │       └── SubObject 复制
    │
    └── UVoiceChannel
            └── 语音数据传输
```

---

## 4. Bunch 序列化

Bunch 是 Channel 内的数据传输单元：

```cpp
struct FOutBunch : public FNetBitWriter
{
    UChannel* Channel;
    int32 ChIndex;
    int32 ChSequence;    // 序列号
    bool bReliable;      // 是否可靠
    bool bOpen;          // 通道开启标记
    bool bClose;         // 通道关闭标记
    bool bPartial;       // 是否是大 Bunch 的分片
};

struct FInBunch : public FNetBitReader
{
    int32 ChIndex;
    int32 ChSequence;
    bool bReliable;
    bool bOpen;
    bool bClose;
    bool bPartial;
};
```

---

## 5. 可靠性保证

### 可靠 Bunch（Reliable）

```
发送端:                         接收端:
    Bunch(Seq=1) ──────────▶  收到，ACK(1)
                              ◀──────────── ACK(1)
    确认收到

    Bunch(Seq=2) ──────X      丢失!
    超时未收到 ACK
    重发 Bunch(Seq=2) ─────▶  收到，ACK(2)
                              ◀──────────── ACK(2)
```

- 可靠 Bunch 使用序列号 + ACK 确认
- 未确认的 Bunch 保存在 `OutRec` 中等待重发
- 严格按序号顺序交付

### 不可靠 Bunch（Unreliable）

```
发送端:
    Bunch ──────────▶ 收到
    Bunch ──────X     丢失（不重发）
    Bunch ──────────▶ 收到

无序号保证，无重发机制
适合频繁更新的数据（位置、旋转等）
```

---

## 6. UActorChannel — Actor 复制通道

```cpp
UCLASS(transient)
class UActorChannel : public UChannel
{
public:
    // 关联的 Actor
    UPROPERTY()
    TObjectPtr<AActor> Actor;

    // 复制器
    TSharedPtr<FObjectReplicator> ActorReplicator;

    // Sub-Object 复制器
    TMap<UObject*, TSharedRef<FObjectReplicator>> ReplicationMap;

    // 复制 Actor 属性
    int64 ReplicateActor();

    // 接收复制数据
    virtual void ReceivedBunch(FInBunch& Bunch) override;

    // 打开/关闭通道（对应 Actor 创建/销毁）
    virtual void SetChannelActor(AActor* InActor,
                                  ESetChannelActorFlags Flags);
};
```

### Actor Channel 生命周期

```
Server:
    Actor 需要复制给 Client
        │
        ├── 查找/创建 ActorChannel
        │
        ├── bOpen = true → Client 创建 Actor
        │
        ├── 每帧 ReplicateActor()
        │       ├── 序列化变更属性
        │       ├── 序列化 RPC 调用
        │       └── 发送 Bunch
        │
        └── Actor 不再相关
                bClose = true → Client 销毁 Actor

Client:
    收到 bOpen Bunch → Spawn Actor
    收到属性 Bunch → 更新属性
    收到 RPC Bunch → 执行 RPC
    收到 bClose Bunch → Destroy Actor
```

---

## 7. UControlChannel — 控制通道

```
Control Channel 消息:
    ├── NMT_Hello         ← Client 握手消息
    ├── NMT_Challenge     ← Server 挑战
    ├── NMT_Login         ← Client 登录
    ├── NMT_Welcome       ← Server 欢迎 (地图信息)
    ├── NMT_Join          ← Client 加入完成
    ├── NMT_Close         ← 连接关闭
    └── NMT_Failure       ← 连接失败
```

---

## 8. 连接建立握手流程

```
Client                              Server
  │                                    │
  │─── NMT_Hello ─────────────────────▶│
  │                                    │
  │◀── NMT_Challenge ─────────────────│
  │                                    │
  │─── NMT_Login (验证信息) ──────────▶│
  │                                    │ 验证
  │◀── NMT_Welcome (MapName, GameMode)│
  │                                    │
  │    加载地图...                     │
  │                                    │
  │─── NMT_Join ──────────────────────▶│
  │                                    │ 创建 PlayerController
  │◀── 开始 Actor 复制 ──────────────│
  │                                    │
```

---

## 9. 小结

`UNetConnection` 管理单个客户端到服务器的网络连接，`UChannel` 在连接内提供逻辑数据通道隔离。`UActorChannel` 是最核心的通道类型，负责 Actor 的属性复制和 RPC 传输。Bunch 序列化机制支持可靠和不可靠两种传输模式，通过序列号和 ACK 实现可靠交付保证。
