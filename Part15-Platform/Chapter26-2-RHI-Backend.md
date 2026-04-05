# 第26.2节 各平台 RHI 后端选择

> **源码路径**：`Engine/Source/Runtime/RHI/` & `Engine/Source/Runtime/Renderer/Private/`

---

### 26.2.1 RHI 后端映射

| 平台 | 默认 RHI | 可选 RHI | 说明 |
|------|---------|---------|------|
| Windows | D3D12 | D3D11, Vulkan | D3D12 为 UE5 默认 |
| Linux | Vulkan | OpenGL | Vulkan 为首选 |
| macOS | Metal | — | 仅支持 Metal |
| iOS | Metal | — | 仅支持 Metal |
| Android | Vulkan | OpenGL ES 3.1 | 高端设备优先 Vulkan |
| PlayStation | AGC (GNM) | — | 平台专属 API |
| Xbox | D3D12 | — | 平台定制 D3D12 |
| Nintendo Switch | NVN / Vulkan | — | 平台专属 API |

### 26.2.2 RHI 选择机制

```cpp
// 运行时 RHI 创建（简化流程）
FDynamicRHI* PlatformCreateDynamicRHI()
{
    // 1. 检查命令行参数 -d3d11, -d3d12, -vulkan, -metal
    // 2. 检查 DefaultGraphicsRHI 配置
    // 3. 回退到平台默认值

    #if PLATFORM_WINDOWS
        return new FD3D12DynamicRHI();      // 默认
    #elif PLATFORM_ANDROID
        if (SupportsVulkan())
            return new FVulkanDynamicRHI();
        else
            return new FOpenGLDynamicRHI();  // 回退
    #endif
}
```

### 26.2.3 Feature Level

```
ERHIFeatureLevel:
  ES3_1    → OpenGL ES 3.1 / Vulkan Mobile   (移动端)
  SM5      → D3D11 / Vulkan Desktop           (PC 标准)
  SM6      → D3D12 / Vulkan 1.3              (PC 高端，支持光追)
```
