> Laravel Rust 0.1.4 · `laravel::http::client::post` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.post.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client.rs#106)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function post 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client.rs#106)

``` rust
pub fn post(url: impl Into<String>) -> PendingRequest
```

Start a `POST` request.

Give the request a body with [`json`](struct.PendingRequest.md#method.json "method laravel::http::client::PendingRequest::json"), [`form`](struct.PendingRequest.md#method.form "method laravel::http::client::PendingRequest::form"), or [`body`](struct.PendingRequest.md#method.body "method laravel::http::client::PendingRequest::body").

``` rust
laravel::http::client::post("https://example.com/users")
    .json(serde_json::json!({ "name": "Taylor" }))
    .await?;
```
