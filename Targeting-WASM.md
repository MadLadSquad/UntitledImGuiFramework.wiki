The framework supports targeting [WASM](https://webassembly.org) as a platform. This guide will help you set up everything to be able to easily deploy to WASM.

## Installing Emscripten
To compile to WASM, you will need to install [Emscripten](https://emscripten.org), which is a toolchain for building C/C++ applications that can run on the web.

### Linux and other Unixes
You need to manually install Emscripten, using the following commands:
```
user $ git clone https://github.com/emscripten-core/emsdk.git
user $ cd emsdk
user $ git pull
user $ ./emsdk install latest
user $ ./emsdk activate latest
user $ source ./emsdk_env.sh
```

### Windows
On Windows, you need to have Python 3 installed. After that, run the following commands:
```
> git clone https://github.com/emscripten-core/emsdk.git
> cd emsdk
> git pull
> emsdk.bat install latest
> emsdk.bat activate latest
> emsdk_env.bat
```

### macOS
On macOS, you can install Emscripten through homebrew:
```
user $ brew install emscripten
```

## Test compilation
Once you have everything installed, run `emcc --version` to check if everything is set up correctly. If everything is fine, you can try compiling a project.

To compile a project, do the following:

1. Create a new folder for building under the root project directory, for example: `wasm-build`
1. Enter the folder
1. Run `emcmake cmake ..`
1. Compile using the provided generated build system. For example, with `emmake`: `emmake make -j <number of compile jobs>`
1. Serve the compiled files: `emrun <project name>.html`
1. Open the served URL in your browser

If built successfully, you should be presented with a page, similar to this:

