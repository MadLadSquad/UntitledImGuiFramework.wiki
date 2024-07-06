In this page, we will list and explain what each of these core files does.

## Core/Components
The `Components` directory has the following files:

1. `InlineComponent` - Defines the abstract class for inline components. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Creating-and-using-the-UI-components)
1. `WindowComponent` - Defines the abstract class for window components. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Creating-and-using-the-UI-components)
1. `TitlebarComponent` - Defines the abstract class for title bar components. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Creating-and-using-the-UI-components)
1. `Instance` - Defines the base `Instance` class. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Instance)

## Core/Events
The `Events` directory contains the following files:

1. `Input` - Defines the Input interface. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Input-interface)
1. `Keys` - Defines key code constants for every key on a standard QWERTY keyboard.

## Core/Interfaces
The `Interfaces` directory contains the following files:

1. `RendererInterface` - Defines the `Renderer` interface. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Renderer)
1. `WindowInterface` - Defines the `Window`. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Window-Interface)

## Core/Platform
The `Platform` directory contains the following files:

1. `WASM` - Platform-specific function when targeting WASM

## Core/
The `Core` directory contains the following files:

1. `Core.hpp` - A bunch of header files that are widely used internally
1. `Defines.hpp` - Defines and constants that are used internally. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#coredefineshpp)
1. `Global` - Defines the global internal variable. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#coreglobal)
1. `Types.hpp` - Contains many type definitions and aliases. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#coretypeshpp)
1. `Utilities` - The Utilities interface is defined here. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Utility-interface)
1. `CDeallocation.hpp` - A header containing a struct that stores intermediate data for the C API. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#corecdeallocationhpp)

## Modules/
The `Modules` folder contains the modules + `Modules.hpp` which includes all modules. 
[Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system)

### Modules/Manager
The `Manager` folder contains the `Modules` interface and the `ModulesManager` internal classes. 
[Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system), 
[Internal Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#modulesmanagermodulesmanager)

## Renderer
The `Renderer` folder contains the rendering code. The `Renderer` files define the internal renderer and the `RendererData` struct. 
[Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#rendererrenderer)

### Renderer/ImGui/ImGui
This class defines internal code that sets up dear imgui. 
[Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#rendererimguiimgui)

### Renderer/Utils
The `Utils` folder contains the following files:

1. `Texture` - The texture class used to load images. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Additional-ImGui-features#texture-class)
1. `Window` - The internal Window class. [Documentation](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Important-internal-classes#rendererutilswindow)

It also contains a `macOS` subdirectory that provides us with the platform functionality for the `Window` interface, by calling a number of Objective-C functions.

## Framework.hpp
Includes header files that are going to be used by all files generated under the `Source` directory.

## C/UImGuiCAPI.h
Includes all header files part of the C API. Included by `Framework.hpp`.
