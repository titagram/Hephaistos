> Laravel Rust 0.1.4 · `laravel::view::csp_nonce` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/fn.csp_nonce.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#559)

[laravel](../index.md)::[view](index.md)

# Function csp_nonce 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#559)

``` rust
pub fn csp_nonce() -> Option<String>
```

Returns the Content Security Policy nonce set for the current request with [`use_csp_nonce`](fn.use_csp_nonce.md "fn laravel::view::use_csp_nonce"), or `None` when no nonce was set.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
