# 第5.8节 GameMode / GameState / PlayerController / PlayerState

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/GameFramework/`
> **关键文件**：`GameModeBase.h`、`GameStateBase.h`、`PlayerController.h`、`PlayerState.h`

## 5.8.1 概述

UE5 的游戏框架 (Game Framework) 由四大核心类构成，它们各自承担不同职责，共同管理游戏规则、状态和玩家交互。

```
┌─────────────────────────────────────────────────────────┐
│                    游戏框架四大支柱                        │
├──────────────┬──────────────────────────────────────────┤
│ AGameModeBase │ 游戏规则制定者（仅服务器端存在）            │
├──────────────┼──────────────────────────────────────────┤
│ AGameStateBase│ 全局游戏状态（所有端都有副本）              │
├──────────────┼──────────────────────────────────────────┤
│APlayerController│ 玩家输入与控制（每个玩家一个）           │
├──────────────┼──────────────────────────────────────────┤
│ APlayerState │ 玩家数据（所有端都有副本）                  │
└──────────────┴──────────────────────────────────────────┘
```

## 5.8.2 四者关系图

```
Server Only:
┌─────────────────────────────┐
│      AGameModeBase          │
│  • 管理游戏规则             │
│  • 决定Pawn类型             │
│  • 处理玩家登录/登出        │
│  • 管理比赛流程             │
└──────────┬──────────────────┘
           │ 引用
           ▼
┌─────────────────────────────┐      ┌─────────────────────────┐
│      AGameStateBase         │      │   APlayerController     │
│  • 全局状态（比分、时间）    │◄────│  • 玩家输入处理          │
│  • 玩家列表                 │      │  • 控制Pawn              │
│  • 网络复制到所有客户端      │      │  • 每个连接的玩家一个    │
│                             │      │  • 拥有 APlayerState     │
│  PlayerArray:               │      └────────┬────────────────┘
│    [0] PlayerState_0  ◄─────┼───────────────┘ 引用
│    [1] PlayerState_1        │
│    [2] PlayerState_2        │
└─────────────────────────────┘

Per Player:
┌─────────────────────────────┐
│       APlayerState          │
│  • 玩家名称                 │
│  • 玩家得分                 │
│  • Ping值                   │
│  • 网络复制到所有客户端      │
└─────────────────────────────┘
```

## 5.8.3 AGameModeBase

```cpp
class AGameModeBase : public AInfo
{
public:
    /** 默认Pawn类 */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TSubclassOf<APawn> DefaultPawnClass;

    /** PlayerController类 */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TSubclassOf<APlayerController> PlayerControllerClass;

    /** PlayerState类 */
    UPROPERTY(EditAnywhere)
    TSubclassOf<APlayerState> PlayerStateClass;

    /** HUD类 */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TSubclassOf<AHUD> HUDClass;

    /** GameState类 */
    UPROPERTY(EditAnywhere, BlueprintReadWrite)
    TSubclassOf<AGameStateBase> GameStateClass;

    /** GameState实例引用 */
    UPROPERTY()
    AGameStateBase* GameState;

    // ============ 玩家管理 ============
    /** 预登录检查（可拒绝连接） */
    virtual void PreLogin(const FString& Options, const FString& Address,
                          const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage);

    /** 创建PlayerController的登录 */
    virtual APlayerController* Login(UPlayer* NewPlayer, ENetRole InRemoteRole,
                                     const FString& Portal, const FString& Options,
                                     const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage);

    /** 登录后回调 */
    virtual void PostLogin(APlayerController* NewPlayer);

    /** 玩家登出 */
    virtual void Logout(AController* Exiting);

    // ============ Pawn管理 ============
    /** 获取默认Pawn类 */
    virtual UClass* GetDefaultPawnClassForController(AController* InController);

    /** 查找玩家起始位置 */
    virtual AActor* FindPlayerStart(AController* Player, const FString& IncomingName = TEXT(""));

    /** 生成默认Pawn */
    virtual APawn* SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot);

    /** 重生玩家 */
    virtual void RestartPlayer(AController* NewPlayer);

    // ============ 游戏流程 ============
    virtual void StartPlay();
    virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage);
    virtual bool ReadyToStartMatch();
};
```

### 仅服务器特性

```
重要：AGameModeBase 仅在服务器端存在！

