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

## Exporting for production manually
You can also create a package manually using the following steps:

1. Find the dependencies as listed on the [installation guide](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Install-guide#dependencies-on-linux-systems)
1. Find the dependencies of our shared modules. A list can be found [here](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/%5BU%5D-Using-the-modules-system#shared-modules).
1. Download the framework source code. Download the tarball published to the GitHub releases page. Do not download the tarball provided by GitHub. Instead, use the artefact published from the CI system, as it has the git modules checked out
1. Run `./install.sh ci` and 
1. Run `./create-project tmp` to create a project called `tmp`
1. Set application compilation mode as noted on the [Production export and deployment page](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Production-export-and-deployment#define-your-application-distribution-type). If packaging the framework in system-wide mode, where there is only 1 framework for all applications, set `system-wide` to `true`. Additionally, set `install-framework` to `true` to install framework header file
1. Go to the `UVKBuildTool/build` directory and run `./UVKBuildTool --build <installation prefix> <location of the project>`
1. Remove any installed files that do not belong to the framework
