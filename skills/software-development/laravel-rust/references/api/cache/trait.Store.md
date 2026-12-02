> Laravel Rust 0.1.4 · `laravel::cache::Store` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/trait.Store.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#68)

[laravel](../index.md)::[cache](index.md)

# Trait Store 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#68)

``` rust
pub trait Store:
    Send
    + Sync
    + 'static {
    // Required methods
    fn get(
        &self,
        key: &str,
    ) -> impl Future<Output = Result<Option<String>, Error>> + Send;
    fn put(
        &self,
        key: &str,
        value: String,
        ttl: Duration,
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn add(
        &self,
        key: &str,
        value: String,
        ttl: Duration,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn increment(
        &self,
        key: &str,
        by: i64,
    ) -> impl Future<Output = Result<Option<i64>, Error>> + Send;
    fn forget(
        &self,
        key: &str,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn flush(&self) -> impl Future<Output = Result<(), Error>> + Send;

    // Provided methods
    fn increment_or_add(
        &self,
        key: &str,
        by: i64,
        ttl: Duration,
    ) -> impl Future<Output = Result<i64, Error>> + Send { ... }
    fn compare_and_swap(
        &self,
        key: &str,
        current: Option<&str>,
        new: String,
        ttl: Duration,
    ) -> impl Future<Output = Result<bool, Error>> + Send { ... }
    fn touch(
        &self,
        key: &str,
        ttl: Duration,
    ) -> impl Future<Output = Result<bool, Error>> + Send { ... }
    fn many(
        &self,
        keys: &[String],
    ) -> impl Future<Output = Result<Vec<Option<String>>, Error>> + Send { ... }
    fn put_many(
        &self,
        values: Vec<(String, String)>,
        ttl: Duration,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
    fn prune(&self) -> impl Future<Output = Result<bool, Error>> + Send { ... }
    fn acquire_lock(
        &self,
        name: &str,
        owner: &str,
        ttl: Duration,
    ) -> impl Future<Output = Result<bool, Error>> + Send { ... }
    fn release_lock(
        &self,
        name: &str,
        owner: &str,
    ) -> impl Future<Output = Result<bool, Error>> + Send { ... }
    fn force_release_lock(
        &self,
        name: &str,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
    fn refresh_lock(
        &self,
        name: &str,
        owner: &str,
        ttl: Duration,
    ) -> impl Future<Output = Result<bool, Error>> + Send { ... }
    fn lock_owner(
        &self,
        name: &str,
    ) -> impl Future<Output = Result<Option<String>, Error>> + Send { ... }
}
```

A cache backend that keeps encoded values by key. Every cache driver creates one.

The framework provides [`MemoryStore`](struct.MemoryStore.md "struct laravel::cache::MemoryStore"), [`DiscardStore`](struct.DiscardStore.md "struct laravel::cache::DiscardStore"), and database and Redis stores. To add another, implement this trait and register a named factory with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::cache::Drivers::extend"):

``` rust
use std::time::Duration;

use laravel::cache::Store;

struct MemcachedStore { /* a client */ }

impl Store for MemcachedStore {
    async fn get(&self, key: &str) -> laravel::Result<Option<String>> {
        // get key...
    }

    async fn put(&self, key: &str, value: String, ttl: Duration) -> laravel::Result<()> {
        // set key 0 ttl value...
    }

    async fn add(&self, key: &str, value: String, ttl: Duration) -> laravel::Result<bool> {
        // add key 0 ttl value...
    }

    async fn increment(&self, key: &str, by: i64) -> laravel::Result<Option<i64>> {
        // incr key by, which misses when the key doesn't exist...
    }

    async fn forget(&self, key: &str) -> laravel::Result<bool> {
        // delete key...
    }

    async fn flush(&self) -> laravel::Result<()> {
        // flush_all...
    }
}
```

Keys arrive with the cache prefix already applied. Values are JSON that the [`Repository`](struct.Repository.md "struct laravel::cache::Repository") encodes. An integer is stored as its decimal digits, so a store can increment it in place. Every value arrives with a TTL, which is never zero.

By default, `increment_or_add`, `touch`, `many`, and `put_many` call the required methods. A store may override them to do the work in one step. `compare_and_swap` fails by default, and [rate limiting](../rate_limit/index.md "mod laravel::rate_limit") needs it.

