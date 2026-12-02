> Laravel Rust 0.1.4 · `laravel::http::client::HttpFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.HttpFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#105)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct HttpFake 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#105)

``` rust
pub struct HttpFake { /* private fields */ }
```

An active HTTP fake, with its patterns and the requests it answered.

The handle can’t be cloned, because its lifetime decides when the fake is active.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-HttpFake"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#109)

### `impl HttpFake`

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#133)

#### `pub fn with(self, pattern: &str, fake: impl Into<FakeHandler>) -> HttpFake`

Answer requests whose URL matches `pattern` with this fake.

The fake may be a status number, a string body, a JSON value, a [`response`](fn.response.md "fn laravel::http::client::response"), a [`sequence`](fn.sequence.md "fn laravel::http::client::sequence"), a [`failed_connection`](fn.failed_connection.md "fn laravel::http::client::failed_connection"), or a closure that receives the [`Request`](struct.Request.md "struct laravel::http::client::Request") and returns any of these. When several patterns match a URL, the first one answers.

``` rust
use laravel::http::client::Request;
use serde_json::json;

let http = client::fake()
    .with("github.com/*", json!({ "login": "taylor" }))
    .with("stripe.com/*", client::sequence().push(500).push(200))
    .with("example.com/*", client::failed_connection())
    .with("api.example.com/*", |request: &Request| {
        if request.has_header("authorization", "Bearer secret") { 200 } else { 401 }
    })
    .with("*", "Hello, world!");
```

<a id="method.prevent_stray_requests"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#141)

#### `pub fn prevent_stray_requests(self) -> HttpFake`

Fail requests that no pattern matches with [`Error::Invalid`](enum.Error.md#variant.Invalid "variant laravel::http::client::Error::Invalid"), instead of giving them an empty `200`.

<a id="method.allow_stray_requests"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#148)

#### `pub fn allow_stray_requests<S>( self, patterns: impl IntoIterator<Item = S>, ) -> HttpFake`

where S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Let requests that no pattern matches reach the network when their URL matches one of these patterns, such as a local service’s URL.

<a id="method.sent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#156)

#### `pub fn sent(&self) -> Vec<Request>`

The requests sent while this fake was active, in order, including requests that got no response.

<a id="method.recorded"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#166)

#### `pub fn recorded(&self) -> Vec<(Request, Response)>`

The requests that got a response while this fake was active, with their responses.

<a id="method.assert_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#181)

#### `pub fn assert_sent(&self, predicate: impl Fn(&Request) -> bool) -> &HttpFake`

Assert that at least one request matching the predicate was sent.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when no matching request was sent. The message lists the requests that were sent.

<a id="method.assert_not_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#197)

#### `pub fn assert_not_sent(&self, predicate: impl Fn(&Request) -> bool) -> &HttpFake`

Assert that no request matching the predicate was sent.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when a matching request was sent. The message lists the requests that were sent.

<a id="method.assert_sent_count"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#213)

#### `pub fn assert_sent_count(&self, expected: usize) -> &HttpFake`

Assert how many requests were sent, counting each retried attempt.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the number of requests sent differs from `expected`.

<a id="method.assert_nothing_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#231)

#### `pub fn assert_nothing_sent(&self) -> &HttpFake`

Assert that no request was sent.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when any request was sent. The message lists the requests.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-HttpFake"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#242)

### `impl Debug for HttpFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#243)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
