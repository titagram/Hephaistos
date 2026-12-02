> Laravel Rust 0.1.4 · `laravel::http::client::failed_connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.failed_connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#97)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function failed_connection 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#97)

``` rust
pub fn failed_connection() -> FakeHandler
```

A fake that fails to connect, as an unreachable host would, for [`HttpFake::with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with").
