This is a list of all applications, we know of, that use the framework:
| Type          | Name                          | Developer   | Links                                                               |
|---------------|-------------------------------|-------------|---------------------------------------------------------------------|
| Image Viewer  | UntitledImageViewer           | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledImageViewer)        |
| Game Manager  | UntitledLinuxGameManager      | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledLinuxGameManager)   |
| Text Editor   | UntitledTextEditor            | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledTextEditor)         |
| Documentation | UntitledDEWelcome             | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDEWelcome)          |
| Utility       | UntitledDESessionLogout       | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDESessionLogout)    |
| Utility       | UntitledDEPolkitAgent \*      | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDEPolkitAgent)      |
| File manager  | UntitledFileManager \*        | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledFileManager)        |
| Utility       | UntitledDESessionManager \*   | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDESessionManager)   |
| Utility       | UntitledDEPowerManager \*     | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDEPowerManager)     |
| Wallpapers    | UntitledDEWallpaperManager \* | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDEWallpaperManager) |
| Settings      | UntitledDESettingsManager \*  | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDESettings)         |
| Calculator    | UntitledCalculator            | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledCalculator)         |
| Utility       | UntitledDesktopCompat \*      | MadLadSquad | [GitHub](https://github.com/MadLadSquad/UntitledDesktopCompat)      |

\* Not yet released

## Third Party software we use in the framework
Core:

| Type              | Name        | Developer                                        | Links                                                |
|-------------------|-------------|--------------------------------------------------|------------------------------------------------------|
| Font rendering    | Freetype    | Freetype Project                                 | [Website](https://freetype.org/)                     |
| OpenGL Loader     | GLEW        | [nigels-com](https://github.com/nigels-com/)     | [GitHub](https://github.com/nigels-com/glew)         |
| Windowing Library | GLFW        | [GLFW Project](https://www.glfw.org/)            | [GitHub](https://github.com/glfw/glfw)               |
| GUI Library       | Dear imgui  | [ocornut](https://github.com/ocornut)            | [GitHub](https://github.com/ocornut/imgui)           |
| Logging Library   | UntitledLog | MadLadSquad                                      | [GitHub](https://github.com/MadLadSquad/UntitledLog) |
| SO Loader         | URLL        | MadLadSquad                                      | [GitHub](https://github.com/MadLadSquad/UntitledRuntimeLibraryLoader) |
| Image Loader      | stb_image   | [nothings](https://github.com/nothings)          | [GitHub](https://github.com/nothings/stb)            |
| YAML Parser       | yaml-cpp    | [jbeder](https://github.com/jbeder)              | [GitHub](https://github.com/jbeder/yaml-cpp)         |
| Build System      | CMake       | [Kitware](https://www.kitware.com/)              | [Website](https://cmake.org/)                        |
| Build System      | GNU Make    | [GNU](https://www.gnu.org/)                      | [Website](https://www.gnu.org/software/make/)        |
| Source Control    | Git         | [Git](https://git-scm.com/)                      | [Website](https://git-scm.com/)                      |
| Utility           | vswhere     | [Microsoft](https://github.com/microsoft/)       | [GitHub](https://github.com/microsoft/vswhere)       |
| Network Library   | curl        | [curl Project](https://curl.se/)                 | [Website](https://curl.se/)                          |
| IDE/Compiler      | VS/MSVC     | [Microsoft](https://visualstudio.microsoft.com/) | [Website](https://visualstudio.microsoft.com/)       |
| Unix Shell        | Bash        | [GNU](https://www.gnu.org/)                      | [Website](https://www.gnu.org/software/bash/)        |

1 dependency modules:
| Module | Type       | Name         | Developer                                   | Links                                                 |
| -------|------------|--------------|---------------------------------------------|-------------------------------------------------------|
| Audio  | Audio      | OpenAl-soft  | [kcat](https://github.com/kcat/)            | [GitHub](https://github.com/kcat/openal-soft)         |
| CLI    | CLI Parser | UCLI Parser  | MadLadSquad                                 | [GitHub](https://github.com/MadLadSquad/UntitledCLIParser) |
| Knobs  | Widget     | imgui-knobs  | [altschuler](https://github.com/altschuler) | [GitHub](https://github.com/altschuler/imgui-knobs)   |
| I18N   | I18N       | UI18N        | MadLadSquad                                 | [GitHub](https://github.com/MadLadSquad/UntitledI18N) |
| Net    | Network    | curl         | [curl Project](https://curl.se/)            | [Website](https://curl.se/)                           |
| Plot   | Widget     | implot       | [epezent](https://github.com/epezent/)      | [GitHub](https://github.com/epezent/implot)           |
| Spin   | Widget     | imspinner    | [dalerank](https://github.com/dalerank/)    | [GitHub](https://github.com/dalerank/imspinner)       |
| Text   | Widgets    | UTextUtils \*| MadLadSquad                                 | [GitHub](https://github.com/MadLadSquad/UntitledTextUtils) | 
| Toggle | Widget     | imgui_toggle | [cmdwtf](https://github.com/cmdwtf)         | [GitHub](https://github.com/cmdwtf/imgui_toggle)      |
| Video  | Video      | 

OS Module:
| Module | Type    | Name          | Developer                               | Links                                                        |
| -------|---------|---------------|-----------------------------------------|--------------------------------------------------------------|
| Notify | Notify  | UNotify \*    | MadLadSquad                             | [GitHub](https://github.com/MadLadSquad/UntitledNotify)      |
| Theme  | Theming | UTheme \*     | MadLadSquad                             | [GitHub](https://github.com/MadLadSquad/UntitledDETheme)     |
| Font   | Utility | UFontUtils \* | MadLadSquad                             | [GitHub](https://github.com/MadLadSquad/UntitledFontUtils)   |
| Polkit | Utility | UPolkitUtils \*| MadLadSquad                             | [GitHub](https://github.com/MadLadSquad/UntitledPolkitUtils) |
| Polkit | Polkit  | Polkit        | [freedesktop](https://freedesktop.org/) | [GitLab](https://gitlab.freedesktop.org/polkit/polkit)       |
| DBus   | Utility | UDBusUtils \* | MadLadSquad                             | [GitHub](https://github.com/MadLadSquad/UntitledDBusUtils)   |
| DBus   | DBus    | DBus          | [freedesktop](https://freedesktop.org/) | [GitLab](https://gitlab.freedesktop.org/dbus/dbus)           |
| Exec   | Utility | UExec         | MadLadSquad                             | [GitHub](https://github.com/MadLadSquad/UntitledExec)        |

\* Not yet released