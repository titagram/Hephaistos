> Laravel Rust 0.1.4 · `laravel::storage::TooLarge` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.TooLarge.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#82)

[laravel](../index.md)::[storage](index.md)

# Struct TooLarge 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#82)

``` rust
pub struct TooLarge { /* private fields */ }
```

The error for a file larger than the limit of a read into memory, such as the 8 MiB limit of [`Disk::get`](struct.Disk.md#method.get "method laravel::storage::Disk::get"). Match it with `error.is::<TooLarge>()`, and read larger files with [`Disk::read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TooLarge"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#86)

### `impl TooLarge`

<a id="method.limit"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#89)

#### `pub const fn limit(&self) -> u64`

The read’s limit, in bytes.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TooLarge"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#81)

### `impl Debug for TooLarge`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#81)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-TooLarge"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#94)

### `impl Display for TooLarge`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#95)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-TooLarge"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#100)

### `impl Error for TooLarge`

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
