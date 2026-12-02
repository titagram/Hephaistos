> Laravel Rust 0.1.4 · `laravel::inertia::preserve_fragment` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.preserve_fragment.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#541)

[laravel](../index.md)::[inertia](index.md)

# Function preserve_fragment 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#541)

``` rust
pub fn preserve_fragment() -> Result<(), Error>
```

Keeps the URL fragment of the current visit across the next redirect.

``` rust
use laravel::http::Redirect;
use laravel::inertia;

pub async fn update() -> laravel::Result<Redirect> {
    inertia::preserve_fragment()?;

    Ok(Redirect::back())
}
```

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` on routes without Inertia’s middleware, as [`render`](fn.render.md "fn laravel::inertia::render") does.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
