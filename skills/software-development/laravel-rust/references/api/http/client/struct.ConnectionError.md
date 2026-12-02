> Laravel Rust 0.1.4 · `laravel::http::client::ConnectionError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.ConnectionError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#104)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct ConnectionError 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#104)

``` rust
pub struct ConnectionError { /* private fields */ }
```

A request that got no response.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ConnectionError"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#113)

### `impl ConnectionError`

<a id="method.is_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#151)

#### `pub fn is_timeout(&self) -> bool`

Whether the request timed out.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#156)

#### `pub fn url(&self) -> &str`

The URL, without its query string.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ConnectionError"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#103)

### `impl Clone for ConnectionError`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#103)

#### `fn clone(&self) -> ConnectionError`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ConnectionError"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#103)

### `impl Debug for ConnectionError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#103)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ConnectionError"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#205)

### `impl Display for ConnectionError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#206)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-ConnectionError"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#211)

### `impl Error for ConnectionError`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/error.rs#212)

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
