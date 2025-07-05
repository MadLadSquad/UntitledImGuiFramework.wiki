## Examples
There are a number of examples for custom renderers in the [UntitledImGuiFramework](https://github.com/MadLadSquad/UntitledImGuiFramework) that you can use:

1. Basic OpenGL - [Built-in OpenGL renderer](https://github.com/MadLadSquad/UntitledImGuiFramework/tree/master/Framework/Renderer/OpenGL)
1. Basic Vulkan - [Built-in Vulkan renderer](https://github.com/MadLadSquad/UntitledImGuiFramework/tree/master/Framework/Renderer/Vulkan)
1. Basic WebGPU - [Built-in WebGPU renderer](https://github.com/MadLadSquad/UntitledImGuiFramework/tree/master/Framework/Renderer/WebGPU)
1. Basic Metal, DirectX11, DirectX12 and [bgfx](https://github.com/bkaradzic/bgfx) - [UImGuiRendererExamples](https://github.com/MadLadSquad/UImGuiRendererExamples)

## Tips
### Creating a compliant renderer
Here is a checklist for nice-to-have features we recommend you implement in your renderer:

1. Supporting V-Sync from the renderer settings
1. Supporting MSAA from the renderer settings
1. Supporting texture filtering in your custom texture renderers
1. Fill the renderer metadata strings if possible
1. Using `ImGui::GetStyle().Colors[ImGuiCol_WindowBg]` as the clear colour
1. Implementing robust framebuffer resizing
1. For custom dear imgui renderer backends(when using renderer abstractions like bgfx):
   - Adding support for multi-viewports
   - Supporting the dynamic font API from dear imgui 1.92
