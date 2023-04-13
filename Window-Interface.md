The Window interface provides a bunch of utility functions to modify the state of your window. Here is what the class looks like:
```cpp
class Window
{
public:
    static void setTitle(String name) noexcept;
    static void setCursorVisibility(bool bVisible) noexcept;

    static void setIcon(String name) noexcept;

    static float aspectRatio() noexcept;

    static FVector2 getCurrentWindowPosition() noexcept;
    static FVector2 getLastWindowPosition() noexcept;
    static FVector2 getWindowPositionChange() noexcept;

    static FVector2& windowSize() noexcept;
    static bool& fullscreen() noexcept;

    static FString& name() noexcept;
    static FString& iconLocation() noexcept;
    static FString& layoutLocation() noexcept;

    static void saveSettings(bool bSaveKeybinds) noexcept;

    static void refreshSettings() noexcept;

    static void close() noexcept;
};
```
The functions are self-explanatory in what they do. However, we have to make some distinctions.

There are 2 types of functions, ones that modify settings and ones that don't. Generally, if the function returns a non-constant reference, it means that if you change the value and call the `saveSettings` member the value will be updated in the window config file. Functions that get saved to the settings are:
1. `name()`
1. `iconLocation()`
1. `fullscreen()`
1. `windowSize()`
1. `setTitle()`

### Settings
Window settings are saved to `Config/Core/Window.yaml` and look like this:
```yaml
layout-location: "DefaultLayout"
icon: "example-icon.png"
width: 800
height: 600
fullscreen: false
window-name: UntitledImGuiFramework Application
``` 
1. `layout-location` - Sets the location of the UI layout config file, set to `DefaultLayout` by default. Prepends `../Config/` and appends `.ini` internally
1. `icon` - The window icon file name. Prepends `../Config/` internally
1. `width`, `height` - Width and height of the window as an integer of pixels
1. `fullscreen` - Whether the window should be full screened or not
1. `window-name` - The title of the window

## Event safety
The entire module is flagged as event safe at `Begin`.
