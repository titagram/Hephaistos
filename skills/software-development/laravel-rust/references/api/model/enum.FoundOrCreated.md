> Laravel Rust 0.1.4 · `laravel::model::FoundOrCreated` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/enum.FoundOrCreated.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#660)

[laravel](../index.md)::[model](index.md)

# Enum FoundOrCreated 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#660)

``` rust
pub enum FoundOrCreated<M> {
    Found(M),
    Created(M),
}
```

The model that a [`FindOrCreate`](struct.FindOrCreate.md "struct laravel::model::FindOrCreate") returns, with whether its row already existed or the call inserted it.

<a id="variants"></a>

## Variants

<a id="variant.Found"></a>

### Found(M)

The row already existed. If the call was `update_or_create`, it updated the row.

<a id="variant.Created"></a>

### Created(M)

The call inserted the row.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-FoundOrCreated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#667)

### impl\<M\> [FoundOrCreated](enum.FoundOrCreated.md)\<M\>

<a id="method.was_created"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#670)

#### `pub const fn was_created(&self) -> bool`

Returns whether the call inserted the row.

<a id="method.model"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#676)

#### `pub const fn model(&self) -> &M`

Returns a reference to the model.

<a id="method.into_model"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#684)

#### `pub fn into_model(self) -> M`

Returns the model, discarding whether the call inserted it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FoundOrCreated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#659)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [FoundOrCreated](enum.FoundOrCreated.md)\<M\>

where M: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#659)

#### `fn clone(&self) -> FoundOrCreated<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FoundOrCreated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#659)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [FoundOrCreated](enum.FoundOrCreated.md)\<M\>

where M: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#659)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-FoundOrCreated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#659)

### impl\<M\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [FoundOrCreated](enum.FoundOrCreated.md)\<M\>

where M: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-PartialEq-for-FoundOrCreated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#659)

### impl\<M\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [FoundOrCreated](enum.FoundOrCreated.md)\<M\>

where M: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#659)

#### `fn eq(&self, other: &FoundOrCreated<M>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-FoundOrCreated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#659)

### impl\<M\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [FoundOrCreated](enum.FoundOrCreated.md)\<M\>

where M: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),
