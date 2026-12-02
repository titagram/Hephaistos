> Laravel Rust 0.1.4 · `laravel::config::database::Source` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/database/enum.Source.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#481)

[laravel](../../index.md)::[config](../index.md)::[database](index.md)

# Enum Source 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#481)

``` rust
#[non_exhaustive]pub enum Source {
    Url(String),
    Sqlite(SqliteConnectOptions),
    Postgres(PgConnectOptions),
    MySql(MySqlConnectOptions),
    MariaDb(MySqlConnectOptions),
}
```

What a connection connects to, as a URL or as `SQLx`’s typed options for one driver.

A URL’s scheme selects its driver: `sqlite:`, `postgres://` or `postgresql://`, `mysql://`, or `mariadb://`. MySQL and MariaDB share a driver but not every statement, so the scheme also tells the query and schema builders which of the two to write SQL for. SQLite paths, including the filenames in typed options, are relative to the application’s base path. Each typed options variant needs its driver’s Cargo feature.

``` rust
use laravel::config::database::{ConnectionConfig, Source};

let mut connection = ConnectionConfig::new("sqlite::memory:");
connection.source = Source::Url("postgres://app:secret@localhost/app".into());
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Url"></a>

### Url([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

A URL, such as `postgres://app:secret@localhost/app`, including any credentials.

<a id="variant.Sqlite"></a>

### Sqlite([SqliteConnectOptions](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/sqlite/struct.SqliteConnectOptions.html))

`SQLx`’s typed SQLite options, such as the file, pragmas, and connection settings.

<a id="variant.Postgres"></a>

### Postgres([PgConnectOptions](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/postgres/struct.PgConnectOptions.html))

`SQLx`’s typed PostgreSQL options, such as credentials, TLS, and startup settings.

<a id="variant.MySql"></a>

### MySql([MySqlConnectOptions](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/mysql/struct.MySqlConnectOptions.html))

`SQLx`’s typed MySQL options, such as credentials, TLS, charset, and connection settings.

<a id="variant.MariaDb"></a>

### MariaDb([MySqlConnectOptions](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/mysql/struct.MySqlConnectOptions.html))

`SQLx`’s typed MySQL options for a MariaDB server.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#479)

### `impl Clone for Source`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#479)

#### `fn clone(&self) -> Source`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#511)

### `impl Debug for Source`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#512)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
