Here is a list of the documentation for the different modules:

- [I18N](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/I18N-Module)
- [Plotting](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Plotting-module)
- [Knobs](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Knobs-module)
- [Spinners](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Spinners-module)
- [Toggles](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Toggles-module)
- [Text Utils](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Text-utils-module)
- [Undo/Redo](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Undo-Redo-module)
- [CLI Parser](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/CLI-Parser-module)
- [Theming](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Theme-module)
- OS
    - [Opening URLs and using file pickers](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Opening-URLs-and-using-file-pickers)
    - [Exec integration](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Exec-submodule)
    - Unix
        - [DBus utilities](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/DBus-utilities)
        - [XDG integration](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/XDG-Basedir-integration)

## Information before you start
### Shared modules
Shared modules are modules that are comprised of third party libraries that do not need to be compiled statically into 
the framework.

The following modules are library modules:
1. OS/Exec module
1. OS/Unix/XDGBasedir module
1. OS/Unix/DBusUtils module
1. CLIParser module
1. OS/Open module

When compiling in non-vendored mode, make sure that those libraries are available system-wide.

Additionally, package maintainers using source-based packaging formats should make sure that all library features are 
enabled.

### Modules interface and config
Modules also have an interface related to them, the `Modules` interface. It controls the modules and their settings. 
There are 2 functions under it:

1. `data` or `UImGui_Modules_data` in C
1. `save` or `UImGui_Modules_save` in C - Saves the module settings to `Config/Core/Modules.yaml`
1. `get` - Returns a reference to the backend class

The `data` returns a reference of type `ModuleSettings` that looks like this:
```cpp
struct ModuleSettings
{
    size_t maxTransactions = 100;

    // Prefixed with `<Application config location>/Theme/` and postfixed with `.theme.yaml` when the theming module
    // attempts to load a theme. An empty value disables theme auto-loading
    FString themeLocation = "";

    bool os;
    bool dbus;
    bool uexec;
    bool theming;
    bool i18n;
    bool undo_redo;
    bool plotting;
    bool knobs;
    bool spinners;
    bool toggles;
    bool text_utils;
    bool cli_parser;
    bool xdg;
    bool open;
};
```
Every module entry contains information on how to use the different data presented here. 

---

The booleans, at the bottom of the struct, can be used to check if a module is enabled at runtime. 
On Unix systems, where the 3-library layout is used(more information [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Understanding-the-framework-library-layout)), distributions may package the 
framework as a system-wide library. Because of this, however, all modules need to be enabled at compile time, as this 
may break specific applications.

For exactly this reason, runtime module checking is needed for per-project module settings. These booleans map 
almost 1:1 to the ones in `uvproj.yaml`.
