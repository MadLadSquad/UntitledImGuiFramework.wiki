The OS module provides many utility headers and functions for working with the underlying operating system. The module also includes a wide variety of submodules:

- DBusUtils - Includes the UntitledDBusUtils library to make dealing with the C DBus API safer and easier
- UExec - Includes the [UntitledExec](https://github.com/MadLadSquad/UntitledExec) library for a cross-platform `exec`-like functions and utilities
- Theming - Includes the UntitledDETheme library and additional utilities for automatically dealing with system and application themes
- Notifications - Includes the [UntitledNotify](https://github.com/MadLadSquad/UntitledNotify) library for cross-flatform desktop notifications
- PolkitUtils - Includes the UntitledPolkitUtils library to make dealing with polkit easier
- UFontUtils - Includes the [UntitledFontUtils](https://github.com/MadLadSquad/UntitledFontUtils) library to make dealing with system fonts easier
- XDG Integration - Includes the [UntitledXDGBasedir](https://github.com/MadLadSquad/UntitledXDGBasedirs) library for handling usage of XDG base directories

To enable the module, modify your `CMakeLists.txt` file so that the following line:
```cmake
option(USE_OS_MODULE "Use the operating system module" OFF)
```
looks like this:
```cmake
option(USE_OS_MODULE "Use the operating system module" ON)
```
or enable it through the CMake CLI, like this:
```
cmake .. -DUSE_OS_MODULE=ON
```
Finally, enable it in your `uvproj.yaml` file like this
```yaml
name: "MyProject"
version: "1.0.0.0"
engine-version: "1.0.0.0"
enabled-modules:
  os: true
```

The module needs to stay enabled for any submodules to be enabled!

## Using the module
Coming soon!

## Checking for the module
To check for the module at compile time, use the `UIMGUI_OS_MODULE_ENABLED` macro.

Runtime checking can be done using the `os` member of the `ModuleSettings` struct. More info can be found [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system#modules-interface-and-config).
