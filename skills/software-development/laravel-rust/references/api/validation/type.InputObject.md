> Laravel Rust 0.1.4 · `laravel::validation::InputObject` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/type.InputObject.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#11)

[laravel](../index.md)::[validation](index.md)

# Type Alias InputObject 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#11)

``` rust
pub type InputObject = IndexMap<String, InputValue>;
```

A map of submitted request fields to their [`InputValue`](enum.InputValue.md "enum laravel::validation::InputValue")s, preserving insertion order.

<a id="aliased-type"></a>

## Aliased Type

``` rust
pub struct InputObject { /* private fields */ }
```
