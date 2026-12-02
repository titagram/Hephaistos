> Laravel Rust 0.1.4 · `laravel::db::AfterCommitError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.AfterCommitError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#377)

[laravel](../index.md)::[db](index.md)

# Struct AfterCommitError 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#377)

``` rust
pub struct AfterCommitError { /* private fields */ }
```

The error a transaction returns when it committed, but work registered with [`after_commit`](fn.after_commit.md "fn laravel::db::after_commit") failed afterward.

The data is committed, so don’t run the transaction again. The error’s [`source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source") is the work’s own error.

``` rust
if error.is::<laravel::db::AfterCommitError>() {
    tracing::error!("The order committed, but its confirmation email failed");
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-AfterCommitError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#375)

### `impl Debug for AfterCommitError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#375)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-AfterCommitError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#375)

### `impl Display for AfterCommitError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#375)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-AfterCommitError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#375)

### `impl Error for AfterCommitError`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#375)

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
