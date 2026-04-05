# 第5.7节 UGameInstance

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Engine/GameInstance.h`
> **辅助文件**：`GameInstance.cpp`

## 5.7.1 概述

`UGameInstance` 是一个跨关卡持久化的单例对象，在整个游戏进程生命周期内存在（从引擎启动到关闭）。当关卡 (Map) 切换时，`UWorld`、`AGameMode`、`APlayerController` 等对象都会被销毁重建，但 `UGameInstance` 保持不变。这使它成为存储全局游戏状态、管理跨关卡数据的理想场所。

## 5.7.2 生命周期对比

```
┌───────────────────────────────────────────────────────┐
│                  游戏进程生命周期                        │
│                                                       │
│  UGameInstance ════════════════════════════════════    │
│                                                       │
│  ┌─── Map A ───┐  ┌─── Map B ───┐  ┌─── Map C ───┐ │
│  │ UWorld_A    │  │ UWorld_B    │  │ UWorld_C    │  │
│  │ GameMode_A  │  │ GameMode_B  │  │ GameMode_C  │  │
│  │ PlayerCtrl_A│  │ PlayerCtrl_B│  │ PlayerCtrl_C│  │
│  │ GameState_A │  │ GameState_B │  │ GameState_C │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
│     创建→销毁       创建→销毁       创建→销毁         │
│                                                       │
│  ↕ 关卡切换时这些对象被销毁重建                         │
│  ═ UGameInstance 始终存活                              │
└───────────────────────────────────────────────────────┘
```

## 5.7.3 UGameInstance 核心定义

```cpp
// GameInstance.h
class UGameInstance : public UObject
{
public:
    // ============ 子系统 ============
    /** 子系统集合 */
    FSubsystemCollection<UGameInstanceSubsystem> SubsystemCollection;

    // ============ 本地玩家 ============
    /** 本地玩家列表 */
    UPROPERTY()
    TArray<ULocalPlayer*> LocalPlayers;

    // ============ 生命周期方法 ============
    /** 初始化（引擎启动时调用一次） */
    virtual void Init();

    /** 游戏开始（首次地图加载后） */
    virtual void OnStart();

    /** 关闭（引擎退出前） */
    virtual void Shutdown();

    /** 每帧调用（可选） */
    virtual void Tick(float DeltaTime);

    // ============ 关卡切换 ============
    /** 关卡切换前回调 */
    virtual void OnWorldChanged(UWorld* OldWorld, UWorld* NewWorld);

    /** 预加载地图 */
    virtual void PreloadContentForURL(FURL InURL);

    // ============ 网络 ============
    /** 处理网络错误 */
    virtual void HandleNetworkError(ENetworkFailure::Type FailureType, bool bIsServer);

    /** 处理旅行错误 */
    virtual void HandleTravelError(ETravelFailure::Type FailureType);

    // ============ 创建玩家 ============
    ULocalPlayer* CreateLocalPlayer(int32 ControllerId, FString& OutError, bool bSpawnPawn);
    bool RemoveLocalPlayer(ULocalPlayer* ExistingPlayer);
    int32 GetNumLocalPlayers() const;
    ULocalPlayer* GetLocalPlayerByIndex(int32 Index) const;

    // ============ 子系统 ============
    UGameInstanceSubsystem* GetSubsystemBase(TSubclassOf<UGameInstanceSubsystem> SubsystemClass) const;

    template<typename T>
    T* GetSubsystem() const;
};
```

## 5.7.4 生命周期时序

```
引擎启动
│
├── FEngineLoop::PreInit()
│     GEngine = NewObject<UGameEngine>()
│
├── UGameEngine::Init()
│     │
│     ├── GameInstance = NewObject<UGameInstance>(this, GameInstanceClass)
│     │
│     ├── GameInstance->InitializeStandalone()
│     │     │
│     │     ├── Init()                    ← 自定义初始化
│     │     │   在此加载全局配置、初始化管理器
│     │     │
│     │     └── SubsystemCollection.Initialize()
│     │         初始化所有 UGameInstanceSubsystem
│     │
│     └── 加载首个地图
│
├── FEngineLoop::Init()
│     GameInstance->OnStart()            ← 游戏正式开始
│
├── 游戏运行中...
│     │
│     ├── 每帧: GameInstance->Tick(DeltaTime)
│     │
│     ├── 关卡切换:
│     │     ├── 旧World销毁
│     │     ├── GameInstance->OnWorldChanged(OldWorld, NewWorld)
│     │     └── 新World初始化
│     │
│     └── (GameInstance 始终存在)
│
└── 引擎关闭
      GameInstance->Shutdown()           ← 清理
      SubsystemCollection.Deinitialize()
```

## 5.7.5 典型使用场景

### 跨关卡数据持久化

```cpp
UCLASS()
class UMyGameInstance : public UGameInstance
{
    GENERATED_BODY()

public:
    // 跨关卡保持的数据
    UPROPERTY()
    int32 TotalScore;

    UPROPERTY()
    TArray<FName> UnlockedLevels;

