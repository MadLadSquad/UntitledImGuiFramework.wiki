## Prerequsites
Before we install the framework make sure you have the following installed:
1. Make, gcc, g++(ones that support C++ 20) on Linux, or MSVC and Visual Studio on Windows(2017 or newer)
1. CMake with it being installed in the environment variables
1. git and preferrably git-lfs
1. On windows a bash shell and terminal emulator should be installed with git, if it isn't install it

Additionally on ubuntu and other binary Linux distributions you are going to need developer packages which are as follows for ubuntu:
```
sudo apt-get install x11-xserver-utils libgl1-mesa-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev gcc make g++ libxmu-dev libxi-dev libgl-dev libglu1-mesa-dev libvulkan1 mesa-vulkan-drivers vulkan-utils libvulkan-dev libasound2-dev libflac-dev libogg-dev libtool libvorbis-dev libopus-dev libsndfile1-dev libglew-dev libssl-dev zlib1g zlib1g-dev
```

## Installing
1. Clone the framework using `git clone https://github.com/MadLadSquad/UntitledImGuiFramework.git --recursive`
1. Enter the directory and run the following command
   1. For Windows `bash install.sh`
   1. For Linux `./install.sh`
2. If the script finishes successfully run the following command
   1. For Windows `bash create-project.sh`
   1. For Linux `./create-project.sh`
3. Enter the name of the project, choose wether to download the offline documentation and start the installation
4. If successful your project is installed under `Projects/<your project's name>`