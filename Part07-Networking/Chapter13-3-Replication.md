# 第13.3节 Actor 复制 (Replication)

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/GameFramework/Actor.h`
> **核心宏/函数**：`DOREPLIFETIME`、`GetLifetimeReplicatedProps`、`UFUNCTION(Server/Client/NetMulticast)`

---

## 1. 属性复制概述

UE5 的 Actor 复制系统自动将服务器上的属性变化同步到客户端：

```
Server:
    Actor->Health = 80;     // 修改属性
    // 引擎自动检测变化并同步

Client:
    Actor->Health == 80;    // 自动接收更新
```

---

## 2. DOREPLIFETIME 宏

```cpp
// 在 .cpp 文件中声明需要复制的属性
void AMyActor::GetLifetimeReplicatedProps(
    TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    // 无条件复制
    DOREPLIFETIME(AMyActor, Health);
    DOREPLIFETIME(AMyActor, Score);

    // 条件复制
    DOREPLIFETIME_CONDITION(AMyActor, Ammo, COND_OwnerOnly);
    DOREPLIFETIME_CONDITION(AMyActor, SecretData, COND_ServerOnly);
}

// .h 中声明属性
UCLASS()
class AMyActor : public AActor
{
    UPROPERTY(Replicated)
    float Health;

    UPROPERTY(Replicated)
    int32 Score;

    UPROPERTY(Replicated)
    int32 Ammo;
};
```

---

## 3. 复制条件 (COND_)

```
+-----------------------------+-----------------------------------+
| 条件                         | 说明                              |
+-----------------------------+-----------------------------------+
| COND_None                   | 无条件复制（默认）                 |
| COND_InitialOnly            | 只在初始复制时同步                 |
| COND_OwnerOnly              | 只同步给 Owner Client              |
| COND_SkipOwner              | 同步给除 Owner 外的所有 Client     |
| COND_SimulatedOnly          | 只同步给 SimulatedProxy            |
| COND_AutonomousOnly         | 只同步给 AutonomousProxy           |
| COND_SimulatedOrPhysics     | SimulatedProxy 或物理模拟          |
| COND_InitialOrOwner         | 初始复制 或 Owner                  |
| COND_Custom                 | 自定义条件                         |
| COND_ReplayOrOwner          | 回放 或 Owner                      |
| COND_ReplayOnly             | 仅回放                             |
| COND_SkipReplay             | 跳过回放                           |
| COND_Never                  | 永不复制                           |
| COND_ServerOnly             | 仅服务器（不复制）                 |
+-----------------------------+-----------------------------------+
```

---

## 4. RPC (Remote Procedure Call)

### Server RPC

```cpp
// 客户端调用，在服务器执行
UFUNCTION(Server, Reliable)
void ServerFireWeapon(FVector Origin, FVector Direction);

// 客户端调用
ServerFireWeapon(MyLocation, MyDirection);
// → 数据通过网络发送到 Server
// → Server 执行 ServerFireWeapon_Implementation()

void AMyActor::ServerFireWeapon_Implementation(
    FVector Origin, FVector Direction)
{
    // 在服务器上执行射击逻辑
    SpawnProjectile(Origin, Direction);
}
```

### Client RPC

```cpp
// 服务器调用，在特定客户端执行
UFUNCTION(Client, Reliable)
void ClientShowDamageEffect(float Damage);

// 服务器调用
ClientShowDamageEffect(25.f);
// → 发送到拥有此 Actor 的客户端
// → 客户端执行 ClientShowDamageEffect_Implementation()
```

### NetMulticast RPC

```cpp
// 服务器调用，在所有客户端（和服务器）执行
UFUNCTION(NetMulticast, Unreliable)
void MulticastPlayExplosionEffect(FVector Location);

// 服务器调用
MulticastPlayExplosionEffect(ExplosionPoint);
// → 广播到所有客户端
// → 每个客户端都执行
```

### RPC 类型对比

```
+----------------+----------+-----------+----------+
| 类型           | 调用端   | 执行端    | 可靠性   |
+----------------+----------+-----------+----------+
| Server         | Client   | Server    | 可选     |
| Client         | Server   | Owner Client| 可选   |
| NetMulticast   | Server   | All       | 可选     |
+----------------+----------+-----------+----------+

Reliable:   保证送达（但增加带宽）
Unreliable: 不保证（适合频繁调用的效果）
```

---

## 5. RepNotify — 复制通知

```cpp
UPROPERTY(ReplicatedUsing = OnRep_Health)
float Health;

UFUNCTION()
void OnRep_Health()
{
    // 当 Health 在客户端被复制更新时调用
    UpdateHealthBar();
    if (Health <= 0)
    {
        PlayDeathAnimation();
    }
}
```

RepNotify 在客户端属性值被更新后自动调用，适合触发视觉/音频效果。

---

## 6. 复制图 (Replication Graph)

### 复制流程

```
Server 每帧:
    │
    ├── 遍历所有可复制 Actor
    │
    ├── 对每个 Client Connection:
    │       │
    │       ├── 检查 Actor 相关性 (Relevancy)
    │       │
    │       ├── 按优先级排序
    │       │
    │       ├── 对优先级最高的 Actor:
    │       │       │
    │       │       ├── 比较属性与上次发送的值
    │       │       │
    │       │       ├── 序列化变更属性 → Bunch
    │       │       │
    │       │       └── 发送 Bunch → Client
    │       │
    │       └── 带宽预算用尽则停止
    │
    └── 下一帧继续
```

---

## 7. Actor 复制开关

```cpp
class AMyActor : public AActor
{
    AMyActor()
    {
        // 启用复制
        bReplicates = true;

        // 启用移动复制
        SetReplicateMovement(true);

        // 网络更新频率
        NetUpdateFrequency = 100.f;    // 每秒最大更新次数
        MinNetUpdateFrequency = 2.f;   // 最低更新频率

        // 网络优先级
        NetPriority = 1.0f;
    }
};
```

---

## 8. SubObject 复制

Actor 的子对象（UActorComponent 等）也可以复制：

```cpp
// 注册可复制的子对象
virtual void ReplicateSubobjects(
    UActorChannel* Channel,
    FOutBunch* Bunch,
    FReplicationFlags* RepFlags) override;

// 组件标记为可复制
UMyComponent* Comp = CreateDefaultSubobject<UMyComponent>(TEXT("Comp"));
Comp->SetIsReplicated(true);
```

---

## 9. 小结

UE5 的 Actor 复制系统通过 `DOREPLIFETIME` 宏声明复制属性，`COND_*` 条件控制复制范围，RPC 机制（Server/Client/NetMulticast）实现远程函数调用。RepNotify 回调允许客户端在属性更新时执行响应逻辑。整个复制过程由引擎自动管理，开发者只需进行声明式配置。
