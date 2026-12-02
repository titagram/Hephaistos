> Laravel Rust 0.1.4 · `laravel::cache::MemoryStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.MemoryStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#16)

[laravel](../index.md)::[cache](index.md)

# Struct MemoryStore 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#16)

``` rust
pub struct MemoryStore { /* private fields */ }
```

A store that keeps values in this process’s memory. `MemoryStore` is the `memory` driver.

Each application has its own memory store, so tests never see each other’s values, and other processes never see this one’s. Clones share the values. The store removes an expired value when it reads it, and removes every expired value after a batch of writes, so memory doesn’t grow with keys that are never read again. The store keeps locks apart from values, so flushing the store leaves the locks alone.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#15)

### `impl Clone for MemoryStore`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#15)

#### `fn clone(&self) -> MemoryStore`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#15)

### `impl Debug for MemoryStore`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#15)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#15)

### `impl Default for MemoryStore`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#15)

#### `fn default() -> MemoryStore`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Store-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#80)

### `impl Store for MemoryStore`

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#81)

#### `async fn get(&self, key: &str) -> Result<Option<String>, Error>`

The value of a key that hasn’t expired. [Read more](trait.Store.md#tymethod.get)

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#87)

#### `async fn put( &self, key: &str, value: String, ttl: Duration, ) -> Result<(), Error>`

Store a value, replacing any value and expiry the key had. [Read more](trait.Store.md#tymethod.put)

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#94)

#### `async fn add( &self, key: &str, value: String, ttl: Duration, ) -> Result<bool, Error>`

Store a value only when the key has none, atomically, and say whether it was stored. [Read more](trait.Store.md#tymethod.add)

<a id="method.increment"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#106)

#### `async fn increment(&self, key: &str, by: i64) -> Result<Option<i64>, Error>`

Add `by` to an integer value atomically, keeping its expiry, and return the result. A missing or expired key returns `None` and stays missing. [Read more](trait.Store.md#tymethod.increment)

<a id="method.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#119)

#### `async fn forget(&self, key: &str) -> Result<bool, Error>`

Remove a key, and say whether it had a value that hadn’t expired. [Read more](trait.Store.md#tymethod.forget)

<a id="method.flush"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#129)

#### `async fn flush(&self) -> Result<(), Error>`

Remove every value in the store, whatever its prefix. Locks stay held. [Read more](trait.Store.md#tymethod.flush)

<a id="method.increment_or_add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#135)

#### `async fn increment_or_add( &self, key: &str, by: i64, ttl: Duration, ) -> Result<i64, Error>`

Add `by` to an integer value, keeping its expiry, or [add](trait.Store.md#tymethod.add "method laravel::cache::Store::add") `by` for `ttl` when the key has no value, and return the result. By default, it tries `increment` and then `add`, and tries both again if another caller changed the key in between. [Read more](trait.Store.md#method.increment_or_add)

<a id="method.compare_and_swap"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#149)

#### `async fn compare_and_swap( &self, key: &str, current: Option<&str>, new: String, ttl: Duration, ) -> Result<bool, Error>`

Store `new` for `ttl` only when the key’s value is `current`, atomically, and say whether it was stored. A `current` of `None` means the key has no value that hasn’t expired, as with [`add`](trait.Store.md#tymethod.add "method laravel::cache::Store::add"). [Read more](trait.Store.md#method.compare_and_swap)

<a id="method.touch"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#161)

#### `async fn touch(&self, key: &str, ttl: Duration) -> Result<bool, Error>`

Give a value that hasn’t expired a new expiry, `ttl` from now, and say whether the key had a value. By default, `touch` reads the value and stores it again. A store can override `touch` to do it in one step. [Read more](trait.Store.md#method.touch)

<a id="method.many"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#173)

#### `async fn many(&self, keys: &[String]) -> Result<Vec<Option<String>>, Error>`

The values of several keys, in the order of `keys`. By default, `many` reads each key in turn. [Read more](trait.Store.md#method.many)

<a id="method.put_many"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#183)

#### `async fn put_many( &self, values: Vec<(String, String)>, ttl: Duration, ) -> Result<(), Error>`

Store several values with one expiry. By default, `put_many` stores each value in turn. [Read more](trait.Store.md#method.put_many)

<a id="method.prune"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#193)

#### `async fn prune(&self) -> Result<bool, Error>`

Remove expired values and locks now, and return whether the store prunes entries itself rather than expiring them automatically. Returns `false` by default, for stores that expire data themselves. [Read more](trait.Store.md#method.prune)

<a id="method.acquire_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#202)

#### `async fn acquire_lock( &self, name: &str, owner: &str, ttl: Duration, ) -> Result<bool, Error>`

Take a lock for `owner` until `ttl` passes, unless the lock is already held, and say whether it was taken. [Read more](trait.Store.md#method.acquire_lock)

<a id="method.release_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#216)

#### `async fn release_lock(&self, name: &str, owner: &str) -> Result<bool, Error>`

Release a lock if `owner` holds it, and say whether it was released. [Read more](trait.Store.md#method.release_lock)

<a id="method.force_release_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#228)

#### `async fn force_release_lock(&self, name: &str) -> Result<(), Error>`

Release a lock, whoever holds it. [Read more](trait.Store.md#method.force_release_lock)

<a id="method.refresh_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#234)

#### `async fn refresh_lock( &self, name: &str, owner: &str, ttl: Duration, ) -> Result<bool, Error>`

Extend a lock that `owner` holds and that hasn’t expired to `ttl` from now, and say whether it was extended. [Read more](trait.Store.md#method.refresh_lock)

<a id="method.lock_owner"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#246)

#### `async fn lock_owner(&self, name: &str) -> Result<Option<String>, Error>`

The owner of a lock that’s held and hasn’t expired. [Read more](trait.Store.md#method.lock_owner)
