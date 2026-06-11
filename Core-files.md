On this page, we will list and explain what each of these core files does.

## Core/Components
The `Components` directory has the following files:

1. `InlineComponent` - Defines the abstract class for inline components. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Creating-and-using-the-UI-components)
1. `WindowComponent` - Defines the abstract class for window components. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Creating-and-using-the-UI-components)
1. `TitlebarComponent` - Defines the abstract class for title bar components. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Creating-and-using-the-UI-components)
1. `TitlebarBuilder` - Implements the `TitlebarBuilder` and `RadioBuilder` classes for building portable titlebar menus that integrate with the macOS global menu when available. The macOS-specific code lives in `TitlebarBuilder.mm`. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Building-better-titlebar-menus)
1. `Instance` - Defines the base `Instance` class. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Instance)

## Core/Interfaces
The `Interfaces` directory contains the following files:

1. `Input` - Defines the Input interface. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Input-interface)
1. `LayoutsInterface` - Defines the UI layouts interface. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Layouts)
1. `PluginInterface` - Defines the plugin interface. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Supporting-plugins)
1. `RendererInterface` - Defines the `Renderer` interface. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Renderer)
1. `WindowInterface` - Defines the `Window`. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Window-Interface)

## Core/Platform
The `Platform` directory contains the following files:

1. `WASM` - Platform-specific functions when targeting WASM

## Core/
The `Core` directory contains the following files:

1. `Core.hpp` - A bunch of header files that are widely used internally
1. `Defines.hpp` - Defines and constants that are used internally. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#coredefineshpp)
1. `Global` - Defines the global internal variable. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#coreglobal)
1. `Types.hpp` - Contains many type definitions and aliases. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#coretypeshpp)
1. `Utilities` - The Utilities interface is defined here. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Utility-interface)
1. `Allocator` - The framework's custom allocator implementation. Used to allow safe sharing of allocations between framework, application and plugins (especially on Windows). [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Memory-management)
1. `CDeallocation.hpp` - A header containing a struct that stores intermediate data for the C API. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#corecdeallocationhpp)
1. `FrameworkMain` - A bridge between the framework and the entry point application. The header declares the bridge functions while the `.cpp` file holds their implementation. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#coreframeworkmain)

## Modules/
The `Modules` folder contains the modules + `Modules.hpp`, which includes all modules.
[Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Using-the-modules-system)

### Modules/Manager
The `Manager` folder contains the `Modules` interface and the `ModulesManager` internal classes.
[Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Using-the-modules-system),
[Internal Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#modulesmanagermodulesmanager)

## Renderer
The `Renderer` folder contains the rendering code. The `Renderer` files define the internal renderer and the `RendererData` struct.
[Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#rendererrenderer)

The `Texture` files define the user-facing `Texture` class.

### Renderer/RendererUtils
The `RendererUtils` interface for building custom renderers. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/The-RendererUtils-interface).

### Renderer/GenericRenderer, Renderer/OpenGL, Renderer/Vulkan & Renderer/WebGPU
The `Renderer/GenericRenderer` folder contains a generic renderer interface, as well as a texturing interface, which are then inherited by the OpenGL, Vulkan and WebGPU renderers respectively.

Each folder has the following classes:

1. `<backend name>Renderer` - Contains rendering code for the given backend
1. `<backend name>Texture` - Contains texture code for the given backend

[Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#renderergenericrenderer).

## ImGui
This folder contains the following:

### ImGui
This class defines internal code that sets up dear imgui. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#imguiimgui)

### UImGuiExtensions
This class defines some glue code that integrates dear imgui with our own custom types. They currently implement:

1. `imgui_stdlib` functions for our own custom `FString` type

### ClientSideBar
An implementation of native dear imgui client-side bar window decorations.

## Window
The `Window` folder contains the code for `GenericWindow`, `GenericMonitor` and the default `GLFW` window implementation, as well as a small utility adapter `Window` class. The `GenericWindow/macOS/` subdirectory also contains Objective-C++ helpers used by `GenericWindow` implementations on macOS.

## Framework.hpp
Includes header files that are going to be used by all files generated under the `Source` directory.

## C/UImGuiCAPI.h
Includes all header files that are part of the C API. Included by `Framework.hpp`.
