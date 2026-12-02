> Laravel Rust 0.1.4 · `laravel::feature::AnyFlag` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/struct.AnyFlag.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#46)

[laravel](../index.md)::[feature](index.md)

# Struct AnyFlag 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#46)

``` rust
pub struct AnyFlag(/* private fields */);
```

A flag found by its stored name while the application runs.

Use it for admin pages and APIs that receive a flag’s name. Every method that takes a `#[flag]` also takes an `AnyFlag`:

``` rust
use laravel::OrAbort;
use laravel::feature::{self, HasFeatures};

let flag = feature::find(name).or_abort(404)?;

match value {
    Some(value) => user.features().activate_with(flag, value).await?,
    None => user.features().deactivate(flag).await?,
}
```

With an `AnyFlag`, `value` returns the flag’s JSON, which is `false` when the flag is inactive, and `activate_with` takes JSON that must fit the flag’s value type. The compiler checks these rules for a `#[flag]`. For an `AnyFlag`, the method checks them when it runs and returns an error if one fails:

- JSON that doesn’t fit the value type returns a `422` error that names the flag, and the store keeps nothing.
- A flag of another scope type, such as a team flag on `user.features()`, returns a `500` error.
- `activate` on a rich flag, or `activate_with` on a `bool` flag, returns a `500` error.

An external flag, which a [store](trait.FeatureStore.md#method.defined_for "method laravel::feature::FeatureStore::defined_for") defines and [`Features::find`](struct.Features.md#method.find "method laravel::feature::Features::find") returns, has no function or value type. Its value is whatever JSON the store holds, or `false` when the store holds none, and both `activate` and `activate_with` store a value for it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-AnyFlag"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#54)

### `impl AnyFlag`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#57)

#### `pub fn name(&self) -> &str`

The stored name, such as `purchase-button`.

<a id="method.is_external"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#70)

#### `pub const fn is_external(&self) -> bool`

Whether a store defines the flag, instead of a `#[flag]` in the application’s code.

<a id="method.is_rich"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#79)

#### `pub const fn is_rich(&self) -> bool`

Whether the flag has a rich value, `Option<T>`, which `activate_with` stores.

A flag that isn’t rich is a `bool`, which `activate` stores. An external flag isn’t rich, and takes either method.

<a id="method.is_for"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#102)

#### `pub fn is_for<S>(&self) -> bool`

where S: [HasFeatures](trait.HasFeatures.md),

Whether the flag is checked for the scope type `S`, such as `User`.

Application-wide flags are for [`Global`](struct.Global.md "struct laravel::feature::Global"). An external flag is for every scope type, because its store found it for a scope.

``` rust
use laravel::feature;

let user_flags: Vec<String> = feature::defined()
    .filter(|flag| flag.is_for::<User>())
    .map(|flag| flag.name().to_owned())
    .collect();
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-AnyFlag"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#45)

### `impl Clone for AnyFlag`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#45)

#### `fn clone(&self) -> AnyFlag`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-AnyFlag"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#123)

### `impl Debug for AnyFlag`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#124)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
