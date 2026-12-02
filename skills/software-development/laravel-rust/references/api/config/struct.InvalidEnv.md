> Laravel Rust 0.1.4 · `laravel::config::InvalidEnv` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/struct.InvalidEnv.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#297)

[laravel](../index.md)::[config](index.md)

# Struct InvalidEnv 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#297)

``` rust
pub struct InvalidEnv { /* private fields */ }
```

The error that [`Env::validate`](struct.Env.md#method.validate "method laravel::config::Env::validate") returns.

`InvalidEnv` lists every variable that was invalid or required but missing, and any problem reading `.env`. Its `Display` output shows one problem per line.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-InvalidEnv"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#296)

### `impl Clone for InvalidEnv`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#296)

#### `fn clone(&self) -> InvalidEnv`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-InvalidEnv"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#296)

### `impl Debug for InvalidEnv`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#296)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-InvalidEnv"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#301)

### `impl Display for InvalidEnv`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#302)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-InvalidEnv"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#296)

### `impl Eq for InvalidEnv`

<a id="impl-Error-for-InvalidEnv"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#313)

### `impl Error for InvalidEnv`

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

<a id="impl-From%3CInvalidEnv%3E-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1359)

### `impl From<InvalidEnv> for StartupError`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

#### `fn from(source: InvalidEnv) -> Self`

Converts to this type from the input type.

<a id="impl-PartialEq-for-InvalidEnv"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#296)

### `impl PartialEq for InvalidEnv`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#296)

#### `fn eq(&self, other: &InvalidEnv) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-InvalidEnv"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#296)

### `impl StructuralPartialEq for InvalidEnv`
