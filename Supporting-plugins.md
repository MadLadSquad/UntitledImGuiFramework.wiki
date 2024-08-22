Some applications may want to give the user the option to install third-party plugins that can extend the capabilities of the application. To achieve this in a nice way, the framework implements a light plugin loader interface that allows applications to load plugins in the form of shared libraries.

> [!NOTE]
> As with all code binaries, the plugins need to be compiled individually for each platform and they may need to be compiled with the same version of the framework, as the application.

## Creating a plugin
Coming soon!

## Listing standard plugins
A common aspect of adding plugin support to your application is setting a configuration file or directory from which plugins are loaded automatically.

We have decided to add this functionality to the `uvproj.yaml` file. Using this standard location for loading plugins makes development easier and also introduces a standard way for users to load plugins in multiple different applications.

The plugins are defined as string entries in the `plugins` array. Example `uvproj.yaml` file:
```yaml
plugins:
  linux:
    - myplugin.so
    - myplugin2.so
  macos:
    - myplugin.dylib
    - myplugin2.dylib
  windows:
    - myplugin.dll
    - myplugin2.dll
```

## The plugins interface
The `Plugins` interface defines functions that can be used to load the plugins. It looks like this:
```cpp
class Plugins
{
public:
    Plugins() noexcept = default;

    static bool load(String location) noexcept;
    static const std::vector<Plugin>& getPlugins() noexcept;
    static void loadStandard() noexcept;

    ~Plugins() noexcept;
};
```
The functions do the following:

1. `load` - manually loads a plugin from a plugin location as a string
1. `getPlugins` - Returns the list of loaded plugins
1. `loadStandard` - A helper function that loads all plugins defined in `uvproj.yaml`