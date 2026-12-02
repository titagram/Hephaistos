> Laravel Rust 0.1.4 · `laravel::time::Moment` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Moment.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#25)

[laravel](../index.md)::[time](index.md)

# Struct Moment 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#25)

``` rust
pub struct Moment(/* private fields */);
```

A point in time, given as a span from now or as the time itself, such as a queued job’s delay or a temporary URL’s expiration.

Spans such as `10.minutes()`, durations, timestamps, and `ZonedDateTime` values convert into a `Moment`. Calendar units count from [`laravel::now()`](../fn.now.md "fn laravel::now") in UTC. A span counts from when the framework uses it, such as when a job is pushed, and a negative span counts as zero.

``` rust
use laravel::time::ToSpan;

let url = laravel::url::temporary_signed_route(invoices::download, 30.minutes(), 1)?;
let url = laravel::url::temporary_signed_route(invoices::download, laravel::now().end_of_day()?, 1)?;
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

### `impl Clone for Moment`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

#### `fn clone(&self) -> Moment`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

### `impl Copy for Moment`

<a id="impl-Debug-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

### `impl Debug for Moment`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

### `impl Eq for Moment`

<a id="impl-From%3C%26ZonedDateTime%3E-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#94)

### `impl From<&ZonedDateTime> for Moment`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#95)

#### `fn from(time: &ZonedDateTime) -> Moment`

Converts to this type from the input type.

<a id="impl-From%3CDuration%3E-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#70)

### `impl From<Duration> for Moment`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#71)

#### `fn from(duration: Duration) -> Moment`

Converts to this type from the input type.

<a id="impl-From%3CExactDuration%3E-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#76)

### `impl From<ExactDuration> for Moment`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#77)

#### `fn from(duration: ExactDuration) -> Moment`

Converts to this type from the input type.

<a id="impl-From%3CSignedDuration%3E-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#64)

### `impl From<SignedDuration> for Moment`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#65)

#### `fn from(duration: SignedDuration) -> Moment`

Converts to this type from the input type.

<a id="impl-From%3CSpan%3E-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#58)

### `impl From<Span> for Moment`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#59)

#### `fn from(span: Span) -> Moment`

Converts to this type from the input type.

<a id="impl-From%3CTimestamp%3E-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#82)

### `impl From<Timestamp> for Moment`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#83)

#### `fn from(time: Timestamp) -> Moment`

Converts to this type from the input type.

<a id="impl-From%3CZonedDateTime%3E-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#88)

### `impl From<ZonedDateTime> for Moment`

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#89)

#### `fn from(time: ZonedDateTime) -> Moment`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

### `impl PartialEq for Moment`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

#### `fn eq(&self, other: &Moment) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#24)

### `impl StructuralPartialEq for Moment`
