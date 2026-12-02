> Laravel Rust 0.1.4 · `laravel::http::client::InvalidRequest` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.InvalidRequest.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#236)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct InvalidRequest 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#236)

``` rust
pub struct InvalidRequest { /* private fields */ }
```

A request that couldn’t be sent.

Its message says what’s wrong, and its [`source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source") holds the underlying error, if there is one.

``` rust
use laravel::http::client::{self, Error};

let _http = client::fake().prevent_stray_requests();
match client::get("https://example.com").await {
    Err(Error::Invalid(error)) if error.is_stray() => {}
    result => {
        result?;
    }
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-InvalidRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#248)

### `impl InvalidRequest`

<a id="method.is_stray"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#271)

#### `pub fn is_stray(&self) -> bool`

Whether the request failed because no [fake](fn.fake.md "fn laravel::http::client::fake") answers it and the fake [prevents stray requests](struct.HttpFake.md#method.prevent_stray_requests "method laravel::http::client::HttpFake::prevent_stray_requests").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-InvalidRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#235)

### `impl Clone for InvalidRequest`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#235)

#### `fn clone(&self) -> InvalidRequest`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-InvalidRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#235)

### `impl Debug for InvalidRequest`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#235)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-InvalidRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#276)

### `impl Display for InvalidRequest`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#277)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-InvalidRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#282)

### `impl Error for InvalidRequest`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#283)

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
