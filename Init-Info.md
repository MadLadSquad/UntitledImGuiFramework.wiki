The `InitInfo` struct in the `Instance.hpp` header is responsible for data needed to initialize the framework. The members of the struct can be seen below:
```cpp
struct InitInfo
{
    std::vector<InlineComponent*> inlineComponents;
    std::vector<TitlebarComponent*> titlebarComponents;
    std::vector<WindowComponent*> windowComponents;
 
    // Provide a global data struct to be shared with all components
    void* globalData = nullptr;
};
```
The 3 arrays contain generic pointers to the different components that should be rendered

The `globalData` void pointer contains data that you can fetch on demand in any component by calling `UImGui::Instance::getGlobal()`