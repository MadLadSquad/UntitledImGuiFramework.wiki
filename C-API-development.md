The C API is developed as an additional API on top of the existing C++ API. They don't differ in many ways. This page lists common differences and dealing with them.

## Namespaces and classes
Where a namespace or class name may appear, the C++ `::` access operator is replaced by `_`, as C doesn't have support for namespaces and classes. 

For example, `UImGui::Window::Platform::setWindowAlwaysOnTop()` will become `UImGui_Window_Platform_setWindowAlwaysOnTop()` in the C API.

## `FVector`, `String` and `FString`
The C API defines the `UImGui_FVector2`, `UImGui_FVector` and `UImGui_FVector4` types. These types define geometrical vectors of `floats`. The C++ API actually uses a `typedef` to `FVector2`, `FVector` and `FVector4` from the C types, under the `UImGui` namespace.  

The `FString` type is not available in the C API, as templates are not a feature of C. Because of this, we're forced to only use `UImGui_String` for C string representations and `char*` for mutable character arrays. `UImGui_String` is defined as `String` in the `UImGui` namespace when using the C++ API

## Coming soon!