> Laravel Rust 0.1.4 · `laravel::rate_limit::Quota` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/rate_limit/struct.Quota.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#109)

[laravel](../index.md)::[rate_limit](index.md)

# Struct Quota 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#109)

``` rust
pub struct Quota { /* private fields */ }
```

What’s left of a [`Limit`](struct.Limit.md "struct laravel::rate_limit::Limit") after an attempt within it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Quota"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#114)

### `impl Quota`

<a id="method.limit"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#117)

#### `pub const fn limit(&self) -> u32`

The number of attempts the limit allows.

<a id="method.remaining"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#123)

#### `pub const fn remaining(&self) -> u32`

The number of attempts left now.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Quota"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

### `impl Clone for Quota`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

#### `fn clone(&self) -> Quota`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Quota"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

### `impl Copy for Quota`

<a id="impl-Debug-for-Quota"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

### `impl Debug for Quota`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Quota"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

### `impl Eq for Quota`

<a id="impl-PartialEq-for-Quota"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

### `impl PartialEq for Quota`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

#### `fn eq(&self, other: &Quota) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Quota"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#108)

### `impl StructuralPartialEq for Quota`
