> Laravel Rust 0.1.4 · `laravel::numeric::ParseDecimalError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/numeric/struct.ParseDecimalError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#42)

[laravel](../index.md)::[numeric](index.md)

# Struct ParseDecimalError 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#42)

``` rust
pub struct ParseDecimalError { /* private fields */ }
```

An error returned when parsing or converting a [`Decimal`](struct.Decimal.md "struct laravel::numeric::Decimal") fails.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ParseDecimalError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

### `impl Clone for ParseDecimalError`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

#### `fn clone(&self) -> ParseDecimalError`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ParseDecimalError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

### `impl Debug for ParseDecimalError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ParseDecimalError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

### `impl Display for ParseDecimalError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-ParseDecimalError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

### `impl Eq for ParseDecimalError`

<a id="impl-Error-for-ParseDecimalError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

### `impl Error for ParseDecimalError`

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

<a id="impl-PartialEq-for-ParseDecimalError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

### `impl PartialEq for ParseDecimalError`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

#### `fn eq(&self, other: &ParseDecimalError) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ParseDecimalError"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#40)

### `impl StructuralPartialEq for ParseDecimalError`
