> Laravel Rust 0.1.4 · `laravel::http::client::Backoff` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.Backoff.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#26)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct Backoff 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#26)

``` rust
pub struct Backoff { /* private fields */ }
```

How long a request waits between its attempts.

A span such as `100.milliseconds()` converts into a backoff that waits the same time after each attempt. [`exponential`](#method.exponential "associated function laravel::http::client::Backoff::exponential") makes a backoff whose wait doubles after each attempt.

``` rust
use laravel::http::client::Backoff;
use laravel::time::ToSpan;

let fixed = Backoff::from(100.milliseconds());

// Waits 100ms, then 200ms, then 400ms...
let growing = Backoff::exponential(100.milliseconds());
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#31)

### `impl Backoff`

<a id="method.exponential"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#33)

#### `pub fn exponential(base: impl Into<ZonedDateTimeArithmetic>) -> Backoff`

Wait `base` after the first attempt, then double the wait after each one.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

### `impl Clone for Backoff`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

#### `fn clone(&self) -> Backoff`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

### `impl Copy for Backoff`

<a id="impl-Debug-for-Backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

### `impl Debug for Backoff`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

### `impl Eq for Backoff`

<a id="impl-From%3CT%3E-for-Backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#51)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for [Backoff](struct.Backoff.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[ZonedDateTimeArithmetic](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTimeArithmetic.html)\>,

The same wait after every attempt.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#52)

#### `fn from(base: T) -> Backoff`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

### `impl PartialEq for Backoff`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

#### `fn eq(&self, other: &Backoff) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/retry.rs#25)

### `impl StructuralPartialEq for Backoff`
