> Laravel Rust 0.1.4 · `laravel::foundation::host` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/fn.host.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#75)

[laravel](../index.md)::[foundation](index.md)

# Function host 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#75)

``` rust
pub fn host() -> Option<Host>
```

Returns the kind of process that runs the application.

Returns `None` in one-off console commands, such as `migrate` or `schedule:run`, and in tests. The [`Host`](enum.Host.md "enum laravel::foundation::Host") example shows how to check it.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
