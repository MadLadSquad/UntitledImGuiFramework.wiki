This page is designed as a resource for distribution maintainers that want to package the UntitledImGuiFramework as a system library.

## Already available packages
Due to our work on the [UntitledPackageGenerator](https://github.com/MadLadSquad/UntitledPackageGenerator), we have implemented the following package formats:
1. DEBs
1. Ebuilds for Gentoo and Funtoo(includes autogens)
1. Pacman pkgbuilds
1. Void templates
1. Flatpaks
1. RPMs
1. Winget

Because of this, we release our own official packages of the UntitledImGuiFramework in these formats(except for winget as we do not support system libraries on Windows).

## Creating a package
If an official package does not exist, you can always create one. If possible, it's recommended that you try to contribute your package format to [UntitledPackageGenerator](https://github.com/MadLadSquad/UntitledPackageGenerator), but it's not required.

---

To package the framework, your compilation script has to do the following things:
1. Make sure all dependencies are installed and selected in your script.
1. [Go through the installation guide](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Install-guide)
1. Once done compiling your example project, create a new directory, enter it and generate cmake with all [modules](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system) enabled at compile time, then compile the project again.
1. Once the project is compiled, copy all the source code to your source code directory and the framework library to your libraries' directory.

