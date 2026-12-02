> Laravel Rust 0.1.4 · `laravel::model::Replica` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Replica.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#577)

[laravel](../index.md)::[model](index.md)

# Struct Replica 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#577)

``` rust
pub struct Replica<'a, M>where
    M: Model,{ /* private fields */ }
```

The columns of a model to copy into a new row, which the model’s `replicate` returns.

A replica holds every column except the key and the timestamps, which the create sets as it does for any row. Use it to fill a create, as in `create!(Post { title: "Copy", ..post.replicate() })`, where the fields you name replace the copied values. The new model holds none of the relations that the original loaded.

``` rust
use laravel::model::create;

let copy = create!(Post {
    title: "Copy",
    ..post.replicate().except([Post::views])
})
.await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#582)

### impl\<'a, M\> [Replica](struct.Replica.md)\<'a, M\>

where M: [Model](trait.Model.md),

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#594)

#### `pub fn except(self, columns: impl Columns<M>) -> Replica<'a, M>`

Leaves out `columns`, so the new row gets their database defaults, or NULL.

Pass columns of one type as an array, or columns of several types as a tuple.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#606)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Replica](struct.Replica.md)\<'\_, M\>

where M: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#607)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#600)

### impl\<M\> [Fill](trait.Fill.md)\<M\> for [Replica](struct.Replica.md)\<'\_, M\>

where M: [Model](trait.Model.md),
