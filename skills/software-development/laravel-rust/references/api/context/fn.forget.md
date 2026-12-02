> Laravel Rust 0.1.4 · `laravel::context::forget` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.forget.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#118)

[laravel](../index.md)::[context](index.md)

# Function forget 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#118)

``` rust
pub fn forget(key: &str)
```

Removes the value added with [`add`](fn.add.md "fn laravel::context::add") for `key`, so later log lines don’t carry it.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application.
