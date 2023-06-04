This page details the ways you can export your application for distribution

# Installation directories and configuration
This part of the page expects full knowledge of the [Config files and folder structure](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Config-files-and-folder-structure) page.

## Unix
On Unix systems such as Linux, the [FHS(Filesystem Hierarchy Standard)](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard) defines installation directories. The following directories are of interest:
- `/bin` - Essential system binaries like `cat` and `ls`. Most applications shouldn't install here
- `/etc` - System wide configuration files, `Config` may be installed here in some
  - `/opt` - Configuration files for add-ons
- `/lib` - Essential libraries. Most applications shouldn't install here
- `/opt` - For add-on applications. If compiling in `vendored`(explained later) mode but not in `static` mode, your application and libraries will be installed there. The binary will be installed in `/usr/bin` using a symbolic link
- `/sbin` - Essential system binaries like `fsck` Most applications shouldn't install here
- `/usr` - Secondary hierarchy for read-only multi-user data. We install there by default
  - `/bin` - When compiling in `unvendored` mode or in `static` mode, your application binary will be installed there
  - `/include` - Headers for your application will be installed there
  - `/lib` - When compiling in `unvendored` mode without being in `static` mode, framework libraries will be installed there
  - `/libexec` - An alternative directory to `bin` for cases where the application is made to be executed by another application(e.g. ibus engines)
  - `/local` - Local host data directory. Same as `/usr` in structure. This may be used to debug deployment without polluting your main `/usr` directory
  - `/sbin` - Non-essential system binaries
  - `/share` - Architecture-independent data. By default, `Content` is installed here
  - `/src` - This can store full source code of your application or the framework

By default, no user interaction is needed to control installation directories, since we already have enough metadata to calculate correct file placement. However, in some cases, it may be useful to override these locations(e.g. in cases where you're developing a plugin for an application). This can be achieved by modifying your `uvproj.yaml` file to look like this:
```yaml
name: "my-application"
version: "1.0.0.0"
engine-version: "1.0.0.0"
enabled-modules:
  os: false
  dbus: false
  uexec: false
  theming: false
  notifications: false
  polkit: false
  ufont: false
  i18n: false
  undo_redo: false
  plotting: false
  knobs: false
  spinners: false
  toggles: false
  text_utils: false
  cli_parser: false
install-override:
  unix:
    framework-library-dir: "lib/"
    framework-application-library-dir: "lib/"
    application-binary-dir: "bin/"
    config-dir: "etc/"
    content-dir: "share/"
```
This example uses the default directories. For example, you can change the `application-binary-dir` to `libexec` when developing an ibus engine

Additionally, you can add custom install directives for files. For example, using the following config:
```yaml
additional-installs:
  unix:
    - file: test.txt
      directory: "tmp/"
```