    UPROPERTY()
    FName CurrentPlayerName;

    // 全局管理器
    UPROPERTY()
    UInventoryManager* InventoryManager;

    virtual void Init() override
    {
        Super::Init();
        TotalScore = 0;
        InventoryManager = NewObject<UInventoryManager>(this);
        LoadSavedData();
    }

    virtual void Shutdown() override
    {
        SaveData();
        Super::Shutdown();
    }
};
```

### 获取 GameInstance

```cpp
// 从任意 UObject（需要WorldContext）
UMyGameInstance* GI = Cast<UMyGameInstance>(
    UGameplayStatics::GetGameInstance(this));

// 从 Actor
UMyGameInstance* GI = GetGameInstance<UMyGameInstance>();

// 模板版本
UMyGameInstance* GI = Cast<UMyGameInstance>(GetWorld()->GetGameInstance());
```

## 5.7.6 Subsystem 系统

UE5 引入了 Subsystem 模式，允许为 `UGameInstance` 添加模块化的功能扩展：

```cpp
// 自定义GameInstance子系统
UCLASS()
class UAnalyticsSubsystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:
    /** Subsystem 初始化（GameInstance::Init 之后） */
    virtual void Initialize(FSubsystemCollectionBase& Collection) override;

    /** Subsystem 清理 */
    virtual void Deinitialize() override;

    /** 是否应创建此Subsystem */
    virtual bool ShouldCreateSubsystem(UObject* Outer) const override;

    // 自定义功能
    void TrackEvent(FName EventName, const TMap<FString, FString>& Params);

private:
    TArray<FAnalyticsEvent> PendingEvents;
};

// 获取子系统
UAnalyticsSubsystem* Analytics = GameInstance->GetSubsystem<UAnalyticsSubsystem>();
Analytics->TrackEvent(TEXT("LevelComplete"), Params);
```

### Subsystem 层级

```
USubsystem
├── UGameInstanceSubsystem     // 跟随 GameInstance 生命周期
├── UWorldSubsystem            // 跟随 World 生命周期
├── ULocalPlayerSubsystem      // 跟随 LocalPlayer 生命周期
└── UEngineSubsystem           // 跟随 Engine 生命周期（最长）
```

## 5.7.7 配置 GameInstance 类

```ini
; DefaultEngine.ini
[/Script/EngineSettings.GameMapsSettings]
GameInstanceClass=/Script/MyProject.MyGameInstance
```

```cpp
// 或在项目设置C++中
UCLASS()
class UMyProjectSettings : public UDeveloperSettings
{
    UPROPERTY(Config, EditAnywhere)
    TSubclassOf<UGameInstance> GameInstanceClass;
};
```

## 5.7.8 数据持久化方案

```cpp
// 方案1: USaveGame 系统
void UMyGameInstance::SaveData()
{
    UMySaveGame* SaveObj = Cast<UMySaveGame>(
        UGameplayStatics::CreateSaveGameObject(UMySaveGame::StaticClass()));
    SaveObj->Score = TotalScore;
    SaveObj->UnlockedLevels = UnlockedLevels;
    UGameplayStatics::SaveGameToSlot(SaveObj, TEXT("SaveSlot1"), 0);
}

void UMyGameInstance::LoadSavedData()
{
    if (UGameplayStatics::DoesSaveGameExist(TEXT("SaveSlot1"), 0))
    {
        UMySaveGame* LoadedGame = Cast<UMySaveGame>(
            UGameplayStatics::LoadGameFromSlot(TEXT("SaveSlot1"), 0));
        TotalScore = LoadedGame->Score;
        UnlockedLevels = LoadedGame->UnlockedLevels;
    }
}

// 方案2: 使用 GameInstance 本身存储临时数据
// (关卡切换期间保持，但进程结束后丢失)
GameInstance->TotalScore += LevelScore;

// 方案3: Config 文件持久化
UPROPERTY(Config)
FString PlayerName;  // 自动读写配置文件
```

## 5.7.9 关卡切换处理

```cpp
void UMyGameInstance::OnWorldChanged(UWorld* OldWorld, UWorld* NewWorld)
{
    Super::OnWorldChanged(OldWorld, NewWorld);

    if (OldWorld)
    {
        // 旧世界即将销毁
        // 保存需要传递的状态
        SaveTransitionData();
    }

    if (NewWorld)
    {
        // 新世界已创建
        // 恢复状态
        RestoreTransitionData();
    }
}

// 触发关卡切换的方式
UGameplayStatics::OpenLevel(this, TEXT("/Game/Maps/Level2"));

// 或使用 ServerTravel（网络游戏）
GetWorld()->ServerTravel(TEXT("/Game/Maps/Level2?listen"));
```

## 5.7.10 小结

`UGameInstance` 是进程级别的单例，跨越关卡切换始终存活，适合存储全局状态和管理跨关卡数据。Subsystem 机制允许模块化地扩展 GameInstance 的功能。数据持久化可结合 `USaveGame` 实现磁盘存储，或直接利用 GameInstance 内存实现关卡间传递。
