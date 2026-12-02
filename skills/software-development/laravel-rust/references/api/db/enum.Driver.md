> Laravel Rust 0.1.4 · `laravel::db::Driver` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.Driver.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#78)

[laravel](../index.md)::[db](index.md)

# Enum Driver 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#78)

``` rust
pub enum Driver {
    Postgres,
    MySql,
    MariaDb,
    Sqlite,
}
```

The SQL dialect a connection uses.

MySQL and MariaDB share a `SQLx` backend, but each accepts statements the other rejects, so they’re separate dialects. A `mariadb://` URL or [`ConnectionConfig::mariadb`](../config/database/struct.ConnectionConfig.md#method.mariadb "associated function laravel::config::database::ConnectionConfig::mariadb") selects MariaDB.

<a id="variants"></a>

## Variants

<a id="variant.Postgres"></a>

### Postgres

PostgreSQL.

<a id="variant.MySql"></a>

### MySql

MySQL.

<a id="variant.MariaDb"></a>

### MariaDb

MariaDB.

<a id="variant.Sqlite"></a>

### Sqlite

SQLite.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

### `impl Clone for Driver`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

#### `fn clone(&self) -> Driver`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

### `impl Copy for Driver`

<a id="impl-Debug-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

### `impl Debug for Driver`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#90)

### `impl Display for Driver`

The database’s name, such as `PostgreSQL` or `MariaDB`.

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#91)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

### `impl Eq for Driver`

<a id="impl-PartialEq-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

### `impl PartialEq for Driver`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

#### `fn eq(&self, other: &Driver) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#77)

### `impl StructuralPartialEq for Driver`
