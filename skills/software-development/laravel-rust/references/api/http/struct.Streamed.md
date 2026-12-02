> Laravel Rust 0.1.4 · `laravel::http::Streamed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Streamed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#44)

[laravel](../index.md)::[http](index.md)

# Struct Streamed 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#44)

``` rust
pub struct Streamed { /* private fields */ }
```

A response sent chunk by chunk as it’s made, such as an AI model’s answer as it arrives. It works with the `useStream` hooks in `@laravel/stream-react` and `@laravel/stream-vue`.

``` rust
use laravel::http::Streamed;

async fn answer() -> Streamed {
    Streamed::channel(|sender| async move {
        while let Some(token) = next_token().await {
            sender.send(token).await?;
        }

        Ok(())
    })
}
```

The response is `text/plain` unless you set a [`content_type`](#method.content_type "method laravel::http::Streamed::content_type"). It tells proxies such as nginx not to buffer it, so each chunk reaches the client as soon as it’s sent. The framework’s middleware, including the `web` group’s, pass the response through without buffering it.

The stream runs in the request’s context, so helpers such as `view()` and `url::route` work inside it, and its logs are tagged with the request. If the stream panics, Laravel reports the panic and ends the response early.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Streamed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#50)

### `impl Streamed`

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#51)

#### `pub fn with_cookie(self, cookie: impl Into<Cookie>) -> Streamed`

Send a cookie with this response. A `(name, value)` pair uses the default attributes, and a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") sets its own. The cookie replaces any cookie that this response already sends with the same name, path, and domain.

``` rust
use laravel::http::{Redirect, Response};

let response = Response::new("Saved").with_cookie(("theme", "dark"));
let redirect = Redirect::to("/").with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#51)

#### `pub fn without_cookie(self, cookie: impl Into<Removal>) -> Streamed`

Remove a browser cookie by sending an expired cookie. A name uses the default path and domain. To match a custom path or domain, pass a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie"). The cookie values that the current request returns stay unchanged.

``` rust
use laravel::http::Response;
use laravel::cookie::Cookie;

let response = Response::new("Signed out")
    .without_cookie("remember")
    .without_cookie(Cookie::new("tour", "").path("/admin"));
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#51)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> Streamed`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name, including one the response would otherwise send:

``` rust
use laravel::view::{View, view};

async fn report() -> View {
    view("reports.show", ()).with_header("cache-control", "no-store")
}
```

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.with_headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#51)

#### `pub fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Streamed`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, such as `.with_headers([("x-one", "1"), ("x-two", "2")])`. Each header replaces any header with the same name, so when the list holds a name twice, the last value wins.

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#55)

#### `pub fn new<S>(chunks: S) -> Streamed`

where S: [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, \<S as [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html)\>::[Item](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html#associatedtype.Item): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Bytes](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.Bytes.html)\>,

Send a stream’s chunks as they arrive. For a producer that can fail, or that needs to know when the client disconnects, use [`channel`](#method.channel "associated function laravel::http::Streamed::channel").

<a id="method.channel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#72)

#### `pub fn channel<F, Fut>(produce: F) -> Streamed`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)([Sender](struct.Sender.md)) -\> Fut, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Send each chunk a producer sends, as soon as it sends it. The producer runs as its own task in the request’s context, so helpers such as `view()` work inside it. The task starts when Laravel builds the response from this value.

[`Sender::send`](struct.Sender.md#method.send "method laravel::http::Sender::send") fails once the client disconnects, so `?` stops the producer without reporting anything. When the producer returns any other error, or panics, Laravel [reports](../errors/index.md "mod laravel::errors") it and ends the response early, so the client can tell that the response was cut short.

<a id="method.content_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#99)

#### `pub fn content_type(self, content_type: impl Into<String>) -> Streamed`

Send this content type, such as `text/markdown`, instead of `text/plain; charset=utf-8`. A content type that isn’t a valid header value turns the response into a `500`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Streamed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#130)

### `impl Debug for Streamed`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#131)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoResponse-for-Streamed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#113)

### `impl IntoResponse for Streamed`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#114)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](struct.Response.md "struct laravel::http::Response"). [Read more](trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](trait.IntoResponse.md#method.without_cookie)

<a id="method.with_header-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#111)

#### `fn with_header<K, V>(self, name: K, value: V) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="method.with_headers-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#122)

#### `fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, each replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.
