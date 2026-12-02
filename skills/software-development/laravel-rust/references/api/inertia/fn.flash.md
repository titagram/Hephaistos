> Laravel Rust 0.1.4 · `laravel::inertia::flash` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.flash.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#469)

[laravel](../index.md)::[inertia](index.md)

# Function flash 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#469)

``` rust
pub fn flash(key: impl Into<String>, value: impl Serialize) -> Result<(), Error>
```

Flashes data to the next page. The data goes in the page’s `flash` field rather than its props, so the browser’s history doesn’t keep it. Use it for notifications:

``` rust
use laravel::http::Redirect;
use laravel::inertia;

pub async fn store() -> laravel::Result<Redirect> {
    inertia::flash("toast", "User created!")?;

    Ok(Redirect::back())
}
```

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` on routes without Inertia’s middleware, as [`render`](fn.render.md "fn laravel::inertia::render") does, or when the value can’t be serialized as JSON.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