Server:  GameMode ✓   GameState ✓   PlayerController[Server] ✓
Client1:            ✗   GameState ✓   PlayerController[Client1] ✓
Client2:            ✗   GameState ✓   PlayerController[Client2] ✓

客户端访问游戏规则 → 通过 GameState 获取复制的状态数据
客户端请求操作 → 通过 RPC 发送到服务器的 GameMode
```

## 5.8.4 AGameStateBase

```cpp
class AGameStateBase : public AInfo
{
public:
    /** 所有玩家的 PlayerState 列表 */
    UPROPERTY(Replicated)
    TArray<APlayerState*> PlayerArray;

    /** 游戏模式类（复制到客户端以便查询） */
    UPROPERTY(Replicated)
    TSubclassOf<AGameModeBase> GameModeClass;

    /** 服务器世界时间（复制同步） */
    UPROPERTY(Replicated)
    double ServerWorldTimeSeconds;

    // 关键方法
    virtual void AddPlayerState(APlayerState* PlayerState);
    virtual void RemovePlayerState(APlayerState* PlayerState);

    /** 获取服务器时间（已同步） */
    double GetServerWorldTimeSeconds() const;

    /** 判断是否有匹配开始 */
    virtual bool HasMatchStarted() const;
    virtual bool HasMatchEnded() const;
};
```

### AGameState（AGameStateBase的子类）

```cpp
// 提供更完整的比赛管理
class AGameState : public AGameStateBase
{
public:
    /** 比赛状态 */
    UPROPERTY(Replicated)
    FName MatchState;

    /** 已过去的时间 */
    UPROPERTY(Replicated)
    int32 ElapsedTime;

    // 比赛状态常量
    static const FName MatchState_EnteringMap;
    static const FName MatchState_WaitingToStart;
    static const FName MatchState_InProgress;
    static const FName MatchState_WaitingPostMatch;
    static const FName MatchState_LeavingMap;
};
```

## 5.8.5 APlayerController

```cpp
class APlayerController : public AController
{
public:
    /** 关联的玩家 */
    UPROPERTY()
    UPlayer* Player;

    /** 关联的 PlayerState */
    UPROPERTY(ReplicatedUsing=OnRep_PlayerState)
    APlayerState* PlayerState;

    /** HUD */
    UPROPERTY()
    AHUD* MyHUD;

    /** 输入组件 */
    UPROPERTY()
    UInputComponent* InputComponent;

    /** 玩家摄像机管理器 */
    UPROPERTY()
    APlayerCameraManager* PlayerCameraManager;

    // ============ 输入相关 ============
    /** 设置输入模式 */
    virtual void SetInputMode(const FInputModeDataBase& InData);

    /** 获取鼠标/视角旋转 */
    virtual void AddYawInput(float Val);
    virtual void AddPitchInput(float Val);

    // ============ Pawn管理 ============
    /** 控制一个Pawn */
    virtual void Possess(APawn* InPawn);
    virtual void UnPossess();
    APawn* GetPawn() const;

    // ============ 网络 ============
    /** 客户端→服务器RPC */
    UFUNCTION(Server, Reliable)
    void ServerAcknowledgePossession(APawn* P);

    /** 服务器→客户端RPC */
    UFUNCTION(Client, Reliable)
    void ClientRestart(APawn* NewPawn);

    // ============ 视角 ============
    virtual void GetPlayerViewPoint(FVector& Location, FRotator& Rotation) const;
    FRotator GetControlRotation() const;
};
```

## 5.8.6 APlayerState

```cpp
class APlayerState : public AInfo
{
public:
    /** 玩家名称 */
    UPROPERTY(Replicated, BlueprintReadWrite)
    FString PlayerName;

    /** 玩家得分 */
    UPROPERTY(Replicated, BlueprintReadWrite)
    float Score;

    /** 玩家ID（唯一） */
    UPROPERTY(Replicated)
    int32 PlayerId;

    /** 网络延迟 (Ping) */
    UPROPERTY(Replicated)
    uint8 Ping;

    /** 精确Ping值 */
    UPROPERTY(Replicated)
    float ExactPing;

    /** 是否是旁观者 */
    UPROPERTY(Replicated)
    uint8 bIsSpectator : 1;

    /** 是否是机器人 */
    UPROPERTY(Replicated)
    uint8 bIsABot : 1;

