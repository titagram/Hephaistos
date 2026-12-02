> Laravel Rust 0.1.4 · `laravel::db::DatabaseManager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.DatabaseManager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#506)

[laravel](../index.md)::[db](index.md)

# Struct DatabaseManager 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#506)

``` rust
pub struct DatabaseManager { /* private fields */ }
```

The application’s registered connections and its default connection name.

The framework registers one manager per application, built from the database configuration. Resolve it with [`manager`](fn.manager.md "fn laravel::db::manager"). Registering and looking up connections never opens a database.

``` rust
use laravel::config::database::ConnectionConfig;
use laravel::db;

let manager = db::manager();

manager.add_connection(
    "reporting",
    ConnectionConfig::new("postgres://reports@10.0.0.5/reporting"),
);

let reporting = manager.connection("reporting")?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-DatabaseManager"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#205)

### `impl DatabaseManager`

<a id="method.before_starting_transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#211)

#### `pub fn before_starting_transaction( &self, callback: impl Fn(&str, usize) -> Result<(), Error> + Send + Sync + 'static, )`

Call `callback` before every connection begins a transaction or savepoint. Returning an error stops the transaction from beginning and returns that error.

The callback receives the connection name and the nesting level the transaction begins in: 0 for a root transaction, and 1 or more for a savepoint.

<a id="method.listen"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#224)

#### `pub fn listen(&self, callback: impl Fn(&QueryInfo) + Send + Sync + 'static)`

Call `callback` after each successful query on every connection. See [`db::listen`](fn.listen.md "fn laravel::db::listen").

``` rust
manager.listen(|query| {
    tracing::debug!(connection = %query.connection, sql = %query.sql, elapsed = ?query.elapsed);
});
```

<a id="method.before_executing"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#233)

#### `pub fn before_executing( &self, callback: impl Fn(&QueryInfo) -> Result<(), Error> + Send + Sync + 'static, )`

Call `callback` before every query on every connection runs, before the query acquires a pooled connection.

Returning an error stops the query, and the query returns that error. Native `SQLx` queries don’t call `callback`.

<a id="impl-DatabaseManager-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#515)

### `impl DatabaseManager`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#520)

#### `pub fn new(config: &Database, base_path: impl Into<PathBuf>) -> DatabaseManager`

Build a manager from the database configuration.

Relative SQLite paths resolve against `base_path`. The manager doesn’t parse a connection’s URL or create its pools until the connection is first used.

<a id="method.add_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#547)

#### `pub fn add_connection(&self, name: impl Into<String>, config: ConnectionConfig)`

Register a connection under `name`, replacing any connection already registered there.

Handles to a replaced connection keep its old configuration and pools, and the pools close once no handle, query, or transaction uses them. Queries through both old and new handles still join a transaction that’s open on the name. You may call this method in boot hooks, in `booted` callbacks, and during requests.

<a id="method.set_default_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#562)

#### `pub fn set_default_connection(&self, name: impl Into<String>)`

Set the default connection name for later lookups across the whole application.

