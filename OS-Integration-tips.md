This page lists tips many common tasks when developing applications for different platforms

## Windows
Coming soon!

## macOS
### Introduction to application bundles
Since macOS is Unix-based, the default installation directories set in the [UVKBuildTool](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Creating-and-using-the-UI-components#a-swift-introduction-to-the-uvkbuildtool) are set to the standard Unix directories.

This is fine for utility applications, that you do not want to be discoverable in application menus, however, if your application is made to be used by generic users, you will need to implement an application bundle.

An [application bundle](https://en.wikipedia.org/wiki/Bundle_(macOS)#Application_bundles) is a special type of folder that contains your application's binaries and some additional metadata. These application bundles are installed to the `/Applications` folder and have the `.app` extension.

These bundles can then be further archived into the familiar `.dmg` format, where they can then be distributed to users on your website, an app store, or a package manager, like [Homebrew](https://brew.sh).


## Freedesktop
### Installing files in standard directories
On Unix-based systems, it's really important to make sure you're following the [Filesystem hierarchy standard](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard) and [XDG base directory specifications](https://specifications.freedesktop.org/basedir-spec/latest/). You can use the [XDG basedir submodule](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/XDG-Basedir-integration) for an easy way to get the correct directories.

### Desktop files
When developing an application for freedesktop-based systems, you need a `.desktop` file for it. This file lists metadata, that controls the following:

1. Whether the application can be seen in the menus
1. What file types the application can open
1. The icon of the application on some desktop environments(for example, GNOME)
1. Right-click items on the dock/taskbar
1. Name of the application in multiple languages
1. And more

Here is an example desktop file, which details everything about it. After being installed to `/usr/share/applications/` the application will appear in the menus and application search in the desktop.

```desktop
[Desktop Entry]
Type=Application
Version=1.0
Name=UntitledDesktop Session Logout
GenericName=SessionLogout
Comment=Allows the user to log out, power off, restart and put the computer to sleep using a GUI
Icon=ude-session-logout
TryExec=ude-session-logout
Exec=ude-session-logout
Categories=System;Utility;
Terminal=false
StartupNotify=false
StartupWMClass=ude-session-logout
```

More information on the [Freedesktop desktop entry specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/index.html#introduction).

> [!TIP]
> Always set the `StartupWMClass` property of the desktop file to your application's binary name, as set in the [uvproj.yaml file](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Config-files-and-folder-structure#the-uvprojyaml-file). This makes some desktop environments, like GNOME, to use the correct icon for your application's window.

### Interacting with the desktop environment
Many applications may need to interact with the desktop environment as part of their feature set. On Freedesktop systems most interactions between applications go through standardised [DBus](https://en.wikipedia.org/wiki/D-Bus) interfaces. You can enable the [dbus submodule](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/DBus-utilities) to easily communicate over the bus in a type- and memory-safe manner.

There are many standard interfaces, however there are 2 main types:

1. Normal interfaces
1. XDG desktop portals

Normal interfaces and XDG desktop portal interfaces can be very similar, however there are a few differences. For starters, XDG desktop portals were created for applications that were are containerised in environments like [Flatpak](https://en.wikipedia.org/wiki/Flatpak) or [Snaps](https://en.wikipedia.org/wiki/Snap_(software)). They may provide better security features, or may be updated more frequently compared to normal interfaces. On the other hand, they may lack many features that might be a security concern in containerised workflows.

A list of XDG desktop portal interfaces can be found [here](https://flatpak.github.io/xdg-desktop-portal/docs/api-reference.html).

A list of normal standardised DBus interfaces can be found [here](https://specifications.freedesktop.org), though they are mixed with other XDG standards.