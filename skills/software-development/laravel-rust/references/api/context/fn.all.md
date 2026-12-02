> Laravel Rust 0.1.4 · `laravel::context::all` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.all.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#149)

[laravel](../index.md)::[context](index.md)

# Function all 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#149)

``` rust
pub fn all() -> Map<String, Value>
```

Returns every value added to the current context with [`add`](fn.add.md "fn laravel::context::add"), without the hidden ones.

A `tracing` layer also receives events written outside the application, such as at startup, so check for a context before calling `all`:

``` rust
use laravel::context::{self, Context};

let values = Context::current().map(|_| context::all()).unwrap_or_default();
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application.
