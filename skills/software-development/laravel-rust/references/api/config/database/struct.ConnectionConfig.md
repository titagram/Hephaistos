> Laravel Rust 0.1.4 · `laravel::config::database::ConnectionConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/database/struct.ConnectionConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#184)

[laravel](../../index.md)::[config](../index.md)::[database](index.md)

# Struct ConnectionConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#184)

``` rust
pub struct ConnectionConfig {
    pub source: Source,
    pub init_sql: Vec<SqlStr>,
    pub max_connections: u32,
    pub time_precision: u8,
    pub acquire_timeout: ExactDuration,
    pub idle_timeout: Option<ExactDuration>,
    pub max_lifetime: Option<ExactDuration>,
    pub write: Option<Endpoint>,
    pub read: Option<Endpoint>,
    pub sticky: bool,
}
```

A database connection: what it connects to, the SQL that starts each session, and its pool settings.

The `Debug` output redacts the source, which may contain credentials, and the initialization SQL.

``` rust
use laravel::config::database::ConnectionConfig;

let mut connection = ConnectionConfig::new("postgres://app:secret@localhost/app");
connection.max_connections = 20;
```

<a id="fields"></a>

## Fields

<a id="structfield.source"></a>

[§](#structfield.source)`source: `[<code>Source</code>](enum.Source.md)

What the connection connects to, as a URL or as `SQLx`’s typed options.

<a id="structfield.init_sql"></a>

[§](#structfield.init_sql)`init_sql: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>SqlStr</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.SqlStr.html)`>`

