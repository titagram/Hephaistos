> Laravel Rust 0.1.4 · `laravel::http::client::sequence` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.sequence.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#92)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function sequence 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#92)

``` rust
pub fn sequence() -> Sequence
```

Start a sequence of fake responses for [`HttpFake::with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with"), which gives one response, in order, to each request that the pattern matches.

``` rust
use laravel::http::client;
use serde_json::json;

let responses = client::sequence()
    .push(500)
    .push(json!({ "id": 1 }))
    .when_empty(404);
```
