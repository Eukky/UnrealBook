# 第6.2节 各平台实现：D3D11、D3D12、Vulkan、Metal

> **源码路径**：
> - `Engine/Source/Runtime/D3D12RHI/`
> - `Engine/Source/Runtime/VulkanRHI/`
> - `Engine/Source/Runtime/Apple/MetalRHI/` (Metal)
> - `Engine/Source/Runtime/Windows/D3D11RHI/`
> **核心类**：`FD3D12DynamicRHI`、`FVulkanDynamicRHI`、`FMetalDynamicRHI`、`FD3D11DynamicRHI`

---

## 1. 后端架构总览

每个图形 API 后端以独立模块实现 `FDynamicRHI` 接口：

```
Engine/Source/Runtime/
    ├── D3D12RHI/           # Direct3D 12 后端（Windows/Xbox 主力）
    │   ├── Private/
    │   │   ├── D3D12Device.h
    │   │   ├── D3D12Adapter.h
    │   │   ├── D3D12CommandContext.h
    │   │   ├── D3D12CommandList.h
    │   │   ├── D3D12Allocation.h
    │   │   └── D3D12Descriptors.h
    │   └── Public/
    ├── VulkanRHI/           # Vulkan 后端（Linux/Android/Windows 可选）
    │   └── Private/
    │       ├── VulkanDynamicRHI.h
    │       ├── VulkanDevice.h
    │       ├── VulkanCommandBuffer.h
    │       └── VulkanDescriptorSets.h
    ├── Windows/D3D11RHI/    # Direct3D 11 后端（Legacy）
    └── Apple/MetalRHI/      # Metal 后端（macOS/iOS）
```

---

## 2. FD3D12DynamicRHI — Direct3D 12 后端

D3D12 是 UE5 在 Windows/Xbox 上的默认后端，充分利用了低层 API 的显式控制特性。

### 2.1 设备初始化

```cpp
// Engine/Source/Runtime/D3D12RHI/Private/D3D12Adapter.h
class FD3D12Adapter
{
    TRefCountPtr<IDXGIAdapter> DxgiAdapter;
    TRefCountPtr<ID3D12Device> RootDevice;      // ID3D12Device 主设备
    TArray<FD3D12Device*> Devices;               // 多 GPU 节点设备
    // ...
};

// Engine/Source/Runtime/D3D12RHI/Private/D3D12Device.h
class FD3D12Device
{
    FD3D12Adapter* ParentAdapter;
    TRefCountPtr<ID3D12Device> Device;
    FD3D12CommandListManager DirectCommandListManager;   // Graphics 队列
    FD3D12CommandListManager AsyncComputeCommandListManager; // Async Compute 队列
    FD3D12CommandListManager CopyCommandListManager;     // Copy 队列
    // Descriptor Heap 管理
    FD3D12DescriptorManager OfflineDescriptorManager;
    FD3D12OnlineHeap OnlineCBVSRVUAVHeap;
};
```

### 2.2 关键架构特征

```
FD3D12DynamicRHI
    ├── FD3D12Adapter (DXGI Adapter 抽象)
    │   └── FD3D12Device (每个 GPU 节点)
    │       ├── CommandListManager (Graphics/Compute/Copy 三个队列)
    │       ├── DescriptorHeap (CBV/SRV/UAV, Sampler, RTV, DSV)
    │       ├── FD3D12CommandContext (命令上下文)
    │       └── 内存分配器 (D3D12MA / Custom Allocator)
    └── Pipeline State Cache
```

- **显式命令队列**：Graphics、AsyncCompute、Copy 三路并行
- **Descriptor 管理**：离线/在线 Heap 分层，支持 Bindless
- **内存管理**：使用 D3D12 Memory Allocator (D3D12MA) 进行子分配
- **Enhanced Barriers**：UE5 支持 D3D12 Enhanced Barriers 实现更细粒度的资源状态跟踪

---

## 3. FVulkanDynamicRHI — Vulkan 后端

Vulkan 后端服务于 Linux、Android 以及 Windows 的可选渲染路径。

### 3.1 设备初始化

```cpp
// Engine/Source/Runtime/VulkanRHI/Private/VulkanDynamicRHI.h
class FVulkanDynamicRHI : public FDynamicRHI
{
    VkInstance Instance;
    TArray<FVulkanDevice*> Devices;
    FVulkanDevice* Device;  // 当前活跃设备
    // ...
};

// Engine/Source/Runtime/VulkanRHI/Private/VulkanDevice.h
class FVulkanDevice
{
    VkDevice Device;
    VkPhysicalDevice Gpu;
    FVulkanQueue* GraphicsQueue;
    FVulkanQueue* ComputeQueue;
    FVulkanQueue* TransferQueue;
    FVulkanDescriptorSetManager DescriptorSetManager;
    FVulkanMemoryManager MemoryManager;
};
```

### 3.2 关键架构特征

```
FVulkanDynamicRHI
    ├── VkInstance
    ├── FVulkanDevice
    │   ├── VkDevice + VkPhysicalDevice
    │   ├── 队列族 (Graphics / Compute / Transfer)
    │   ├── FVulkanCommandBufferManager
    │   ├── FVulkanDescriptorSetManager
    │   │   └── Descriptor Pool 池化分配
    │   ├── FVulkanMemoryManager
    │   │   └── VMA (Vulkan Memory Allocator) 集成
    │   └── FVulkanPipelineCache
    └── Validation Layer (Debug 模式)
```