[Locks](struct.Lock.md "struct laravel::cache::Lock") are optional. A store supports them by implementing the five lock methods, from [`acquire_lock`](#method.acquire_lock "method laravel::cache::Store::acquire_lock") to [`lock_owner`](#method.lock_owner "method laravel::cache::Store::lock_owner"), which fail by default. Lock names arrive with the cache prefix already applied. An owner is a random token that identifies one [`Lock`](struct.Lock.md "struct laravel::cache::Lock").

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.get"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#75)

#### `fn get( &self, key: &str, ) -> impl Future<Output = Result<Option<String>, Error>> + Send`

The value of a key that hasn’t expired.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the store can’t be read. A missing or expired key returns `None` rather than an error.

<a id="tymethod.put"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#82)

#### `fn put( &self, key: &str, value: String, ttl: Duration, ) -> impl Future<Output = Result<(), Error>> + Send`

Store a value, replacing any value and expiry the key had.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the store can’t be written.

<a id="tymethod.add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#89)

#### `fn add( &self, key: &str, value: String, ttl: Duration, ) -> impl Future<Output = Result<bool, Error>> + Send`

Store a value only when the key has none, atomically, and say whether it was stored.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the store can’t be written.

<a id="tymethod.increment"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#97)

#### `fn increment( &self, key: &str, by: i64, ) -> impl Future<Output = Result<Option<i64>, Error>> + Send`

Add `by` to an integer value atomically, keeping its expiry, and return the result. A missing or expired key returns `None` and stays missing.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when the store can’t be written, when the value isn’t an integer, or on overflow.

<a id="tymethod.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#104)

#### `fn forget(&self, key: &str) -> impl Future<Output = Result<bool, Error>> + Send`

Remove a key, and say whether it had a value that hadn’t expired.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the store can’t be written.

<a id="tymethod.flush"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#111)

#### `fn flush(&self) -> impl Future<Output = Result<(), Error>> + Send`

Remove every value in the store, whatever its prefix. Locks stay held.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails when the store can’t be written.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.increment_or_add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#120)

#### `fn increment_or_add( &self, key: &str, by: i64, ttl: Duration, ) -> impl Future<Output = Result<i64, Error>> + Send`

Add `by` to an integer value, keeping its expiry, or [add](#tymethod.add "method laravel::cache::Store::add") `by` for `ttl` when the key has no value, and return the result. By default, it tries `increment` and then `add`, and tries both again if another caller changed the key in between.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails when the store can’t be written, when the value isn’t an integer, or on overflow.

<a id="method.compare_and_swap"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#148)

#### `fn compare_and_swap( &self, key: &str, current: Option<&str>, new: String, ttl: Duration, ) -> impl Future<Output = Result<bool, Error>> + Send`

Store `new` for `ttl` only when the key’s value is `current`, atomically, and say whether it was stored. A `current` of `None` means the key has no value that hasn’t expired, as with [`add`](#tymethod.add "method laravel::cache::Store::add").

[Rate limiting](../rate_limit/index.md "mod laravel::rate_limit") needs it. By default it fails, so a store that doesn’t implement it can’t rate limit.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails when the store can’t be read or written, or when it doesn’t implement `compare_and_swap`.

<a id="method.touch"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#173)

#### `fn touch( &self, key: &str, ttl: Duration, ) -> impl Future<Output = Result<bool, Error>> + Send`

Give a value that hasn’t expired a new expiry, `ttl` from now, and say whether the key had a value. By default, `touch` reads the value and stores it again. A store can override `touch` to do it in one step.

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Fails when the store can’t be read or written.

<a id="method.many"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#189)

#### `fn many( &self, keys: &[String], ) -> impl Future<Output = Result<Vec<Option<String>>, Error>> + Send`

The values of several keys, in the order of `keys`. By default, `many` reads each key in turn.

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Fails when the store can’t be read.

<a id="method.put_many"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#205)

#### `fn put_many( &self, values: Vec<(String, String)>, ttl: Duration, ) -> impl Future<Output = Result<(), Error>> + Send`

Store several values with one expiry. By default, `put_many` stores each value in turn.

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Fails when the store can’t be written.

<a id="method.prune"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#222)

#### `fn prune(&self) -> impl Future<Output = Result<bool, Error>> + Send`

Remove expired values and locks now, and return whether the store prunes entries itself rather than expiring them automatically. Returns `false` by default, for stores that expire data themselves.

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Fails when the store can’t be written.

<a id="method.acquire_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#232)

#### `fn acquire_lock( &self, name: &str, owner: &str, ttl: Duration, ) -> impl Future<Output = Result<bool, Error>> + Send`

Take a lock for `owner` until `ttl` passes, unless the lock is already held, and say whether it was taken.

<a id="errors-12"></a>

##### [§](#errors-12)Errors

Fails when the store can’t be written, or when it doesn’t support locks.

<a id="method.release_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#242)

#### `fn release_lock( &self, name: &str, owner: &str, ) -> impl Future<Output = Result<bool, Error>> + Send`

Release a lock if `owner` holds it, and say whether it was released.

<a id="errors-13"></a>

##### [§](#errors-13)Errors

Fails when the store can’t be written, or when it doesn’t support locks.

<a id="method.force_release_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#252)

#### `fn force_release_lock( &self, name: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Release a lock, whoever holds it.

<a id="errors-14"></a>

##### [§](#errors-14)Errors

Fails when the store can’t be written, or when it doesn’t support locks.

<a id="method.refresh_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#263)

#### `fn refresh_lock( &self, name: &str, owner: &str, ttl: Duration, ) -> impl Future<Output = Result<bool, Error>> + Send`

Extend a lock that `owner` holds and that hasn’t expired to `ttl` from now, and say whether it was extended.

<a id="errors-15"></a>

##### [§](#errors-15)Errors

Fails when the store can’t be written, or when it doesn’t support locks.

<a id="method.lock_owner"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#273)

#### `fn lock_owner( &self, name: &str, ) -> impl Future<Output = Result<Option<String>, Error>> + Send`

The owner of a lock that’s held and hasn’t expired.

<a id="errors-16"></a>

##### [§](#errors-16)Errors

Fails when the store can’t be read, or when it doesn’t support locks.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Store-for-Arc%3CS%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#279)

### impl\<S\> [Store](trait.Store.md) for [Arc](https://doc.rust-lang.org/nightly/alloc/rcs/arc/struct.Arc.html)\<S\>

where S: [Store](trait.Store.md),

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#280)

#### `async fn get(&self, key: &str) -> Result<Option<String>, Error>`

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#284)

#### `async fn put( &self, key: &str, value: String, ttl: Duration, ) -> Result<(), Error>`

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#288)

#### `async fn add( &self, key: &str, value: String, ttl: Duration, ) -> Result<bool, Error>`

<a id="method.increment"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#292)

#### `async fn increment(&self, key: &str, by: i64) -> Result<Option<i64>, Error>`

<a id="method.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#296)

#### `async fn forget(&self, key: &str) -> Result<bool, Error>`

<a id="method.flush"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#300)

#### `async fn flush(&self) -> Result<(), Error>`

<a id="method.increment_or_add-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#304)

#### `async fn increment_or_add( &self, key: &str, by: i64, ttl: Duration, ) -> Result<i64, Error>`

<a id="method.compare_and_swap-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#308)

#### `async fn compare_and_swap( &self, key: &str, current: Option<&str>, new: String, ttl: Duration, ) -> Result<bool, Error>`

<a id="method.touch-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#312)

#### `async fn touch(&self, key: &str, ttl: Duration) -> Result<bool, Error>`

<a id="method.many-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#316)

#### `async fn many(&self, keys: &[String]) -> Result<Vec<Option<String>>, Error>`

<a id="method.put_many-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#320)

#### `async fn put_many( &self, values: Vec<(String, String)>, ttl: Duration, ) -> Result<(), Error>`

<a id="method.prune-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#324)

#### `async fn prune(&self) -> Result<bool, Error>`

<a id="method.acquire_lock-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#328)

#### `async fn acquire_lock( &self, name: &str, owner: &str, ttl: Duration, ) -> Result<bool, Error>`

<a id="method.release_lock-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#332)

#### `async fn release_lock(&self, name: &str, owner: &str) -> Result<bool, Error>`

<a id="method.force_release_lock-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#336)

#### `async fn force_release_lock(&self, name: &str) -> Result<(), Error>`

<a id="method.refresh_lock-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#340)

#### `async fn refresh_lock( &self, name: &str, owner: &str, ttl: Duration, ) -> Result<bool, Error>`

<a id="method.lock_owner-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#344)

#### `async fn lock_owner(&self, name: &str) -> Result<Option<String>, Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Store-for-DiscardStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/store.rs#356)

### `impl Store for DiscardStore`

<a id="impl-Store-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/memory.rs#80)

### `impl Store for MemoryStore`
