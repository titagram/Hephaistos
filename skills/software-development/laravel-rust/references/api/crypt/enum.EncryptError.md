> Laravel Rust 0.1.4 · `laravel::crypt::EncryptError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/enum.EncryptError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#560)

[laravel](../index.md)::[crypt](index.md)

# Enum EncryptError 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#560)

``` rust
#[non_exhaustive]pub enum EncryptError {
    Serialize(Error),
    Random(Error),
}
```

A value couldn’t be encrypted.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Serialize"></a>

### Serialize([Error](https://docs.rs/serde_json/1.0.151/x86_64-unknown-linux-gnu/serde_json/error/struct.Error.html))

The value couldn’t be serialized as JSON.

<a id="variant.Random"></a>

### Random([Error](https://docs.rs/getrandom/0.3.4/x86_64-unknown-linux-gnu/getrandom/error/struct.Error.html))

The operating system couldn’t provide random bytes for the IV.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-EncryptError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#558)

### `impl Debug for EncryptError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#558)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-EncryptError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#558)

### `impl Display for EncryptError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#558)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-EncryptError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#558)

### `impl Error for EncryptError`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#558)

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

<a id="impl-From%3CError%3E-for-EncryptError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#563)

### `impl From<Error> for EncryptError`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#558)

#### `fn from(source: Error) -> EncryptError`

Converts to this type from the input type.
