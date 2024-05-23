UntitledImGuiFramework allows you to add standard window decorations to your main bar. This way, you can have a more compact interface that looks native to your app, rather than to the OS.

## Setting up the bar
Modify your title bar code to look like this:
```cpp
if (ImGui::BeginMainMenuBar())
{
    UImGui::ClientSideBar::Begin();

    // Your code here

    UImGui::ClientSideBar::End(deltaTime);
    ImGui::EndMainMenuBar();
}
```
Additionally, you can provide flags to `UImGui::ClientSideBar::End`. By default, it is set to `UIMGUI_CLIENT_SIDE_BAR_FLAG_ALL`. The `UImGui::ClientSideBarFlags` enum looks like this:
```cpp
typedef enum UImGui_ClientSideBarFlags
{
    UIMGUI_CLIENT_SIDE_BAR_FLAG_NONE = 0,
    UIMGUI_CLIENT_SIDE_BAR_FLAG_MINIMISE_BUTTON,
    UIMGUI_CLIENT_SIDE_BAR_FLAG_MAXIMISE_BUTTON,
    UIMGUI_CLIENT_SIDE_BAR_FLAG_CLOSE_BUTTON,
    UIMGUI_CLIENT_SIDE_BAR_FLAG_MOVEABLE,
    UIMGUI_CLIENT_SIDE_BAR_FLAG_ALL = UIMGUI_CLIENT_SIDE_BAR_FLAG_MINIMISE_BUTTON
                                    | UIMGUI_CLIENT_SIDE_BAR_FLAG_MAXIMISE_BUTTON
                                    | UIMGUI_CLIENT_SIDE_BAR_FLAG_CLOSE_BUTTON
                                    | UIMGUI_CLIENT_SIDE_BAR_FLAG_MOVEABLE
} UImGui_ClientSideBarFlags;
```

## C API
The following functions are part of the client-side bar C API:
1. `void UImGui_ClientSideBar_Begin()` - equivalent to `UImGui::ClientSideBar::Begin`
1. `void UImGui_ClientSideBar_End(float deltaTime, UImGui_ClientSideBarFlags flags)` - equivalent to `UImGui::ClientSideBar::End`