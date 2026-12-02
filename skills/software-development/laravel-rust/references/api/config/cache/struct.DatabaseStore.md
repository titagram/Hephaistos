> Laravel Rust 0.1.4 · `laravel::config::cache::DatabaseStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cache/struct.DatabaseStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#272)

[laravel](../../index.md)::[config](../index.md)::[cache](index.md)

# Struct DatabaseStore 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#272)

``` rust
pub struct DatabaseStore {
    pub connection: Option<String>,
    pub table: String,
    pub lock_connection: Option<String>,
    pub lock_table: String,
    pub prune_every: Option<ExactDuration>,
}
```

A store that keeps values in one database table and locks in another, with the `database` driver.

Keys include the cache prefix and must fit the table’s `key` column. Table names may contain only letters, digits, and underscores, and may be qualified by a schema. A store without a `connection` uses whichever connection is the default when each operation runs, including a scoped default from [`db::using_connection`](../../db/fn.using_connection.md).

Inside a transaction on the store’s connection, cache operations join the transaction. A rollback discards their writes, and other processes see the writes only after the commit. A [memo](../../cache/struct.Repository.md#method.memo) doesn’t roll back, so it can return a discarded value until its scope ends.

Reads may use a read replica unless the connection is sticky, but `add` and counters always read from the writer. On PostgreSQL and MySQL, locks stay outside any transaction, so other processes see them at once and a rollback doesn’t release them. SQLite allows only one writer, so on SQLite a lock joins the transaction.

After a write, the store deletes expired values and locks in the background, at most once per [`prune_every`](#method.prune_every "method laravel::config::cache::DatabaseStore::prune_every") interval. Requests never wait for this pruning. If pruning fails, the store logs a warning and tries again later.

``` rust
use laravel::config::cache::DatabaseStore;

let store = DatabaseStore::new().connection("reporting").table("report_cache");
```

<a id="fields"></a>

## Fields

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The name of the database connection, or `None` for the default connection.

<a id="structfield.table"></a>

[§](#structfield.table)`table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table for values, optionally qualified by its schema, such as `cache.entries`.

<a id="structfield.lock_connection"></a>

[§](#structfield.lock_connection)`lock_connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The database connection for locks, or `None` to use the store’s connection.

<a id="structfield.lock_table"></a>

[§](#structfield.lock_table)`lock_table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table for locks, optionally qualified by its schema.

<a id="structfield.prune_every"></a>

[§](#structfield.prune_every)`prune_every: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)`>`

How often the store deletes expired values and locks in the background, or `None` to never delete them automatically. The default is one hour.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#286)

### `impl DatabaseStore`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#290)

#### `pub fn new() -> DatabaseStore`

Returns a store that uses the default database connection, the `cache` table, and the `cache_locks` table.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#303)

#### `pub fn from_env(env: &Env) -> DatabaseStore`

Returns a store that reads `DB_CACHE_CONNECTION`, `DB_CACHE_TABLE`, `DB_CACHE_LOCK_CONNECTION`, and `DB_CACHE_LOCK_TABLE`. A variable that isn’t set keeps the default from [`DatabaseStore::new`](#method.new "associated function laravel::config::cache::DatabaseStore::new").

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#317)

#### `pub fn connection(self, name: impl Into<String>) -> DatabaseStore`

Sets the named database connection to use instead of the default connection.

<a id="method.table"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#324)

#### `pub fn table(self, table: impl Into<String>) -> DatabaseStore`

Sets the table for values, optionally qualified by its schema.

<a id="method.lock_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#331)

#### `pub fn lock_connection(self, name: impl Into<String>) -> DatabaseStore`

Sets the named database connection for locks, instead of the store’s connection.

<a id="method.lock_table"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#338)

#### `pub fn lock_table(self, table: impl Into<String>) -> DatabaseStore`

Sets the table for locks, optionally qualified by its schema.

<a id="method.prune_every"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#355)

#### `pub fn prune_every( self, interval: impl Into<ZonedDateTimeArithmetic>, ) -> DatabaseStore`

Sets how often, at most, the store deletes expired values and locks in the background, such as `30.minutes()` with [`ToSpan`](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.ToSpan.html "trait laravel::prelude::ToSpan") in scope. All the processes that share the tables prune once per interval between them. After one process prunes, the others skip pruning until the interval passes. A zero interval turns pruning off.

``` rust
use laravel::config::cache::DatabaseStore;
use laravel::time::ToSpan;

let store = DatabaseStore::new().prune_every(30.minutes());
```

<a id="method.without_pruning"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#364)

#### `pub const fn without_pruning(self) -> DatabaseStore`

Turns off deleting expired values and locks in the background. To delete them, run the `cache:prune` command yourself, such as from the scheduler.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#271)

### `impl Clone for DatabaseStore`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#271)

#### `fn clone(&self) -> DatabaseStore`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#271)

### `impl Debug for DatabaseStore`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#271)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#370)

### `impl Default for DatabaseStore`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#371)

#### `fn default() -> DatabaseStore`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#271)

### `impl Eq for DatabaseStore`

<a id="impl-From%3CDatabaseStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#376)

### `impl From<DatabaseStore> for StoreConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#377)

#### `fn from(store: DatabaseStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#271)

### `impl PartialEq for DatabaseStore`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#271)

#### `fn eq(&self, other: &DatabaseStore) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#271)

### `impl StructuralPartialEq for DatabaseStore`
