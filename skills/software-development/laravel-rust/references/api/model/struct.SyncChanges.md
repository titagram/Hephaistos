> Laravel Rust 0.1.4 · `laravel::model::SyncChanges` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.SyncChanges.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#70)

[laravel](../index.md)::[model](index.md)

# Struct SyncChanges 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#70)

``` rust
pub struct SyncChanges<K> {
    pub attached: Vec<K>,
    pub detached: Vec<K>,
    pub updated: Vec<K>,
}
```

The related keys that [`ManyToMany::sync`](struct.ManyToMany.md#method.sync "method laravel::model::ManyToMany::sync") and [`ManyToMany::toggle`](struct.ManyToMany.md#method.toggle "method laravel::model::ManyToMany::toggle") attached, detached, and updated.

<a id="fields"></a>

## Fields

<a id="structfield.attached"></a>

[§](#structfield.attached)`attached: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<K>`

The keys that gained a join row, in the order the call gave them.

<a id="structfield.detached"></a>

[§](#structfield.detached)`detached: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<K>`

The keys that lost their join row.

<a id="structfield.updated"></a>

[§](#structfield.updated)`updated: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<K>`

The keys whose existing join row `sync` gave new values, from pairs of related models and values.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SyncChanges%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

### impl\<K\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [SyncChanges](struct.SyncChanges.md)\<K\>

where K: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

#### `fn clone(&self) -> SyncChanges<K>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SyncChanges%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

### impl\<K\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [SyncChanges](struct.SyncChanges.md)\<K\>

where K: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SyncChanges%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

### impl\<K\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [SyncChanges](struct.SyncChanges.md)\<K\>

where K: [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html),

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

#### `fn default() -> SyncChanges<K>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-SyncChanges%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

### impl\<K\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [SyncChanges](struct.SyncChanges.md)\<K\>

where K: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-PartialEq-for-SyncChanges%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

### impl\<K\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [SyncChanges](struct.SyncChanges.md)\<K\>

where K: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

#### `fn eq(&self, other: &SyncChanges<K>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-SyncChanges%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#69)

### impl\<K\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [SyncChanges](struct.SyncChanges.md)\<K\>

where K: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),
