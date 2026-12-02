> Laravel Rust 0.1.4 · `laravel::task::TimedOut` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/struct.TimedOut.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#162)

[laravel](../index.md)::[task](index.md)

# Struct TimedOut 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#162)

``` rust
pub struct TimedOut { /* private fields */ }
```

The error for an operation that didn’t finish within the limit that [`timeout`](fn.timeout.md "fn laravel::task::timeout") gave it.

Match it with `error.is::<TimedOut>()`. When a handler returns this error, the response is `504 Gateway Timeout`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#166)

### `impl TimedOut`

<a id="method.limit"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#169)

#### `pub fn limit(&self) -> ExactDuration`

Returns the limit that the operation exceeded.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#161)

### `impl Debug for TimedOut`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#161)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#174)

### `impl Display for TimedOut`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#175)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-TimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#180)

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
