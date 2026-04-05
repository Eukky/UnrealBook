# 第10.3节 UPrimitiveComponent 的物理集成

## 源码路径
```
Engine/Source/Runtime/Engine/Classes/Components/PrimitiveComponent.h
Engine/Source/Runtime/Engine/Classes/PhysicsEngine/BodyInstance.h
Engine/Source/Runtime/Engine/Classes/PhysicsEngine/BodySetup.h
Engine/Source/Runtime/PhysicsCore/Public/BodyInstanceCore.h
Engine/Source/Runtime/PhysicsCore/Public/BodySetupCore.h
```

## 概述

在 UE5 中，所有可渲染且可参与物理模拟的组件都继承自 `UPrimitiveComponent`。从游戏对象到物理引擎的桥接通过 `FBodyInstance` → `Physics Proxy` → Chaos Solver 这一链路完成。本节分析这一桥接机制的完整数据流。

## 1. 从 Component 到物理引擎的桥接链

```
+-----------------------------------------------------------+
|  AActor                                                    |
|  └─ UPrimitiveComponent (可渲染 + 可碰撞组件)              |
|      ├─ UStaticMeshComponent                               |
|      ├─ USkeletalMeshComponent                             |
|      ├─ UShapeComponent (Box/Sphere/Capsule)               |
|      └─ ULandscapeHeightfieldCollisionComponent            |
+-----------------------------------------------------------+
           │ 持有
           v
+-----------------------------------------------------------+
|  FBodyInstance (每个 Component 至少一个)                     |
|  ├─ 物理属性 (质量、阻尼、重力开关...)                       |
|  ├─ 碰撞设置 (碰撞通道、响应类型)                           |
|  └─ 物理引擎句柄                                            |
+-----------------------------------------------------------+
           │ 创建/管理
           v
+-----------------------------------------------------------+
|  FSingleParticlePhysicsProxy                                |
|  ├─ GameThread Particle (GT 数据)                           |
|  └─ PhysicsThread Handle (PT 数据)                          |
+-----------------------------------------------------------+
           │ 注册到
           v
+-----------------------------------------------------------+
|  FPBDRigidsSolver (Chaos Solver)                            |
+-----------------------------------------------------------+
```

## 2. UPrimitiveComponent 物理相关接口

```cpp
// Engine/Source/Runtime/Engine/Classes/Components/PrimitiveComponent.h
class UPrimitiveComponent : public USceneComponent
{
    // ===== 核心物理数据 =====
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = Collision)
    FBodyInstance BodyInstance;  // 主刚体实例

    // ===== 碰撞设置 =====
    UPROPERTY()
    TEnumAsByte<ECollisionEnabled::Type> CollisionEnabled;

    // ===== 物理模拟控制 =====
    UFUNCTION(BlueprintCallable)
    void SetSimulatePhysics(bool bSimulate);

    UFUNCTION(BlueprintCallable)
    void AddForce(FVector Force, FName BoneName, bool bAccelChange);

    UFUNCTION(BlueprintCallable)
    void AddImpulse(FVector Impulse, FName BoneName, bool bVelChange);

    UFUNCTION(BlueprintCallable)
    void SetPhysicsLinearVelocity(FVector NewVel, bool bAddToCurrent);

    // ===== 碰撞事件 =====
    UPROPERTY(BlueprintAssignable)
    FComponentHitSignature OnComponentHit;

    UPROPERTY(BlueprintAssignable)
    FComponentBeginOverlapSignature OnComponentBeginOverlap;

    // ===== 物理初始化 =====
    virtual void CreatePhysicsState();  // 创建物理状态
    virtual void DestroyPhysicsState(); // 销毁物理状态

    // ===== 场景查询 =====
    virtual bool LineTraceComponent(FHitResult& OutHit, ...);
    virtual bool SweepComponent(FHitResult& OutHit, ...);
    virtual bool OverlapComponent(const FVector& Pos, ...);
};
```

## 3. FBodyInstance —— 物理实例核心

`FBodyInstance` 是连接 Component 和物理引擎的核心数据结构：

