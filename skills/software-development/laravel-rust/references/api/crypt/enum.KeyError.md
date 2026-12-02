> Laravel Rust 0.1.4 · `laravel::crypt::KeyError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/enum.KeyError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#522)

[laravel](../index.md)::[crypt](index.md)

# Enum KeyError 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#522)

``` rust
#[non_exhaustive]pub enum KeyError {
    Missing,
    InvalidEncoding,
    InvalidLength {
        cipher: Cipher,
        length: usize,
    },
    InvalidPreviousKey {
        cipher: Cipher,
        position: usize,
    },
    UnsupportedCipher(String),
}
```

The application key is missing or invalid.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Missing"></a>

### Missing

There’s no `APP_KEY`.

<a id="variant.InvalidEncoding"></a>

### InvalidEncoding

The key isn’t valid base64.

<a id="variant.InvalidLength"></a>

### InvalidLength

The key isn’t the cipher’s key size.

<a id="variant.InvalidLength.fields"></a>

#### Fields

<a id="variant.InvalidLength.field.cipher"></a>

[§](#variant.InvalidLength.field.cipher)`cipher: `[<code>Cipher</code>](enum.Cipher.md)

The cipher.

<a id="variant.InvalidLength.field.length"></a>

[§](#variant.InvalidLength.field.length)`length: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

The key’s length, in bytes.

<a id="variant.InvalidPreviousKey"></a>

### InvalidPreviousKey

A previous key isn’t valid base64, or isn’t the cipher’s key size.

<a id="variant.InvalidPreviousKey.fields"></a>

#### Fields

<a id="variant.InvalidPreviousKey.field.cipher"></a>

[§](#variant.InvalidPreviousKey.field.cipher)`cipher: `[<code>Cipher</code>](enum.Cipher.md)

The cipher.

<a id="variant.InvalidPreviousKey.field.position"></a>

[§](#variant.InvalidPreviousKey.field.position)`position: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

The key’s position in the list, counting from 1.

<a id="variant.UnsupportedCipher"></a>

### UnsupportedCipher([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The cipher isn’t supported.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-KeyError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

### `impl Clone for KeyError`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

#### `fn clone(&self) -> KeyError`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-KeyError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

### `impl Debug for KeyError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-KeyError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

### `impl Display for KeyError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-KeyError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

### `impl Eq for KeyError`

<a id="impl-Error-for-KeyError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

### `impl Error for KeyError`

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

<a id="impl-PartialEq-for-KeyError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

### `impl PartialEq for KeyError`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

#### `fn eq(&self, other: &KeyError) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-KeyError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#520)

### `impl StructuralPartialEq for KeyError`
