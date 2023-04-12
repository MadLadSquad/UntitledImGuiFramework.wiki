Here, we will document important internal classes.

## Core/Defines.hpp
The `Defines.hpp` header contains the following definitions:
1. Defines `__declspec(dllimport)`/`__declspec(dllexport)` when compiling for Windows
1. Defines the `std_filesystem` macro, to make working with older compilers that support `std::filesystem` as part of `std::experimental::filesystem` possible
1. Defines the `IMGUI_START` macro that is called as the first thing in the entry point

Additionally, it defines the `ComponentState` enum:
```cpp
/**
 * @brief The ComponentState enum defines 3 fields that represent the event state of the given component, the given
 * component can then check its own state(if in PAUSED or RUNNING state) and call specific components of its event
 * functions. The OFF state is there to make it easy to fully shut down a component until the program closes
 */
enum ComponentState
{
    // The component is not running but its events are still running
    UIMGUI_COMPONENT_STATE_PAUSED,
    // The component is running
    UIMGUI_COMPONENT_STATE_RUNNING,
    // The component is not running and its events are not running, only the constructor and destructor are called
    UIMGUI_COMPONENT_STATE_OFF,
};
```
And the `ComponentType` enum:
```cpp
/**
 * @brief An enum that defines component types to be used by various functions
 * @var UIMGUI_COMPONENT_TYPE_INLINE - Defines an inline component
 * @var UIMGUI_COMPONENT_TYPE_TITLEBAR - Defines a titlebar component
 * @var UIMGUI_COMPONENT_PYE_WINDOW - Defines a window component
 */
enum [[maybe_unused]] ComponentType
{
    UIMGUI_COMPONENT_TYPE_INLINE,
    UIMGUI_COMPONENT_TYPE_TITLEBAR,
    UIMGUI_COMPONENT_TYPE_WINDOW
};
```

## Core/Global
This class defines the `Global` class, which stores global data used internally, such as pointers to the `Instance` and `RendererInternal` classes and the single instances of the `WindowInternal` and `ModulesManager` classes.

It also has the `init` member function, which is equivalent to the `Begin` event listed on the [Internal Event Safety page](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Internal-events-and-event-safety).

## Core/Types.hpp
It defines the following types:
```cpp
struct UIMGUI_PUBLIC_API FVector2
{
    float x{};
    float y{};
};

struct UIMGUI_PUBLIC_API FVector
{
    float x{};
    float y{};
    float z{};
};

struct UIMGUI_PUBLIC_API FVector4
{
    float x{};
    float y{};
    float z{};
    float w{};
};

typedef std::string FString;
typedef const char* String;
```
and also calls `using namespace UVKLog;` to remove the `UVKLog` namespace when logging

## Modules/Manager/ModulesManager
This file defines the internal `ModulesManager` class, the `Modules` interface and the `ModuleSettings` struct.

The `ModulesManager` class manages module settings, which module is enabled at runtime and at compile time and managing the modules' lifetime.

It looks like this:
```cpp
class ModulesManager
{
private:
    ModuleSettings settings;
#ifdef UIMGUI_LOCALE_MODULE_ENABLED
    LocaleManager localeManager{};
#endif

#ifdef UIMGUI_UNDO_MODULE_ENABLED
    StateTracker stateTracker{};
#endif

    void init();
    void initModules();
    void save() const noexcept;
};
```
Reference:
1. `init` - Loads module settings
1. `initModules` - Initializes modules with the settings
1. `save` - saves settings to `Modules.yaml`

## Renderer/Renderer
The internal `Renderer` class looks like this:
```cpp
class UIMGUI_PUBLIC_API RendererInternal
{
public:
    void start() noexcept;
    void stop() noexcept;
private:
    FString vendorString;
    FString apiVersion;
    FString driverVersion;
    FString gpuName;

    void loadConfig();
    void saveConfig() const noexcept;

    RendererData data{};
};
```
Reference:
1. `start` - Initializes and starts the renderer
1. `stop` - Destroys the renderer and deallocates all renderer data
1. The 4 strings - GPU information that can be fetched using the renderer interface
1. `loadConfig` - Loads the renderer config file, `Renderer.yaml`
1. `saveConfig` - Saves the renderer data stored in the `data` field to `Renderer.yaml`

## Renderer/ImGui/ImGui
The `GUIRenderer` class contains internal functions that set up dear imgui through the different stages of the render loop. It looks like this:
```cpp
class GUIRenderer
{
public:
    static void init(GLFWwindow* glfwwindow, const std::string& ini);
    static void beginUI(float deltaTime);
    static void beginFrame();
    static void shutdown();
};
```
Reference:
1. `init` - Creates an imgui context, sets up themes and style, calls the `begin` events of the components and the instance
1. `beginUI` - Called at the beginning of every render loop iteration
1. `beginFrame` - Starts a new imgui frame
1. `shutdown` - Cleans up imgui resources

