> Laravel Rust 0.1.4 · `laravel::context::has` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.has.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#104)

[laravel](../index.md)::[context](index.md)

# Function has 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#104)

``` rust
pub fn has(key: &str) -> bool
```

Returns whether the current context has a value for `key`, added with [`add`](fn.add.md "fn laravel::context::add"). Hidden values don’t count.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application.
