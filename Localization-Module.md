The locale module provides tools for implementing [i18n and m17n](https://en.wikipedia.org/wiki/Internationalization_and_localization) features.

## Enabling the localization module
To enable the localization module you can either hardcode the `USE_LOCALE_MODULE` option in your `CMakeLists.txt` file by finding the following line:
```cmake
option(USE_LOCALE_MODULE "Use the locale module" OFF)
```
and modifying the line to look like this
```cmake
option(USE_LOCALE_MODULE "Use the locale module" ON)
```

Alternatively you can also generate your project files using CMake options by running the following CMake command:
```sh
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DUSE_LOCALE_MODULE=ON
```

---

Next, in you source file, include the `Modules.hpp` header in your components like this:
```cpp
#include <Modules/Modules.hpp>
```

## Using the module
Coming soon!