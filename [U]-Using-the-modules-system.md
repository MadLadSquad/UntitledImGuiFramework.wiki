Here is a list of the documentation for the different modules:

1. Vulkan renderer submodule
1. [Locale module](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Localization-Module)
1. [Plotting module](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Plotting-module)
1. [Undo/Redo module](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Undo-Redo-module)
1. Audio module
1. Video module
1. Networking module
1. OS Module

## Information before you start
Modules also have an interface related to them, the `Modules` interface. It controls the modules and their settings. There are 2 functions under it:
1. `data`
1. `save`

The second function as you might have guessed saves the module settings to `Config/Core/Modules.yaml`

The first function simply returns a reference of type `ModuleSettings` that looks like this:
```cpp
struct ModuleSettings
{
    size_t maxTransactions = 100;
};
```
every module entry contains information on how to use the different data presented here