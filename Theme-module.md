The [UntitledImGuiTheme](https://github.com/MadLadSquad/UntitledImGuiTheme) library, provides functions to load and 
save dear imgui themes to a YAML format, as well as a widget to edit the current theme.

## Enabling the module
To enable the themes module, you can either hard-code the `USE_THEME_MODULE` option in your `CMakeLists.txt` file by 
finding the following line: 
```cmake
option(USE_THEME_MODULE "Compile in the UDE theme integration system for supporting theming in your application" OFF)
```
and modifying the line to look like this:
```cmake
option(USE_THEME_MODULE "Compile in the UDE theme integration system for supporting theming in your application" ON)
```
Alternatively, you can also enable it through the CMake CLI:
```cmake
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DUSE_THEME_MODULE=ON
```

Finally, update your `uvproj.yaml` so that the `spinners` key under `enabled-modules` is set to true like this:
```yaml
name: "MyProject"
version: "1.0.0.0"
engine-version: "1.0.0.0"
enabled-modules:
  theming: true
```

---

Next, in your source file, include the `Modules.hpp` like this:
```cpp
#include <Modules/Modules.hpp>
```

## Event safety
The entire module is flagged as event safe at `All ready`.

## Testing out the module
When the theming module is enabled, the framework will automatically load the theme under 
`Config/Theme/default.theme.yaml`. This theme contains all fields that can be changed. 
The values are the default dear imgui dark theme values.

The theme format is detailed [here](https://github.com/MadLadSquad/UntitledImGuiTheme/wiki/Theme-format).

The library API is specified [here](https://github.com/MadLadSquad/UntitledImGuiTheme/wiki/Using-the-library#api).