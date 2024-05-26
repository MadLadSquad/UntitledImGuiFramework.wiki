In this page, we will detail the cross-platform `dbus-utils` module provided by our own 
[UntitledDBusUtils](https://github.com/MadLadSquad/UntitledDBusUtils) library.

Runtime checking can be done using the `dbus` member of the `ModuleSettings` struct. More info can be found 
[here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system#modules-interface-and-config).

## Enabling in the build system
To enable it, simply change the source code of the `CMakeLists.txt` file to this:
```cmake
option(ENABLE_DBUS_UTILS "Compile in additional utility functions that make using the C DBus API safer" ON)
```
Otherwise, simply add the following argument through the `cmake` CLI: `-DENABLE_DBUS_UTILS=ON` and don't forget to also 
enable the OS module!

Finally, update your `uvproj.yaml` so that the `dbus` key under `enabled-modules` is set to true like this:
```yaml
name: "MyProject"
version: "1.0.0.0"
engine-version: "1.0.0.0"
enabled-modules:
  os: true
  dbus: true
```

## Event safety
The entire module is flagged as event safe at `Any time`.

## Using the library
The library has already been documented on its own GitHub repo's [wiki](https://github.com/MadLadSquad/UntitledDBusUtils/wiki/Home).

## Checking for the module
To check for the module at compile time, use the `UIMGUI_OPEN_SUBMODULE_ENABLED` macro.

Runtime checking can be done using the `dbus` member of the `ModuleSettings` struct. More info can be found 
[here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system#modules-interface-and-config).