```cpp
// Engine/Source/Runtime/Engine/Classes/PhysicsEngine/BodyInstance.h
USTRUCT(BlueprintType)
struct FBodyInstance : public FBodyInstanceCore
{
    // ===== 碰撞配置 =====
    UPROPERTY(EditAnywhere, Category = Collision)
    FCollisionResponseContainer CollisionResponses;
    // 对每个碰撞通道的响应(Block/Overlap/Ignore)

    UPROPERTY(EditAnywhere, Category = Collision)
    TEnumAsByte<ECollisionChannel> ObjectType;
    // 此物体所属的碰撞通道

    // ===== 物理属性 =====
    UPROPERTY(EditAnywhere, Category = Physics)
    float MassInKgOverride;  // 质量覆盖(kg)

    UPROPERTY(EditAnywhere, Category = Physics)
    float LinearDamping;     // 线性阻尼

    UPROPERTY(EditAnywhere, Category = Physics)
    float AngularDamping;    // 角阻尼

    UPROPERTY(EditAnywhere, Category = Physics)
    float MaxAngularVelocity; // 最大角速度

    // ===== 物理材质 =====
    UPROPERTY(EditAnywhere, Category = Physics)
    TObjectPtr<UPhysicalMaterial> PhysMaterialOverride;

    // ===== 物理引擎句柄 =====
    // 指向 Chaos 粒子的句柄（运行时）
    FPhysicsActorHandle ActorHandle;

    // ===== 核心方法 =====
    void InitBody(UBodySetup* Setup, const FTransform& Transform,
                  UPrimitiveComponent* Owner, FPhysScene* Scene);
    void TermBody();

    void AddForce(const FVector& Force, bool bAllowSubstepping);
    void AddTorqueInRadians(const FVector& Torque);
    void SetLinearVelocity(const FVector& NewVel, bool bAddToCurrent);

    FTransform GetUnrealWorldTransform() const;
    void SetBodyTransform(const FTransform& NewTransform);
};
```

## 4. UBodySetup —— 碰撞几何定义

```cpp
// Engine/Source/Runtime/Engine/Classes/PhysicsEngine/BodySetup.h
UCLASS()
class UBodySetup : public UBodySetupCore
{
    // ===== 简单碰撞形状 =====
    UPROPERTY()
    FKAggregateGeom AggGeom;
    // 包含多个简单形状的集合：
    //   TArray<FKSphereElem>   球体
    //   TArray<FKBoxElem>      盒体
    //   TArray<FKSphylElem>    胶囊体
    //   TArray<FKConvexElem>   凸包

    // ===== 复杂碰撞 =====
    UPROPERTY()
    UModel* CollisionModel;  // 三角网格碰撞

    // ===== 碰撞类型 =====
    UPROPERTY(EditAnywhere, Category = Collision)
    TEnumAsByte<EBodyCollisionResponse::Type> CollisionReponse;

    // ===== Cook 后的碰撞数据 =====
    FBodySetupShapeIterator ShapeIterator; // 已烘焙的碰撞形状
};
```

### 碰撞形状的层级

```
碰撞形状类型：

简单碰撞 (Simple Collision)    复杂碰撞 (Complex Collision)
┌─────────────────────┐        ┌─────────────────────┐
│ FKSphereElem (球)    │        │ TriMesh (三角网格)   │
│ FKBoxElem (盒)       │        │  - 从渲染 Mesh 生成  │
│ FKSphylElem (胶囊)   │        │  - 用于精确碰撞      │
│ FKConvexElem (凸包)  │        │  - 开销较大          │
│ FKTaperedCapsule    │        │                      │
└─────────────────────┘        └─────────────────────┘

CollisionTraceFlag 决定使用哪种：
  CTF_UseDefault          使用默认
  CTF_UseSimpleAndComplex 都使用
  CTF_UseSimpleAsComplex  简单碰撞当复杂用
  CTF_UseComplexAsSimple  复杂碰撞当简单用
```

## 5. 物理状态创建流程

```
CreatePhysicsState() 调用链：

UPrimitiveComponent::CreatePhysicsState()
  │
  ├─ 获取 UBodySetup (从 Mesh 资产或手动设置)
  │
  ├─ FBodyInstance::InitBody(BodySetup, Transform, Owner, PhysScene)
  │   │
  │   ├─ 创建碰撞形状 (从 AggGeom 转换为 Chaos 形状)
  │   │   ├─ Sphere → Chaos::FImplicitSphere
  │   │   ├─ Box    → Chaos::FImplicitBox
  │   │   ├─ Convex → Chaos::FImplicitConvex
  │   │   └─ TriMesh→ Chaos::FImplicitTriangleMesh
  │   │
  │   ├─ 创建 Physics Proxy
  │   │   └─ FSingleParticlePhysicsProxy::Create()
  │   │       ├─ 创建 GameThread Particle
  │   │       └─ 设置质量/惯性/阻尼属性
  │   │
  │   └─ 注册到 Solver
  │       └─ Solver->RegisterObject(Proxy)
  │           ├─ 创建 PhysicsThread 粒子
  │           └─ 加入碰撞加速结构
  │
  └─ 设置碰撞响应通道
```

