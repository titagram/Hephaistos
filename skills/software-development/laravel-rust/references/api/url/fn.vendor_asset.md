> Laravel Rust 0.1.4 · `laravel::url::vendor_asset` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/fn.vendor_asset.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#100)

[laravel](../index.md)::[url](index.md)

# Function vendor_asset 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#100)

``` rust
pub fn vendor_asset(namespace: &str, path: &str) -> String
```

The URL of a package’s asset that was registered with [`Routing::assets`](../routing/struct.Routing.md#method.assets "method laravel::routing::Routing::assets"). For example, `vendor_asset("inspire", "inspire.css")` returns `http://localhost/vendor/inspire/inspire.css?id=3f9a…`.

The `id` is a hash of the file, so the URL changes when the file does, and browsers may cache the URL indefinitely. The URL of an asset that isn’t registered has no `id`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application [`Context`](../context/struct.Context.md "struct laravel::context::Context").