    /** 关联的Pawn（仅服务器可靠） */
    UPROPERTY()
    APawn* PawnPrivate;

    // 关键方法
    virtual void CopyProperties(APlayerState* PlayerState);
    virtual void OnDeactivated();
    virtual void OnReactivated();
};
```

## 5.8.7 登录流程 (Login Flow)

```
客户端请求连接
│
├── Server: AGameModeBase::PreLogin()
│     ├── 验证版本、密码、封禁列表
│     ├── 如果拒绝: ErrorMessage = "原因"
│     └── 如果允许: ErrorMessage = ""
│
├── Server: AGameModeBase::Login()
│     ├── 创建 APlayerController
│     │   SpawnActor<APlayerController>(PlayerControllerClass, ...)
│     ├── 创建 APlayerState
│     │   PlayerController->InitPlayerState()
│     └── 返回 PlayerController
│
├── Server: AGameModeBase::PostLogin(NewPlayer)
│     ├── 注册到 GameState->PlayerArray
│     ├── 查找 PlayerStart
│     ├── SpawnDefaultPawnFor(NewPlayer, StartSpot)
│     ├── NewPlayer->Possess(NewPawn)
│     └── 开始复制 Pawn 到客户端
│
└── Client: APlayerController::BeginPlay()
      ├── 接收 Pawn 复制
      ├── AcknowledgePossession
      └── 开始处理输入
```

## 5.8.8 自定义游戏框架示例

```cpp
// 自定义GameMode
UCLASS()
class AMyGameMode : public AGameModeBase
{
    GENERATED_BODY()

public:
    AMyGameMode()
    {
        DefaultPawnClass = AMyCharacter::StaticClass();
        PlayerControllerClass = AMyPlayerController::StaticClass();
        PlayerStateClass = AMyPlayerState::StaticClass();
        GameStateClass = AMyGameState::StaticClass();
        HUDClass = AMyHUD::StaticClass();
    }

    virtual void PostLogin(APlayerController* NewPlayer) override
    {
        Super::PostLogin(NewPlayer);
        // 自定义：通知所有玩家有新玩家加入
        for (auto* PS : GameState->PlayerArray)
        {
            // 广播
        }
    }
};

// 自定义PlayerState
UCLASS()
class AMyPlayerState : public APlayerState
{
    GENERATED_BODY()

public:
    UPROPERTY(Replicated)
    int32 Kills;

    UPROPERTY(Replicated)
    int32 Deaths;

    UPROPERTY(Replicated)
    int32 TeamId;

    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutProps) const override
    {
        Super::GetLifetimeReplicatedProps(OutProps);
        DOREPLIFETIME(AMyPlayerState, Kills);
        DOREPLIFETIME(AMyPlayerState, Deaths);
        DOREPLIFETIME(AMyPlayerState, TeamId);
    }
};
```

## 5.8.9 配置 GameMode

```ini
; DefaultEngine.ini（全局默认GameMode）
[/Script/EngineSettings.GameMapsSettings]
GlobalDefaultGameMode=/Script/MyProject.MyGameMode

; 也可以在地图的 World Settings 中覆盖
; 每张地图可以使用不同的 GameMode
```

```
URL参数指定GameMode:
  /Game/Maps/MyMap?Game=/Script/MyProject.MyGameMode

控制台命令:
  open /Game/Maps/MyMap?Game=/Script/MyProject.MyGameMode
```

## 5.8.10 AGameModeBase vs AGameMode

```
AGameModeBase (基础版):
  ✓ 基本的登录/登出
  ✓ Pawn生成/重生
  ✓ 适合简单游戏

AGameMode (完整版, 继承自AGameModeBase):
  ✓ 所有基础功能
  ✓ MatchState 状态机
  ✓ WaitingToStart → InProgress → WaitingPostMatch
  ✓ 适合竞技/回合制游戏
```

## 5.8.11 小结

游戏框架四大类各司其职：`AGameModeBase` 在服务器端制定规则和管理流程，`AGameStateBase` 保持全局状态并复制到所有客户端，`APlayerController` 处理每个玩家的输入和控制，`APlayerState` 存储每个玩家的公开数据。登录流程 (PreLogin → Login → PostLogin) 是多人游戏连接建立的核心链路。理解这四者的职责边界和生命周期是构建多人游戏的基础。
