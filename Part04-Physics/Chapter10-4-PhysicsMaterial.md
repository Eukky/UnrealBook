# 第10.4节 物理材质与碰撞响应

## 源码路径
```
Engine/Source/Runtime/PhysicsCore/Public/PhysicalMaterials/PhysicalMaterial.h
Engine/Source/Runtime/Engine/Classes/Engine/EngineTypes.h       - ECollisionChannel
Engine/Source/Runtime/Engine/Classes/PhysicsEngine/BodyInstance.h - 碰撞响应
Engine/Source/Runtime/PhysicsCore/Public/PhysicsSettingsEnums.h
```

## 概述

UE5 的碰撞系统包含两个关键维度：**物理材质**（Physical Material）决定碰撞时的物理表现（摩擦力、弹性、密度等），**碰撞响应**（Collision Response）决定两个物体之间是否碰撞、是否产生重叠事件或完全忽略。本节分析这两个系统的源码实现。

## 1. UPhysicalMaterial —— 物理材质

```cpp
// Engine/Source/Runtime/PhysicsCore/Public/PhysicalMaterials/PhysicalMaterial.h
UCLASS(BlueprintType, Blueprintable, CollapseCategories)
class UPhysicalMaterial : public UObject
{
    // ===== 基础物理属性 =====

    // 摩擦系数 [0, 无上限]
    // 0 = 无摩擦(冰面), 1 = 高摩擦(橡胶)
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = PhysicalMaterial)
    float Friction;

    // 静摩擦系数（可选覆盖）
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = PhysicalMaterial)
    float StaticFriction;

    // 摩擦力组合模式
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = PhysicalMaterial)
    TEnumAsByte<EFrictionCombineMode::Type> FrictionCombineMode;
    // Average, Min, Multiply, Max

    // 弹性系数(恢复系数) [0, 1]
    // 0 = 完全非弹性碰撞, 1 = 完全弹性碰撞
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = PhysicalMaterial)
    float Restitution;

    // 弹性组合模式
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = PhysicalMaterial)
    TEnumAsByte<EFrictionCombineMode::Type> RestitutionCombineMode;

    // 密度 (g/cm^3, 水 = 1.0)
    // 用于从碰撞体积自动计算质量
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = PhysicalMaterial)
    float Density;

    // ===== Chaos Destruction 相关 =====

    // 材质强度参数（拉伸/压缩/剪切强度）
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "PhysicalMaterial|Strength")
    FPhysicalMaterialStrength Strength;

    // 破坏阈值修正器
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "PhysicalMaterial|DamageModifier")
    FPhysicalMaterialDamageModifier DamageModifier;

    // ===== 表面类型 =====
    UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = PhysicalProperties)
    TEnumAsByte<EPhysicalSurface> SurfaceType;
    // 用于脚步声、粒子效果等的表面类型标记
};
```

### 材质强度结构体

```cpp
USTRUCT(BlueprintType)
struct FPhysicalMaterialStrength
{
    // 拉伸强度 (MPa) - 材质能承受的拉力
    UPROPERTY(EditAnywhere, Category = "Strength")
    float TensileStrength;

    // 压缩强度 (MPa) - 材质能承受的压力
    UPROPERTY(EditAnywhere, Category = "Strength")
    float CompressionStrength;

    // 剪切强度 (MPa) - 材质能承受的剪切力
    UPROPERTY(EditAnywhere, Category = "Strength")
    float ShearStrength;
};
```

## 2. 摩擦力组合模式

当两个物体碰撞时，最终摩擦系数由两个材质的摩擦系数组合而来：

```
摩擦力组合模式 (EFrictionCombineMode)：

  Average:   μ = (μ_A + μ_B) / 2     ← 默认
  Min:       μ = min(μ_A, μ_B)
  Multiply:  μ = μ_A * μ_B
  Max:       μ = max(μ_A, μ_B)

组合优先级（从高到低）：
  Max > Multiply > Min > Average

示例：
  物体 A: Friction=0.5, CombineMode=Average
  物体 B: Friction=0.8, CombineMode=Max
  → 使用 Max 模式（优先级更高）
  → 最终摩擦 = max(0.5, 0.8) = 0.8
```

## 3. ECollisionChannel —— 碰撞通道

