> Laravel Rust 0.1.4 · `laravel::db::schema::IndexDefinition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.IndexDefinition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1183)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct IndexDefinition 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1183)

``` rust
pub struct IndexDefinition { /* private fields */ }
```

An index or a primary key that one of [`Blueprint`](struct.Blueprint.md "struct laravel::db::schema::Blueprint")’s index methods adds.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-IndexDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1217)

### `impl IndexDefinition`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1231)

#### `pub fn name(&mut self, name: impl Into<String>) -> &mut IndexDefinition`

Name the index, instead of using the conventional name `{table}_{columns}_{kind}`.

<a id="method.language"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1240)

#### `pub fn language(&mut self, language: impl Into<String>) -> &mut IndexDefinition`

Set the PostgreSQL text search configuration of a full-text index. The default is `english`.

Pass the same configuration to [`Search::language`](../struct.Search.md#method.language "method laravel::db::Search::language") so that searches use the index.

<a id="method.algorithm"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1256)

#### `pub fn algorithm( &mut self, algorithm: impl Into<String>, ) -> &mut IndexDefinition`

Set the index method of an [`index`](struct.Blueprint.md#method.index "method laravel::db::schema::Blueprint::index"), such as `gin` for a PostgreSQL `jsonb` column, or `hash` on MySQL and MariaDB. SQLite has one index method and ignores this setting.

``` rust
tx.schema().alter("products", |table| {
    table.index("attributes").algorithm("gin");
}).await?;
```

<a id="method.online"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1275)

#### `pub const fn online(&mut self) -> &mut IndexDefinition`

On PostgreSQL, build the index `concurrently`, so that writes to the table continue while the index builds.

PostgreSQL can’t build an index concurrently inside a transaction, so run the change on a connection, such as in a migration that takes `&AnyConnection`. Other databases ignore this setting.

``` rust
db.schema().alter("users", |table| {
    table.index("email").online();
}).await?;
```

<a id="method.lock"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1292)

#### `pub const fn lock(&mut self, lock: Lock) -> &mut IndexDefinition`

On MySQL and MariaDB, set the strongest [`Lock`](enum.Lock.md "enum laravel::db::schema::Lock") that the statement that adds the index may take. Other databases ignore this setting.

``` rust
use laravel::db::schema::Lock;

db.schema().alter("users", |table| {
    table.index("last_seen_at").lock(Lock::None);
}).await?;
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-IndexDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1182)

### `impl Clone for IndexDefinition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1182)

#### `fn clone(&self) -> IndexDefinition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-IndexDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1182)

### `impl Debug for IndexDefinition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1182)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
