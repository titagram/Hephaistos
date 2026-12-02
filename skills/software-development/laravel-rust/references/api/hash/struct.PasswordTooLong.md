> Laravel Rust 0.1.4 · `laravel::hash::PasswordTooLong` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/hash/struct.PasswordTooLong.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#174)

[laravel](../index.md)::[hash](index.md)

# Struct PasswordTooLong 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#174)

``` rust
pub struct PasswordTooLong;
```

The error for a password longer than [`MAX_PASSWORD_BYTES`](constant.MAX_PASSWORD_BYTES.md "constant laravel::hash::MAX_PASSWORD_BYTES"), which [`make`](fn.make.md "fn laravel::hash::make") refuses to hash.

Declare form fields as [`Password`](struct.Password.md "struct laravel::hash::Password"), so that a password this long fails validation instead.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-PasswordTooLong"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

### `impl Clone for PasswordTooLong`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

#### `fn clone(&self) -> PasswordTooLong`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-PasswordTooLong"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

### `impl Copy for PasswordTooLong`

<a id="impl-Debug-for-PasswordTooLong"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

### `impl Debug for PasswordTooLong`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-PasswordTooLong"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

### `impl Display for PasswordTooLong`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-PasswordTooLong"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

### `impl Eq for PasswordTooLong`

<a id="impl-Error-for-PasswordTooLong"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

### `impl Error for PasswordTooLong`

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

<a id="impl-PartialEq-for-PasswordTooLong"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

### `impl PartialEq for PasswordTooLong`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

#### `fn eq(&self, other: &PasswordTooLong) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-PasswordTooLong"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#172)

### `impl StructuralPartialEq for PasswordTooLong`
