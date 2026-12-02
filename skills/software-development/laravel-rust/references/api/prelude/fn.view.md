> Laravel Rust 0.1.4 · `laravel::prelude::view` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/fn.view.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#66)

[laravel](../index.md)::[prelude](index.md)

# Function view 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#66)

``` rust
pub fn view(name: impl Into<String>, data: impl IntoViewData) -> View
```

A view to render with some data, returned from a handler or rendered with [`View::render`](../view/struct.View.md#method.render "method laravel::view::View::render").

The data is any `Serialize` value that serializes to a map, such as a struct or the data that \[`data!`\] builds. Pass `()` for no data:

``` rust
use laravel::view::{View, view};

async fn about() -> View {
    view("about", ())
}
```

<a id="view-names"></a>

## [§](#view-names)View names

A name uses dots for directories, without an extension: `users.index` is `resources/views/users/index.html`, or the file with another engine’s extension. Templates refer to each other the same way, as in `{% extends "layouts.app" %}`. A package’s views are named with their namespace, as in `billing::invoice`.

The view isn’t looked up until it renders, so a missing view fails at render time, not when `view` is called.
