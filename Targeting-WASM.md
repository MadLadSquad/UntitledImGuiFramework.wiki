The framework supports targeting [WASM](https://webassembly.org) as a platform. This guide will help you set up everything to be able to easily deploy to WASM.

> [!NOTE]
> Be aware of the [limitations of WASM](https://github.com/MadLadSquad/UntitledImGuiFramework/wiki/Install-guide#about-wasms-limitations).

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

<img src="https://github.com/MadLadSquad/UntitledImGuiFramework/assets/40400590/98800442-f68e-447d-902c-b7e91063de72">


## Using a custom HTML template, pre-js and post-js
### Custom HTML
When shipping an application for production, you might want to provide a custom HTML file. To do that, you can use the following base template code:
```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Document</title>
    </head>
    <body>
        <canvas id="canvas" oncontextmenu="event.preventDefault()"></canvas>

        <script type='text/javascript'>
            var Module = {
                canvas: (function() { return document.getElementById('canvas'); })()
            };
        </script>
        <script src="./<project name>.js"></script>
    </body>
</html>
```
Make sure to replace `<project name>.js` with your own project's Javascript file.

After that, you can disable the `USE_HTML_GENERATION` option in your `Config/cmake/<project name>.cmake` file, like this:
```cmake
set(USE_HTML_GENERATION OFF)
```

### Custom Javascript
To enable pre- and post-javascript, simply enable the following options in your `Config/cmake/<your project>.cmake` file, like this:
```cmake
set(ENABLE_PRE_SCRIPT ON)
set(ENABLE_POST_SCRIPT ON)
```
The 2 JavaScript files in question can be found under the `Config/WASM/` folder.

More information on when pre- and post-javascript files are called can be found [here](https://emscripten.org/docs/tools_reference/emcc.html).

### Custom canvas selectors
If your HTML template uses another name for your rendering canvas, instead of `#canvas`, you can change the `canvas-selector` setting under the `emscripten` object of the `Config/Core/Renderer.yaml` file:
```yaml
emscripten:
  canvas-selector: "#canvas"
```

> [!CAUTION]
> A mismatch between the canvas selector in your HTML template and the one set in your `Config/Core/Renderer.yaml` WILL NOT PRODUCE AN ERROR. Instead, it will lead to a distorted view and low resolution.

### Bonus - custom loading screen example
If you load the web demo for the framework at <https://uimgui.madladsquad.com> for the first time, you might notice that a loading screen shows for a bit, before the demo is loaded.

This is especially useful for applications with large binaries, so we decided to give you an example of how you can implement such a loading screen.

First, use a custom HTML template as listed in the above instructions. Next, modify your template to look like this:
```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>My project</title>
        <link rel="icon" type="image/png" href="./favicon.png">
        <link rel="stylesheet" href="./main.css" type="text/css">
    </head>
    <body>
        <p id="overlay">Loading...</p>
        <canvas id="canvas" oncontextmenu="event.preventDefault()"></canvas>

        <script type='text/javascript'>
            function $(x) { return document.getElementById(x) }
            var Module = {
                canvas: (() => { return $('canvas'); })(),
                onRuntimeInitialized: () => { $('overlay').style.display = 'none'; },
            };
        </script>
	<script src="./<project name>.js"></script>
    </body>
</html>
```
Next, create a `main.css` file that looks like this:
```css
html, body {
    padding: 0;
    margin: 0;
}

canvas {
    width: 100vw;
    height: 100vh;
}

#overlay {
    padding: 0;
    margin: 0;
    width: 100%;
    height: 100%;
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: #8cb369;
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 999;
    font-size: 48px;
    font-weight: bold;
    color: #fff;
}
```
Since production builds copy the contents of the `Config/WASM/` folder into the build directory, you can freely reference the `main.css` file with `./`.