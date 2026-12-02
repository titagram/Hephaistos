> Laravel Rust 0.1.4 · `laravel::config::cache::FailoverStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cache/struct.FailoverStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#194)

[laravel](../../index.md)::[config](../index.md)::[cache](index.md)

# Struct FailoverStore 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#194)

``` rust
pub struct FailoverStore {
    pub stores: Vec<String>,
}
```

A store that uses other stores in order, with the `failover` driver.

[`StoreConfig::failover`](enum.StoreConfig.md#method.failover "associated function laravel::config::cache::StoreConfig::failover") describes how the store chooses between them.

<a id="fields"></a>

## Fields

<a id="structfield.stores"></a>

[§](#structfield.stores)`stores: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The names of the stores to use, first to last.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FailoverStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#193)

### `impl Clone for FailoverStore`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#193)

#### `fn clone(&self) -> FailoverStore`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FailoverStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#193)

### `impl Debug for FailoverStore`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#193)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-FailoverStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#193)

### `impl Eq for FailoverStore`

<a id="impl-PartialEq-for-FailoverStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#193)

### `impl PartialEq for FailoverStore`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#193)

#### `fn eq(&self, other: &FailoverStore) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-FailoverStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#193)

### `impl StructuralPartialEq for FailoverStore`
