The framework includes an OpenGL, Vulkan and WebGPU renderers. Though these renderers are fine for most applications, usages that require more advanced rendering, including basic features such as having multiple pipelines, are impossible to achieve with the built-in renderers.

This is why with release 1.1 of the framework, the entire renderer abstraction was reworked to allow projects to plug in their own custom rendering solutions.

# Configuration
In order to start using a custom renderer, you need to configure your `Config/Core/Renderer.yaml` file so that the `renderer` field is set to `custom`. More information can be found [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Renderer#settings).

In code, renderer backends are represented using the `RendererType` enum, which looks like this:
```cpp
enum UImGui_RendererType
{
    UIMGUI_RENDERER_TYPE_OPENGL,
    UIMGUI_RENDERER_TYPE_VULKAN_WEBGPU,
    UIMGUI_RENDERER_TYPE_CUSTOM,
    UIMGUI_RENDERER_TYPE_COUNT,
    UIMGUI_RENDERER_TYPE_ALT_NAMES_COUNT
};
```
So setting the renderer type to `custom` automatically switches this variable to `UIMGUI_RENDERER_TYPE_CUSTOM`. 

A custom renderer also has access to the `custom-renderer` field which can be parsed using a callback that will be introduced in the following page.