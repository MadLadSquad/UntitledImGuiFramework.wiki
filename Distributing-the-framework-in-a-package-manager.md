This page is designed as a resource for distribution maintainers that want to package the UntitledImGuiFramework as a system library.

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

## Example packages
[MadLadSquad](https://madladsquad.com) maintains the following package repositories that you can use as a reference for your own applications:

1. Gentoo & Funtoo Linux: [UntitledDesktopOverlay](https://github.com/MadLadSquad/UntitledDesktopOverlay)
1. Homebrew - Coming soon!
1. Debian & derivatives - Coming soon!
1. RPM - Coming soon!
1. Arch linux PKGBUILDs - Coming soon!
1. Flatpak - Coming soon!
1. NIX - Coming soon!
