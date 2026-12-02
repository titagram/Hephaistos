> Laravel Rust 0.1.4 · `laravel::db::schema::ForeignColumns` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.ForeignColumns.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1302)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct ForeignColumns 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1302)

``` rust
pub struct ForeignColumns<'b> { /* private fields */ }
```

The columns of a foreign key that [`Blueprint::foreign`](struct.Blueprint.md#method.foreign "method laravel::db::schema::Blueprint::foreign") starts. Call [`references`](#method.references "method laravel::db::schema::ForeignColumns::references") to name the table and columns they reference.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1307)

### impl\<'b\> [ForeignColumns](struct.ForeignColumns.md)\<'b\>

<a id="method.references"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1309)

#### `pub fn references( self, table: impl Into<String>, columns: impl IntoColumns, ) -> &'b mut ForeignKeyDefinition`

Reference `columns` of `table`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1300)

### impl\<'b\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [ForeignColumns](struct.ForeignColumns.md)\<'b\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1300)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
