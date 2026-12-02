> Laravel Rust 0.1.4 · `laravel::view::use_csp_nonce` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/fn.use_csp_nonce.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#544)

[laravel](../index.md)::[view](index.md)

# Function use_csp_nonce 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#544)

``` rust
pub fn use_csp_nonce(nonce: impl Into<String>)
```

Sets a Content Security Policy nonce for the current request.

Every tag that \[`vite`\] and [`vite_react_refresh`](fn.vite_react_refresh.md "fn laravel::view::vite_react_refresh") render for this request includes `nonce="..."`, and templates can read the same value with `{{ csp_nonce() }}` for inline `<script>` or `<style>` tags. Passing an empty string clears the nonce.

``` rust
use laravel::http::{Next, Request, Response, middleware};
use laravel::view;

#[middleware]
pub async fn csp_headers(request: Request, next: Next) -> Response {
    let nonce = laravel::str::random(32);

    view::use_csp_nonce(&nonce);

    let response = next.run(request).await;

    response.with_header(
        "content-security-policy",
        format!("script-src 'nonce-{nonce}' 'strict-dynamic'; style-src 'nonce-{nonce}'"),
    )
}
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
