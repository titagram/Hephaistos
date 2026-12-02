> Laravel Rust 0.1.4 · `laravel::cache::DiscardStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.DiscardStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#354)

[laravel](../index.md)::[cache](index.md)

# Struct DiscardStore 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#354)

``` rust
pub struct DiscardStore;
```

A store that keeps nothing, so every read misses. `DiscardStore` is the `discard` driver.

`add` returns `false`, and `increment` returns `None`. Acquiring or releasing one of its locks always succeeds, so its locks exclude nothing.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DiscardStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#353)

### `impl Clone for DiscardStore`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#353)

#### `fn clone(&self) -> DiscardStore`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-DiscardStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#353)

### `impl Copy for DiscardStore`

<a id="impl-Debug-for-DiscardStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#353)

### `impl Debug for DiscardStore`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#353)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-DiscardStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#353)

### `impl Default for DiscardStore`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#353)

#### `fn default() -> DiscardStore`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Store-for-DiscardStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#356)

### `impl Store for DiscardStore`

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#357)

#### `async fn get(&self, _key: &str) -> Result<Option<String>, Error>`

The value of a key that hasn’t expired. [Read more](trait.Store.md#tymethod.get)

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#361)

#### `async fn put( &self, _key: &str, _value: String, _ttl: Duration, ) -> Result<(), Error>`

Store a value, replacing any value and expiry the key had. [Read more](trait.Store.md#tymethod.put)

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#365)

#### `async fn add( &self, _key: &str, _value: String, _ttl: Duration, ) -> Result<bool, Error>`

Store a value only when the key has none, atomically, and say whether it was stored. [Read more](trait.Store.md#tymethod.add)

<a id="method.increment"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#369)

#### `async fn increment(&self, _key: &str, _by: i64) -> Result<Option<i64>, Error>`

Add `by` to an integer value atomically, keeping its expiry, and return the result. A missing or expired key returns `None` and stays missing. [Read more](trait.Store.md#tymethod.increment)

<a id="method.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#373)

#### `async fn forget(&self, _key: &str) -> Result<bool, Error>`

Remove a key, and say whether it had a value that hadn’t expired. [Read more](trait.Store.md#tymethod.forget)

<a id="method.flush"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#377)

#### `async fn flush(&self) -> Result<(), Error>`

Remove every value in the store, whatever its prefix. Locks stay held. [Read more](trait.Store.md#tymethod.flush)

<a id="method.increment_or_add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#381)

#### `async fn increment_or_add( &self, _key: &str, by: i64, _ttl: Duration, ) -> Result<i64, Error>`

Add `by` to an integer value, keeping its expiry, or [add](trait.Store.md#tymethod.add "method laravel::cache::Store::add") `by` for `ttl` when the key has no value, and return the result. By default, it tries `increment` and then `add`, and tries both again if another caller changed the key in between. [Read more](trait.Store.md#method.increment_or_add)

<a id="method.compare_and_swap"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#385)

#### `async fn compare_and_swap( &self, _key: &str, current: Option<&str>, _new: String, _ttl: Duration, ) -> Result<bool, Error>`

Store `new` for `ttl` only when the key’s value is `current`, atomically, and say whether it was stored. A `current` of `None` means the key has no value that hasn’t expired, as with [`add`](trait.Store.md#tymethod.add "method laravel::cache::Store::add"). [Read more](trait.Store.md#method.compare_and_swap)

<a id="method.acquire_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#389)

#### `async fn acquire_lock( &self, _name: &str, _owner: &str, _ttl: Duration, ) -> Result<bool, Error>`

Take a lock for `owner` until `ttl` passes, unless the lock is already held, and say whether it was taken. [Read more](trait.Store.md#method.acquire_lock)

<a id="method.release_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#393)

#### `async fn release_lock(&self, _name: &str, _owner: &str) -> Result<bool, Error>`

Release a lock if `owner` holds it, and say whether it was released. [Read more](trait.Store.md#method.release_lock)

<a id="method.force_release_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#397)

#### `async fn force_release_lock(&self, _name: &str) -> Result<(), Error>`

Release a lock, whoever holds it. [Read more](trait.Store.md#method.force_release_lock)

<a id="method.refresh_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#401)

#### `async fn refresh_lock( &self, _name: &str, _owner: &str, _ttl: Duration, ) -> Result<bool, Error>`

Extend a lock that `owner` holds and that hasn’t expired to `ttl` from now, and say whether it was extended. [Read more](trait.Store.md#method.refresh_lock)

<a id="method.lock_owner"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#405)

#### `async fn lock_owner(&self, _name: &str) -> Result<Option<String>, Error>`

The owner of a lock that’s held and hasn’t expired. [Read more](trait.Store.md#method.lock_owner)

<a id="method.touch"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#173)

#### `fn touch( &self, key: &str, ttl: Duration, ) -> impl Future<Output = Result<bool, Error>> + Send`

Give a value that hasn’t expired a new expiry, `ttl` from now, and say whether the key had a value. By default, `touch` reads the value and stores it again. A store can override `touch` to do it in one step. [Read more](trait.Store.md#method.touch)

<a id="method.many"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#189)

#### `fn many( &self, keys: &[String], ) -> impl Future<Output = Result<Vec<Option<String>>, Error>> + Send`

The values of several keys, in the order of `keys`. By default, `many` reads each key in turn. [Read more](trait.Store.md#method.many)

<a id="method.put_many"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#205)

#### `fn put_many( &self, values: Vec<(String, String)>, ttl: Duration, ) -> impl Future<Output = Result<(), Error>> + Send`

Store several values with one expiry. By default, `put_many` stores each value in turn. [Read more](trait.Store.md#method.put_many)

<a id="method.prune"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#222)

#### `fn prune(&self) -> impl Future<Output = Result<bool, Error>> + Send`

Remove expired values and locks now, and return whether the store prunes entries itself rather than expiring them automatically. Returns `false` by default, for stores that expire data themselves. [Read more](trait.Store.md#method.prune)
