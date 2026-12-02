> Laravel Rust 0.1.4 · `laravel::model::MorphQuery` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.MorphQuery.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#582)

[laravel](../index.md)::[model](index.md)

# Struct MorphQuery 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#582)

``` rust
pub struct MorphQuery<K>where
    K: MorphField,{ /* private fields */ }
```

The query that a `#[morph_to]` relation method returns, such as `comment.commentable()`.

Call [`first`](#method.first "method laravel::model::MorphQuery::first") to read the model that the relation refers to.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MorphQuery%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#587)

### impl\<K\> [MorphQuery](struct.MorphQuery.md)\<K\>

where K: MorphField,

<a id="method.first"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#604)

#### `pub fn first( self, ) -> impl Future<Output = Result<Option<<K as MorphField>::Enum>, Error>> + Send`

Returns the model the relation refers to, or `None` when the row no longer exists or the relation’s columns are NULL.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-MorphQuery%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1207)

### impl\<K\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [MorphQuery](struct.MorphQuery.md)\<K\>

where K: MorphField,

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1208)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
