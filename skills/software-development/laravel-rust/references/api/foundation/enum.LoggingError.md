> Laravel Rust 0.1.4 · `laravel::foundation::LoggingError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/enum.LoggingError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#127)

[laravel](../index.md)::[foundation](index.md)

# Enum LoggingError 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#127)

``` rust
#[non_exhaustive]pub enum LoggingError {
    Files {
        path: PathBuf,
        source: InitError,
    },
    AlreadyInstalled,
    OpenTelemetry(Box<dyn Error + Send + Sync>),
}
```

Why the logger couldn’t be installed.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Files"></a>

### Files

The `daily` channel’s directory can’t be written.

<a id="variant.Files.fields"></a>

#### Fields

<a id="variant.Files.field.path"></a>

[§](#variant.Files.field.path)`path: `[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)

The directory.

<a id="variant.Files.field.source"></a>

[§](#variant.Files.field.source)`source: `[<code>InitError</code>](https://docs.rs/tracing-appender/0.2.5/x86_64-unknown-linux-gnu/tracing_appender/rolling/builder/struct.InitError.html)

Why the directory can’t be written.

<a id="variant.AlreadyInstalled"></a>

### AlreadyInstalled

The process already has a `tracing` subscriber, such as one a test installed.

<a id="variant.OpenTelemetry"></a>

### OpenTelemetry([Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<dyn [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html)\>)

The OpenTelemetry exporter’s configuration is invalid, such as an endpoint that isn’t a URL.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-LoggingError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#125)

### `impl Debug for LoggingError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#125)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-LoggingError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#125)

### `impl Display for LoggingError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#125)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-LoggingError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#125)

### `impl Error for LoggingError`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#125)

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
