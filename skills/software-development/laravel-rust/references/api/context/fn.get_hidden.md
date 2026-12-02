> Laravel Rust 0.1.4 · `laravel::context::get_hidden` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.get_hidden.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#92)

[laravel](../index.md)::[context](index.md)

# Function get_hidden 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#92)

``` rust
pub fn get_hidden<T>(key: &str) -> Option<T>where
    T: DeserializeOwned,
```

Returns the value added to the current context with [`add_hidden`](fn.add_hidden.md "fn laravel::context::add_hidden"), or `None` if the key has no hidden value or the value doesn’t deserialize as a `T`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application.
