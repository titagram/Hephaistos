> Laravel Rust 0.1.4 · `laravel::context::get` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.get.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#79)

[laravel](../index.md)::[context](index.md)

# Function get 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#79)

``` rust
pub fn get<T>(key: &str) -> Option<T>where
    T: DeserializeOwned,
```

Returns the value added to the current context with [`add`](fn.add.md "fn laravel::context::add"), or `None` if the key has no value or the value doesn’t deserialize as a `T`.

``` rust
let tenant: Option<String> = laravel::context::get("tenant");
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application.
