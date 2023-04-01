The [imgui-knobs](https://github.com/altschuler/imgui-knobs) library provides knob widgets to dear imgui like these:

![knobs](https://user-images.githubusercontent.com/956928/164050142-96a8dde4-7d2e-43e4-9afe-14ab48eac243.png)

# Enabling the module
To enable the knobs module, you can either hard-code the `USE_PLOTTING_MODULE` option in your `CMakeLists.txt` file by finding the following line:
```cmake
option(USE_KNOBS_MODULE "Use the plotting module" OFF)
```
and setting it to this:
```cmake
option(USE_KNOBS_MODULE "Use the plotting module" ON)
```
Alternatively, you can also use CMake options trough the CLI:
```cmake
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DUSE_KNOBS_MODULE=ON
```

---

Next, include the `Modules.hpp` header in your components, like this:
```cpp
#include <Modules/Modules.hpp>
```

## Testing out the module
In one of your widgets, add the following code to your tick function:
```cpp
static float value = 0;

if (ImGuiKnobs::Knob("Volume", &value, -6.0f, 6.0f, 0.1f, "%.1fdB", ImGuiKnobVariant_Tick)) {
    // value was changed
}
```
compile and run

## Learning the module
To learn more about the knobs module, navigate to the [imgui-knobs github repository](https://github.com/altschuler/imgui-knobs)
