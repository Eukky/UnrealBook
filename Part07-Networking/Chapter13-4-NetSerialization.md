# 第13.4节 网络序列化

> **源码路径**：`Engine/Source/Runtime/Engine/Classes/Engine/NetSerialization.h`
> **核心类**：`FBitWriter`、`FBitReader`、`FArchive`

---

## 1. 位流序列化

UE5 网络层使用位级别（Bit-Level）序列化而非字节级别，以最大化带宽利用率：

```cpp
// 位写入器
class FBitWriter : public FArchive
{
public:
    // 写入指定位数的值
    void WriteBit(uint8 Value);
    void Serialize(void* Data, int64 Num);  // 按字节
    void SerializeBits(void* Data, int64 NumBits);  // 按位
    void SerializeInt(uint32& Value, uint32 Max);   // 范围压缩

    // 当前写入位置
    int64 GetNumBits() const;
    int64 GetNumBytes() const;
};

// 位读取器
class FBitReader : public FArchive
{
public:
    uint8 ReadBit();
    void Serialize(void* Data, int64 Num);
    void SerializeBits(void* Data, int64 NumBits);
    void SerializeInt(uint32& Value, uint32 Max);

    int64 GetBitsLeft() const;
};
```

---

## 2. 范围压缩 (SerializeInt)

```cpp
// 当已知值的范围时，用最少的位存储
// 值范围 [0, Max)
Writer.SerializeInt(Value, 100);
// 100 需要 7 位 (2^7 = 128 > 100)
// 节省: 32位 → 7位

// 示例
Writer.SerializeInt(Health, 101);    // 0-100 → 7 bits
Writer.SerializeInt(AmmoCount, 31);  // 0-30  → 5 bits
Writer.SerializeInt(TeamId, 4);      // 0-3   → 2 bits
```

---

## 3. 自定义 NetSerialize

对于需要特殊序列化的结构体，可以实现 `NetSerialize`：

```cpp
USTRUCT()
struct FMyNetData
{
    GENERATED_BODY()

    UPROPERTY()
    FVector Location;

    UPROPERTY()
    float Health;

    UPROPERTY()
    uint8 Flags;

    // 自定义网络序列化
    bool NetSerialize(FArchive& Ar, class UPackageMap* Map,
                      bool& bOutSuccess)
    {
        // 位置: 量化压缩
        bOutSuccess = SerializeQuantizedVector(Ar, Location, FVector::ZeroVector);

        // 生命值: 压缩到 0-100 范围
        uint8 CompressedHealth = FMath::Clamp(
            FMath::RoundToInt(Health), 0, 100);
        Ar.SerializeBits(&CompressedHealth, 7);
        if (Ar.IsLoading())
        {
            Health = CompressedHealth;
        }

        // Flags: 直接写 8 位
        Ar.SerializeBits(&Flags, 8);

        return true;
    }
};

// 注册自定义序列化
template<>
struct TStructOpsTypeTraits<FMyNetData> : public TStructOpsTypeTraitsBase2<FMyNetData>
{
    enum { WithNetSerializer = true };
};
```

---

## 4. 常见压缩策略

### 4.1 向量量化

```cpp
// 位置压缩 (约 1cm 精度)
bool SerializeQuantizedVector(FArchive& Ar, FVector& Vector,
                               FVector DefaultValue)
{
    // 将 float 量化为 int, 减少传输位数
    // X: 20 bits (-524288 ~ 524287 cm)
    // Y: 20 bits
    // Z: 20 bits
    // 总计: 60 bits vs 原始 96 bits
}
```

### 4.2 旋转压缩

```cpp
// 旋转压缩 (CompressedRotation)
void FRotator::SerializeCompressed(FArchive& Ar)
{
    // Yaw:   16 bits (65536 步 ≈ 0.005° 精度)
    // Pitch: 16 bits
    // Roll:  8 bits (通常不需要高精度)
    // 总计: 40 bits vs 原始 96 bits
}

// 更紧凑: SerializeCompressedShort
// Yaw: 8 bits, Pitch: 8 bits, Roll: 8 bits
// 总计: 24 bits (约 1.4° 精度)
```

### 4.3 布尔打包

```cpp
// 多个布尔值打包为位域
uint8 Flags = 0;
Flags |= (bIsRunning    ? 1 : 0) << 0;
Flags |= (bIsCrouching  ? 1 : 0) << 1;
Flags |= (bIsAiming     ? 1 : 0) << 2;
Flags |= (bIsReloading  ? 1 : 0) << 3;
Ar.SerializeBits(&Flags, 4);
// 4 个布尔 → 4 bits vs 4 bytes
```

---

## 5. FArchive 网络序列化适配

```cpp
// FArchive 的网络模式方法
class FArchive
{
public:
    bool IsLoading() const;   // 读取（反序列化）
    bool IsSaving() const;    // 写入（序列化）
    bool IsNetArchive() const; // 是否是网络 Archive

    // 序列化运算符（需要自定义时重载）
    friend FArchive& operator<<(FArchive& Ar, FMyType& Value);
};
```

---

## 6. 属性比较与增量序列化

```
属性复制不是每帧发送全部数据，而是只发送变更:

帧 1:
    Health: 100  [首次] → 发送 "Health = 100"
    Ammo:   30   [首次] → 发送 "Ammo = 30"
    Pos:    (0,0,0) [首次] → 发送

帧 2:
    Health: 100  [未变] → 不发送
    Ammo:   29   [变更] → 发送 "Ammo = 29"
    Pos:    (1,0,0) [变更] → 发送

帧 3:
    Health: 80   [变更] → 发送 "Health = 80"
    Ammo:   29   [未变] → 不发送
    Pos:    (2,0,0) [变更] → 发送
```

变更检测通过 `FObjectReplicator` 维护的 Shadow State（上次发送值的副本）实现。

---

## 7. 网络版本兼容

```cpp
// 通过 CustomVersion 处理版本差异
Ar.UsingCustomVersion(FMyNetworkVersion::GUID);

if (Ar.CustomVer(FMyNetworkVersion::GUID) >= FMyNetworkVersion::AddedNewField)
{
    Ar << NewField;
}
```

---

## 8. 小结

UE5 的网络序列化以位级别精度操作，通过 `FBitWriter`/`FBitReader` 实现高效的带宽利用。范围压缩（`SerializeInt`）、向量量化、旋转压缩等策略大幅减少传输数据量。自定义 `NetSerialize` 接口允许开发者对特殊数据类型进行深度优化。增量序列化机制确保只传输变更的属性，进一步降低网络开销。
