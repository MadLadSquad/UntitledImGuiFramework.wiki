This is a list of all applications, we know of, that use the framework:

| Type          | Name                          | Developer   | Links                                                               |
|---------------|-------------------------------|-------------|---------------------------------------------------------------------|
| Game Manager  | UntitledLinuxGameManager      | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledLinuxGameManager)   |
| Documentation | UntitledDEWelcome             | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDEWelcome)          |
| Utility       | UntitledDESessionLogout       | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDESessionLogout)    |
| Utility       | UntitledDEPolkitAgent \*      | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDEPolkitAgent)      |
| IBus IM       | UntitledIBusHandwriting       | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledIBusHandwriting)    |
| Panel         | UDFPanel                      | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UDFPanel)                   |
| Website       | UImGuiDemo                    | MadLadSquad | [Web](https://uimgui.madladsquad.com), [GitHub](https://github.com/MadLadSquad/UImGuiDemo) |
| Debugging     | LuaDebugger                   | ElCapor     | [GitHub](https://github.com/ElCapor/LuaDebugger)                    |

\* Not yet released

## Third Party software we use in the framework
Core:

| Type              | Name        | Developer                                        | Links                                                                 |
|-------------------|-------------|--------------------------------------------------|-----------------------------------------------------------------------|
| Font rendering    | Freetype    | Freetype Project                                 | [Website](https://freetype.org/)                                      |
| OpenGL Loader     | GLEW        | [nigels-com](https://github.com/nigels-com/)     | [GitHub](https://github.com/nigels-com/glew)                          |
| Windowing Library | GLFW        | [GLFW Project](https://www.glfw.org/)            | [GitHub](https://github.com/glfw/glfw)                                |
| GUI Library       | Dear imgui  | [ocornut](https://github.com/ocornut)            | [GitHub](https://github.com/ocornut/imgui)                            |
| Logging Library   | UntitledLog | [MadLadSquad](https://madladsquad.com)           | [GitHub](https://github.com/MadLadSquad/UntitledLog)                  |
| SO Loader         | URLL        | [MadLadSquad](https://madladsquad.com)           | [GitHub](https://github.com/MadLadSquad/UntitledRuntimeLibraryLoader) |
| Image Loader      | stb_image   | [nothings](https://github.com/nothings)          | [GitHub](https://github.com/nothings/stb)                             |
| YAML Parser       | yaml-cpp    | [jbeder](https://github.com/jbeder)              | [GitHub](https://github.com/jbeder/yaml-cpp)                          |
| Build System      | CMake       | [Kitware](https://www.kitware.com/)              | [Website](https://cmake.org/)                                         |
| Build System      | GNU Make    | [GNU](https://www.gnu.org/)                      | [Website](https://www.gnu.org/software/make/)                         |
| Source Control    | Git         | [Git](https://git-scm.com/)                      | [Website](https://git-scm.com/)                                       |
| Utility           | vswhere     | [Microsoft](https://github.com/microsoft/)       | [GitHub](https://github.com/microsoft/vswhere)                        |
| Network Library   | curl        | [curl Project](https://curl.se/)                 | [Website](https://curl.se/)                                           |
| IDE/Compiler      | VS/MSVC     | [Microsoft](https://visualstudio.microsoft.com/) | [Website](https://visualstudio.microsoft.com/)                        |
| Unix Shell        | Bash        | [GNU](https://www.gnu.org/)                      | [Website](https://www.gnu.org/software/bash/)                         |
| Toolchain         | Emscripten  | [Emscripten](https://emscripten.org/)            | [Website](https://emscripten.org/)                         |
| Widget            | cimgui_extra| [MadLadSquad](https://madladsquad.com)           | [GitHub](https://github.com/MadLadSquad/cimgui_extra) |

Single dependency modules:

| Module | Type       | Name         | Developer                                   | Links                                                      |
|--------|------------|--------------|---------------------------------------------|------------------------------------------------------------|
| CLI    | CLI Parser | UCLI Parser  | [MadLadSquad](https://madladsquad.com)      | [GitHub](https://github.com/MadLadSquad/UntitledCLIParser) |
| Knobs  | Widget     | imgui-knobs  | [altschuler](https://github.com/altschuler) | [GitHub](https://github.com/altschuler/imgui-knobs)        |
| I18N   | I18N       | UI18N        | [MadLadSquad](https://madladsquad.com)      | [GitHub](https://github.com/MadLadSquad/UntitledI18N)      |
| Plot   | Widget     | implot       | [epezent](https://github.com/epezent/)      | [GitHub](https://github.com/epezent/implot)                |
| Spin   | Widget     | imspinner    | [dalerank](https://github.com/dalerank/)    | [GitHub](https://github.com/dalerank/imspinner)            |
| Text   | Widgets    | UTextUtils   | [MadLadSquad](https://madladsquad.com)      | [GitHub](https://github.com/MadLadSquad/UntitledTextUtils) | 
| Toggle | Widget     | imgui_toggle | [cmdwtf](https://github.com/cmdwtf)         | [GitHub](https://github.com/cmdwtf/imgui_toggle)           |

OS Module:

| Module | Type    | Name         | Developer                               | Links                                                       |
|--------|---------|--------------|-----------------------------------------|-------------------------------------------------------------|
| Font   | Utility | UFontUtils   | [MadLadSquad](https://madladsquad.com)  | [GitHub](https://github.com/MadLadSquad/UntitledFontUtils)  |
| DBus   | Utility | UDBusUtils   | [MadLadSquad](https://madladsquad.com)  | [GitHub](https://github.com/MadLadSquad/UntitledDBusUtils)  |
| DBus   | DBus    | DBus         | [freedesktop](https://freedesktop.org/) | [GitLab](https://gitlab.freedesktop.org/dbus/dbus)          |
| Exec   | Utility | UExec        | [MadLadSquad](https://madladsquad.com)  | [GitHub](https://github.com/MadLadSquad/UntitledExec)       |
| XDG    | Utility | UXDG_BASEDIR | [MadLadSquad](https://madladsquad.com)  | [GitHub](https://github.com/MadLadSquad/UntitledXDGBasedir) |
| Open   | Opener  | UntitledOpen | [MadLadSquad](httpsY//madladsquad.com)  | [GitHub](https://github.com/MadLadSquad/UntitledOpen)       |

Development libraries:

| Type         | Name | Developer                                | Links                                    |
|--------------|------|------------------------------------------|------------------------------------------|
| Graphics API | Dawn | [google](https://developers.google.com/) | [GitHub](https://github.com/google/dawn) |

\* Not yet released
