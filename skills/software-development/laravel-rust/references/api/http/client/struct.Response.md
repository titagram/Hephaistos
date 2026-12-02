> Laravel Rust 0.1.4 · `laravel::http::client::Response` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.Response.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#29)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct Response 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#29)

``` rust
pub struct Response { /* private fields */ }
```

A response to an outgoing request, with its body already read.

``` rust
let response = laravel::http::client::get("https://example.com/users/1").await?;

if response.status() == 404 {
    return Ok(());
}

let user: User = response.ensure_successful()?.json()?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#36)

### `impl Response`

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#47)

#### `pub fn status(&self) -> StatusCode`

The response’s status, which compares with numbers, as in `response.status() == 404`.

<a id="method.successful"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#52)

#### `pub fn successful(&self) -> bool`

Whether the status is `2xx`.

<a id="method.redirect"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#59)

#### `pub fn redirect(&self) -> bool`

Whether the status is `3xx`.

The client follows up to 10 redirects, so a response rarely has a `3xx` status.

<a id="method.failed"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#64)

#### `pub fn failed(&self) -> bool`

Whether the status is `4xx` or `5xx`.

<a id="method.client_error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#69)

#### `pub fn client_error(&self) -> bool`

Whether the status is `4xx`.

<a id="method.server_error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#74)

#### `pub fn server_error(&self) -> bool`

Whether the status is `5xx`.

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#79)

#### `pub fn header(&self, name: &str) -> Option<&str>`

A header’s value, if the response has the header and its value is text.

<a id="method.headers"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#84)

#### `pub fn headers(&self) -> &HeaderMap`

Every header of the response.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#89)

#### `pub fn url(&self) -> &str`

The URL that responded, after any redirects.

<a id="method.bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#94)

#### `pub fn bytes(&self) -> &Bytes`

The raw body.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#99)

#### `pub fn text(&self) -> Cow<'_, str>`

The body as text, replacing any invalid UTF-8.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#112)

#### `pub fn json<T>(&self) -> Result<T, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

The body decoded as JSON, whatever the status.

To treat an error response as an error, call [`ensure_successful`](#method.ensure_successful "method laravel::http::client::Response::ensure_successful") first.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an [`Error::Decode`](enum.Error.md#variant.Decode "variant laravel::http::client::Error::Decode") when the body isn’t JSON of this type. The error’s message includes the status and the start of the body.

<a id="method.ensure_successful"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#130)

#### `pub fn ensure_successful(self) -> Result<Response, Error>`

Return this response when it’s [successful](#method.successful "method laravel::http::client::Response::successful"), or an [`Error::Status`](enum.Error.md#variant.Status "variant laravel::http::client::Error::Status") that holds it when its status is outside `2xx`.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the status isn’t `2xx`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#28)

### `impl Clone for Response`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#28)

#### `fn clone(&self) -> Response`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#143)

### `impl Debug for Response`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/response.rs#144)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CResponse%3E-for-StreamedResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#218)

### `impl From<Response> for StreamedResponse`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#219)

#### `fn from(response: Response) -> StreamedResponse`

Converts to this type from the input type.
