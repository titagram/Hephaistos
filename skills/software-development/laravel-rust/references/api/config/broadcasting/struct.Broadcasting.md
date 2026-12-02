> Laravel Rust 0.1.4 · `laravel::config::broadcasting::Broadcasting` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/broadcasting/struct.Broadcasting.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#20)

[laravel](../../index.md)::[config](../index.md)::[broadcasting](index.md)

# Struct Broadcasting 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#20)

``` rust
pub struct Broadcasting {
    pub default: String,
    pub connections: BTreeMap<String, ConnectionConfig>,
    pub queue_connection: Option<String>,
    pub queue: Option<String>,
}
```

The named broadcast connections, and the queue that delivers broadcast events.

The defaults define the `reverb`, `log`, and `discard` connections, and select `discard`, which delivers nothing. The application refuses to start in these cases:

- The default connection isn’t defined.
- The default connection is a Reverb connection with invalid settings.
- `queue_connection` names a queue connection that isn’t defined.

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the connection that broadcasts use, read from `BROADCAST_CONNECTION`. The default is `discard`, which delivers nothing.

<a id="structfield.connections"></a>

[§](#structfield.connections)`connections: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>ConnectionConfig</code>](enum.ConnectionConfig.md)`>`

The connections, keyed by the names the application gives them.

<a id="structfield.queue_connection"></a>

[§](#structfield.queue_connection)`queue_connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The queue connection for broadcast jobs, read from `BROADCAST_QUEUE_CONNECTION`. `None` uses the default queue connection.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The queue for broadcast jobs, read from `BROADCAST_QUEUE`. `None` uses the queue connection’s default queue.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Broadcasting"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#49)

### `impl Broadcasting`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#53)

#### `pub fn from_env(env: &Env) -> Broadcasting`

Reads the section from `BROADCAST_CONNECTION`, `BROADCAST_QUEUE_CONNECTION`, and `BROADCAST_QUEUE`, and reads the `reverb` connection with [`Reverb::from_env`](struct.Reverb.md#method.from_env "associated function laravel::config::broadcasting::Reverb::from_env"). A missing or empty `BROADCAST_CONNECTION` selects `discard`.

<a id="method.add_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#74)

#### `pub fn add_connection( &mut self, name: impl Into<String>, connection: impl Into<ConnectionConfig>, ) -> &mut Broadcasting`

Adds a named connection, replacing any connection with that name.

``` rust
use laravel::config::broadcasting::{Broadcasting, Reverb};

let mut broadcasting = Broadcasting::default();
broadcasting.add_connection("reverb", Reverb::new("app", "key", "secret"));
broadcasting.default = "reverb".into();
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Broadcasting"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#19)

### `impl Clone for Broadcasting`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#19)

#### `fn clone(&self) -> Broadcasting`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Broadcasting"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#19)

### `impl Debug for Broadcasting`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#19)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Broadcasting"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#34)

### `impl Default for Broadcasting`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#35)

#### `fn default() -> Broadcasting`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
