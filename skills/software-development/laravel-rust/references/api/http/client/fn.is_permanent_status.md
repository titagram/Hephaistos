> Laravel Rust 0.1.4 · `laravel::http::client::is_permanent_status` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.is_permanent_status.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#85)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function is_permanent_status 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#85)

``` rust
pub fn is_permanent_status(status: u16) -> bool
```

Whether an HTTP status refuses a request for good, so sending the request again can’t help.

Returns `true` for a 4xx status other than `408`, `409`, and `429`, which mean a timeout, a conflict, and a rate limit.
