> Laravel Rust 0.1.4 · `laravel::session::MemoryStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/struct.MemoryStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#321)

[laravel](../index.md)::[session](index.md)

# Struct MemoryStore 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#321)

``` rust
pub struct MemoryStore { /* private fields */ }
```

Keeps sessions in memory, for tests. This store is the `memory` driver.

Clones share the same sessions, and the sessions are lost when the process exits.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#320)

### `impl Clone for MemoryStore`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#320)

#### `fn clone(&self) -> MemoryStore`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#320)

### `impl Debug for MemoryStore`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#320)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#320)

### `impl Default for MemoryStore`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#320)

#### `fn default() -> MemoryStore`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-SessionStore-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#339)

### `impl SessionStore for MemoryStore`

<a id="method.read"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#340)

#### `async fn read( &self, id: &str, lifetime: Duration, ) -> Result<Option<String>, Error>`

The payload of the session `id`. Returns `None` when the session is missing or has been idle longer than `lifetime`. [Read more](trait.SessionStore.md#tymethod.read)

<a id="method.write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#348)

#### `async fn write( &self, id: &str, payload: String, _lifetime: Duration, identity: &Identity, write: Write, ) -> Result<(), Error>`

Store a session’s payload. Stores that expire data themselves may use `lifetime`. Stores that keep who a session belongs to may use `identity`, which describes the request that saves the session. [Read more](trait.SessionStore.md#tymethod.write)

<a id="method.destroy"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#370)

#### `async fn destroy(&self, id: &str) -> Result<(), Error>`

Remove the session `id`, such as after its ID was regenerated. [Read more](trait.SessionStore.md#tymethod.destroy)

<a id="method.destroy_others"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#375)

#### `async fn destroy_others( &self, user_id: &Value, except: &str, ) -> Result<(), Error>`

Remove every session of the user whose ID is `user_id`, as [`Identity::user_id`](struct.Identity.md#method.user_id "method laravel::session::Identity::user_id") gives it, except the session `except`. [Read more](trait.SessionStore.md#method.destroy_others)

<a id="method.collect_garbage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#381)

#### `async fn collect_garbage(&self, lifetime: Duration) -> Result<(), Error>`

Remove sessions that have been idle longer than `lifetime`. [`StartSession`](struct.StartSession.md "struct laravel::session::StartSession") calls this method on the requests that the session config’s lottery picks. The default does nothing, for stores that expire data themselves. [Read more](trait.SessionStore.md#method.collect_garbage)
