In this page, we will list and explain what each of these core files does.

## Core/Components
The `Components` directory has the following files:
1. `InlineComponent` - Defines the abstract class for inline components
1. `WindowComponent` - Defines the abstract class for window components
1. `TitlebarComponent` - Defines the abstract class for titlebar components
1. `Instance` - Defines the base `Instance` class

## Core/Events
The `Events` directory contains the following files:
1. `Input` - Defines the Input interface
1. `Keys` - Defines key code constants for every key on a standard QWERTY keyboard

## Core/Interfaces
The `Interfaces` directory contains the following files:
1. `RendererInterface` - Defines the `Renderer` interface
1. `WindowInterface` - Defines the `Window`

## Core/Threads
The `Threads` directory contains the code behind logic threads

## Core/
The `Core` directory contains the following files:
1. `Core.hpp` - A bunch of header files that are widely used internally
1. `Defines.hpp` - Defines and constants that are used internally
1. `Global` - Defines the global internal variable
1. `Types.hpp` - Contains many type definitions and aliases
1. `Utilities` - The Utilities interface is defined here

## Modules/
The `Modules` folder contains the modules + `Modules.hpp` which includes all modules.

### Modules/Manager
The `Manager` folder contains the `Modules` interface and the `ModulesManager` internal classes.

## Renderer
The `Renderer` folder contains the rendering code. The `Renderer` files define the internal renderer and the `RendererData` struct.

### Renderer/ImGui/ImGui
This class defines internal code that sets up dear imgui.

### Renderer/Utils
The `Utils` folder contains the following files:
1. `Texture` - The texture class used to load images
1. `Window` - The internal Window class

## Framework.hpp
Includes header files that are going to be used by all files generated under the `Source` directory.
