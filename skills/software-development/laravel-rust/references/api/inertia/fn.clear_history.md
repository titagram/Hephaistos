> Laravel Rust 0.1.4 · `laravel::inertia::clear_history` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.clear_history.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#500)

[laravel](../index.md)::[inertia](index.md)

# Function clear_history 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#500)

``` rust
pub fn clear_history() -> Result<(), Error>
```

Clears the browser history on the next page, so encrypted pages can’t be restored.

``` rust
use laravel::http::Redirect;
use laravel::inertia;

pub async fn destroy() -> laravel::Result<Redirect> {
    inertia::clear_history()?;

    Ok(Redirect::to("/login"))
}
```

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` on routes without Inertia’s middleware, as [`render`](fn.render.md "fn laravel::inertia::render") does.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
