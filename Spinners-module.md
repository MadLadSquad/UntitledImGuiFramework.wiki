The [imspinner](https://github.com/dalerank/imspinner) library, provides spinners widgets for dear imgui, like these:

![spinners](https://user-images.githubusercontent.com/918081/224479266-8e90252f-40c7-41fc-8675-350097289b38.gif)

## Enabling the module
To enable the spinners module, you can either hard-code the `USE_SPINNER_MODULE` option in your `CMakeLists.txt` file by finding the following line: 
```cmake
option(USE_SPINNER_MODULE "Use the spinner module" OFF)
```
and modifying the line to look like this:
```cmake
option(USE_SPINNER_MODULE "Use the spinner module" ON)
```
Alternatively, you can also enable it through the CMake CLI:
```cmake
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DUSE_SPINNER_MODULE=ON
```

## Checking for the module
To check for the module at compile time, use the `UIMGUI_SPINNERS_MODULE_ENABLED` macro.

At runtime, use the `spinners` public boolean constant member of `ModulesManager`.
Finally, update your `uvproj.yaml` so that the `spinners` key under `enabled-modules` is set to true like this:
```yaml
name: "MyProject"
version: "1.0.0.0"
engine-version: "1.0.0.0"
enabled-modules:
  spinners: true
```

---

Next, in your source file, include the `Modules.hpp` like this:
```cpp
#include <Modules/Modules.hpp>
```

## Event safety
The entire module is flagged as event safe at `All initiated`.

## Testing out the module
In one of your widgets, add the following code to your tick function:
```cpp
ImSpinner::demoSpinners()
```
This will display all the available spinners, like the image at the start of the page.

## Learning the module
To learn more about this third party library, check out the [imspinner GitHub repository](https://github.com/dalerank/imspinner).