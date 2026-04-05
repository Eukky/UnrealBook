# 第17.2节 数据接口 (NiagaraDataInterface)

> **源码路径**：
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraDataInterface.h`
> - `Engine/Plugins/FX/Niagara/Source/NiagaraCore/Public/NiagaraDataInterfaceBase.h`
> - `Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraDataInterface*.h`

## 17.2.1 概述

`UNiagaraDataInterface`（DI）是 Niagara 与外部数据源交互的桥梁。它允许粒子系统读取/写入各种外部数据——网格体、纹理、曲线、物理场、骨骼网格等。

```
┌─────────────────────────────────────────────────┐
│          Data Interface 在 Niagara 中的角色        │
│                                                  │
│  Niagara Module (HLSL/VectorVM)                  │
│       │                                          │
│       │ 调用 DI 函数                              │
│       v                                          │
│  UNiagaraDataInterface                           │
│  ├── CPU: VectorVM 外部函数回调                   │
│  ├── GPU: HLSL 代码注入 + Buffer 绑定            │
│  └── 提供数据: Mesh顶点, 纹理采样, 曲线求值...    │
│       │                                          │
│       v                                          │
│  外部数据源                                       │
│  ├── UStaticMesh / USkeletalMesh                 │
│  ├── UTexture2D / UVolumeTexture                 │
│  ├── UCurveFloat / UCurveVector                  │
│  ├── Physics Collision                           │
│  ├── Grid2D / Grid3D (读写)                      │
│  └── Audio Spectrum / Spline / etc.              │
│                                                  │
└─────────────────────────────────────────────────┘
```

## 17.2.2 UNiagaraDataInterface 基类

```cpp
// Engine/Plugins/FX/Niagara/Source/Niagara/Classes/NiagaraDataInterface.h
UCLASS(Abstract, EditInlineNew)
class UNiagaraDataInterface : public UNiagaraDataInterfaceBase
{
    GENERATED_BODY()

public:
    //=== 函数注册（CPU VectorVM） ===
    virtual void GetFunctions(
        TArray<FNiagaraFunctionSignature>& OutFunctions) = 0;
    // 声明此 DI 提供的所有可调用函数

    virtual void GetVMExternalFunction(
        const FVMExternalFunctionBindingInfo& BindingInfo,
        void* InstanceData,
        FVMExternalFunction& OutFunc) = 0;
    // 将函数绑定到 VectorVM 的外部函数回调

    //=== GPU Shader 代码生成 ===
    virtual bool GetFunctionHLSL(
        const FNiagaraDataInterfaceGPUParamInfo& ParamInfo,
        const FNiagaraDataInterfaceGeneratedFunction& FunctionInfo,
        int FunctionInstanceIndex,
        FString& OutHLSL) = 0;
    // 生成 GPU 端调用的 HLSL 函数体

    virtual void GetParameterDefinitionHLSL(
        const FNiagaraDataInterfaceGPUParamInfo& ParamInfo,
        FString& OutHLSL) = 0;
    // 生成 GPU 端的参数/Buffer 声明

    //=== 实例数据管理 ===
    virtual int32 PerInstanceDataSize() const { return 0; }
    // 每个 Emitter 实例的私有数据大小

    virtual bool InitPerInstanceData(void* PerInstanceData,
        FNiagaraSystemInstance* SystemInstance) { return true; }
    // 初始化实例数据

    virtual void DestroyPerInstanceData(void* PerInstanceData,
        FNiagaraSystemInstance* SystemInstance) {}

    //=== Proxy（渲染线程数据） ===
    virtual FNiagaraDataInterfaceProxy* GetProxy() = 0;
    // 返回渲染线程端的 Proxy 对象

