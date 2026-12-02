> Laravel Rust 0.1.4 · `laravel::http::client::base_url` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.base_url.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client.rs#162)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function base_url 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client.rs#162)

``` rust
pub fn base_url(url: impl Into<String>) -> PendingRequest
```

Start a reusable request whose relative URLs resolve against `url`.

Configure the request once, then start each request from it with a verb, such as [`get`](struct.PendingRequest.md#method.get "method laravel::http::client::PendingRequest::get"):

``` rust
use laravel::http::client::{self, PendingRequest};

fn github(token: &str) -> PendingRequest {
    client::base_url("https://api.github.com")
        .token(token)
        .accept_json()
        .ensure_successful()
}

let github = github("secret");

let user: User = github.get("/user").await?.json()?;
let repositories: Vec<Repository> = github.get("/user/repos").await?.json()?;
```