- **Command Buffer 池化**：预分配 Command Buffer 池，避免频繁创建销毁
- **Descriptor Set 管理**：使用多 Pool 策略，支持动态和固定 Descriptor
- **Pipeline Cache**：持久化 VkPipelineCache 到磁盘加速后续启动
- **Render Pass 兼容性**：自动管理 VkRenderPass 和 Framebuffer 缓存

---

## 4. FMetalDynamicRHI — Metal 后端

Metal 后端用于 macOS 和 iOS 平台。

### 4.1 关键架构特征

```
FMetalDynamicRHI
    ├── id<MTLDevice> (Metal 设备)
    ├── MTLCommandQueue (命令队列)
    ├── FMetalCommandEncoder
    │   ├── Render Command Encoder
    │   ├── Compute Command Encoder
    │   └── Blit Command Encoder
    ├── FMetalStateCache (Pipeline State 缓存)
    └── FMetalHeapAllocator (堆内存分配)
```

- **Command Encoder 模式**：Metal 使用 Encoder 模型，每种操作类型对应不同 Encoder
- **自动引用计数**：Metal 资源使用 Objective-C ARC 管理生命周期
- **Tile-Based Deferred Rendering**：iOS 上优化 Tile 内存访问
- **Metal 3 支持**：UE5 支持 Mesh Shader（Object/Mesh Function）和 Ray Tracing

---

## 5. FD3D11DynamicRHI — Direct3D 11 后端

D3D11 后端作为 Legacy 支持存在，其 API 较高层，无需显式管理资源状态和同步。

```
FD3D11DynamicRHI
    ├── ID3D11Device
    ├── ID3D11DeviceContext (Immediate Context)
    │   └── 所有命令直接通过 Immediate Context 提交
    ├── 状态缓存 (PSO 模拟)
    └── DXGI SwapChain
```

- **Immediate Context**：所有渲染命令通过单一 Immediate Context 串行执行
- **驱动自动管理**：资源状态转换、内存分配由驱动隐式处理
- **Feature Level**：对应 `ERHIFeatureLevel::SM5`

---

## 6. 各后端差异对比

```
+------------------+----------+----------+--------+--------+
| 特性             | D3D12    | Vulkan   | Metal  | D3D11  |
+------------------+----------+----------+--------+--------+
| 命令队列模型     | 多队列   | 多队列   | 单队列 | 单Context|
| 资源状态管理     | 显式     | 显式     | 自动   | 隐式   |
| 内存管理         | 显式     | 显式     | 半自动 | 隐式   |
| Descriptor 模型  | Heap     | Set/Pool | Arg    | Bind   |
|                  |          |          | Buffer | Slot   |
| Async Compute    | 原生     | 原生     | 支持   | 有限   |
| Ray Tracing      | DXR 1.1  | VK_KHR   | Metal 3| 不支持 |
| Mesh Shader      | 支持     | 扩展     | Metal 3| 不支持 |
| Pipeline Cache   | PSO磁盘 | VkCache  | MTL    | 无     |
|                  | 缓存     | 持久化   | 缓存   |        |
| Feature Level    | SM5/SM6  | SM5/SM6  | SM5    | SM5    |
+------------------+----------+----------+--------+--------+
```

---

## 7. 设备初始化统一流程

无论哪个后端，初始化都遵循相同的调用序列：

```
PlatformCreateDynamicRHI()
    |
    v
+-- IDynamicRHIModule::CreateRHI()
|       → 创建对应平台的 FDynamicRHI 子类
|
+-- FDynamicRHI::Init()
|       → 创建设备、队列、Heap 等核心对象
|       → 初始化 Pipeline State Cache
|       → 注册 Pixel Format 支持信息
|
+-- FDynamicRHI::PostInit()
|       → 初始化 PixelFormat 信息表
|       → 创建默认资源（空纹理等）
|
+-- RHI 就绪，上层可提交命令
```

---

## 8. 平台选择策略

引擎启动时根据以下因素选择 RHI 后端：

1. **编译时平台宏**：`PLATFORM_WINDOWS`、`PLATFORM_LINUX`、`PLATFORM_APPLE` 等
2. **命令行参数**：`-d3d12`、`-vulkan`、`-d3d11` 显式指定
3. **配置文件**：`DefaultEngine.ini` 中的 `[/Script/WindowsTargetPlatform.WindowsTargetSettings]`
4. **硬件检测**：检查 GPU 驱动版本、Feature Level 支持

```ini
; DefaultEngine.ini 示例
[/Script/WindowsTargetPlatform.WindowsTargetSettings]
DefaultGraphicsRHI=DefaultGraphicsRHI_DX12
```

---

## 9. 小结

各平台 RHI 后端通过继承 `FDynamicRHI` 基类、实现 `IRHICommandContext` / `IRHIComputeContext` 接口来完成对底层图形 API 的适配。D3D12 和 Vulkan 作为新一代低层 API，提供了更多显式控制能力（多队列、显式同步、显式内存管理），而 Metal 和 D3D11 则在某些方面提供了更高层的自动化。UE5 的 RHI 设计巧妙地在这些差异之上提供了统一的抽象层。
