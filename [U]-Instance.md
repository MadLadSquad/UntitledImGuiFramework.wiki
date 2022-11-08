The Instance is the class that handles most of the operation of your application as it is responsible for setting up important settings and the UI events.

The instance persists trough the whole runtime of the application and is used to instantiate UI components and global data

## Symbols that belong to the instance
As said before, the `Instance` is a class, it contains the following member functions and variables
```cpp
Instance() noexcept;
virtual void begin() = 0;
virtual void tick(float deltaTime) = 0;
virtual void end() = 0;
virtual ~Instance() noexcept;

virtual void onEventConfigureStyle(ImGuiStyle& style, ImGuiIO& io) = 0; // An event that when called configures styling information for the UI

static void* getGlobal() noexcept; // Returns the global structure provided in the init info

template<ComponentType cmpType>
static auto* getComponentByIDs(const FString& name, uint64_t id); // Retrieves a component given its identifiers

template<typename T>
static T* cast(); // Casts an `Instance*` to a `Subclass*`

InitInfo initInfo; // A struct containing information on how the framework needs to be initialized

void beginAutohandle() noexcept; // Used to automatically handle downstream begin events
void tickAutohandle(float deltaTime) noexcept; // Used to automatically handle downstream tick events
void endAutohandle() noexcept; // Used to automatically handle downstream end events
```
additionally the `InitInfo` struct
```cpp
std::vector<InlineComponent*> inlineComponents; // list of inline components
std::vector<TitlebarComponent*> titlebarComponents; // list of titlebar components
std::vector<WindowComponent*> windowComponents; // list of window components

// Provide a global data struct to be shared with all components
void* globalData = nullptr;
```
and the `ComponentType` enum
```cpp
UIMGUI_COMPONENT_TYPE_INLINE,
UIMGUI_COMPONENT_TYPE_TITLEBAR,
UIMGUI_COMPONENT_TYPE_WINDOW
``` 
are closely tied with the `Instance`. Comments for all of those classes are provided in the code

For more information on the InitInfo, go [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Init-Info), for more information on component types, go [here]()