## 6. 力/冲量的传递路径

```
Blueprint: AddForce(FVector)
     │
     v
UPrimitiveComponent::AddForce()
     │
     v
FBodyInstance::AddForce()
     │
     v
通过 Physics Proxy 推送到物理线程
     │
     v
Chaos Particle::SetForce() / AddForce()
     │
     v
FPBDRigidsEvolutionGBF::IntegrateV()
     │  F = m * a
     │  v += (F/m) * dt
     v
位置更新 x += v * dt
```

## 7. 碰撞事件回调链

```
Chaos 碰撞检测
     │
     v
碰撞事件收集 (FCollisionEventData)
     │
     v
FPhysScene::DispatchPhysicsCollisionHit()
     │
     v
UPrimitiveComponent::DispatchBlockingHit()
     │
     v
OnComponentHit 委托广播
     │
     ├─ Blueprint Event: OnComponentHit
     └─ C++ 绑定的回调函数
```

## 8. SkeletalMesh 的物理集成

骨骼网格组件有多个 `FBodyInstance`，每个物理骨骼对应一个：

```
USkeletalMeshComponent 物理布局：
+--------------------------------------------------+
|  USkeletalMeshComponent                           |
|  ├─ FBodyInstance BodyInstance  (根刚体)          |
|  └─ UPhysicsAsset* PhysicsAsset                  |
|      └─ TArray<USkeletalBodySetup*> SkeletalBodies |
|          ├─ Body[0]: Pelvis   (胶囊)              |
|          ├─ Body[1]: Spine    (胶囊)              |
|          ├─ Body[2]: Head     (球体)              |
|          ├─ Body[3]: UpperArm_L (胶囊)            |
|          └─ ...                                   |
|      └─ TArray<UPhysicsConstraintTemplate*>       |
|          ├─ Constraint[0]: Pelvis-Spine (铰链)    |
|          ├─ Constraint[1]: Spine-Head (球关节)     |
|          └─ ...                                   |
+--------------------------------------------------+
```

## 9. Welding（焊接）机制

当子组件附加到父组件时，可以通过 Welding 将它们合并为单个刚体：

```cpp
// bAutoWeld = true 时的行为
// 子 Component 的碰撞形状会被添加到父 Component 的 Body 上

Parent Body:  [Box Shape]
               +
Child Body:   [Sphere Shape]
               =
Welded Body:  [Box Shape + Sphere Shape]  ← 单个物理刚体

// 优势：减少物理引擎中的刚体数量，降低求解开销
// 限制：焊接后子体不能独立模拟
```

## 10. 异步物理更新

```
游戏线程与物理线程的交互时序：

Frame N:
  GT: [Tick Components] → [Push to Physics] → [其他工作...]
  PT:                      [Simulate Frame N] → [写结果]

Frame N+1:
  GT: [Pull Physics Results] → [更新 Transform] → [Push...]
  PT:                           [Simulate Frame N+1]

物理结果延迟一帧到达游戏线程（默认行为）
可通过 bUseAsyncScene 和 FixedTimeStep 配置
```

## 关键类总结

| 类/结构体 | 所在模块 | 职责 |
|-----------|---------|------|
| `UPrimitiveComponent` | Engine | 可碰撞组件基类，持有 FBodyInstance |
| `FBodyInstance` | Engine | 单个刚体实例，桥接 Component 和 Chaos |
| `FBodyInstanceCore` | PhysicsCore | 引擎无关的刚体核心属性 |
| `UBodySetup` | Engine | 碰撞几何定义（Simple + Complex） |
| `FKAggregateGeom` | Engine | 简单碰撞形状集合 |
| `UPhysicsAsset` | Engine | 骨骼网格物理资产（多 Body + 约束） |
| `FSingleParticlePhysicsProxy` | Chaos | GT/PT 数据桥接代理 |
| `FPhysicsActorHandle` | PhysicsCore | Chaos 粒子句柄别名 |
