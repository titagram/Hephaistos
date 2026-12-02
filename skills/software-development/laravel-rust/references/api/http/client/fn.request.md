> Laravel Rust 0.1.4 · `laravel::http::client::request` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.request.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client.rs#134)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function request 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client.rs#134)

``` rust
pub fn request(method: Method, url: impl Into<String>) -> PendingRequest
```

Start a request with any method.

``` rust
use laravel::http::Method;

laravel::http::client::request(Method::OPTIONS, "https://example.com").await?;
```
