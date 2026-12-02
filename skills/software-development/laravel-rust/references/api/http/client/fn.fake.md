> Laravel Rust 0.1.4 · `laravel::http::client::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#53)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#53)

``` rust
pub fn fake() -> HttpFake
```

Answer this application’s outgoing requests with fakes, and record them for assertions.

Every request gets an empty `200` unless a [`with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with") pattern matches its URL. A pattern may match anywhere in the URL, and `*` matches any text, so `github.com/*` matches `https://api.github.com/user`. To fail unmatched requests instead, call [`prevent_stray_requests`](struct.HttpFake.md#method.prevent_stray_requests "method laravel::http::client::HttpFake::prevent_stray_requests").

Keep the returned handle alive while the test exercises the application. Dropping the handle removes this fake, and any fake that was active before it becomes active again. The application’s HTTP requests, console commands, and application scopes share the fake, but separate applications never do. Faked requests run through the client’s hooks and retries as real requests do, without waiting between attempts. Each skipped wait still counts toward the request’s [`total_timeout`](struct.PendingRequest.md#method.total_timeout "method laravel::http::client::PendingRequest::total_timeout").

<a id="panics"></a>

## [§](#panics)Panics

Panics outside a request, a command, or `Application::scope`.

``` rust
use laravel::{Application, config::Env, http::client};
use serde_json::{Value, json};

let app = Application::configure().replace_env(Env::default()).create();
laravel::testing::__run(app.scope(async || {
    let http = client::fake().with("api.github.com/*", json!({ "login": "taylor" }));

    let user: Value = client::get("https://api.github.com/users/taylor")
        .await
        .unwrap()
        .json()
        .unwrap();

    assert_eq!(user["login"], "taylor");
    http.assert_sent(|request| request.url() == "https://api.github.com/users/taylor");
}));
```
