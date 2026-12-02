> Laravel Rust 0.1.4 · `laravel::http::client::StreamedResponse` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.StreamedResponse.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#42)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct StreamedResponse 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#42)

``` rust
pub struct StreamedResponse { /* private fields */ }
```

A response whose body you read as it arrives, from [`PendingRequest::stream`](struct.PendingRequest.md#method.stream "method laravel::http::client::PendingRequest::stream").

Use it for large downloads, and for APIs that send their answer in parts, such as server-sent events. The status and headers are available as soon as the response begins. Read the body once, with [`chunks`](#method.chunks "method laravel::http::client::StreamedResponse::chunks"), [`events`](#method.events "method laravel::http::client::StreamedResponse::events"), or [`into_response`](#method.into_response "method laravel::http::client::StreamedResponse::into_response").

The request’s [timeout](struct.PendingRequest.md#method.timeout "method laravel::http::client::PendingRequest::timeout") limits each wait for more of the body, rather than the whole body, so a long stream that keeps sending data isn’t cut off.

``` rust
use laravel::http::client;
use laravel::stream::StreamExt;

let mut events = client::get("https://example.com/updates")
    .ensure_successful()
    .stream()
    .await?
    .events();

while let Some(event) = events.next().await {
    println!("{}", event?.data());
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-StreamedResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#56)

### `impl StreamedResponse`

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#64)

#### `pub fn status(&self) -> StatusCode`

The response’s status, which compares with numbers, as in `response.status() == 404`.

<a id="method.successful"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#69)

#### `pub fn successful(&self) -> bool`

Whether the status is `2xx`.

<a id="method.redirect"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#76)

#### `pub fn redirect(&self) -> bool`

Whether the status is `3xx`.

The client follows redirects, so a response rarely has a `3xx` status.

<a id="method.failed"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#81)

#### `pub fn failed(&self) -> bool`

Whether the status is `4xx` or `5xx`.

<a id="method.client_error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#86)

#### `pub fn client_error(&self) -> bool`

Whether the status is `4xx`.

<a id="method.server_error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#91)

#### `pub fn server_error(&self) -> bool`

Whether the status is `5xx`.

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#96)

#### `pub fn header(&self, name: &str) -> Option<&str>`

A header’s value, if the response has the header and its value is text.

<a id="method.headers"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#101)

#### `pub fn headers(&self) -> &HeaderMap`

Every header of the response.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#106)

#### `pub fn url(&self) -> &str`

The URL that responded, after any redirects.

<a id="method.chunks"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#114)

#### `pub fn chunks( self, ) -> impl Stream<Item = Result<Bytes, Error>> + Send + Unpin + 'static`

The body as a stream of byte chunks, in the order they arrive.

A faked body arrives one line per chunk. The stream ends when the body ends, or after an error, such as an [`Error::Connection`](enum.Error.md#variant.Connection "variant laravel::http::client::Error::Connection") when no more of the body arrives in time.

<a id="method.events"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#166)

#### `pub fn events( self, ) -> impl Stream<Item = Result<ServerSentEvent, Error>> + Send + Unpin + 'static`

The body as a stream of [server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html), each one yielded once it’s complete.

The stream skips comments, and it skips an event that the body ends before finishing.

``` rust
use laravel::http::client;
use laravel::stream::StreamExt;
use serde_json::{Value, json};

let mut events = client::post("https://api.openai.com/v1/chat/completions")
    .token(api_key)
    .json(json!({ "model": "gpt", "stream": true, "messages": [] }))
    .ensure_successful()
    .stream()
    .await?
    .events();

while let Some(event) = events.next().await {
    let event = event?;

    if event.data() == "[DONE]" {
        break;
    }

    let delta: Value = event.json()?;
    print!("{}", delta["choices"][0]["delta"]["content"].as_str().unwrap_or_default());
}
```

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#185)

#### `pub async fn into_response(self) -> Result<Response, Error>`

Read the rest of the body into an ordinary [`Response`](struct.Response.md "struct laravel::http::client::Response").

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the connection breaks before the body ends, or when no more of the body arrives in time.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-StreamedResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#229)

### `impl Debug for StreamedResponse`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#230)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CResponse%3E-for-StreamedResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#218)

### `impl From<Response> for StreamedResponse`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#219)

#### `fn from(response: Response) -> StreamedResponse`

Converts to this type from the input type.
