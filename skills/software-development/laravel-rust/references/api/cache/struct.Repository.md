> Laravel Rust 0.1.4 · `laravel::cache::Repository` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.Repository.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#56)

[laravel](../index.md)::[cache](index.md)

# Struct Repository 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#56)

``` rust
pub struct Repository { /* private fields */ }
```

A named cache store that reads and writes typed values. [`laravel::cache::store`](fn.store.md "fn laravel::cache::store") returns one.

The repository encodes values as JSON, so it can cache anything Serde can serialize. Reading a value back as another type is an error rather than a miss, except in [`remember`](#method.remember "method laravel::cache::Repository::remember") and [`flexible`](#method.flexible "method laravel::cache::Repository::flexible"), which compute a new value. The repository prefixes every key with the cache prefix. Repositories are cheap to clone and share their store.

The repository stores `None` like any other value, so [`remember`](#method.remember "method laravel::cache::Repository::remember") doesn’t run again for a callback that returned `None`. Lifetimes in calendar units count from `laravel::now()` in UTC. Values expire on the application’s clock, so time travel in tests expires them, except in the Redis store, which expires values on Redis’s clock. The database store rounds expiration times up to its connection’s time precision.

Each key the repository reads, writes, or removes, and each flush, logs a `debug` line on the `laravel::cache` target with the store’s name, the key without the prefix, and `duration_ms`. Writes also log `ttl_seconds`. For `many` and `put_many`, each key’s line has the whole batch’s duration. Counters, `touch`, locks, and the keys `flexible` keeps for itself aren’t logged.

A repository’s operations panic outside the application. To use a repository in a task, spawn the task with [`laravel::task::spawn`](../task/fn.spawn.md "fn laravel::task::spawn"), not `tokio::spawn`.

``` rust
use laravel::time::ToSpan;

let reports = laravel::cache::store("reports")?;

let report: Report = reports
    .remember("monthly", 10.minutes(), || async { generate_report().await })
    .await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Repository"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#64)

### `impl Repository`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#77)

#### `pub fn name(&self) -> &str`

The store’s name, as configured.

<a id="method.memo"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#101)

#### `pub fn memo(&self) -> Repository`

This store with a memo, which remembers the values it reads for the rest of the current request, command, or scope. Reading a key again uses the remembered value instead of the store. The memo remembers misses too.

Writing a key through any repository for the store forgets the value remembered for that key, and flushing forgets every value. The repository doesn’t log a read of a remembered value as a cache hit or miss again. When another process writes a value, the next request’s memo reads it. Work spawned with [`laravel::task`](../task/index.md "mod laravel::task") shares its caller’s memo.

``` rust
let cache = laravel::cache::memo()?;

let settings: Option<Settings> = cache.get("settings").await?; // Reads the store...
let settings: Option<Settings> = cache.get("settings").await?; // Uses the remembered value...
```

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#117)

#### `pub async fn get<T>(&self, key: &str) -> Result<Option<T>, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

The value of a key, or `None` when it’s missing or expired.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the store can’t be read, or when the value can’t be read as a `T`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside an application context.

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#135)

#### `pub async fn has(&self, key: &str) -> Result<bool, Error>`

Whether a key has a value that hasn’t expired.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the store can’t be read.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside an application context.

<a id="method.many"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#156)

#### `pub async fn many<T>( &self, keys: impl IntoIterator<Item = impl AsRef<str>>, ) -> Result<Vec<Option<T>>, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

The values of several keys, in the order of `keys`, with `None` for each key that’s missing or expired. The database store reads them in one query.

``` rust
let users: Vec<Option<User>> = laravel::cache::many(["user:1", "user:2"]).await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the store can’t be read, or when a value can’t be read as a `T`.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics outside an application context.

<a id="method.pull"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#180)

#### `pub async fn pull<T>(&self, key: &str) -> Result<Option<T>, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

Remove a key and return the value it had.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when the store can’t be read or written, or when the value can’t be read as a `T`.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics outside an application context.

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#205)

#### `pub async fn put( &self, key: &str, value: impl Serialize, ttl: impl Into<ZonedDateTimeArithmetic>, ) -> Result<(), Error>`

Store a value for `ttl`, such as `5.minutes()` with [`ToSpan`](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.ToSpan.html "trait laravel::prelude::ToSpan") in scope, or a `std::time::Duration`. A zero TTL removes the key instead.

``` rust
use laravel::time::ToSpan;

laravel::cache::put("greeting", "Hello", 5.minutes()).await?;
```

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the value can’t be serialized, or when the store can’t be written.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics outside an application context.

<a id="method.put_many"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#243)

#### `pub async fn put_many<K, V>( &self, values: impl IntoIterator<Item = (K, V)>, ttl: impl Into<ZonedDateTimeArithmetic>, ) -> Result<(), Error>`

where K: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>, V: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

Store several values for `ttl`. A zero TTL removes the keys instead. The database store writes them in one query.

``` rust
use laravel::time::ToSpan;

laravel::cache::put_many([("user:1", "Taylor"), ("user:2", "Abigail")], 1.minute()).await?;
```

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails when a value can’t be serialized, or when the store can’t be written.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics outside an application context.

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#296)

#### `pub async fn add( &self, key: &str, value: impl Serialize, ttl: impl Into<ZonedDateTimeArithmetic>, ) -> Result<bool, Error>`

Store a value only when the key has none, and say whether it was stored. Checking and storing are one atomic operation, so concurrent callers can use `add` as a claim. A zero TTL stores nothing.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails when the value can’t be serialized, or when the store can’t be written.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics outside an application context.

<a id="method.increment"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#338)

#### `pub async fn increment(&self, key: &str, by: i64) -> Result<Option<i64>, Error>`

Add `by` to an integer value atomically, keeping its expiry, and return the result. A missing or expired key returns `None` and stays missing. To start a count, [`add`](#method.add "method laravel::cache::Repository::add") a starting value first.

``` rust
use laravel::time::ToSpan;

let cache = laravel::cache::store("database")?;
cache.add("visits", 0, 1.hour()).await?;
let visits = cache.increment("visits", 1).await?;
```

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails when the store can’t be written, when the value isn’t an integer, or on overflow.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics outside an application context.

<a id="method.increment_or_add"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#370)

#### `pub async fn increment_or_add( &self, key: &str, by: i64, ttl: impl Into<ZonedDateTimeArithmetic>, ) -> Result<i64, Error>`

Add `by` to an integer value atomically, keeping its expiry, and return the result.

When the key is missing or expired, `increment_or_add` [adds](#method.add "method laravel::cache::Repository::add") it with `by` as its value for `ttl` instead. The lifetime applies only when the key is added, so to refresh an existing key, use [`touch`](#method.touch "method laravel::cache::Repository::touch"). A negative `by` counts down. With a zero lifetime, only an existing value changes.

``` rust
use laravel::time::ToSpan;

let hits = laravel::cache::increment_or_add("hits:203.0.113.7", 1, 1.minute()).await?;
```

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Fails when the store can’t be written, when the value isn’t an integer, or on overflow.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics outside an application context.

<a id="method.decrement"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#414)

#### `pub async fn decrement(&self, key: &str, by: i64) -> Result<Option<i64>, Error>`

Subtract `by` from an integer value atomically. See [`increment`](#method.increment "method laravel::cache::Repository::increment").

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Fails when the store can’t be written, when the value isn’t an integer, or on overflow.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

Panics outside an application context.

<a id="method.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#431)

#### `pub async fn forget(&self, key: &str) -> Result<bool, Error>`

Remove a key, and say whether it had a value that hadn’t expired.

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Fails when the store can’t be written.

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics outside an application context.

<a id="method.touch"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#470)

#### `pub async fn touch( &self, key: &str, ttl: impl Into<ZonedDateTimeArithmetic>, ) -> Result<bool, Error>`

Give a value that hasn’t expired a new lifetime, `ttl` from now, without rewriting it, and say whether the key had a value. A zero lifetime removes the key instead.

``` rust
use laravel::time::ToSpan;

laravel::cache::touch("session:summary", 30.minutes()).await?;
```

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Fails when the store can’t be read or written.

<a id="panics-11"></a>

##### [§](#panics-11)Panics

Panics outside an application context.

<a id="method.remember"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#510)

#### `pub async fn remember<T, F, Fut>( &self, key: &str, ttl: impl Into<ZonedDateTimeArithmetic>, callback: F, ) -> Result<T, Error>`

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html), F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> Fut, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>\>,

The cached value of a key, or else the callback’s value, which `remember` stores for `ttl`.

Concurrent misses each run the callback. When the work must happen once, use [`add`](#method.add "method laravel::cache::Repository::add") as a claim. When the callback fails, `remember` returns its error and stores nothing. A cached value that can’t be read as a `T`, such as one cached before the type changed, counts as a miss, so the callback replaces it.

``` rust
use laravel::time::ToSpan;

let users: Vec<User> = laravel::cache::remember("users", 1.minute(), || async {
    find_users().await
}).await?;
```

<a id="errors-12"></a>

##### [§](#errors-12)Errors

Fails when the store can’t be read or written, or with the callback’s error.

<a id="panics-12"></a>

##### [§](#panics-12)Panics

Panics outside an application context.

<a id="method.flexible"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#568)

#### `pub async fn flexible<T, F, Fut>( &self, key: &str, fresh: impl Into<ZonedDateTimeArithmetic>, stale: impl Into<ZonedDateTimeArithmetic>, callback: F, ) -> Result<T, Error>`

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

The cached value of a key, served while it’s stale and refreshed in the background.

For `fresh` after the callback computes a value, `flexible` returns the cached value. After that, until `stale` has passed since the value was computed, `flexible` still returns the stale value at once, while a [background task](../task/fn.background.md "fn laravel::task::background") runs the callback and stores the new value. The task holds a [lock](#method.lock "method laravel::cache::Repository::lock"), so only one process refreshes the value. Once `stale` has passed, the value has expired, and the callback runs before `flexible` returns, as in [`remember`](#method.remember "method laravel::cache::Repository::remember").

``` rust
use laravel::time::ToSpan;

let stats: Stats = laravel::cache::flexible("stats", 5.seconds(), 10.seconds(), || async {
    compute_stats().await
}).await?;
```

The callback may run after the request has finished, so it must own what it uses. Clone or move values into it. When the background task fails, `flexible` reports the error instead of returning it. A cached value that can’t be read as a `T` counts as expired, as in `remember`.

<a id="errors-13"></a>

##### [§](#errors-13)Errors

Fails when the store can’t be read or written, or with the callback’s error when it runs before returning.

<a id="panics-13"></a>

##### [§](#panics-13)Panics

Panics outside an application context.

<a id="method.prune"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#611)

#### `pub async fn prune(&self) -> Result<bool, Error>`

Remove expired values and locks from the store now, and return whether the store prunes entries itself rather than expiring them automatically. The database store also prunes in the background, at most once per its `prune_every` interval. The memory store removes expired values as it writes new ones.

<a id="errors-14"></a>

##### [§](#errors-14)Errors

Fails when the store can’t be written.

<a id="method.flush"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#625)

#### `pub async fn flush(&self) -> Result<(), Error>`

Remove every value in the store, including values stored under other prefixes. Flushing a database store empties its table.

<a id="errors-15"></a>

##### [§](#errors-15)Errors

Fails when the store can’t be written.

<a id="panics-14"></a>

##### [§](#panics-14)Panics

Panics outside an application context.

<a id="method.lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#660)

#### `pub fn lock(&self, name: &str, ttl: impl Into<ZonedDateTimeArithmetic>) -> Lock`

A lock in this store, held for `ttl` once it’s taken. Creating the lock does no I/O.

``` rust
use laravel::time::ToSpan;

let lock = laravel::cache::store("database")?.lock("reports", 10.seconds());

if lock.acquire().await? {
    // Generate the reports...

    lock.release().await?;
}
```

<a id="method.restore_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#674)

#### `pub fn restore_lock(&self, name: &str, owner: &str) -> Lock`

A lock that `owner` holds, where `owner` is the token from another lock’s [`owner`](struct.Lock.md#method.owner "method laravel::cache::Lock::owner"). Use it to release or check the lock in another task or process, and refresh it with [`refresh_for`](struct.Lock.md#method.refresh_for "method laravel::cache::Lock::refresh_for").

``` rust
laravel::cache::restore_lock("processing", &owner)?.release().await?;
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Repository"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#55)

### `impl Clone for Repository`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#55)

#### `fn clone(&self) -> Repository`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Repository"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#911)

### `impl Debug for Repository`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/repository.rs#912)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