```cpp
// Engine/Source/Runtime/Engine/Classes/Engine/EngineTypes.h
UENUM(BlueprintType)
enum ECollisionChannel
{
    // ===== 引擎预定义通道 =====
    ECC_WorldStatic,          // 静态世界几何体
    ECC_WorldDynamic,         // 动态世界物体
    ECC_Pawn,                 // 角色 (Pawn)
    ECC_Visibility,           // 可见性追踪
    ECC_Camera,               // 摄像机碰撞
    ECC_PhysicsBody,          // 物理刚体
    ECC_Vehicle,              // 载具
    ECC_Destructible,         // 可破坏物体

    // ===== 自定义通道 (项目定义) =====
    ECC_GameTraceChannel1,    // 游戏自定义追踪通道 1
    ECC_GameTraceChannel2,    // 游戏自定义追踪通道 2
    // ... 最多 18 个自定义追踪通道

    ECC_EngineTraceChannel1,  // 引擎自定义追踪通道
    // ... 最多 6 个引擎追踪通道

    ECC_MAX = 32              // 最多 32 个通道
};
```

### 碰撞通道架构

```
碰撞通道系统：
+-----------------------------------------------------------+
|                 32 个碰撞通道槽位                            |
| [0-7]   引擎预定义    WorldStatic/Dynamic/Pawn/Camera/...  |
| [8-25]  游戏自定义    GameTraceChannel1-18                  |
| [26-31] 引擎自定义    EngineTraceChannel1-6                 |
+-----------------------------------------------------------+
         │
         v 每个 FBodyInstance 设置：
+-----------------------------------------------------------+
| ObjectType:  此物体属于哪个通道 (如 ECC_Pawn)              |
| Responses:   对其他 32 个通道分别设置响应类型               |
|   [WorldStatic] → Block                                    |
|   [WorldDynamic] → Block                                   |
|   [Pawn] → Overlap                                         |
|   [Visibility] → Block                                     |
|   [Camera] → Ignore                                        |
|   ...                                                      |
+-----------------------------------------------------------+
```

## 4. 碰撞响应类型

```cpp
UENUM(BlueprintType)
enum ECollisionResponse
{
    ECR_Ignore,    // 忽略 - 完全不检测碰撞
    ECR_Overlap,   // 重叠 - 检测碰撞但不产生物理阻挡
    ECR_Block,     // 阻挡 - 产生物理碰撞响应
    ECR_MAX
};
```

### 碰撞响应矩阵

```
碰撞响应需要双方都同意才能生效：

  物体A 对 B 的响应    物体B 对 A 的响应    最终效果
  ─────────────────    ─────────────────    ─────────
  Block                Block                Block (阻挡)
  Block                Overlap              Overlap (重叠)
  Block                Ignore               Ignore (忽略)
  Overlap              Overlap              Overlap (重叠)
  Overlap              Ignore               Ignore (忽略)
  Ignore               Ignore               Ignore (忽略)

原则：取两者中"最弱"的响应
  Block > Overlap > Ignore
```

## 5. FCollisionResponseContainer —— 碰撞响应容器

```cpp
// 存储对所有 32 个通道的响应
USTRUCT()
struct FCollisionResponseContainer
{
    // 每个通道的响应 (Block/Overlap/Ignore)
    // 使用紧凑的 2-bit 编码存储
    UPROPERTY(EditAnywhere, Category = Collision)
    TEnumAsByte<ECollisionResponse> WorldStatic;

    UPROPERTY(EditAnywhere, Category = Collision)
    TEnumAsByte<ECollisionResponse> WorldDynamic;

    UPROPERTY(EditAnywhere, Category = Collision)
    TEnumAsByte<ECollisionResponse> Pawn;

    // ... 其他通道

    // 批量设置
    void SetAllChannels(ECollisionResponse NewResponse);
    void SetResponse(ECollisionChannel Channel, ECollisionResponse Response);
    ECollisionResponse GetResponse(ECollisionChannel Channel) const;
};
```

## 6. Collision Preset（碰撞预设）

```
碰撞预设是常用碰撞配置的模板：

  ┌──────────────────┬──────────────┬──────────────────────┐
  │ 预设名            │ ObjectType   │ 关键响应              │
  ├──────────────────┼──────────────┼──────────────────────┤
  │ NoCollision      │ WorldStatic  │ 全部 Ignore          │
  │ BlockAll         │ WorldStatic  │ 全部 Block           │
  │ OverlapAll       │ WorldStatic  │ 全部 Overlap         │
  │ BlockAllDynamic  │ WorldDynamic │ 全部 Block           │
  │ OverlapAllDynamic│ WorldDynamic │ 全部 Overlap         │
  │ Pawn             │ Pawn         │ WorldStatic:Block    │
  │                  │              │ Pawn:Block           │
  │ CharacterMesh    │ Pawn         │ 大部分 Ignore        │
  │ PhysicsActor     │ PhysicsBody  │ 全部 Block           │
  │ Vehicle          │ Vehicle      │ 全部 Block           │
  │ Trigger          │ WorldDynamic │ 全部 Overlap         │
  └──────────────────┴──────────────┴──────────────────────┘
```

