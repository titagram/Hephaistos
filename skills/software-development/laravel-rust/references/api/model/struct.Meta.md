> Laravel Rust 0.1.4 · `laravel::model::Meta` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Meta.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#155)

[laravel](../index.md)::[model](index.md)

# Struct Meta 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#155)

``` rust
pub struct Meta<M>where
    M: Model,{
    pub name: &'static str,
    pub table: &'static str,
    pub morph: &'static str,
    pub connection: Option<&'static str>,
    pub key: Column<M, <M as Model>::Key>,
    pub route_key: &'static str,
    pub columns: &'static [Field<M>],
    pub created_at: Option<Stamp<M>>,
    pub updated_at: Option<Stamp<M>>,
    pub keep_ciphertexts: fn(&mut M, &M),
}
```

What a query needs to know about a [`Model`](trait.Model.md "trait laravel::model::Model").

<a id="fields"></a>

## Fields

<a id="structfield.name"></a>

[§](#structfield.name)`name: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The struct’s name, which error messages use.

<a id="structfield.table"></a>

[§](#structfield.table)`table: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The name of the model’s table.

<a id="structfield.morph"></a>

[§](#structfield.morph)`morph: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The name that a polymorphic relation’s type column stores for the model, such as `post`.

The name defaults to the struct’s name in snake case. `#[model(morph = "..")]` sets a different one.

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<&'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)`>`

The connection the model’s queries run on, or `None` for the default connection.

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>Column</code>](struct.Column.md)`<M, <M as `[<code>Model</code>](trait.Model.md)`>::`[<code>Key</code>](trait.Model.md#associatedtype.Key)`>`

The model’s key column.

<a id="structfield.route_key"></a>

[§](#structfield.route_key)`route_key: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The column that route model binding finds the model by.

<a id="structfield.columns"></a>

[§](#structfield.columns)`columns: &'static [`[<code>Field</code>](struct.Field.md)`<M>]`

Every column of the model, in field order.

<a id="structfield.created_at"></a>

[§](#structfield.created_at)`created_at: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Stamp</code>](struct.Stamp.md)`<M>>`

The column that holds when the row was created, if the model has one.

<a id="structfield.updated_at"></a>

[§](#structfield.updated_at)`updated_at: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Stamp</code>](struct.Stamp.md)`<M>>`

The column that holds when the row last changed, if the model has one.

<a id="structfield.keep_ciphertexts"></a>

[§](#structfield.keep_ciphertexts)`keep_ciphertexts: `[<code>fn</code>](https://doc.rust-lang.org/nightly/std/primitive.fn.html)`(`[<code>&amp;mut M</code>](https://doc.rust-lang.org/nightly/std/primitive.reference.html)`, `[<code>&amp;M</code>](https://doc.rust-lang.org/nightly/std/primitive.reference.html)`)`

Restores the previous ciphertext of each [`Encrypted`](../crypt/struct.Encrypted.md "struct laravel::crypt::Encrypted") column whose update set the same value it already encrypted.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Meta%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#218)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Meta](struct.Meta.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#219)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
