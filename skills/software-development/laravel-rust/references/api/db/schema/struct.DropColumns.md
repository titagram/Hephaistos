> Laravel Rust 0.1.4 · `laravel::db::schema::DropColumns` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.DropColumns.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1337)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct DropColumns 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1337)

``` rust
pub struct DropColumns { /* private fields */ }
```

The columns that [`Blueprint::drop_column`](struct.Blueprint.md#method.drop_column "method laravel::db::schema::Blueprint::drop_column") drops.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-DropColumns"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1343)

### `impl DropColumns`

<a id="method.instant"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1354)

#### `pub const fn instant(&mut self) -> &mut DropColumns`

On MySQL and MariaDB, drop the columns with `algorithm=instant`, without copying the table. Other databases ignore this setting.

``` rust
tx.schema().alter("users", |table| {
    table.drop_column("legacy_flags").instant();
}).await?;
```

<a id="method.lock"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1361)

#### `pub const fn lock(&mut self, lock: Lock) -> &mut DropColumns`

On MySQL and MariaDB, set the strongest [`Lock`](enum.Lock.md "enum laravel::db::schema::Lock") that the statement that drops the columns may take. Other databases ignore this setting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DropColumns"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1336)

### `impl Clone for DropColumns`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1336)

#### `fn clone(&self) -> DropColumns`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-DropColumns"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1336)

### `impl Debug for DropColumns`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1336)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
