> Laravel Rust 0.1.4 · `laravel::http::client::Error` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/enum.Error.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#37)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Enum Error 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#37)

``` rust
#[non_exhaustive]pub enum Error {
    Connection(ConnectionError),
    Status(Box<Response>),
    Decode(DecodeError),
    Invalid(InvalidRequest),
}
```

Why an outgoing request failed.

`?` converts it into [`laravel::Error`](../../struct.Error.md "struct laravel::Error"). A failure that reaches a handler becomes a `500` response, and Laravel reports it with the URL but without the query string.

``` rust
use laravel::http::client::{self, Error};

match client::get("https://example.com").ensure_successful().await {
    Ok(response) => {
        // Use the response here...
    }
    Err(Error::Connection(error)) if error.is_timeout() => {
        // Try again later...
    }
    Err(Error::Status(response)) if response.status() == 404 => {
        // Treat the record as deleted...
    }
    Err(error) => return Err(error.into()),
}
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Connection"></a>

### Connection([ConnectionError](struct.ConnectionError.md))

No response arrived, because the host couldn’t be found or reached, TLS failed, the request timed out, or a fake failed the connection.

<a id="variant.Status"></a>

### Status([Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<[Response](struct.Response.md)\>)

The response’s status was outside `2xx`, and the request called [`ensure_successful`](struct.PendingRequest.md#method.ensure_successful "method laravel::http::client::PendingRequest::ensure_successful") or [`retry`](struct.PendingRequest.md#method.retry "method laravel::http::client::PendingRequest::retry"), or the code called [`Response::ensure_successful`](struct.Response.md#method.ensure_successful "method laravel::http::client::Response::ensure_successful").

<a id="variant.Decode"></a>

### Decode([DecodeError](struct.DecodeError.md))

The response’s body isn’t JSON of the expected type.

<a id="variant.Invalid"></a>

### Invalid([InvalidRequest](struct.InvalidRequest.md))

The request couldn’t be sent. Its URL, a header, or its body is invalid, the client’s [transport](struct.Client.md#method.configure_transport "method laravel::http::client::Client::configure_transport") can’t be built, or requests are [faked](fn.fake.md "fn laravel::http::client::fake") and no fake answers this one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#58)

### `impl Error`

<a id="method.response"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#60)

#### `pub fn response(&self) -> Option<&Response>`

The response that failed, for [`Error::Status`](#variant.Status "variant laravel::http::client::Error::Status"), or `None` for the other variants.

<a id="method.is_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#68)

#### `pub fn is_timeout(&self) -> bool`

Whether the request timed out.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#35)

### `impl Clone for Error`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#35)

#### `fn clone(&self) -> Error`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#35)

### `impl Debug for Error`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#35)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#35)

### `impl Display for Error`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#35)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#35)

### `impl Error for Error`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#35)

#### `fn source(&self) -> Option<&(dyn Error + 'static)>`

Returns the lower-level source of this error, if any. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source)

<a id="method.description"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#137)

#### `fn description(&self) -> &str`

👎Deprecated since 1.42.0:

use the Display impl or to_string()

[Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.description)

<a id="method.cause"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#147)

#### `fn cause(&self) -> Option<&dyn Error>`

👎Deprecated since 1.33.0:

replaced by Error::source, which can support downcasting

Replaced by [`Error::source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source").

<a id="method.provide"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#260)

#### `fn provide<'a>(&'a self, request: &mut Request<'a>)`

🔬This is a nightly-only experimental API. (`error_generic_member_access`)

Provides type-based access to context intended for error reports. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.provide)
