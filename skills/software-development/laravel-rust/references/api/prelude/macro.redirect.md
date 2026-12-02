> Laravel Rust 0.1.4 · `laravel::prelude::redirect` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/macro.redirect.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/url.rs#91)

[laravel](../index.md)::[prelude](index.md)

# Macro redirect 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/url.rs#91)

``` rust
macro_rules! redirect {
    ($handler:expr $(,)?) => { ... };
    ($handler:expr, $($params:tt)+) => { ... };
}
```

Build a [`Redirect`](../http/struct.Redirect.md "struct laravel::http::Redirect") to a route from its handler and optional parameters.

Accepts the same forms as [`route!`](../url/macro.route.md): a handler alone for parameterless routes, positional arguments in order, or named `key = value` pairs (where extra keys become query parameters). Chain any [`Redirect`](../http/struct.Redirect.md "struct laravel::http::Redirect") method onto the result, such as `.with(...)` or `.with_fragment(...)`.

``` rust
use laravel::prelude::*;

async fn store() -> Redirect {
    redirect!(posts::show, 42)
        .with("status", "Post published!")
        .with_fragment("comments")
}

async fn cancel() -> Redirect {
    redirect!(dashboard::show)
}
```
