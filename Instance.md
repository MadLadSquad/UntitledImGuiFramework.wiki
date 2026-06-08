The Instance is the class that handles most of the operation of your application, as it is responsible for setting up 
core settings and UI events.

The instance persists through the whole runtime of the application and is used to instantiate UI components and global data.

## Symbols that belong to the instance
As said before, the `Instance` is a class. It contains the following member functions and variables:
```cpp
Instance() noexcept;

// Events of the instance
virtual void begin() = 0;
virtual void tick(float deltaTime) = 0;
virtual void end() = 0;
virtual ~Instance() noexcept;

virtual void onEventConfigureStyle(ImGuiStyle& style, ImGuiIO& io) = 0;

// Returns the global from the InitInfo struct
static void* getGlobal() noexcept;

// Returns a component given a type and ID
template<ComponentType cmpType>
static auto* getComponentByIDs(const FString& name, uint64_t id) noexcept;

// Casts the instance to a type for example from Parent to Child type
template<typename T>
static T* cast() noexcept;

// The InitInfo struct
InitInfo initInfo;

// Autohandlers for events
void beginAutohandle() const noexcept;
void tickAutohandle(float deltaTime) const noexcept;
void endAutohandle() const noexcept;

// Closes the application
static void shutdown() noexcept;

// CLI arguments
TVector<FString> arguments;
char** argv;
int argc;

// Application metadata from uvproj.yaml. Check out this page for more info: https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Config-files-and-folder-structure#the-uvprojyaml-file
FString applicationName;
FString applicationVersion;
FString engineVersion;

// Returns the currently active instance
static Instance* get() noexcept;

// Reopens uvproj.yaml and reloads the application metadata strings
void reloadApplicationMetadata() noexcept;
```
Additionally, the `InitInfo` struct looks like this:
```cpp
TVector<InlineComponent*> inlineComponents; // list of inline components
TVector<TitlebarComponent*> titlebarComponents; // list of title bar components
TVector<WindowComponent*> windowComponents; // list of window components

// Provide a global data struct to be shared with all components
void* globalData = nullptr;
bool bGlobalAllocatedOnHeap = true; // Set this to false if the global is a stack pointer

GenericRenderer* customRenderer = nullptr;
GenericTexture* customTexture = nullptr;
GenericWindow* customWindow = nullptr;

UImGui_CInitInfo* cInitInfo = nullptr;

FString frameworkLibraryDir = ".";
FString applicationDir = ".";
FString applicationLibraryDir = ".";

FString configDir = "../Config/";
FString projectDir = "../";

FString contentDir = "../Content/";

FString frameworkIncludeDir = "../Framework/";
FString applicationIncludeDir = "../Source/";
```
Finally, the `ComponentType` enum looks like this:
```cpp
UIMGUI_COMPONENT_TYPE_INLINE,
UIMGUI_COMPONENT_TYPE_TITLEBAR,
UIMGUI_COMPONENT_TYPE_WINDOW
``` 
The `InitInfo` struct and `ComponentType` enum are closely tied with the `Instance`. Comments for all of those classes 
are provided in the code.

For more information on the InitInfo, go [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Init-Info), for more information on component types, go [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Creating-and-using-the-UI-components).

## Event safety
The entire module is flagged as event safe at `Any time`, except for the following members of the `Instance`:

1. `getComponentByIDs()` - `Post-startup`
1. `onEventConfigureStyle` - `GUI`

> [!TIP]
> The application metadata strings from `uvproj.yaml` are listed as `post-construct`, but can actually become `Any time`, as long as you call `UImGui::Instance::reloadApplicationMetadata` after you've set up your [directory strings](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Init-Info#directory-strings).