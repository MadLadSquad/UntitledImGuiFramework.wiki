## Platform support
Before we begin, here's a list of the current officially supported platforms:

1. Windows
1. macOS - Some platform-dependent window functions do not exist
1. Linux
   - X11
   - Wayland - Missing all window platform-dependent functions
1. WASM - Limited in capabilities

### Wayland issues
Currently we have not implemented most platform-dependent windowing functions for Wayland, due to it being "usable" but not development-ready as of now. Parts of the window interface may also be broken on Wayland.

### About WASM's limitations
As you know Web Assembly, a.k.a. WASM runs inside a web browser, which means it's sandboxed. Moreover, a WASM file relies on JavaScript code for any functionality it doesn't implement itself. This means that the following features of the framework will not work, or will work differently, when targeting WASM:

1. The whole OS module and its submodules are disabled
1. Vulkan renderer is automatically replaced by the WebGPU renderer
1. All platform-dependent window functions are unavailable
1. Much of the window interface itself will not work
1. Working with the clipboard through code is finicky, as is working with it through user input :/
1. Plugin support is disabled, since Emscripten requires that all libraries and applications use static linking
1. The `get*` functions from the renderer interface are mostly unavailable

## Dependencies
### Windows

- Visual Studio
- MSVC
- A GPU that supports Vulkan 1.3
- CMake
- Git (including the git bash)
- GitLFS
- Vulkan SDK

After all of this is installed, give yourself symlink permissions. To do that, open `run` and run `secpol.msc`:

