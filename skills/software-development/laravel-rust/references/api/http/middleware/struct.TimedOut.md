> Laravel Rust 0.1.4 · `laravel::http::middleware::TimedOut` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.TimedOut.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#307)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct TimedOut 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#307)

``` rust
pub struct TimedOut { /* private fields */ }
```

The error that Laravel reports when a request takes longer than its [`Timeout`](struct.Timeout.md "struct laravel::http::middleware::Timeout").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#311)

### `impl TimedOut`

<a id="method.after"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#314)

#### `pub fn after(&self) -> ExactDuration`

How long the request was allowed to take.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#306)

### `impl Clone for TimedOut`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#306)

#### `fn clone(&self) -> TimedOut`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#306)

### `impl Copy for TimedOut`

<a id="impl-Debug-for-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#306)

### `impl Debug for TimedOut`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#306)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#319)

### `impl Display for TimedOut`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#320)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#306)

### `impl Error for TimedOut`

<a id="method.source"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#111)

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
