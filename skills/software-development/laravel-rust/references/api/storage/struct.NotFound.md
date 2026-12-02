> Laravel Rust 0.1.4 · `laravel::storage::NotFound` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.NotFound.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#22)

[laravel](../index.md)::[storage](index.md)

# Struct NotFound 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#22)

``` rust
pub struct NotFound { /* private fields */ }
```

The error for a file that doesn’t exist on its disk. When a handler returns it, it is reported as a server error, because a file that the application expects is usually one it stored itself.

Match it with `error.is::<NotFound>()` to handle a missing file, such as by returning a `404` for a file that the request named. Read the path with [`path`](#method.path "method laravel::storage::NotFound::path").

``` rust
use laravel::storage::{self, NotFound};

let settings = match storage::get("settings.json").await {
    Err(error) if error.is::<NotFound>() => None,
    read => Some(read?),
};
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-NotFound"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#26)

### `impl NotFound`

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#29)

#### `pub fn path(&self) -> &str`

The file’s path on its disk.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-NotFound"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#21)

### `impl Debug for NotFound`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#21)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-NotFound"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#34)

### `impl Display for NotFound`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#35)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-NotFound"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/error.rs#40)

### `impl Error for NotFound`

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
