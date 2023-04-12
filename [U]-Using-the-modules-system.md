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
  - Native bar interactions
  - Notifications
  - System wide theming
  - Opening links in the browser
  - Native file picker menus
  - [Exec integration](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Exec-submodule)
  - Fonts
  - Unix
    - DBus utilities
    - Polkit utilities
    - XDG integration
- Audio
- Video
- Networking

## Information before you start
Modules also have an interface related to them, the `Modules` interface. It controls the modules and their settings. There are 2 functions under it:
1. `data`
1. `save`

The second function, as you might have guessed, saves the module settings to `Config/Core/Modules.yaml`.

The first function simply returns a reference of type `ModuleSettings` that looks like this:
```cpp
struct ModuleSettings
{
    size_t maxTransactions = 100;
};
```
Every module entry contains information on how to use the different data presented here.