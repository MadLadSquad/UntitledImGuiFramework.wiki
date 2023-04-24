Here is a list of the documentation for the different modules:
- [Locale](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Localization-Module)
- [Plotting](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Plotting-module)
- [Knobs](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Knobs-module)
- [Spinners](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Spinners-module)
- [Toggles](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Toggles-module)
- Text Utils
- Markdown
- [Undo/Redo](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Undo-Redo-module)
- [CLI Parser](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/CLI-Parser-module)
- OS
  - OS theming
  - Native bar interactions
  - Notifications
  - System wide theming
  - Opening links and URLs
  - Native file picker menus
  - [Exec integration](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Exec-submodule)
  - Fonts
  - Unix
    - DBus utilities
    - Polkit utilities
    - XDG integration
    - X11 integration
    - Wayland integration
- Audio
- Video
- Networking

## Information before you start
### Modules interface and config
Modules also have an interface related to them, the `Modules` interface. It controls the modules and their settings. There are 2 functions under it:
1. `data`
1. `save` - Saves the module settings to `Config/Core/Modules.yaml`
1. `get` - Returns a reference to the backend class

The `data` returns a reference of type `ModuleSettings` that looks like this:
```cpp
struct ModuleSettings
{
    size_t maxTransactions = 100;
};
```
Every module entry contains information on how to use the different data presented here.

## Checking if a module is enabled at runtime
Especially on Unix based systems, it often happens that the framework is packaged globally, this means, however, that you need to check for modules at run time, since they will all be enabled at compile time. To do this use the static member variables of the `Module` interface. They map exactly 1:1 with the module names defined in `uvproj.yaml` file.