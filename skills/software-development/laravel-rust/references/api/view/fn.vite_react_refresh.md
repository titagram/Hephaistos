> Laravel Rust 0.1.4 · `laravel::view::vite_react_refresh` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/fn.vite_react_refresh.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#615)

[laravel](../index.md)::[view](index.md)

# Function vite_react_refresh 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#615)

``` rust
pub fn vite_react_refresh() -> Html
```

Returns React Fast Refresh’s preamble, which a React app needs before its asset tags while Vite’s dev server runs. Otherwise, it returns empty markup. In templates, the helper is `vite_react_refresh()`.

The preamble carries any nonce set with [`use_csp_nonce`](fn.use_csp_nonce.md "fn laravel::view::use_csp_nonce").

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
