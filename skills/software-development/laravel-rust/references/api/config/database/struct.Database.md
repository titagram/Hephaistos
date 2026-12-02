> Laravel Rust 0.1.4 · `laravel::config::database::Database` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/database/struct.Database.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#41)

[laravel](../../index.md)::[config](../index.md)::[database](index.md)

# Struct Database 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#41)

``` rust
pub struct Database {
    pub default: String,
    pub connections: BTreeMap<String, ConnectionConfig>,
}
```

The named database connections, each to SQLite, PostgreSQL, MySQL, or MariaDB.

| Field         | Variable                                                                                                                                  | Default    |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------|------------|
| `default`     | `DB_CONNECTION`                                                                                                                           | `postgres` |
| `connections` | `DATABASE_URL`, `DB_MAX_CONNECTIONS`, `DB_TIME_PRECISION`, `DB_READ_HOSTS`, `DB_WRITE_URL`, and `DB_STICKY` set up the default connection | None       |

Reading the configuration doesn’t open any database connection.

``` rust
use laravel::config::database::{ConnectionConfig, Database};
use laravel::config::{self, Env};

#[config::section]
fn database(env: &Env) -> Database {
    let mut database = Database::from_env(env);

    database.add_connection(
        "reporting",
        ConnectionConfig::new("sqlite://storage/app/reporting.sqlite?mode=rwc"),
    );

    database
}
```

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the connection that the `laravel::db` helpers use.

<a id="structfield.connections"></a>

[§](#structfield.connections)`connections: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>ConnectionConfig</code>](struct.ConnectionConfig.md)`>`

The connections, keyed by name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Database"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#57)

### `impl Database`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#59)

#### `pub fn from_env(env: &Env) -> Database`

Reads the section from the environment, starting from its defaults.

<a id="method.apply_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#105)

#### `pub fn apply_env(&mut self, env: &Env) -> &mut Database`

Applies the environment to the default connection.

Each variable that’s set replaces one setting, and the connection’s other settings stay as they are:

| Variable             | Setting                                                                                                                                                                                                                                                              |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `DATABASE_URL`       | The URL, in `source`                                                                                                                                                                                                                                                 |
| `DB_MAX_CONNECTIONS` | `max_connections`                                                                                                                                                                                                                                                    |
| `DB_TIME_PRECISION`  | `time_precision`                                                                                                                                                                                                                                                     |
| `DB_READ_HOSTS`      | `read`, as a comma-separated list of hosts such as `replica-1:5432,replica-2:5432`. An entry that contains `://`, such as `postgres://reader:secret@replica-3/app`, is a URL used as written. Other entries keep `DATABASE_URL`’s credentials, database, and options |
| `DB_WRITE_URL`       | `write`, the URL that writes and transactions use                                                                                                                                                                                                                    |
| `DB_STICKY`          | `sticky`                                                                                                                                                                                                                                                             |

When no default connection is defined, `DATABASE_URL` defines one, and the other variables do nothing without it.

[`from_env`](#method.from_env "associated function laravel::config::database::Database::from_env") calls `apply_env` on the connections it starts with. If you define the default connection yourself, call `apply_env` again afterward:

``` rust
use laravel::config::database::{ConnectionConfig, Database};
use laravel::config::{self, Env};

#[config::section]
fn database(env: &Env) -> Database {
    let mut database = Database::from_env(env);

    database
        .add_connection(
            "postgres",
            ConnectionConfig::new("postgres://postgres@127.0.0.1/laravel"),
        )
        .apply_env(env);

    database
}
```

<a id="method.add_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#147)

#### `pub fn add_connection( &mut self, name: impl Into<String>, connection: ConnectionConfig, ) -> &mut Database`

Adds a named connection, replacing any connection with the same name.

``` rust
use laravel::config::database::{ConnectionConfig, Database};

let mut database = Database::default();
database.add_connection(
    "reporting",
    ConnectionConfig::new("sqlite://storage/app/reporting.sqlite?mode=rwc"),
);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Database"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#40)

### `impl Clone for Database`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#40)

#### `fn clone(&self) -> Database`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Database"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#40)

### `impl Debug for Database`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#40)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Database"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#48)

### `impl Default for Database`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#49)

#### `fn default() -> Database`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
