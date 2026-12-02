> Laravel Rust 0.1.4 · `laravel::rate_limit::TooManyAttempts` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/rate_limit/struct.TooManyAttempts.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#135)

[laravel](../index.md)::[rate_limit](index.md)

# Struct TooManyAttempts 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#135)

``` rust
pub struct TooManyAttempts { /* private fields */ }
```

The error for an attempt over a [`Limit`](struct.Limit.md "struct laravel::rate_limit::Limit"). It responds with a `429 Too Many Requests` and the `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` headers. `Retry-After` is the number of seconds until the next attempt is allowed, and `X-RateLimit-Reset` is that time as a Unix timestamp.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TooManyAttempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#140)

### `impl TooManyAttempts`

<a id="method.limit"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#143)

#### `pub const fn limit(&self) -> u32`

The number of attempts the limit allows.

<a id="method.retry_after"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#149)

#### `pub fn retry_after(&self) -> ExactDuration`

How long until the limit allows the next attempt.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TooManyAttempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

### `impl Clone for TooManyAttempts`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

#### `fn clone(&self) -> TooManyAttempts`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TooManyAttempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

### `impl Debug for TooManyAttempts`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-TooManyAttempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

### `impl Display for TooManyAttempts`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-TooManyAttempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

### `impl Eq for TooManyAttempts`

<a id="impl-Error-for-TooManyAttempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

### `impl Error for TooManyAttempts`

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

<a id="impl-PartialEq-for-TooManyAttempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

### `impl PartialEq for TooManyAttempts`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

#### `fn eq(&self, other: &TooManyAttempts) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-TooManyAttempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#132)

### `impl StructuralPartialEq for TooManyAttempts`
