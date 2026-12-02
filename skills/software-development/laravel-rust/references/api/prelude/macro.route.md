> Laravel Rust 0.1.4 · `laravel::prelude::route` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/macro.route.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/url.rs#36)

[laravel](../index.md)::[prelude](index.md)

# Macro route 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/url.rs#36)

``` rust
macro_rules! route {
    (@key $key:ident) => { ... };
    (@key $key:literal) => { ... };
    (@params) => { ... };
    (@params $($key:tt = $value:expr),+ $(,)?) => { ... };
    (@params $param:expr $(,)?) => { ... };
    (@params $($param:expr),+ $(,)?) => { ... };
    ($handler:expr $(,)?) => { ... };
    ($handler:expr, $($params:tt)+) => { ... };
}
```

Build the absolute URL of a route from its handler and optional parameters.

Pass the handler alone when the route has no parameters, positional arguments in order, or named `key = value` pairs (where extra keys become query parameters). Named arguments may mix models, numbers, and strings in the same call, and may use string literals for keys that aren’t Rust identifiers, such as `"utm-source" = "news"`.

Returns `laravel::Result<String>`, as [`url::route`](../url/fn.route.md "fn laravel::url::route") does.

``` rust
use laravel::prelude::*;

let home = route!(dashboard::show)?;
let post = route!(posts::show, 42)?;
let comment = route!(comments::show, 42, 7)?;
let filtered = route!(posts::show, post = 42, tab = "comments")?;
```
