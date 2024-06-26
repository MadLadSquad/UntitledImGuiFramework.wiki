In this page, we will detail the cross-platform exec module provided by our own [UntitledExec](https://github.com/MadLadSquad/UntitledExec) library.

Runtime checking can be done using the `uexec` member of the `ModuleSettings` struct. More info can be found [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system#modules-interface-and-config).

## Enabling in the build system
To enable it, enable the `ENABLED_UEXEC` option in your `Config/cmake/<project name>.cmake` file by adding the following line:
```cmake 
set(ENABLE_UEXEC ON)
```
Otherwise, simply add the following argument through the `cmake` CLI: `-DENABLE_UEXEC=ON` and don't forget to
also enable the OS module!

Finally, update your `uvproj.yaml` so that the `uexec` key under `enabled-modules` is set to true like this:
```yaml
name: "MyProject"
version: "1.0.0.0"
engine-version: "1.0.0.0"
enabled-modules:
  os: true
  uexec: true
```

## Event safety
The entire module is flagged as event safe at `Any time`.

## Using the library
The library has already been documented on its own GitHub repo's wiki 
[here](https://github.com/MadLadSquad/UntitledExec/wiki), simply skip the initial installation instructions since 
they're not relevant.

## Checking for the module
To check for the module at compile time, use the `UIMGUI_UEXEC_SUBMODULE_ENABLED` macro.

Runtime checking can be done using the `uexec` member of the `ModuleSettings` struct. More info can be found 
[here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system#modules-interface-and-config).
