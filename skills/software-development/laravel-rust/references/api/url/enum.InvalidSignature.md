> Laravel Rust 0.1.4 · `laravel::url::InvalidSignature` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/enum.InvalidSignature.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#264)

[laravel](../index.md)::[url](index.md)

# Enum InvalidSignature 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#264)

``` rust
#[non_exhaustive]pub enum InvalidSignature {
    Incorrect,
    Expired,
}
```

Why a request’s signature isn’t valid. Both variants respond with `403 Forbidden`.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Incorrect"></a>

### Incorrect

The signature is missing, or it doesn’t match the URL because the URL was changed or never signed.

<a id="variant.Expired"></a>

### Expired

The signature is correct, but the URL has expired.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-InvalidSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

### `impl Clone for InvalidSignature`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

#### `fn clone(&self) -> InvalidSignature`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-InvalidSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

### `impl Copy for InvalidSignature`

<a id="impl-Debug-for-InvalidSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

### `impl Debug for InvalidSignature`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-InvalidSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

### `impl Display for InvalidSignature`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-InvalidSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

### `impl Eq for InvalidSignature`

<a id="impl-Error-for-InvalidSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

### `impl Error for InvalidSignature`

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

<a id="impl-PartialEq-for-InvalidSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

### `impl PartialEq for InvalidSignature`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

#### `fn eq(&self, other: &InvalidSignature) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-InvalidSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#262)

### `impl StructuralPartialEq for InvalidSignature`