Trusted SQL that runs on every new physical connection. Add it with [`initialize`](#method.initialize "method laravel::config::database::ConnectionConfig::initialize").

<a id="structfield.max_connections"></a>

[§](#structfield.max_connections)`max_connections: `[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)

The most physical connections that each host’s pool opens. The default is 10. Use 1 for an in-memory SQLite database.

<a id="structfield.time_precision"></a>

[§](#structfield.time_precision)`time_precision: `[<code>u8</code>](https://doc.rust-lang.org/nightly/std/primitive.u8.html)

The number of fractional digits of seconds that times keep, from 0 for whole seconds to 6 for microseconds. The default is 6. Timestamps, date-times, and times are truncated to this precision before they reach the database. The schema builder’s time columns use it too, unless they set their own [`precision`](../../db/schema/struct.ColumnDefinition.md#method.precision).

<a id="structfield.acquire_timeout"></a>

[§](#structfield.acquire_timeout)`acquire_timeout: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long acquiring a connection from each host’s pool may take, including opening the connection. The default is 30 seconds.

<a id="structfield.idle_timeout"></a>

[§](#structfield.idle_timeout)`idle_timeout: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)`>`

How long an unused physical connection stays open. The default is 10 minutes.

<a id="structfield.max_lifetime"></a>

[§](#structfield.max_lifetime)`max_lifetime: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)`>`

How long the pool uses a physical connection before replacing it. The default is 30 minutes.

<a id="structfield.write"></a>

[§](#structfield.write)`write: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Endpoint</code>](struct.Endpoint.md)`>`

Where writes go instead of the connection’s source.

<a id="structfield.read"></a>

[§](#structfield.read)`read: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Endpoint</code>](struct.Endpoint.md)`>`

Where reads go. Without a reader, reads use the writer. When the reader can’t connect, the read returns an error instead of falling back to the writer.

<a id="structfield.sticky"></a>

[§](#structfield.sticky)`sticky: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether reads use the writer after the current request, command, or scope has written. A read that runs concurrently with a write may still use a reader, so await the write first.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#216)

### `impl ConnectionConfig`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#219)

#### `pub fn new(url: impl Into<String>) -> ConnectionConfig`

Returns a connection to a URL. The application parses the URL and creates the pool when the connection is first used.

<a id="method.sqlite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#239)

#### `pub const fn sqlite(options: SqliteConnectOptions) -> ConnectionConfig`

Returns a SQLite connection that uses `SQLx`’s typed options.

``` rust
use laravel::config::database::ConnectionConfig;
use laravel::db::sqlx::sqlite::SqliteConnectOptions;

let options = SqliteConnectOptions::new()
    .filename("app.sqlite")
    .create_if_missing(true);

let config = ConnectionConfig::sqlite(options);
```

<a id="method.postgres"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#257)

#### `pub const fn postgres(options: PgConnectOptions) -> ConnectionConfig`

Returns a PostgreSQL connection that uses `SQLx`’s typed options.

``` rust
use laravel::config::database::ConnectionConfig;
use laravel::db::sqlx::postgres::PgConnectOptions;

let options = PgConnectOptions::new().host("localhost").database("app");

let config = ConnectionConfig::postgres(options);
```

<a id="method.mysql"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#276)

#### `pub const fn mysql(options: MySqlConnectOptions) -> ConnectionConfig`

Returns a MySQL connection that uses `SQLx`’s typed options. For MariaDB, use [`Self::mariadb`](#method.mariadb "associated function laravel::config::database::ConnectionConfig::mariadb").

``` rust
use laravel::config::database::ConnectionConfig;
use laravel::db::sqlx::mysql::MySqlConnectOptions;

let options = MySqlConnectOptions::new().host("localhost").database("app");

let config = ConnectionConfig::mysql(options);
```

<a id="method.mariadb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#294)

#### `pub const fn mariadb(options: MySqlConnectOptions) -> ConnectionConfig`

Returns a MariaDB connection that uses `SQLx`’s MySQL options, which MariaDB shares.

``` rust
use laravel::config::database::ConnectionConfig;
use laravel::db::sqlx::mysql::MySqlConnectOptions;

let options = MySqlConnectOptions::new().host("localhost").database("app");

let config = ConnectionConfig::mariadb(options);
```

<a id="method.initialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#327)

#### `pub fn initialize(self, sql: impl SqlSafeStr) -> ConnectionConfig`

Runs trusted SQL on every new physical connection, after the SQL added before it.

The SQL runs each time a connection opens, including a connection that replaces a lost one, but not each time the pool hands out a connection. When initialization fails, the pool discards the connection and opens another within the acquire timeout. SQL that isn’t a string literal needs `sqlx::AssertSqlSafe`. Never build that SQL from user input.

``` rust
use laravel::config::database::ConnectionConfig;

let config = ConnectionConfig::new("sqlite::memory:")
    .initialize("PRAGMA foreign_keys = ON");
```

<a id="method.acquire_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#349)

#### `pub fn acquire_timeout( self, timeout: impl Into<ZonedDateTimeArithmetic>, ) -> ConnectionConfig`

Sets how long acquiring a connection may take, including opening the connection, such as `5.seconds()`. The default is 30 seconds.

``` rust
use laravel::config::database::ConnectionConfig;
use laravel::time::ToSpan;

let connection = ConnectionConfig::new("postgres://app@10.0.0.5/reporting")
    .acquire_timeout(5.seconds())
    .idle_timeout(5.minutes())
    .max_lifetime(60.minutes());

assert_eq!(connection.acquire_timeout, 5.seconds());
assert_eq!(connection.idle_timeout, Some(5.minutes().into()));
```

<a id="method.idle_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#358)

#### `pub fn idle_timeout( self, timeout: impl Into<ZonedDateTimeArithmetic>, ) -> ConnectionConfig`

Sets how long an unused connection stays open, such as `5.minutes()`. The default is 10 minutes. To keep unused connections open, set the `idle_timeout` field to `None`.

<a id="method.max_lifetime"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#368)

#### `pub fn max_lifetime( self, lifetime: impl Into<ZonedDateTimeArithmetic>, ) -> ConnectionConfig`

Sets how long the pool uses a connection before replacing it, such as `60.minutes()`. The default is 30 minutes. To keep connections until they fail, set the `max_lifetime` field to `None`.

<a id="method.max_connections"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#384)

#### `pub const fn max_connections(self, max: u32) -> ConnectionConfig`

Sets the maximum number of open connections in each host’s pool. The default is 10.

``` rust
use laravel::config::database::ConnectionConfig;

let connection = ConnectionConfig::new("postgres://app@10.0.0.5/reporting").max_connections(20);

assert_eq!(connection.max_connections, 20);
```

<a id="method.time_precision"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#401)

#### `pub const fn time_precision(self, digits: u8) -> ConnectionConfig`

Sets the number of fractional digits of seconds that times keep, from 0 for whole seconds to 6 for microseconds. The default is 6.

``` rust
use laravel::config::database::ConnectionConfig;

let connection = ConnectionConfig::new("mysql://app@10.0.0.5/legacy").time_precision(0);

assert_eq!(connection.time_precision, 0);
```

<a id="method.write"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#409)

#### `pub fn write(self, endpoint: Endpoint) -> ConnectionConfig`

Sends write queries to `endpoint` instead of the connection’s source.

<a id="method.read"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#428)

#### `pub fn read(self, endpoint: Endpoint) -> ConnectionConfig`

Sends read queries to `endpoint`, such as a set of read replicas.

``` rust
use laravel::config::database::{ConnectionConfig, Endpoint};

let connection = ConnectionConfig::new("postgres://app@primary/app")
    .read(Endpoint::hosts(["replica-1", "replica-2"]))
    .sticky(true);

assert!(connection.read.is_some());
assert!(connection.sticky);
```

<a id="method.sticky"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#437)

#### `pub const fn sticky(self, sticky: bool) -> ConnectionConfig`

Sets whether later reads in the same request, command, or scope go to the writer after that request, command, or scope has written to this connection.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#183)

### `impl Clone for ConnectionConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#183)

#### `fn clone(&self) -> ConnectionConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#444)

### `impl Debug for ConnectionConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#445)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
