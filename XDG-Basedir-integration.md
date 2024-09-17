C and C++ integration with the 
[XDG Basedir specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html) is provided, 
when compiling on Unix platforms, by the [UntitledXDGBasedir](https://github.com/MadLadSquad/UntitledXDGBasedir) library.

## Enabling
To enable it, update your `uvproj.yaml` so that the `xdg` key under `enabled-modules` is set to `true` like this:
```yaml
name: "MyProject"
version: "1.0.0.0"
engine-version: "1.0.0.0"
enabled-modules:
  os: true
  xdg: true
```
Then, regenerate the modules cache by running the following command:
```
user $ ./UVKBuildTool --generate <project directory>
```
After that, refresh your CMake project with `cmake ..`!

## Event safety
The entire module is flagged as event safe at `Any time`

## Using the library
Check out the 
[UntitledXDGBasedir wiki](https://github.com/MadLadSquad/UntitledXDGBasedir/wiki). Initial installation instructions 
can be skipped, as they are not relevant. All compile options are turned on

## Checking for the module
To check for the module at compile time, use the `UIMGUI_XDG_BASEDIR_SUBMODULE_ENABLED` macro.

Runtime checking can be done using the `xdg` member of the `ModuleSettings` struct. More info can be found 
[here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system#modules-interface-and-config).

## C API
You can find out more about the [UntitledXDGBasedir](https://github.com/MadLadSquad/UnititledXDGBasedir) library's C API [here](https://github.com/MadLadSquad/UntitledXDGBasedir/wiki/Using-the-library#c-api-1).