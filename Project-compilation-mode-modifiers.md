Compilation mode modifiers are compilation options that modify the way the project is compiled in some way.

## `BUILD_VARIANT_STATIC` option
By default, `BUILD_VARIANT_STATIC` is left to `OFF`. When set to `ON` all shared libraries are converted to static ones, including the framework and project libraries. 

When set to `OFF` the behaviour is the following:
- Any platform
  - Shared `yaml-cpp`
  - Shared `freetype`
  - Any other library is compiled statically
- Unix systems
  - Shared Framework library
  - Shared Application library
  - Application executable
- Windows systems
  - Shared Framework library
  - Application executable

Meanwhile, when set to `ON`:
- Any platform - All libraries are compiled statically
- Unix systems - Framework, Application and Executable are compiled into the executable
- Windows systems - Framework and Executable are compiled into the executable

### Enabling static mode
To enable it, use the CMake CLI like this:
```bash
cmake .. -DBUILD_VARIANT_STATIC=ON
```
or hardcode the `CMakeLists.txt` file where the following line:
```cmake
option(BUILD_VARIANT_STATIC "Builds the Framework, application library(exists only on Unix) and executable into a single
    executable binary" OFF)
```
should look like this:
```cmake
option(BUILD_VARIANT_STATIC "Builds the Framework, application library(exists only on Unix) and executable into a single
    executable binary" ON)
```

### Exports
When enabled, the `UIMGUI_BUILD_VARIANT_STATIC` macro is defined.

## `BUILD_VARIANT_VENDOR` option
Coming soon!