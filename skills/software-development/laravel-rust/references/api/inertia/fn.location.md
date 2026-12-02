> Laravel Rust 0.1.4 · `laravel::inertia::location` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.location.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#557)

[laravel](../index.md)::[inertia](index.md)

# Function location 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#557)

``` rust
pub fn location(url: impl AsRef<str>) -> Result<Response<String>, Error>
```

Returns a response that sends the browser to a URL with a full page load rather than an Inertia visit, such as to an external payment page. Return the response from the handler.

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` on routes without Inertia’s middleware, as [`render`](fn.render.md "fn laravel::inertia::render") does.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
