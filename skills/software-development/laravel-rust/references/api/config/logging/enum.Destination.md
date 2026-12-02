> Laravel Rust 0.1.4 · `laravel::config::logging::Destination` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/logging/enum.Destination.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#256)

[laravel](../../index.md)::[config](../index.md)::[logging](index.md)

# Enum Destination 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#256)

``` rust
pub enum Destination {
    Stderr,
    Stdout,
    Daily,
    LaravelCloudSocket,
}
```

Where a channel writes.

<a id="variants"></a>

## Variants

<a id="variant.Stderr"></a>

### Stderr

Writes to standard error, where process managers and containers collect logs.

<a id="variant.Stdout"></a>

### Stdout

Writes to standard output.

<a id="variant.Daily"></a>

### Daily

Writes one file per day in [`Logging::path`](struct.Logging.md#structfield.path "field laravel::config::logging::Logging::path"), and keeps [`Logging::days`](struct.Logging.md#structfield.days "field laravel::config::logging::Logging::days") of them.

<a id="variant.LaravelCloudSocket"></a>

### LaravelCloudSocket

Writes to [Laravel Cloud](https://cloud.laravel.com)’s socket, which the [`cloud`](../cloud/struct.Cloud.md "struct laravel::config::cloud::Cloud") section names, for Laravel Cloud’s Logs page.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Destination"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#268)

### `impl Destination`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#271)

#### `pub const fn name(self) -> &'static str`

Returns the destination’s name, as `LOG_CHANNEL` lists it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Destination"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

### `impl Clone for Destination`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

#### `fn clone(&self) -> Destination`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Destination"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

### `impl Copy for Destination`

<a id="impl-Debug-for-Destination"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

### `impl Debug for Destination`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Destination"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

### `impl Eq for Destination`

<a id="impl-PartialEq-for-Destination"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

### `impl PartialEq for Destination`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

#### `fn eq(&self, other: &Destination) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Destination"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#255)

### `impl StructuralPartialEq for Destination`
