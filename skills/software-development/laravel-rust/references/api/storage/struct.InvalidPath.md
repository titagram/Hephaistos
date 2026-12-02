> Laravel Rust 0.1.4 · `laravel::storage::InvalidPath` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.InvalidPath.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#46)

[laravel](../index.md)::[storage](index.md)

# Struct InvalidPath 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#46)

``` rust
pub struct InvalidPath { /* private fields */ }
```

The error for a path that can’t name a file on a disk, such as a path with a `..` segment. When a handler returns it, it is reported as a server error. Match it with `error.is::<InvalidPath>()`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-InvalidPath"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#51)

### `impl InvalidPath`

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#54)

#### `pub fn path(&self) -> &str`

The path exactly as it was given.

<a id="method.reason"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#60)

#### `pub fn reason(&self) -> &str`

Why the path is invalid.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-InvalidPath"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#45)

### `impl Debug for InvalidPath`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#45)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-InvalidPath"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#65)

### `impl Display for InvalidPath`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#66)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-InvalidPath"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#76)

### `impl Error for InvalidPath`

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
