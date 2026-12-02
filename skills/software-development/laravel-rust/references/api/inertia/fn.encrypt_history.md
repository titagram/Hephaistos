> Laravel Rust 0.1.4 · `laravel::inertia::encrypt_history` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.encrypt_history.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#515)

[laravel](../index.md)::[inertia](index.md)

# Function encrypt_history 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#515)

``` rust
pub fn encrypt_history(encrypt: bool) -> Result<(), Error>
```

Encrypts the current request’s page in the browser history.

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` on routes without Inertia’s middleware, as [`render`](fn.render.md "fn laravel::inertia::render") does.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
