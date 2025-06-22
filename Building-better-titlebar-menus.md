One of the many ubiquitous UI components in modern desktop applications is the titlebar menu. You already know that titlebar components can be used to build such a menu with dear imgui.

However, drawing the menu using raw dear imgui calls is not the best solution when building portable applications.

Why is it not the best solution? Introducing macOS and its global menu:

<img width="1470" alt="image" src="https://github.com/user-attachments/assets/63cd6b18-ab83-498a-ab5b-265ccf966934" />

It might not be apparent at first, especially for first-time macOS users, but the terminal emulator in the picture above actually renders a menu. Application menus on macOS are actually registered with a global OS menu that changes depending on the currently, focused application. This means that any application that wants to comply with macOS design guidelines has to stop rendering its own menu on macOS
and register its menu with the OS instead.

To solve this issue, with release 1.2 the titlebar menu builder was introduced. This class allows you to easily build menu bars that will be rendered with dear imgui on all platforms, except on macOS, where the menu will be registered directly with the operating system automatically.

## API overview
Then API consists of the `TitlebarBuilder` and the `RadioBuilder` class, which allow you to build out your menu with a fluent builder interface. They look like this:
```cpp
class RadioBuilder
{
public:
    explicit RadioBuilder(int& selectedIndex) noexcept;
    RadioBuilder& init(int& selectedIndex) noexcept;
    RadioBuilder& add(const FString& label, bool* bEnabled = nullptr);
};

class TitlebarBuilder
{
public:
    TitlebarBuilder& setBuildNativeOnMacOS(bool bBuildNativeOnMacOS) noexcept;
    TitlebarBuilder& setContext(void* data) noexcept;

    TitlebarBuilder& addMenuItem(const FString& label, const FString& hint = "", const TFunction<void(void*)>& f = [](void*) -> void {}, bool* bEnabled = nullptr) noexcept;
    TitlebarBuilder& addSeparator() noexcept;
    TitlebarBuilder& addSubmenu(const FString& label, const TitlebarBuilder& submenu, bool* bEnabled = nullptr) noexcept;
    TitlebarBuilder& addCheckbox(const FString& label, bool& bSelected, bool* bEnabled = nullptr);
    TitlebarBuilder& addRadioGroup(const RadioBuilder& submenu);

    void finish() noexcept;

    void render() noexcept;

    void clear() noexcept;
};
```

### Building basic menus
The member functions are as follows:

1. `setBuildNativeOnMacOS` - This functions allows you to toggle global menu integration on macOS. Does nothing on other platforms
1. `setContext` - Sets a `void*` context that can be consumed by on-click callback events for menu items
1. `addMenuItem` - Adds a menu item to the current titlebar builder instance. A menu item can have a string label, a string hint(for key bindings), a `void(void*)` callback function that will be called when the button is clicked and a `bool*` that controls whether the item can be clicked(if set to `nullptr` the item is not disabled)
1. `addSeparator` - Adds a separator
1. `addSubmenu` - Adds a submenu. Submenus are built by proving a label for the submenu and a constant reference to another `TitlebarBuilder`. It also has the same `bool* bEnabled` argument.
1. `addCheckbox` - Adds a checkbox. It can have a label and a pointer to a boolean that will be changed by the framework. It also has the same `bool* bEnabled` argument.

### Drawing radio buttons
To draw radio buttons, you need to submit a `RadioBuilder` instance.

The `init()` function or the single-argument constructor are used to initialise the `RadioBuilder` with its integer that is used to tell the different radio buttons apart.

The `add()` function adds a radio button. It can have a label and an optional `bool*` that controls whether the item can be clicked(if set to `nullptr` the item is not disabled).

Use `TitlebarBuilder::addRadioGroup()` to add the radio group to the menu.

> [!CAUTION]
> Failing to call the `init()` function or the single-argument constructor with a valid non-null pointer to an integer will result in an error. In such case the radio group will not be rendered

### Rendering the menu
Now that you know how to build a menu, we need to render it. The following functions deal with rendering the menu:

1. `finish` - finishes constructing the menu. Call this as the last function when building the menu
1. `render` - Renders the menu. Should be called every frame inside the tick event of a titlebar component.

> [!WARNING]
> When targeting an OS menu on macOS, there is a common issue where your first menu is with the name of your application. This is normal and is caused by macOS always requiring the first menu in the menu bar to be with the name of the application. Use the `__APPLE__` macro to conditionally create a submenu with an empty(`""`) label that will serve as your "Application menu".

> [!TIP]
> If you have a shortcut for a menu item that's registered through the `Input` interface, you can display it in the menu by setting the hint string of a menu item to the output of `Utility::keyToText(action, false)`

### Rebuilding the menu and reactivity
Due to the design of both dear imgui and the macOS OS menu API, it is currently impossible to have much reactivity in the menu, beyond dynamically changing whether a widget is enabled or disabled.

For use-cases which require dynamic changing of labels and more, the entire menu needs to be rebuilt from scratch by calling the `clear` function and building the menu in the same manner as before.

## Example
Here is an example menu:
```cpp
void MyApp::Title::begin()
{
    beginAutohandle();

    static bool bEnabled = false;

#ifdef __APPLE__
    .addSubmenu("", UImGui::TitlebarBuilder{}
        .addMenuItem("Quit", "LCMD+Q", [](void*) -> void { UImGui::Instance::shutdown(); })
    )
#endif
    .addSubmenu("File", UImGui::TitlebarBuilder{}
        .addMenuItem("Open", "LCMD+O")
        .addMenuItem("Save", "LCMD+S")
        .addSeparator()
        .addMenuItem("After separator")
        .addSubmenu("Test", UImGui::TitlebarBuilder{}
            .addMenuItem("A")
            .addMenuItem("B")
            .addSeparator()
            .addMenuItem("C", "", [](void*) -> void { Logger::log("C", ULOG_LOG_TYPE_WARNING); }, &bEnabled)
        )
        .addSeparator()
        .addCheckbox("Re-enable C", bEnabled)
        .addSeparator()
        .addRadioGroup(UImGui::RadioBuilder(i)
            .add("Apple")
            .add("Orange")
            .add("Pear")
            .add("Dragonfruit", &bEnabled)
        )
    ).addSubmenu("Testing", UImGui::TitlebarBuilder{}
        .addMenuItem("Open", "LCTRL+LCMD+LOpt+UpArr")
        .addMenuItem("Save", "LOpt+S")
        .addSeparator()
        .addMenuItem("After separator")
        .addSeparator()
    ).setBuildNativeOnMacOS(true).finish();
}
```

## Event safety
The event safety for most functions in the builder is `begin` and `post-begin`. The `render` function's event safety is `tick`.

## C API
A C API is also provided. It follows the basic C API development conventions, as defined [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/C-API-development).
