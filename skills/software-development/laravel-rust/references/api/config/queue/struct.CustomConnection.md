> Laravel Rust 0.1.4 · `laravel::config::queue::CustomConnection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.CustomConnection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#227)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct CustomConnection 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#227)

``` rust
pub struct CustomConnection {
    pub driver: String,
    pub queue: String,
    pub settings: Option<DriverSettings>,
}
```

A connection that uses a driver the application or a package registers by name.

[`ConnectionConfig::custom`](enum.ConnectionConfig.md#method.custom "associated function laravel::config::queue::ConnectionConfig::custom") returns one.

<a id="fields"></a>

## Fields

<a id="structfield.driver"></a>

[§](#structfield.driver)`driver: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The driver’s name, matched case-insensitively.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue that jobs join when they don’t name one.

<a id="structfield.settings"></a>

[§](#structfield.settings)`settings: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>DriverSettings</code>](../struct.DriverSettings.md)`>`

The connection’s own settings, which the driver’s factory reads with [`ConnectionDefinition::settings`](../../queue/struct.ConnectionDefinition.md#method.settings).

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CustomConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#237)

### `impl CustomConnection`

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#240)

#### `pub fn queue(self, queue: impl Into<String>) -> CustomConnection`

Sets the queue that jobs join when they don’t name one.

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#265)

#### `pub fn settings<T>(self, settings: T) -> CustomConnection`

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Gives the connection settings of a type that the driver defines, for a driver that several connections use with different options.

``` rust
use laravel::config::queue::{ConnectionConfig, Queue};

#[derive(Debug)]
struct BeanstalkdSettings {
    host: String,
}

let mut queue = Queue::default();
queue.add_connection(
    "beanstalkd",
    ConnectionConfig::custom("beanstalkd").settings(BeanstalkdSettings {
        host: "localhost".into(),
    }),
);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CustomConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#226)

### `impl Clone for CustomConnection`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#226)

#### `fn clone(&self) -> CustomConnection`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CustomConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#226)

### `impl Debug for CustomConnection`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#226)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-CustomConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#226)

### `impl Eq for CustomConnection`

<a id="impl-From%3CCustomConnection%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#217)

### `impl From<CustomConnection> for ConnectionConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#218)

#### `fn from(connection: CustomConnection) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-CustomConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#226)

### `impl PartialEq for CustomConnection`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#226)

#### `fn eq(&self, other: &CustomConnection) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-CustomConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#226)

### `impl StructuralPartialEq for CustomConnection`
