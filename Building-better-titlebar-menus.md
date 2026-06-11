One of the many ubiquitous UI components in modern desktop applications is the titlebar menu. You already know that titlebar components can be used to build such a menu with dear imgui.

However, drawing the menu using raw dear imgui calls is not the best solution when building portable applications.

Why is it not the best solution? Introducing macOS and its global menu:

<img width="1470" alt="image" src="https://github.com/user-attachments/assets/63cd6b18-ab83-498a-ab5b-265ccf966934" />

It might not be apparent at first, especially for first-time macOS users, but the terminal emulator in the picture above actually renders a menu. Application menus on macOS are actually registered with a global OS menu that changes depending on the currently focused application. This means that any application that wants to comply with macOS design guidelines has to stop rendering its own menu on macOS
and register its menu with the OS instead.

To solve this issue, with release 1.2, the titlebar menu builder was introduced. This class allows you to easily build menu bars that will be rendered with dear imgui on all platforms, except on macOS, where the menu will be registered directly with the operating system automatically.

## API overview
The API consists of the `TitlebarBuilder` and the `RadioBuilder` class, which allow you to build out your menu with a fluent builder interface. They look like this:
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

    TitlebarBuilder& addAppMenuDefaultItems();
    TitlebarBuilder& addWindowMenuDefaultItems();
    TitlebarBuilder& addEditMenuDefaultItems();

    void finish() noexcept;

    void renderFull() noexcept;
    void renderInline() noexcept;

    void clear() noexcept;
};
```

### Building basic menus
The member functions are as follows:

1. `setBuildNativeOnMacOS` - This function allows you to toggle global menu integration on macOS. Does nothing on other platforms
1. `setContext` - Sets a `void*` context that can be consumed by on-click callback events for menu items
1. `addMenuItem` - Adds a menu item to the current titlebar builder instance. A menu item can have a string label, a string hint (for key bindings), a `void(void*)` callback function that will be called when the button is clicked and a `bool*` that controls whether the item can be clicked (if set to `nullptr`, the item is not disabled)
1. `addSeparator` - Adds a separator
1. `addSubmenu` - Adds a submenu. Submenus are built by providing a label for the submenu and a constant reference to another `TitlebarBuilder`. It also has the same `bool* bEnabled` argument.
1. `addCheckbox` - Adds a checkbox. It can have a label and a pointer to a boolean that will be changed by the framework. It also has the same `bool* bEnabled` argument.

### Drawing radio buttons
To draw radio buttons, you need to submit a `RadioBuilder` instance.

The `init()` function or the single-argument constructor is used to initialise the `RadioBuilder` with its integer that is used to tell the different radio buttons apart.

The `add()` function adds a radio button. It can have a label and an optional `bool*` that controls whether the item can be clicked (if set to `nullptr`, the item is not disabled).

Use `TitlebarBuilder::addRadioGroup()` to add the radio group to the menu.

> [!CAUTION]
> Failing to call the `init()` function or the single-argument constructor with a valid non-null pointer to an integer will result in an error. In such a case, the radio group will not be rendered.

### Rendering the menu
Now that you know how to build a menu, we need to render it.

First, you need to finish building the menu. Run the `finish` function as the last call when building your menu.

Once the menu is finished, you need to render it. Rendering is done every frame inside the tick event of a titlebar component. We have 2 functions that do that:

1. `renderFull` - If rendering using dear imgui, this function automatically creates a dear imgui main menu bar widget and automatically renders the menu inside it.
1. `renderInline` - Only renders the widgets that are inside the menu. This is useful for integrating the output of the menu builder with the [client-side bar feature](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Client-side-bar).

Other than the added convenience of calling `renderFull`, there are no differences between these functions.

> [!WARNING]
> When targeting an OS menu on macOS, there is a common issue where your first menu is named after your application. This is normal and is caused by macOS always requiring the first menu in the menu bar to be the name of the application. Use the `__APPLE__` macro to conditionally create a submenu with an empty (`""`) label that will serve as your "Application menu".

> [!TIP]
> If you have a shortcut for a menu item that's registered through the `Input` interface, you can display it in the menu by setting the hint string of a menu item to the output of `Utility::keyToText(action, false)`

> [!TIP]
> Consider using the [client-side bar feature](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Client-side-bar) if you also want to render custom UI inside your header bar.

### Rebuilding the menu and reactivity
Due to the design of both dear imgui and the macOS OS menu API, it is currently impossible to have much reactivity in the menu, beyond dynamically changing whether a widget is enabled or disabled.

For use cases which require dynamic changing of labels and more, the entire menu needs to be rebuilt from scratch by calling the `clear` function and building the menu in the same manner as before.

## Complying with macOS standards
For your application to comply with the design language of macOS, it needs to have some more components displayed on its menu.

### The application menu
The application menu is the first menu of your application's menu bar. It is always visible and is always named after your application, no matter the name you submit to macOS.

There are some items that are required to be in the application menu, for example, an `About <application>` button, a `Quit <application>` button, or a `Services` submenu. Some applications can have additional menu items. For example, Safari also offers options for opening the settings or for clearing the browsing history:

<img width="321" alt="image" src="https://github.com/user-attachments/assets/b376f7aa-247a-4271-8836-cefe2bf64a72" />

You can generate these defaults using the `addAppMenuDefaultItems()` function inside your application menu:

<img width="260" alt="image" src="https://github.com/user-attachments/assets/442b9114-20d8-4ad9-be9f-71fba446830e" />

In development builds, or when the correct fields in the `Info.plist` file are not set, your `About <application>` popup might look like this:

<img width="311" alt="image" src="https://github.com/user-attachments/assets/126150bd-d9b8-496c-9b2b-88bbbac836ee" />

Make sure to set strings such as `NSHumanReadableCopyright`, `CFBundleName`, `CFBundleVersion` or `CFBundleShortVersionString` in your `Info.plist` file. This way, macOS can generate an `About <application>` popup for your application automatically. Example:

<img width="311" alt="image" src="https://github.com/user-attachments/assets/d28cd2f3-ff62-4d56-b672-4de410bc6db2" />

> [!CAUTION]
> The function needs to be called for the first submenu of your application.

### The `Edit` menu
The edit menu is a common menu that most applications have. It should deal with tasks related to editing something in your application such as copy/paste, undo/redo, etc.

Applications on macOS should provide an `Edit` menu with the following default items:

<img width="283" alt="image" src="https://github.com/user-attachments/assets/19941d78-1561-47cf-a44d-67e2079caaa7" />

You can add the default items using the `addEditMenuDefaultItems()` function.

> [!CAUTION]
> The function needs to be called for a submenu that is already named `Edit`

> [!NOTE]
> The macOS design guidelines mention that the `Edit` menu should always be after the `File` menu or in case a `File` menu does not exist, directly after the application menu.

### The `Window` menu
Applications on macOS should have a `Window` menu that adds more advanced window controls, compared to the traffic light buttons. Your application might also add custom items to it. For example, Safari adds buttons to control tab arrangement:

<img width="714" alt="image" src="https://github.com/user-attachments/assets/4329105d-849b-4840-b42c-ad808a74c911" />

You can add the default items using the `addWindowMenuDefaultItems()` function:

<img width="563" alt="image" src="https://github.com/user-attachments/assets/23397a7b-ae15-4a1a-819f-c1df37194837" />

> [!CAUTION]
> The function needs to be called for a submenu that is already named `Window`

> [!NOTE]
> The `Window` menu is generally placed last, before the `Help` menu.

### The `Help` menu
On macOS, applications have to display a `Help` menu as their last menu. This menu consists of a search bar that can be used to search both the application's help book and its menu items.

Your application can also add additional items to the `Help` menu, for example IDEs by JetBrains often add many additional help resources:

<img width="439" alt="image" src="https://github.com/user-attachments/assets/e5401c67-1c8a-46d3-9cd6-f37b5cbbb698" />

You can add the default help menu for your application using `addHelpMenuDefaultItems()` function:

<img width="377" alt="image" src="https://github.com/user-attachments/assets/fbb86c33-24ca-435d-9aaf-4ede7cb940fb" />

For applications that have not set a help book in their `Info.plist` file, a popup like this will open when clicking on the `<Application> Help` button (once a help book is added, the button will redirect automatically):

<img width="275" alt="image" src="https://github.com/user-attachments/assets/cd9df9c8-c0a4-4887-80b8-34ce86d4af31" />

Documentation on setting or adding help books can be found [here](https://developer.apple.com/library/archive/documentation/Carbon/Conceptual/ProvidingUserAssitAppleHelp/authoring_help/authoring_help_book.html).

> [!CAUTION]
> The function needs to be called for a submenu that is already named `Help`

> [!NOTE]
> The `Help` menu should always be the last menu of your application.

## Example
Here is an example menu:
```cpp
void MyApp::Title::begin()
{
    beginAutohandle();

    static bool bEnabled = false;

    builder
#ifdef __APPLE__
    .addSubmenu("", UImGui::TitlebarBuilder{}
        .addAppMenuDefaultItems()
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
    )
#ifdef __APPLE__
    .addSubmenu("Window", UImGui::TitlebarBuilder{}
        .addWindowMenuDefaultItems()
    )
#endif
    .addSubmenu("Help", UImGui::TitlebarBuilder{}
        .addHelpMenuDefaultItems()
    )
    .setBuildNativeOnMacOS(true).finish();
}
```

## Event safety
The event safety for most functions in the builder is `begin` and `post-begin`. The `render` function's event safety is `tick`.

## C API
A C API is also provided. It follows the basic C API development conventions, as defined [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/C-API-development).
