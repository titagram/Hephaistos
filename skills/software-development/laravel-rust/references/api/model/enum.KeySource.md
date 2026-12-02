> Laravel Rust 0.1.4 · `laravel::model::KeySource` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/enum.KeySource.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#281)

[laravel](../index.md)::[model](index.md)

# Enum KeySource 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#281)

``` rust
pub enum KeySource<K> {
    Database,
    Generated(K),
    Input,
}
```

Where `create` gets a new row’s key.

<a id="variants"></a>

## Variants

<a id="variant.Database"></a>

### Database

The database assigns the key, such as an auto-incrementing integer.

<a id="variant.Generated"></a>

### Generated(K)

The application generates the key, such as a new UUID.

<a id="variant.Input"></a>

### Input

The create must set the key.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-KeySource%3CK%3E"></a>



### impl\<K\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [KeySource](enum.KeySource.md)\<K\>

where K: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>



#### `fn clone(&self) -> KeySource<K>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-KeySource%3CK%3E"></a>



### impl\<K\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [KeySource](enum.KeySource.md)\<K\>

where K: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-KeySource%3CK%3E"></a>



### impl\<K\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [KeySource](enum.KeySource.md)\<K\>

where K: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-PartialEq-for-KeySource%3CK%3E"></a>



### impl\<K\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [KeySource](enum.KeySource.md)\<K\>

where K: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>



#### `fn eq(&self, other: &KeySource<K>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-KeySource%3CK%3E"></a>



### impl\<K\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [KeySource](enum.KeySource.md)\<K\>

where K: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),
