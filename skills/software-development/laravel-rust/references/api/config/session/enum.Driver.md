> Laravel Rust 0.1.4 · `laravel::config::session::Driver` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/session/enum.Driver.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#93)

[laravel](../../index.md)::[config](../index.md)::[session](index.md)

# Enum Driver 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#93)

``` rust
pub enum Driver {
    File,
    Database,
    Redis,
    Cookie,
    Memory,
    Custom(String),
}
```

Where session data is stored.

The default is the cookie, which needs no storage. Driver names are case-insensitive. Any name other than the built-in ones selects a store registered through [`Drivers`](../../session/struct.Drivers.md), and a name with no registered store stops the application at startup. An empty name fails to parse.

``` rust
use laravel::config::session::Driver;

assert_eq!("dynamodb".parse::<Driver>()?, Driver::Custom("dynamodb".to_owned()));
```

<a id="variants"></a>

## Variants

<a id="variant.File"></a>

### File

Stores sessions in files, in the [`Session::files`](struct.Session.md#structfield.files "field laravel::config::session::Session::files") directory.

<a id="variant.Database"></a>

### Database

Stores sessions in the [`Session::table`](struct.Session.md#structfield.table "field laravel::config::session::Session::table") table, on the [`Session::connection`](struct.Session.md#structfield.connection "field laravel::config::session::Session::connection") database connection. Sessions are always read from the write connection, never a read replica. The [`lottery`](struct.Session.md#structfield.lottery "field laravel::config::session::Session::lottery") decides when a request deletes expired rows.

<a id="variant.Redis"></a>

### Redis

Stores sessions in Redis, on the Redis connection that [`Session::connection`](struct.Session.md#structfield.connection "field laravel::config::session::Session::connection") names, with the cache prefix. Needs the `redis` feature.

Each request writes its session’s key again with the session’s lifetime, so Redis expires idle sessions. Unless `REDIS_URL` names a database, the default connection uses a different database from the `cache` connection, so clearing the cache keeps sessions.

<a id="variant.Cookie"></a>

### Cookie

Stores sessions in the encrypted session cookie itself.

<a id="variant.Memory"></a>

### Memory

Stores sessions in memory, for tests. The sessions are lost when the process exits.

<a id="variant.Custom"></a>

### Custom([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Stores sessions in a store that the application or a package registers.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

### `impl Clone for Driver`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

#### `fn clone(&self) -> Driver`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

### `impl Debug for Driver`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

### `impl Default for Driver`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

#### `fn default() -> Driver`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

### `impl Eq for Driver`

<a id="impl-FromStr-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#116)

### `impl FromStr for Driver`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#117)

#### `type Err = UnknownValue`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#119)

#### `fn from_str(value: &str) -> Result<Driver, <Driver as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-PartialEq-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

### `impl PartialEq for Driver`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

#### `fn eq(&self, other: &Driver) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#92)

### `impl StructuralPartialEq for Driver`
