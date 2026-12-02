> Laravel Rust 0.1.4 · `laravel::inertia::share` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.share.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#441)

[laravel](../index.md)::[inertia](index.md)

# Function share 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#441)

``` rust
pub fn share(key: impl Into<String>, value: impl IntoProp) -> Result<(), Error>
```

Shares a prop with the current request’s page.

``` rust
use laravel::inertia::{self, Page};

pub async fn show() -> laravel::Result<Page> {
    inertia::share("section", "billing")?;

    Ok(inertia::render("Billing/Index", ()))
}
```

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` on routes without Inertia’s middleware, as [`render`](fn.render.md "fn laravel::inertia::render") does.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
