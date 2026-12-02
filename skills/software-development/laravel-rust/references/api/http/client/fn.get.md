> Laravel Rust 0.1.4 · `laravel::http::client::get` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.get.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client.rs#85)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function get 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client.rs#85)

``` rust
pub fn get(url: impl Into<String>) -> PendingRequest
```

Start a `GET` request.

``` rust
let response = laravel::http::client::get("https://example.com/users")
    .query([("page", 2)])
    .await?;
```