![image](https://github.com/user-attachments/assets/3f376774-c1d1-48a5-b695-393e18a19779)

A window like this should open:

![image](https://github.com/user-attachments/assets/3c1f64ba-e0ca-486f-96ed-d1a0521087ad)

Navigate to `Local Policies -> User Rights Assignment` and double-click on the value of `Create symbolic links`:

![image](https://github.com/user-attachments/assets/7b004580-c3a0-4af1-9423-d577aad72e49)

Click on `Add User or Group`. Inside the text box, type in your name and then click `Check Names` for it to auto-complete. Click `Ok`, exit the window, log out and log back in.

> [!CAUTION]
> Setting the security policy and logging in and out is required for the framework to install. Do not take this step lightly.

### macOS
On macOS you need to install homebrew and preferably, Xcode, or an IDE like CLion.

The following libraries should be installed using homebrew:
```
user $ brew install glfw yaml-cpp
```
After that, install the [Vulkan SDK](https://vulkan.lunarg.com/sdk/home).

> [!CAUTION]
> The homebrew packages for vulkan are incomplete and cannot be used for actual local development. Please install the Vulkan SDK manually! That being said, they are useful for CI builds, where you can use them without any problems.

### Linux

- make
- gcc compiler/libc that supports C++ 17
- CMake
- Vulkan-Loader and GPU drivers
- A GPU that supports Vulkan 1.2

Additional developer packages may be required, especially when compiling with system-wide libraries. Packages are listed below. 

#### Debian/Ubuntu:
```sh
sudo apt-get install git gcc make g++ cmake libglfw3 libglfw3-dev libyaml-cpp-dev libvulkan-dev libvulkan1 libxinerama-dev libxcursor-dev libxi-dev pkgconf libfreetype-dev libdbus-dev policykit-1 libpolkit-agent-1-dev libpolkit-gobject-1-dev libfontconfig-dev vulkan-validationlayers vulkan-validationlayers-dev libxkbcommon-dev
```

#### Fedora:
```sh
sudo dnf install git gcc make g++ cmake glfw glfw-devel freetype freetype-devel vulkan vulkan-devel yaml-cpp yaml-cpp-devel dbus dbus-devel polkit polkit-devel fontconfig-devel vulkan-validation-layers-devel
```

#### Gentoo:
```sh
doas emerge glfw vulkan-layers vulkan-loader xorg-x11 freetype yaml-cpp sys-apps/dbus polkit fontconfig
```

#### Arch:
```sh
sudo pacman -S base-devel cmake git glfw freetype2 yaml-cpp dbus polkit fontconfig vulkan-headers vulkan-validation-layers make gcc xorg-server libxinerama libxcursor libxi pkgconf 
```
\* For Vulkan packages and drivers, refer to the manual on the [arch wiki](https://wiki.archlinux.org/title/Vulkan).

#### Void:
```sh
sudo xbps-install git gcc make cmake glfw freetype yaml-cpp dbus polkit fontconfig pkgconf Vulkan-Headers Vulkan-ValidationLayers xorg libX11 libX11-devel yaml-cpp-devel glfw-devel freetype-devel dbus-devel polkit-devel fontconfig-devel
```

#### NixOS:
A note from [Stanislav Vasilev(Madman10K)](https://github.com/Madman10K), the founder of MadLadSquad: As I like to say `Nix arbeitet nix!`. Please don't use this pile of garbage and choose a normal Linux distribution. Unfortunately, however, I am forced to use the framework in a Nix environment for work-related reasons that are confidential. Anyway, if any masochist around here wants to actually use nix, you can run `nix-shell` after cloning the repository.

This should be enough for local development, however we're not planning to add any further support for NixOS in the future. As said previously, consider migrating to a normal Linux system. Some examples include:

1. Debian
1. Ubuntu
1. Linux Mint
1. Fedora
1. Arch Linux
1. Gentoo Linux
1. Void Linux
1. Linux from scratch
1. Slackware
1. RHEL
1. openSUSE

## Install
Steps:

1. Clone the framework using `git`: `git clone https://github.com/MadLadSquad/UntitledImGuiFramework.git --recursive`
1. Enter the new folder
1. Run the `install.sh` script. This will install the necessary files for the framework, but will not compile it. If the script failed, check out how to clean up your environment in the troubleshooting section below. Run instructions below:
    - On Windows, git bundles Git Bash which emulates the bash shell found on Linux, so you can run it with `./install.sh` or run `bash install.sh` into CMD
    - On Linux, just run it with the terminal by using `./install.sh`
5. Answer the prompts
6. Wait
7. If there is an error, read through the error log and go to [Troubleshooting](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BEU%5D-Install-guide#troubleshooting).

After the `install` script is finished, you can now create your project. To create a project, use the same script 
running instructions below and do the following:

1. Run `./create-project.sh`
2. Enter your application's name
3. Wait
4. If there was an error, read the error log and go to [Troubleshooting](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BEU%5D-Install-guide#troubleshooting).
5. Your project will be built under the `Projects/<project name>/build` directory

> [!TIP]
> You can run `./create-project.sh name` to create a project in a headless environment like a CI server

> [!CAUTION]
> Make sure that you're running the terminal instance as an `Administrator` when running in headless mode

## Troubleshooting
### Cleaning up your environment when the installation fails
Builds sometimes fail and while it's important to report build problems to us here, it's also important to know how 
to rebuild once the problem is resolved. The issue is, without proper clean-up, you can't rerun the `./install.sh` 
script. 

Generally, this is done automatically when the `install.sh` script runs. In case of an issue, below are some things you can do:

1. Delete the `build` folder under the `UVKBuildTool` folder
1. Delete the `Projects` folder
1. Go back to the framework directory
1. Rerun `install.sh`

### Visual Studio: Command Line error /02 and /RTC1 options are incompatible
This is a very common generation error. To fix it, right-click on the `UntitledImGuiFramework` project in the 
`Solution Explorer` then click the `Properties` button. 

Next, navigate to the `C/C++` section, expand the list and click on `Code Generation`. Inside the list view, 
you should see a setting called `Basic Runtime Checks`, which you need to set to `Default`.

![image](https://user-images.githubusercontent.com/40400590/169692438-93c1015e-53f8-4a3e-8e87-4a9fc568df56.png)

### Other errors
Don't see your error here? Please create an issue to [the GitHub issue tracker](https://github.com/MadLadSquad/UntitledImGuiFramework/issues) and send us your build log with your system information. This way, we can resolve your problem, and if needed, document it here if needed. 
Thanks for using the UntitledImGuiFramework :grinning: 
