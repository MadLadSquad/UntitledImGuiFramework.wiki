The `Renderer` interface defines 2 functions as listed below:
1. `data`
1. `saveSettings`

The first function returns a reference to the `RendererData` struct that looks like this:
```cpp
struct RendererData
{
    bool bVulkan = false;               // Enables the vulkan submodule
    bool bUsingVSync = true;            // Enables V-Sync, defaults to true
    uint32_t msaaSamples = 8;           // The number of samples for MSAA, supersampling
    bool bSampleRateShading = false;    // A boolean that if set to true enables sample rate shading, simply MSAA on shaders
    float sampleRateShadingMult = 0.0f; // Multiplier for sample rate shading, the higher = less performance but more quality
};
```
you can see descriptions in the code comments above

The `saveSettings` function saves the settings in this struct to the Renderer config file under `Config/Core/Renderer.yaml`