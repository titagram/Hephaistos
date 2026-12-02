> Laravel Rust 0.1.4 · `laravel::feature::Global` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/struct.Global.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#544)

[laravel](../index.md)::[feature](index.md)

# Struct Global 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#544)

``` rust
pub struct Global;
```

The scope of application-wide features, whose function takes no scope.

For example, `fn maintenance_banner() -> bool` is an application-wide feature. The free functions, such as [`active`](fn.active.md "fn laravel::feature::active"), check these features, so you name this type only to ask whether a flag is application-wide.

``` rust
use laravel::feature::{self, Global, flag};

#[flag]
fn maintenance_banner() -> bool {
    false
}

let application_wide: Vec<String> = feature::defined()
    .filter(|flag| flag.is_for::<Global>())
    .map(|flag| flag.name().to_owned())
    .collect();
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Global"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

### `impl Clone for Global`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

#### `fn clone(&self) -> Global`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Global"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

### `impl Copy for Global`

<a id="impl-Debug-for-Global"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

### `impl Debug for Global`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Global"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

### `impl Eq for Global`

<a id="impl-HasFeatures-for-Global"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#546)

### `impl HasFeatures for Global`

<a id="method.feature_key"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#547)

#### `fn feature_key(&self) -> ScopeKey`

The key the store keeps this scope’s values under. [Read more](trait.HasFeatures.md#tymethod.feature_key)

<a id="method.features"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#473)

#### `fn features(&self) -> Features<'_, Self>`

Check and change features for this scope. [Read more](trait.HasFeatures.md#method.features)

<a id="impl-PartialEq-for-Global"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

### `impl PartialEq for Global`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

#### `fn eq(&self, other: &Global) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Global"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#543)

### `impl StructuralPartialEq for Global`