To change the default for one block of code, use [`using_connection`](#method.using_connection "method laravel::db::DatabaseManager::using_connection").

<a id="method.default_connection_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#575)

#### `pub fn default_connection_name(&self) -> String`

Return the default connection name, or the name a surrounding [`using_connection`](#method.using_connection "method laravel::db::DatabaseManager::using_connection") set for this task.

``` rust
let name = laravel::db::manager().default_connection_name();
```

<a id="method.connection_names"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#592)

#### `pub fn connection_names(&self) -> Vec<String>`

Return every registered connection name in sorted order, including connections never used.

``` rust
let names = laravel::db::manager().connection_names();
```

<a id="method.configuration"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#615)

#### `pub fn configuration(&self, name: &str) -> Result<ConnectionConfig, Error>`

Return a copy of a connection’s configuration. Changing the copy doesn’t change the registered connection. Pass the changed copy to [`add_connection`](#method.add_connection "method laravel::db::DatabaseManager::add_connection") to replace it.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when no connection is registered under `name`.

``` rust
let config = laravel::db::manager().configuration("reporting")?;
```

<a id="method.using_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#635)

#### `pub async fn using_connection<F>( &self, name: impl Into<String>, future: F, ) -> <F as Future>::Output`

where F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html),

Run `future` with `name` as its default connection, leaving the application’s default unchanged.

The override applies only inside `future`, including tasks it starts through the framework, such as with `task::spawn`. Raw `tokio::spawn` tasks and new application scopes don’t inherit it. When `future` finishes, panics, or is dropped, the previous default applies again. The name isn’t checked until a query looks it up.

``` rust
let manager = laravel::db::manager();
manager.using_connection("reporting", async {
    assert_eq!(laravel::db::manager().default_connection_name(), "reporting");
}).await;
```

<a id="method.default_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#646)

#### `pub fn default_connection(&self) -> Result<AnyConnection, Error>`

Return a handle to the default connection, without opening it.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when the default name isn’t registered, or its driver’s Cargo feature isn’t enabled.

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#658)

#### `pub fn connection(&self, name: &str) -> Result<AnyConnection, Error>`

Return a handle to the connection registered under `name`, without opening it. Handles to one connection share its pools. Call [`AnyConnection::typed`](enum.AnyConnection.md#method.typed "method laravel::db::AnyConnection::typed") for a [`Connection`](struct.Connection.md "struct laravel::db::Connection") on one backend.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error when `name` isn’t registered, or its driver’s Cargo feature isn’t enabled.

<a id="method.connect"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#689)

#### `pub fn connect(&self, config: ConnectionConfig) -> Result<AnyConnection, Error>`

Create a connection that isn’t registered under any name. Its [`name`](enum.AnyConnection.md#method.name "method laravel::db::AnyConnection::name") is `on-demand`.

Creating the handle doesn’t open a database connection. Keep the handle to reuse its pools, which close when the last handle drops.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when the configuration’s driver feature isn’t enabled.

<a id="method.disconnect"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#707)

#### `pub fn disconnect(&self, name: &str)`

Close the reader and writer pools of the connection registered under `name`.

Existing handles open new pools on their next query, and connections already checked out, such as an open transaction’s, may finish. Read routing state doesn’t change, including sticky writes and [`use_write_connection_when_reading`](enum.AnyConnection.md#method.use_write_connection_when_reading "method laravel::db::AnyConnection::use_write_connection_when_reading"). An unregistered name does nothing.

<a id="method.purge"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#718)

#### `pub fn purge(&self, name: &str)`

Give later lookups of the connection new pools with the same configuration.

Existing handles and transactions keep the old pools, which close once nothing uses them. Call [`disconnect`](#method.disconnect "method laravel::db::DatabaseManager::disconnect") first to close the old pools right away. Read routing state doesn’t change. An unregistered name does nothing.

<a id="method.remove_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#732)

#### `pub fn remove_connection(&self, name: &str)`

Unregister a connection, so later lookups of `name` fail. Existing handles and transactions keep working, and the connection’s pools close once nothing uses them.

<a id="method.shutdown"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#758)

#### `pub fn shutdown(&self) -> impl Future<Output = ()> + Send + use<>`

Close every pool this manager opened, permanently, and return a future that resolves once every connection checked out of them is returned.

Closing starts when you call this method, even if you drop the future. Open transactions may finish, but no handle can acquire a connection afterward. Shutdown also closes pools that [`disconnect`](#method.disconnect "method laravel::db::DatabaseManager::disconnect") or [`purge`](#method.purge "method laravel::db::DatabaseManager::purge") replaced.

The future waits for every checked-out connection, so don’t await it while you hold one. When you call this yourself, bound the wait with a timeout.

``` rust
let closing = manager.shutdown();
let _ = tokio::time::timeout(std::time::Duration::from_secs(5), closing).await;
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-DatabaseManager"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#763)

### `impl Debug for DatabaseManager`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#764)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
