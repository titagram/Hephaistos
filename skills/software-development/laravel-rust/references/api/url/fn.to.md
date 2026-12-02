> Laravel Rust 0.1.4 · `laravel::url::to` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/fn.to.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#81)

[laravel](../index.md)::[url](index.md)

# Function to 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#81)

``` rust
pub fn to(path: &str) -> String
```

The absolute URL of a path. For example, `to("/about")` returns `http://localhost/about`.

The URL starts with the current request’s scheme and host, or with `APP_URL` outside a request. A query string is kept. A full URL, such as `https://laravel.com` or `mailto:taylor@laravel.com`, comes back unchanged. Slashes at either end of the path are trimmed, so `to("/")` returns `http://localhost`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application [`Context`](../context/struct.Context.md "struct laravel::context::Context").