    //=== 相等性比较（合并优化） ===
    virtual bool Equals(const UNiagaraDataInterface* Other) const;
    virtual bool CopyToInternal(UNiagaraDataInterface* Destination) const;
};
```

## 17.2.3 内置 Data Interface 列表

```
┌─────────────────────────────────────────────────────┐
│            内置 Data Interface 分类                   │
├─────────────────────────────────────────────────────┤
│                                                      │
│ 网格体:                                              │
│ ├── UNiagaraDataInterfaceSkeletalMesh  (骨骼网格)    │
│ ├── UNiagaraDataInterfaceStaticMesh    (静态网格)    │
│ └── UNiagaraDataInterfaceMeshRendererInfo            │
│                                                      │
│ 纹理:                                                │
│ ├── UNiagaraDataInterfaceTexture       (2D 纹理)     │
│ ├── UNiagaraDataInterfaceCubeTexture   (立方体纹理)  │
│ └── UNiagaraDataInterfaceVolumeTexture (3D 纹理)     │
│                                                      │
│ 曲线:                                                │
│ ├── UNiagaraDataInterfaceCurve         (float 曲线)  │
│ ├── UNiagaraDataInterfaceVectorCurve   (Vector 曲线) │
│ ├── UNiagaraDataInterfaceVector4Curve  (Vector4 曲线)│
│ └── UNiagaraDataInterfaceColorCurve    (颜色曲线)    │
│                                                      │
│ Grid / RenderTarget (读写):                           │
│ ├── UNiagaraDataInterfaceGrid2DCollection            │
│ ├── UNiagaraDataInterfaceGrid3DCollection            │
│ ├── UNiagaraDataInterfaceRenderTarget2D              │
│ └── UNiagaraDataInterfaceRenderTargetVolume          │
│                                                      │
│ 物理/碰撞:                                           │
│ ├── UNiagaraDataInterfaceCollisionQuery              │
│ ├── UNiagaraDataInterfacePhysicsAsset                │
│ └── UNiagaraDataInterfaceRigidMeshCollisionQuery     │
│                                                      │
│ 其他:                                                │
│ ├── UNiagaraDataInterfaceSpline       (样条线)       │
│ ├── UNiagaraDataInterfaceCamera       (摄像机)       │
│ ├── UNiagaraDataInterfaceOcclusion    (遮挡查询)     │
│ ├── UNiagaraDataInterfaceVectorField  (向量场)       │
│ ├── UNiagaraDataInterfaceAudioSpectrum(音频频谱)     │
│ ├── UNiagaraDataInterfaceAudioPlayer  (音频播放)     │
│ ├── UNiagaraDataInterfaceCurlNoise    (Curl 噪声)    │
│ ├── UNiagaraDataInterfaceExport       (数据导出)     │
│ ├── UNiagaraDataInterfaceParticleRead (粒子读取)     │
│ ├── UNiagaraDataInterfaceArray*       (数组类型)     │
│ └── UNiagaraDataInterfaceLandscape    (地形)         │
│                                                      │
└─────────────────────────────────────────────────────┘
```

## 17.2.4 CPU 端使用：VectorVM 外部函数

```cpp
// 示例: 自定义 DI 的 CPU 端实现
class UMyCustomDI : public UNiagaraDataInterface
{
    GENERATED_BODY()

public:
    UPROPERTY(EditAnywhere)
    float MyParameter;

    // 1. 声明函数签名
    virtual void GetFunctions(
        TArray<FNiagaraFunctionSignature>& OutFunctions) override
    {
        FNiagaraFunctionSignature Sig;
        Sig.Name = TEXT("GetMyValue");
        Sig.Inputs.Add(FNiagaraVariable(
            FNiagaraTypeDefinition::GetFloatDef(), TEXT("InputX")));
        Sig.Outputs.Add(FNiagaraVariable(
            FNiagaraTypeDefinition::GetFloatDef(), TEXT("OutputValue")));
        Sig.bMemberFunction = true;
        Sig.bRequiresContext = false;
        OutFunctions.Add(Sig);
    }

