> Laravel Rust 0.1.4 · `laravel::db::schema::ForeignKeyDefinition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.ForeignKeyDefinition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1324)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct ForeignKeyDefinition 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1324)

``` rust
pub struct ForeignKeyDefinition { /* private fields */ }
```

A foreign key. Unless you name it, the foreign key is named `{table}_{columns}_foreign`.

Its methods choose what happens to a row when the row it references is deleted or when the referenced key changes.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ForeignKeyDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1441)

### `impl ForeignKeyDefinition`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1456)

#### `pub fn name(&mut self, name: impl Into<String>) -> &mut ForeignKeyDefinition`

Name the constraint.

<a id="method.column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1470)

#### `pub fn column(&mut self, column: impl Into<String>) -> &mut ForeignKeyDefinition`

Reference `column` instead of `id`.

``` rust
tx.schema().create("posts", |table| {
    table.foreign_uuid("author_uuid").references("users").column("uuid");
}).await?;
```

<a id="method.on_delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1478)

#### `pub const fn on_delete( &mut self, action: ReferentialAction, ) -> &mut ForeignKeyDefinition`

Set what happens to this row when the row it references is deleted, such as [`ReferentialAction::SetDefault`](enum.ReferentialAction.md#variant.SetDefault "variant laravel::db::schema::ReferentialAction::SetDefault"). Methods such as [`cascade_on_delete`](#method.cascade_on_delete "method laravel::db::schema::ForeignKeyDefinition::cascade_on_delete") set the common actions.

<a id="method.on_update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1484)

#### `pub const fn on_update( &mut self, action: ReferentialAction, ) -> &mut ForeignKeyDefinition`

Set what happens to this row when the key it references changes.

<a id="method.cascade_on_delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1490)

#### `pub const fn cascade_on_delete(&mut self) -> &mut ForeignKeyDefinition`

Delete this row when the row it references is deleted.

<a id="method.restrict_on_delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1495)

#### `pub const fn restrict_on_delete(&mut self) -> &mut ForeignKeyDefinition`

Refuse to delete a row that this row references.

<a id="method.null_on_delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1500)

#### `pub const fn null_on_delete(&mut self) -> &mut ForeignKeyDefinition`

Set this row’s key to NULL when the row it references is deleted.

<a id="method.no_action_on_delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1505)

#### `pub const fn no_action_on_delete(&mut self) -> &mut ForeignKeyDefinition`

Refuse to delete a referenced row, checking the reference at the end of the statement.

<a id="method.cascade_on_update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1510)

#### `pub const fn cascade_on_update(&mut self) -> &mut ForeignKeyDefinition`

Change this row’s key when the key it references changes.

<a id="method.restrict_on_update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1515)

#### `pub const fn restrict_on_update(&mut self) -> &mut ForeignKeyDefinition`

Refuse to change a key that this row references.

<a id="method.null_on_update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1520)

#### `pub const fn null_on_update(&mut self) -> &mut ForeignKeyDefinition`

Set this row’s key to NULL when the key it references changes.

<a id="method.no_action_on_update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1525)

#### `pub const fn no_action_on_update(&mut self) -> &mut ForeignKeyDefinition`

Refuse to change a referenced key, checking the reference at the end of the statement.

<a id="method.deferrable"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1533)

#### `pub const fn deferrable(&mut self) -> &mut ForeignKeyDefinition`

Let a transaction defer this foreign key’s checks until it commits, as [`without_foreign_key_constraints`](struct.Schema.md#method.without_foreign_key_constraints "method laravel::db::schema::Schema::without_foreign_key_constraints") does on PostgreSQL. PostgreSQL and SQLite support deferred checks, and MySQL and MariaDB ignore this setting.

<a id="method.initially_deferred"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1549)

#### `pub const fn initially_deferred(&mut self) -> &mut ForeignKeyDefinition`

Check this foreign key’s references when the transaction commits, so that a transaction may insert rows in any order. PostgreSQL and SQLite support deferred checks, and MySQL and MariaDB ignore this setting.

``` rust
tx.schema().alter("employees", |table| {
    table.foreign_id("manager_id").references("employees").initially_deferred();
}).await?;
```

<a id="method.lock"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1556)

#### `pub const fn lock(&mut self, lock: Lock) -> &mut ForeignKeyDefinition`

On MySQL and MariaDB, set the strongest [`Lock`](enum.Lock.md "enum laravel::db::schema::Lock") that the statement that adds the foreign key may take. Other databases ignore this setting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ForeignKeyDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1323)

### `impl Clone for ForeignKeyDefinition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1323)

#### `fn clone(&self) -> ForeignKeyDefinition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ForeignKeyDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1323)

### `impl Debug for ForeignKeyDefinition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1323)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
