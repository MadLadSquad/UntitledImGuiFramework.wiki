The plotting module provides a bunch of plotting widgets to imgui. We use the 
[implot library](https://github.com/epezent/implot) to handle this functionality.

## Enabling the module
To enable the plotting module, you can either hard-code the `USE_PLOTTING_MODULE` option in your `CMakeLists.txt` 
file by finding the following line:
```cmake
option(USE_PLOTTING_MODULE "Use the plotting module" OFF)
```
and modifying the line to look like this:
```cmake
option(USE_PLOTTING_MODULE "Use the plotting module" ON)
```

Alternatively, you can also generate your project files using CMake options by running the following CMake command:
```sh
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DUSE_PLOTTING_MODULE=ON
```

Finally, update your `uvproj.yaml` so that the `plotting` key under `enabled-modules` is set to true like this:
```yaml
name: "MyProject"
version: "1.0.0.0"
engine-version: "1.0.0.0"
enabled-modules:
  plotting: true
```

---

Next, in your source file, include the `Modules.hpp` header in your components like this:
```cpp
#include <Modules/Modules.hpp>
```

## Event safety
The entire module is flagged as event safe at `All ready`

## Testing out the module
In one of your widgets, add the following code to your tick function
```cpp
ImGui::SetNextItemWidth(250);
if (ImPlot::BeginPlot("##Pie1", ImVec2(350, 350), ImPlotFlags_Equal | ImPlotFlags_NoMouseText))
{
    static const char* labels[] = { "Data 1", "Data 2" };
    double dt[] = { 10.0f, 12.0f };

    ImPlot::SetupAxis(ImAxis_X1, nullptr, ImPlotAxisFlags_NoDecorations);
    ImPlot::SetupAxis(ImAxis_Y1, nullptr, ImPlotAxisFlags_NoDecorations);
    ImPlot::SetupAxesLimits(0, 1, 0, 1, ImPlotCond_Always);

    ImPlot::SetupLegend(ImPlotLocation_North | ImPlotLocation_West, ImPlotLegendFlags_Horizontal);
    ImPlot::PlotPieChart(labels, dt, 2, 0.5, 0.5, 0.4, "%.3f", 90.0f, ImPlotPieChartFlags_Normalize);
    ImPlot::EndPlot();
}
```
and if you run your application, you will get some type of output like this:

<img style="width: initial; height: initial;" src="https://user-images.githubusercontent.com/40400590/201493596-53101e75-11ed-4acb-87b7-09a1da771902.png"/>

## Learning the module
To learn more about using implot, check out the [implot GitHub repository](https://github.com/epezent/implot).

## Checking for the module
To check for the module at compile time, use the `UIMGUI_PLOTTING_MODULE_ENABLED` macro.

Runtime checking can be done using the `plotting` member of the `ModuleSettings` struct. More info can be found 
[here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system#modules-interface-and-config).
