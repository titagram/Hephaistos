> Laravel Rust 0.1.4 · `laravel::model::Joined` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Joined.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#136)

[laravel](../index.md)::[model](index.md)

# Struct Joined 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#136)

``` rust
pub struct Joined<N, J> {
    pub model: N,
    pub join: J,
}
```

A related model with the join table row that links it to its parent, as a `BelongsToMany<Role, Membership>` holds them.

The value derefs to the model, and the `join` field holds the row. It serializes as the model’s fields, with the row under `join`.

When the join table links a model to the parent twice, the model appears twice, each time with its own row. The relation’s writes that take the model, such as `detach` and `update_join_row`, change both rows, because they find rows by the model’s key.

``` rust
let role: &Joined<Role, Membership> = &user.roles[0];
let name: &str = &role.name;
let expires_at = role.join.expires_at;

let Joined { model: role, join } = role.clone();
```

<a id="fields"></a>

## Fields

<a id="structfield.model"></a>

[§](#structfield.model)`model: N`

The related model.

<a id="structfield.join"></a>

[§](#structfield.join)`join: J`

The row of the join table.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

### impl\<N, J\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Joined](struct.Joined.md)\<N, J\>

where N: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), J: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

#### `fn clone(&self) -> Joined<N, J>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

### impl\<N, J\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Joined](struct.Joined.md)\<N, J\>

where N: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html), J: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#144)

### impl\<N, J\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Joined](struct.Joined.md)\<N, J\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#145)

#### `type Target = N`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#147)

#### `fn deref(&self) -> &N`

Dereferences the value.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

### impl\<'de, N, J\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Joined](struct.Joined.md)\<N, J\>

where N: [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\>, J: [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\>,

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<Joined<N, J>, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#721)

### impl\<N, J, V\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for [Joined](struct.Joined.md)\<N, J\>

where N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md),

A related model that a query loaded with its join row.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#727)

### impl\<N, J, V\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for &[Joined](struct.Joined.md)\<N, J\>

where N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md),

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#163)

### impl\<'a, N, J\> [Notifiables](../notification/trait.Notifiables.md)\<'a, N\> for &'a [Joined](struct.Joined.md)\<N, J\>

Converts a joined model into notifiables through the related model.

<a id="method.into_notifiables"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#164)

#### `fn into_notifiables(self) -> Vec<&'a N>`

The notifiables, in order.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

### impl\<N, J\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Joined](struct.Joined.md)\<N, J\>

where N: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html), J: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

#### `fn eq(&self, other: &Joined<N, J>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#153)

### impl\<'a, N, J\> [Recipients](../mail/trait.Recipients.md) for &'a [Joined](struct.Joined.md)\<N, J\>

where [&amp;'a N](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](../mail/struct.Address.md)\>,

Converts a joined model into mail recipients through the model’s own `Address` conversion.

<a id="method.into_addresses"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#157)

#### `fn into_addresses(self) -> Vec<Address>`

Returns the recipients’ addresses.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

### impl\<N, J\> [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) for [Joined](struct.Joined.md)\<N, J\>

where N: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html), J: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#135)

### impl\<N, J\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [Joined](struct.Joined.md)\<N, J\>

where N: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html), J: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),
