> Laravel Rust 0.1.4 · `laravel::config::queue::DatabaseQueue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.DatabaseQueue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#282)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct DatabaseQueue 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#282)

``` rust
pub struct DatabaseQueue {
    pub connection: Option<String>,
    pub table: String,
    pub queue: String,
}
```

A connection that keeps jobs in a database table, with the `database` driver.

``` rust
use laravel::config::queue::DatabaseQueue;

let queue = DatabaseQueue::new()
    .connection("reporting")
    .table("report_jobs")
    .queue("reports");
```

<a id="fields"></a>

## Fields

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The name of the database connection, or `None` for the default connection.

<a id="structfield.table"></a>

[§](#structfield.table)`table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table, optionally qualified by its schema, such as `queue.jobs`.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue that jobs join when they don’t name one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-DatabaseQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#291)

### `impl DatabaseQueue`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#295)

#### `pub fn new() -> DatabaseQueue`

Returns a connection that uses the default database connection, the `jobs` table, and the `default` queue.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#305)

#### `pub fn from_env(env: &Env) -> DatabaseQueue`

Returns a connection that reads `DB_QUEUE_CONNECTION`, `DB_QUEUE_TABLE`, and `DB_QUEUE`. A variable that isn’t set keeps the default from [`DatabaseQueue::new`](#method.new "associated function laravel::config::queue::DatabaseQueue::new").

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#317)

#### `pub fn connection(self, name: impl Into<String>) -> DatabaseQueue`

Sets the named database connection to use instead of the default connection.

<a id="method.table"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#324)

#### `pub fn table(self, table: impl Into<String>) -> DatabaseQueue`

Sets the table, optionally qualified by its schema.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#331)

#### `pub fn queue(self, queue: impl Into<String>) -> DatabaseQueue`

Sets the queue that jobs join when they don’t name one.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DatabaseQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#281)

### `impl Clone for DatabaseQueue`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#281)

#### `fn clone(&self) -> DatabaseQueue`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-DatabaseQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#281)

### `impl Debug for DatabaseQueue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#281)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-DatabaseQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#337)

### `impl Default for DatabaseQueue`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#338)

#### `fn default() -> DatabaseQueue`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-DatabaseQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#281)

### `impl Eq for DatabaseQueue`

<a id="impl-From%3CDatabaseQueue%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#193)

### `impl From<DatabaseQueue> for ConnectionConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#194)

#### `fn from(queue: DatabaseQueue) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-DatabaseQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#281)

### `impl PartialEq for DatabaseQueue`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#281)

#### `fn eq(&self, other: &DatabaseQueue) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-DatabaseQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#281)

### `impl StructuralPartialEq for DatabaseQueue`
