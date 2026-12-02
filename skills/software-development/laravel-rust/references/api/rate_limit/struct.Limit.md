> Laravel Rust 0.1.4 · `laravel::rate_limit::Limit` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/rate_limit/struct.Limit.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#25)

[laravel](../index.md)::[rate_limit](index.md)

# Struct Limit 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#25)

``` rust
pub struct Limit { /* private fields */ }
```

A number of attempts allowed within a span of time, such as 60 a minute.

``` rust
use laravel::rate_limit::Limit;
use laravel::time::ToSpan;

const LOGIN: Limit = Limit::per_minute(5);

let exports = Limit::per(100, 5.minutes());
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Limit"></a>



### `impl Limit`

<a id="method.per_second"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#38)

#### `pub const fn per_second(max: u32) -> Limit`

`max` attempts a second.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `max` is zero.

<a id="method.per_minute"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#49)

#### `pub const fn per_minute(max: u32) -> Limit`

`max` attempts a minute.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when `max` is zero.

<a id="method.per_hour"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#60)

#### `pub const fn per_hour(max: u32) -> Limit`

`max` attempts an hour.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when `max` is zero.

<a id="method.per_day"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#71)

#### `pub const fn per_day(max: u32) -> Limit`

`max` attempts a day.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when `max` is zero.

<a id="method.per"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#82)

#### `pub fn per(max: u32, span: impl Into<ZonedDateTimeArithmetic>) -> Limit`

`max` attempts within a span, such as `5.minutes()`.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when `max` is zero, or the span is shorter than a millisecond.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Limit"></a>



### `impl Clone for Limit`

<a id="method.clone"></a>



#### `fn clone(&self) -> Limit`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Limit"></a>



### `impl Copy for Limit`

<a id="impl-Debug-for-Limit"></a>



### `impl Debug for Limit`

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Limit"></a>



### `impl Eq for Limit`

<a id="impl-Hash-for-Limit"></a>



### `impl Hash for Limit`

<a id="method.hash"></a>



#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Limit"></a>



### `impl PartialEq for Limit`

<a id="method.eq"></a>



#### `fn eq(&self, other: &Limit) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Limit"></a>



### `impl StructuralPartialEq for Limit`
