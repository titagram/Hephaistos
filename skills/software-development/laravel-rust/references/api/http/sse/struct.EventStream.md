> Laravel Rust 0.1.4 · `laravel::http::sse::EventStream` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/sse/struct.EventStream.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#69)

[laravel](../../index.md)::[http](../index.md)::[sse](index.md)

# Struct EventStream 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#69)

``` rust
pub struct EventStream { /* private fields */ }
```

A stream of server-sent events, sent as a response.

``` rust
use laravel::http::sse::{Event, EventStream};
use laravel::stream::{self, Stream, StreamExt};
use laravel::view::{data, view};

async fn stream() -> EventStream {
    EventStream::new(added_tasks().map(|task| {
        Event::new("task-added", view("tasks.index", data! { task }).fragment("row"))
    }))
}
```

Data sent without a name becomes an `update` event. The stream ends with an `update` event whose data is `</stream>`, which the `@laravel/stream` hooks listen for:

``` rust
use laravel::http::Json;
use laravel::http::sse::EventStream;
use laravel::stream::{self, StreamExt};

async fn progress() -> EventStream {
    // Sends `update` events of `{"done":1}`, `{"done":2}`, and `{"done":3}`...
    let events = stream::iter(1..=3).map(|done| Json(serde_json::json!({ "done": done })));

    EventStream::new(events)
}
```

Each view renders as its event is sent. When a view fails to render, or JSON can’t be serialized, Laravel reports the error and skips the event. By then the response has already begun, so it can’t become an error page.

On a quiet stream, the response sends a comment every 15 seconds so proxies don’t close the connection. The stream ends when the server begins to shut down, so it doesn’t hold up a deploy. In that case, the stream ends without its end event, so browsers reconnect to the new server.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-EventStream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#82)

### `impl EventStream`

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#83)

#### `pub fn with_cookie(self, cookie: impl Into<Cookie>) -> EventStream`

Send a cookie with this response. A `(name, value)` pair uses the default attributes, and a [`Cookie`](../../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") sets its own. The cookie replaces any cookie that this response already sends with the same name, path, and domain.

``` rust
use laravel::http::{Redirect, Response};

let response = Response::new("Saved").with_cookie(("theme", "dark"));
let redirect = Redirect::to("/").with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#83)

#### `pub fn without_cookie(self, cookie: impl Into<Removal>) -> EventStream`

Remove a browser cookie by sending an expired cookie. A name uses the default path and domain. To match a custom path or domain, pass a [`Cookie`](../../cookie/struct.Cookie.md "struct laravel::cookie::Cookie"). The cookie values that the current request returns stay unchanged.

``` rust
use laravel::http::Response;
use laravel::cookie::Cookie;

let response = Response::new("Signed out")
    .without_cookie("remember")
    .without_cookie(Cookie::new("tour", "").path("/admin"));
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#83)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> EventStream`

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

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#83)

#### `pub fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> EventStream`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, such as `.with_headers([("x-one", "1"), ("x-two", "2")])`. Each header replaces any header with the same name, so when the list holds a name twice, the last value wins.

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#86)

#### `pub fn new<E>(events: impl Stream<Item = E> + Send + 'static) -> EventStream`

where E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Event](struct.Event.md)\> + 'static,

Send the stream’s events. Each item is an [`Event`](struct.Event.md "struct laravel::http::sse::Event"), or data for an `update` event.

<a id="method.channel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#119)

#### `pub fn channel<F, Fut>(produce: F) -> EventStream`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)([Sender](struct.Sender.md)) -\> Fut, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), [Error](../../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Send each event a producer sends, as soon as it sends it. The producer runs as its own task in the request’s context, so helpers such as `view()` work inside it and errors propagate with `?`. The task starts when Laravel builds the response from this value.

[`Sender::send`](struct.Sender.md#method.send "method laravel::http::sse::Sender::send") fails with [`ClientGone`](../struct.ClientGone.md "struct laravel::http::ClientGone") once the client disconnects, so `?` stops the producer without reporting anything. When the producer returns any other error, or panics, Laravel [reports](../../errors/index.md "mod laravel::errors") it and ends the stream early without sending the end event.

``` rust
use laravel::http::sse::{Event, EventStream};

async fn progress() -> EventStream {
    EventStream::channel(async |sse| {
        sse.send("Starting").await?;
        sse.send(Event::new("done", "Finished")).await?;
        Ok(())
    })
}
```

<a id="method.end_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#146)

#### `pub fn end_with(self, event: impl Into<Event>) -> EventStream`

End the stream with this event, instead of an `update` event of `</stream>`.

<a id="method.without_end_event"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#152)

#### `pub fn without_end_event(self) -> EventStream`

End the stream without an end event.

<a id="method.keep_alive"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#159)

#### `pub fn keep_alive( self, every: impl Into<ZonedDateTimeArithmetic>, ) -> EventStream`

Send a comment at this interval on a quiet stream, such as `30.seconds()`, so proxies don’t close the connection. The default is every 15 seconds.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-EventStream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#185)

### `impl Debug for EventStream`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#186)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoResponse-for-EventStream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#194)

### `impl IntoResponse for EventStream`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#195)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../struct.Response.md "struct laravel::http::Response"). [Read more](../trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](../trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](../trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](../trait.IntoResponse.md#method.without_cookie)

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