## 7. 碰撞过滤的运行时流程

```
碰撞过滤链路（从宽相到事件生成）：

1. Broad Phase AABB 交叠
     │
2. 碰撞通道过滤 (Channel Filter)
     │ 检查 A.ObjectType 对应 B 的响应
     │ 检查 B.ObjectType 对应 A 的响应
     │ 如果任一方为 Ignore → 跳过
     │
3. Collision Filter Callback (自定义过滤)
     │ FCollisionQueryFilterCallback
     │ 用户可注册自定义过滤逻辑
     │
4. Narrow Phase 精确碰撞检测
     │ 生成接触点 (Contact Points)
     │
5. 根据响应类型分发：
     ├─ Block → 物理碰撞求解 + OnComponentHit 事件
     └─ Overlap → OnComponentBeginOverlap 事件
```

## 8. 场景查询与碰撞通道

```cpp
// 场景查询使用碰撞通道进行过滤
// LineTrace 示例
bool UWorld::LineTraceSingleByChannel(
    FHitResult& OutHit,
    const FVector& Start,
    const FVector& End,
    ECollisionChannel TraceChannel,   // 追踪使用的通道
    const FCollisionQueryParams& Params)
{
    // TraceChannel 会与场景中物体的碰撞响应进行匹配
    // 只有物体对 TraceChannel 的响应为 Block 时才会命中
}

// LineTraceByObjectType 按物体类型查询
bool UWorld::LineTraceSingleByObjectType(
    FHitResult& OutHit,
    const FVector& Start,
    const FVector& End,
    const FCollisionObjectQueryParams& ObjectQueryParams)
{
    // 直接检查物体的 ObjectType 是否在查询集合中
}
```

## 9. 物理材质在 Chaos 中的应用

```
Chaos 碰撞求解中材质参数的使用：

接触约束求解:
  1. 获取接触点两侧的 PhysicalMaterial
  2. 组合摩擦系数: μ = Combine(μ_A, μ_B, CombineMode)
  3. 组合弹性系数: e = Combine(e_A, e_B, CombineMode)
  4. 法向冲量: J_n = -(1+e) * v_n / (1/m_A + 1/m_B)
  5. 摩擦冲量: J_t = clamp(J_t, -μ*J_n, μ*J_n)  // 库仑摩擦

密度 → 质量计算:
  Mass = Volume * Density * 1000  (Density 单位 g/cm^3)
  自动从碰撞形状体积和密度计算质量
```

## 10. EPhysicalSurface —— 表面类型

```cpp
// 可在项目设置中定义最多 62 个自定义表面类型
UENUM(BlueprintType)
enum EPhysicalSurface
{
    SurfaceType_Default,
    SurfaceType1,    // 例如: Wood
    SurfaceType2,    // 例如: Metal
    SurfaceType3,    // 例如: Concrete
    SurfaceType4,    // 例如: Grass
    // ... 最多到 SurfaceType62
    SurfaceType_Max
};

// 用途：在 HitResult 中获取表面类型
// 然后根据表面类型播放不同的音效/粒子效果
EPhysicalSurface SurfType = HitResult.PhysMaterial->SurfaceType;
switch (SurfType)
{
    case SurfaceType1: PlaySound("Wood_Impact"); break;
    case SurfaceType2: PlaySound("Metal_Impact"); break;
    // ...
}
```

## 关键类总结

| 类/结构体 | 职责 |
|-----------|------|
| `UPhysicalMaterial` | 物理材质定义（摩擦/弹性/密度/强度） |
| `FPhysicalMaterialStrength` | 材质力学强度（拉伸/压缩/剪切） |
| `FPhysicalMaterialDamageModifier` | 破坏阈值修正（用于 Destruction） |
| `ECollisionChannel` | 碰撞通道枚举（32 个槽位） |
| `ECollisionResponse` | 碰撞响应类型（Ignore/Overlap/Block） |
| `FCollisionResponseContainer` | 对所有通道的响应配置 |
| `EPhysicalSurface` | 表面类型标记（音效/特效分类） |
| `EFrictionCombineMode` | 摩擦力组合模式 |
