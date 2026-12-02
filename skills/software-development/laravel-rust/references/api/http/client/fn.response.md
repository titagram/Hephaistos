> Laravel Rust 0.1.4 · `laravel::http::client::response` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.response.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#76)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function response 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#76)

``` rust
pub fn response() -> FakeResponse
```

Start a fake response for [`HttpFake::with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with"), as an empty `200`.

When a request is [streamed](struct.PendingRequest.md#method.stream "method laravel::http::client::PendingRequest::stream"), the fake body arrives one line at a time. A faked error status, sequence, or failed connection applies before the stream begins, and the fake always delivers the whole body. To test a stream that stalls or breaks part way, send the request to a local server instead.

``` rust
use laravel::http::client;

let response = client::response()
    .status(201)
    .header("x-request-id", "abc")
    .json(serde_json::json!({ "id": 1 }));
```