    // 2. 绑定 VectorVM 函数
    virtual void GetVMExternalFunction(
        const FVMExternalFunctionBindingInfo& BindingInfo,
        void* InstanceData,
        FVMExternalFunction& OutFunc) override
    {
        if (BindingInfo.Name == TEXT("GetMyValue"))
        {
            OutFunc = FVMExternalFunction::CreateLambda(
                [this](FVectorVMExternalFunctionContext& Context)
                {
                    VectorVM::FExternalFuncInputHandler<float> InX(Context);
                    VectorVM::FExternalFuncRegisterHandler<float> OutVal(Context);

                    for (int32 i = 0; i < Context.GetNumInstances(); ++i)
                    {
                        float X = InX.GetAndAdvance();
                        OutVal.SetAndAdvance(X * MyParameter);
                    }
                });
        }
    }
};
```

## 17.2.5 GPU 端使用：HLSL 代码注入

```cpp
// 3. 生成 GPU HLSL 代码
virtual bool GetFunctionHLSL(...,
    FString& OutHLSL) override
{
    OutHLSL = TEXT(R"(
        void GetMyValue_{ParameterName}(float InX, out float OutValue)
        {
            OutValue = InX * MyParameter_{ParameterName};
        }
    )");
    return true;
}

// 4. 声明 GPU 参数
virtual void GetParameterDefinitionHLSL(...,
    FString& OutHLSL) override
{
    OutHLSL = TEXT(R"(
        float MyParameter_{ParameterName};
    )");
}
```

## 17.2.6 FNiagaraDataInterfaceProxy — 渲染线程代理

由于 Niagara 的 GPU 模拟在渲染线程执行，DI 需要一个线程安全的 Proxy：

```cpp
struct FNiagaraDataInterfaceProxy
{
    virtual ~FNiagaraDataInterfaceProxy() {}

    // 在渲染线程设置 Shader 参数
    virtual void SetShaderParameters(
        FRHICommandList& RHICmdList,
        FNiagaraShader* Shader,
        const void* InstanceData) {}

    // 提供 GPU Buffer
    virtual FRHIShaderResourceView* GetSRV() { return nullptr; }
    virtual FRHIUnorderedAccessView* GetUAV() { return nullptr; }
};
```

## 17.2.7 实例数据生命周期

```
DI 实例数据生命周期:
┌──────────────────────────────────────────┐
│                                           │
│  SystemInstance 创建                       │
│    │                                      │
│    ├── DI::PerInstanceDataSize() → N bytes│
│    │   → 分配 N bytes 实例数据             │
│    │                                      │
│    ├── DI::InitPerInstanceData()          │
│    │   → 初始化（如绑定 SkeletalMesh ref）  │
│    │                                      │
│    ├── 每帧 Tick:                          │
│    │   DI::PerInstanceTick()              │
│    │   → 更新实例数据                      │
│    │                                      │
│    ├── DI::PerInstanceTickPostSimulate()  │
│    │   → 模拟后处理                        │
│    │                                      │
│    └── SystemInstance 销毁                 │
│        DI::DestroyPerInstanceData()       │
│                                           │
└──────────────────────────────────────────┘
```

## 17.2.8 自定义 DI 开发清单

| 步骤 | 方法 | 说明 |
|------|------|------|
| 1 | 继承 `UNiagaraDataInterface` | 创建 DI 类 |
| 2 | `GetFunctions()` | 声明可调用函数签名 |
| 3 | `GetVMExternalFunction()` | 绑定 CPU 端实现 |
| 4 | `GetFunctionHLSL()` | 提供 GPU HLSL 函数体 |
| 5 | `GetParameterDefinitionHLSL()` | 声明 GPU 参数 |
| 6 | `PerInstanceDataSize()` | 指定实例数据大小 |
| 7 | `InitPerInstanceData()` | 初始化实例数据 |
| 8 | 实现 `FNiagaraDataInterfaceProxy` | 渲染线程数据代理 |
| 9 | `Equals()` / `CopyToInternal()` | 支持合并优化 |

## 17.2.9 小结

Data Interface 是 Niagara 可扩展性的核心机制。通过 DI，粒子系统可以：
- 从骨骼网格体表面生成粒子
- 采样纹理获取颜色/高度信息
- 读写 Grid 数据实现流体等高级效果
- 执行碰撞查询与物理交互
- 访问音频频谱驱动视觉效果
- 沿样条线分布粒子
