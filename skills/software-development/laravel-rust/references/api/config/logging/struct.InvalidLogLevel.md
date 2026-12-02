> Laravel Rust 0.1.4 · `laravel::config::logging::InvalidLogLevel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/logging/struct.InvalidLogLevel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#211)

[laravel](../../index.md)::[config](../index.md)::[logging](index.md)

# Struct InvalidLogLevel 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#211)

``` rust
pub struct InvalidLogLevel(/* private fields */);
```

The error for a log level that isn’t a level, or a filter that doesn’t parse.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-InvalidLogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

### `impl Clone for InvalidLogLevel`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

#### `fn clone(&self) -> InvalidLogLevel`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-InvalidLogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

### `impl Debug for InvalidLogLevel`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-InvalidLogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

### `impl Display for InvalidLogLevel`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-InvalidLogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

### `impl Eq for InvalidLogLevel`

<a id="impl-Error-for-InvalidLogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

### `impl Error for InvalidLogLevel`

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

<a id="impl-PartialEq-for-InvalidLogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

### `impl PartialEq for InvalidLogLevel`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

#### `fn eq(&self, other: &InvalidLogLevel) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-InvalidLogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#209)

### `impl StructuralPartialEq for InvalidLogLevel`
