> Laravel Rust 0.1.4 · `laravel::inertia::render` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.render.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#417)

[laravel](../index.md)::[inertia](index.md)

# Function render 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#417)

``` rust
pub fn render(component: impl Into<String>, props: impl IntoProps) -> Page
```

Renders a page component with its props as the current request’s page. Return the [`Page`](struct.Page.md "struct laravel::inertia::Page") from a handler:

``` rust
use laravel::inertia::{self, Page, props};

pub async fn show() -> Page {
    inertia::render("Users/Show", props! { name => "Taylor" })
}
```

`props` may be [`Props`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Props.html "struct laravel::inertia::props::Props"), any `Serialize` type that serializes to an object (such as a struct), or `()` when the page needs no props beyond your shared data.

On a route without Inertia’s middleware, such as a route in the `api` group, returning the page fails the request with a `500`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
