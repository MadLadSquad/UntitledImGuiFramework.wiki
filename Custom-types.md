The framework defines the following custom types. You can see them all in the list below.

> [!CAUTION]
> You shouldn't use containers from the standard C++ library directly. We provide custom definitions for all standard library containers with a custom allocator in order to allow for plugin support on Windows. It's good practice to use our custom types, but if you're not developing with plugin support in mind, you're free not to obey this rule.

C & C++ types:

1. `UImGui_FVector2`/`FVector2` - 2D float vector
1. `UImGui_FVector`/`FVector` - 3D float vector
1. `UImGui_FVector4`/`FVector4` - 4D float vector
1. `UImGui_String`/`String` - C string a.k.a. `const char*`

C++ containers:

1. `TFunction` - a macro that expands into `std::function`
1. `FString` - Equivalent to `std::string`
1. `FString8` - Equivalent to `std::u8string`
1. `FString16` - Equivalent to `std::u16string`
1. `FString32` - Equivalent to `std::u32string`
1. `FWString` - Equivalent to `std::wstring`
1. `TVector` - Equivalent to `std::vector`
1. `TQueue` - Equivalent to `std::queue`
1. `TDeque` - Equivalent to `std::deque`
1. `TPriorityQueue` - Equivalent to `std::priority_queue`
1. `TStack` - Equivalent to `std::stack`
1. `TForwardList` - Equivalent to `std::forward_list`
1. `TList` - Equivalent to `std::list`
1. `TUnorderedSet` - Equivalent to `phmap::parallel_flat_hash_set`
1. `TSet` - Equivalent to `phmap::btree_set`
1. `TSTDSet` - Equivalent to `std::set`
1. `TSTDUnorderedSet` - Equivalent to `std::unordered_set`
1. `TMultiset` - Equivalent to `phmap::btree_multiset`
1. `TSTDMultiset` - Equivalent to `std::multiset`
1. `TSTDUnorderedMultiset` - Equivalent to `std::unordered_multiset`
1. `TMap` - Equivalent to `phmap::btree_map`
1. `TSTDMap` - Equivalent to `std::map`
1. `TMultimap` - Equivalent to `phmap::btree_multimap`
1. `TSTDMultimap` - Equivalent to `std::multimap`
1. `TSTDUnorderedMap` - Equivalent to `std::unordered_map`
1. `TUnorderedMap` - Equivalent to `phmap::parallel_flat_hash_map`
1. `TSTDUnorderedMultimap` - Equivalent to `std::unordered_multimap`
