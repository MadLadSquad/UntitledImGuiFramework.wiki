## Dependencies
### Windows
- Visual Studio
- MSVC
- A GPU that supports Vulkan 1.3
- CMake
- Git (including the git bash)
- GitLFS

### Linux
- make
- gcc compiler/libc that supports C++ 17
- CMake
- Vulkan-Loader and GPU drivers
- A GPU that supports Vulkan 1.2

#### Dependencies on Linux systems
Additional developer packages may be required, especially when compiling with system-wide libraries.

Debian/Ubuntu:
```sh
sudo apt-get install x11-xserver-utils libgl1-mesa-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev gcc make g++ libxmu-dev libxi-dev libgl-dev libglu1-mesa-dev libvulkan1 mesa-vulkan-drivers vulkan-utils libvulkan-dev libtool libglew-dev libglfw3 libglfw3-dev libyaml-cpp-dev
```

Fedora: Coming soon!

Gentoo/Funtoo: Coming soon!

Arch: Coming soon!

Void: Coming soon!


## Install
1. Clone the framework using `git`: `git clone https://github.com/MadLadSquad/UntitledImGuiFramework.git --recursive`
1. Enter the new folder
1. Run the `install.sh` script. This will install the necessary files for the framework, but will not compile it. If the script failed, check out how to clean up your environment in the troubleshooting section below. Run instructions below:
   - On Windows, git bundles Git Bash which emulates the bash shell found on Linux, so you can run it with `./install.sh` or run `bash install.sh` into CMD
   - On Linux, just run it with the terminal by using `./install.sh`
5. Answer the prompts
6. Wait
7. If there is an error, read through the error log and go to [Troubleshooting](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BEU%5D-Install-guide#troubleshooting).

After the `install` script is finished, you can now create your project. To create a project, use the same script running instructions below and do the following:
1. Run `./create-project.sh`
2. Enter your application's name
3. Wait
4. If there was an error, read the error log and go to [Troubleshooting](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BEU%5D-Install-guide#troubleshooting).

## Troubleshooting
### Cleaning up your environment when the installation fails
Builds sometimes fail and while it's important to report build problems to us here, it's also important to know how to rebuild once the problem is resolved. The issue is, without proper cleanup, you can't rerun the `./install.sh` script. Below are some things you can do:
1. Delete the `build` folders under the `UVKBuildTool` folder
1. Delete the `Projects` folder
1. Go back to the framework directory
1. Rerun `install.sh`

### Visual Studio: Command Line error /02 and /RTC1 options are incompatible
This is a very common generation error. To fix it, right-click on the `UntitledImGuiFramework` project in the `Solution Explorer` then click the `Properties` button. 

Next, navigate to the `C/C++` section, expand the list and click on `Code Generation`. Inside the list view, you should see a setting called `Basic Runtime Checks`, which you need to set to `Default`.

![image](https://user-images.githubusercontent.com/40400590/169692438-93c1015e-53f8-4a3e-8e87-4a9fc568df56.png)

### Other errors
Don't see your error here? Please create an issue to [the GitHub issue tracker](https://github.com/MadLadSquad/UntitledImGuiFramework/issues) and send us your build log with your system information. This way, we can resolve your problem, and if needed, document it here if needed. Thanks for using the UntitledImGuiFramework :grinning: 