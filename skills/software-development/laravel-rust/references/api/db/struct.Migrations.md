> Laravel Rust 0.1.4 · `laravel::db::Migrations` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Migrations.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#66)

[laravel](../index.md)::[db](index.md)

# Struct Migrations 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#66)

``` rust
pub struct Migrations { /* private fields */ }
```

The migrations that an application runs, in name order.

If two migrations have the same name, the application fails to start. Each `migrate` run records its migrations under one batch number, which is one higher than the previous run’s.

`migrate:fresh` drops every table and view, whatever created them, regardless of foreign keys. On PostgreSQL, it drops them in every schema on the search path, along with the functions, procedures, types such as enums, domains, and sequences there. It leaves extensions and the objects they own alone.

If a PostgreSQL or MySQL database doesn’t exist, `migrate` and `migrate:fresh` offer to create it. With `--force`, they create it without asking. With `--no-interaction` and without `--force`, they don’t create the database and fail.

Build a set with [`migrations!`](macro.migrations.md "macro laravel::db::migrations"), then register it with [`ApplicationBuilder::with_migrations`](../foundation/struct.ApplicationBuilder.md#method.with_migrations), or from a package with [`Registrar::migrations`](../container/struct.Registrar.md#method.migrations).

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Migrations"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#76)

### `impl Migrations`

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#85)

#### `pub fn add(&mut self, migrations: Migrations) -> &mut Migrations`

Add the migrations of another set, such as a package’s migrations.

``` rust
use laravel::db::Migrations;

let mut migrations = Migrations::default();
migrations.add(Migrations::default());
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Migrations"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#65)

### `impl Clone for Migrations`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#65)

#### `fn clone(&self) -> Migrations`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Migrations"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#65)

### `impl Debug for Migrations`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#65)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Migrations"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#65)

### `impl Default for Migrations`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/migrations.rs#65)

#### `fn default() -> Migrations`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
