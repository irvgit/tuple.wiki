# tuple
Welcome to the tuple wiki!

# About
tuple is a library implementing tuple as an `aggregate,` `trivial` type.

This tuple is:
- Aggregate
- Trivial
- Structural
- Constexpr

This library is:
- Single header only
- No external dependency
- Lightweight
- Portable
- Tiny (< 300 loc)
- Entirely constexpr
- Free from any namespace/ADL polution (only exposing required ADL)
- Free from any preprocessor, codegen, or hacks.
- Free from any nested errors (all functions are strictly restraint)

# Example
```cpp
auto constexpr tuple = tpl::tuple{123, "test", nullptr};
static_assert(std::is_aggregate_v<decltype(tuple)>);
static_assert(std::is_trivial_v<decltype(tuple)>);
```

# Motivation
Guaranteed copy elision/in place construction of prvalues due to copy elision in aggregate initialization:
> If the initializer expression is a prvalue and the cv-unqualified version of the source type is the same as the destination type, the initializer expression is used to initialize the destination object.

```cpp
struct non_copy_or_movable_type {
    non_copy_or_movable_type() = default;
    non_copy_or_movable_type(const non_copy_or_movable_type&) = delete;
};

auto main() -> std::int32_t {
    std::tuple{non_copy_or_movable_type{}}; // error: type is not move/copy constructable; copy/move constructor is deleted
    tpl::tuple{non_copy_or_movable_type{}}; // ok; the prvalue expression constructs directly in place/copy elision is garuenteed
}
```

# Contents:
The tuple type:
```cpp
auto tuple = tpl::tuple{123, "test", nullptr};
```
All standard tuple utility functions are implemented, and have complete modular interoperability across all tuple-like types.
```cpp
auto [a, b, c] = tuple;
using first_element_type = std::tuple_element_t<0, decltype(tuple)>;
auto constexpr size      = std::tuple_size_v<decltype(tuple)>;
auto&& second_element    = tpl::get<1>(tuple);
auto result              = tpl::apply([](auto&&...) { return 0; }, tuple);
auto forwarded_as_tuple  = tpl::forward_as_tuple(a, b, c);
auto concatinated        = tpl::tuple_cat(tuple, std::pair<std::string, std::string>{}, std::tuple<std::uint8_t, std::uint16_t, std::uint32_t>{}, std::array<std::uint8_t, 4>{});
```
Some extra essential utility functions are also implemented:
```cpp
auto tuple_from_tuple_like = tpl::extra::from_tuple_like(std::array<std::uint8_t, 2>{}); // constructs a tpl::tuple from any tuple-like type (mainly for constructing a tpl::tuple from a tuple-like type, as tpl::tuple does not have any constructors overloaded for doing so)
auto as_forwarding_tuple   = tpl::extra::as_forwarding_tuple(tuple);                     // constructs a tpl::tuple type of forwarding references (equivilent of apply -> forward_as_tuple)
auto as_std_tuple          = tpl::extra::to_std_tuple(tuple);                            // constructs an std::tuple from any tuple-like type (mainly for constructing an std::tuple from a tpl::tuple)
tpl::extra::assign(tuple, as_forwarding_tuple);                                          // assigns all elements of the second tuple to all elements of the first tuple, as tpl::tuple does not have any operators overloaded for doing so
```

# Furthermore:
tuple can be used as a non-type template parameter due to being `structural`:
```cpp
template <auto>
auto function() {}

auto main() -> std::int32_t {
    function<tpl::tuple{1, 2, 3, 4, 5}>();
}
```
