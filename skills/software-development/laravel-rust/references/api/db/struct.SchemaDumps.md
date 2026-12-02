> Laravel Rust 0.1.4 · `laravel::db::SchemaDumps` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.SchemaDumps.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#20)

[laravel](../index.md)::[db](index.md)

# Struct SchemaDumps 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#20)

``` rust
pub struct SchemaDumps { /* private fields */ }
```

The schema dumps compiled into the application, one per connection, built by [`schema!`](macro.schema.md).

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SchemaDumps"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#30)

### `impl SchemaDumps`

<a id="method.for_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#57)

#### `pub fn for_connection( &self, connection: &str, base_path: &Path, ) -> Result<Option<SchemaFile>, Error>`

The connection’s dump: the embedded one, or else `database/schema/<connection>-schema.dump` or `<connection>-schema.sql` under the base path.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the file on disk can’t be read.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SchemaDumps"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#19)

### `impl Clone for SchemaDumps`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#19)

#### `fn clone(&self) -> SchemaDumps`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SchemaDumps"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#24)

### `impl Debug for SchemaDumps`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#25)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SchemaDumps"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#19)

### `impl Default for SchemaDumps`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations/schema_dump.rs#19)

#### `fn default() -> SchemaDumps`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
