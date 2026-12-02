> Laravel Rust 0.1.4 · `laravel::auth::InvalidVerificationLink` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.InvalidVerificationLink.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#38)

[laravel](../index.md)::[auth](index.md)

# Struct InvalidVerificationLink 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#38)

``` rust
pub struct InvalidVerificationLink;
```

The error for a verification link that was sent to another user, or to an address the logged-in user no longer has. [`EmailVerification::verify`](struct.EmailVerification.md#method.verify "method laravel::auth::EmailVerification::verify") fails with this error and a `403`.

You may render it to offer a new link, as you would for an [`InvalidSignature`](../url/enum.InvalidSignature.md "enum laravel::url::InvalidSignature"):

``` rust
use laravel::auth::InvalidVerificationLink;

laravel::Application::configure().with_errors(|errors, _| {
    errors.render(|_: &InvalidVerificationLink, _request, status| {
        Some((status, "This link isn't for your current email address. Please request a new one."))
    });
});
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-InvalidVerificationLink"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

### `impl Clone for InvalidVerificationLink`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-InvalidVerificationLink"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

### `impl Copy for InvalidVerificationLink`

<a id="impl-Debug-for-InvalidVerificationLink"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

### `impl Debug for InvalidVerificationLink`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-InvalidVerificationLink"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

### `impl Display for InvalidVerificationLink`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-InvalidVerificationLink"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

### `impl Eq for InvalidVerificationLink`

<a id="impl-Error-for-InvalidVerificationLink"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

### `impl Error for InvalidVerificationLink`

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

<a id="impl-PartialEq-for-InvalidVerificationLink"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

### `impl PartialEq for InvalidVerificationLink`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

#### `fn eq(&self, other: &Self) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-InvalidVerificationLink"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#36)

### `impl StructuralPartialEq for InvalidVerificationLink`
