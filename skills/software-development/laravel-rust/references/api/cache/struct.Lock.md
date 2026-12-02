> Laravel Rust 0.1.4 · `laravel::cache::Lock` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.Lock.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#48)

[laravel](../index.md)::[cache](index.md)

# Struct Lock 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#48)

``` rust
pub struct Lock { /* private fields */ }
```

A named lock in a cache store, held by its owner until it’s released or its duration passes.

Only one owner holds a lock at a time, across every process using the store. Getting a `Lock` does no I/O. The [`acquire`](#method.acquire "method laravel::cache::Lock::acquire"), [`get`](#method.get "method laravel::cache::Lock::get"), and [`block`](#method.block "method laravel::cache::Lock::block") methods take the lock.

``` rust
use laravel::cache;
use laravel::time::ToSpan;

let lock = cache::lock("reports", 10.seconds())?;

if lock.acquire().await? {
    // Held for up to 10 seconds...

    lock.release().await?;
}

// Released when the callback finishes...
cache::lock("reports", 10.seconds())?
    .get(|| async { Ok(()) })
    .await?;
```

A lock’s operations panic outside the application, as a [`Repository`](struct.Repository.md "struct laravel::cache::Repository")’s do.

[`get`](#method.get "method laravel::cache::Lock::get") releases the lock even when its caller stops waiting, such as a request that times out. Otherwise, dropping a lock doesn’t release it, and neither does a panic in the task holding it. In those cases, the lock stays held until its duration passes. Choose a duration longer than the work the lock protects, or [refresh](#method.refresh "method laravel::cache::Lock::refresh") the lock.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#57)

### `impl Lock`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#77)

#### `pub fn name(&self) -> &str`

The lock’s name, without the cache prefix.

<a id="method.owner"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#84)

#### `pub fn owner(&self) -> &str`

The owner token that identifies this lock’s holder. Pass it to another process, such as a queued job, to release the lock there with [`restore_lock`](struct.Repository.md#method.restore_lock "method laravel::cache::Repository::restore_lock").

<a id="method.between_attempts"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#90)

#### `pub fn between_attempts(self, wait: impl Into<ZonedDateTimeArithmetic>) -> Lock`

Wait this long between attempts while [blocking](#method.block "method laravel::cache::Lock::block"). Defaults to 250 milliseconds.

<a id="method.acquire"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#107)

#### `pub async fn acquire(&self) -> Result<bool, Error>`

Take the lock, unless it’s already held, and say whether it was taken. A lock this owner already holds isn’t taken again, so `acquire` returns `false`. To keep holding the lock, [refresh](#method.refresh "method laravel::cache::Lock::refresh") it instead.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the store can’t be written or doesn’t support locks, or when the lock’s duration is zero, as a [restored](struct.Repository.md#method.restore_lock "method laravel::cache::Repository::restore_lock") lock’s is.

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside an application context.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#139)

#### `pub async fn get<T, F, Fut>(&self, callback: F) -> Result<Option<T>, Error>`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> Fut, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>\>,

Take the lock, run the callback, and release the lock, even when the callback fails or the caller stops waiting. Returns `None` without running the callback when someone else holds the lock.

``` rust
use laravel::time::ToSpan;

let sent = laravel::cache::lock("invoices", 2.minutes())?
    .get(|| async { send_invoices().await })
    .await?;

if sent.is_none() {
    // Another process is sending them...
}
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails as [`acquire`](#method.acquire "method laravel::cache::Lock::acquire") and [`release`](#method.release "method laravel::cache::Lock::release") do, or with the callback’s error.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside an application context.

<a id="method.block"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#178)

#### `pub fn block(&self, wait: impl Into<ZonedDateTimeArithmetic>) -> Block<'_>`

Wait up to `wait` for the lock, trying again every [`between_attempts`](#method.between_attempts "method laravel::cache::Lock::between_attempts"). Await the returned [`Block`](struct.Block.md "struct laravel::cache::Block") to take the lock, or call [`get`](struct.Block.md#method.get "method laravel::cache::Block::get") on it to run a callback while holding the lock. Awaiting it fails with [`LockTimeout`](struct.LockTimeout.md "struct laravel::cache::LockTimeout") when the lock isn’t free in time.

``` rust
use laravel::cache::{self, LockTimeout};
use laravel::time::ToSpan;

let lock = cache::lock("reports", 10.seconds())?;

match lock.block(5.seconds()).await {
    Ok(()) => {
        // Held, after waiting up to 5 seconds...
        lock.release().await?;
    }
    Err(error) if error.is::<LockTimeout>() => {
        // Still held by someone else...
    }
    Err(error) => return Err(error),
}

let report = lock.block(5.seconds()).get(|| async { Ok("generated") }).await?;
```

<a id="method.release"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#194)

#### `pub async fn release(&self) -> Result<bool, Error>`

Release the lock if this owner holds it, and say whether it did.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the store can’t be written, or when it doesn’t support locks.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics outside an application context.

<a id="method.force_release"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#207)

#### `pub async fn force_release(&self) -> Result<(), Error>`

Release the lock, whoever holds it.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when the store can’t be written, or when it doesn’t support locks.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics outside an application context.

<a id="method.refresh"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#222)

#### `pub async fn refresh(&self) -> Result<bool, Error>`

Extend the lock to its duration from now, if this owner still holds it, and say whether it was extended.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the store can’t be written or doesn’t support locks, or when the lock’s duration is zero. Refresh a restored lock with [`refresh_for`](#method.refresh_for "method laravel::cache::Lock::refresh_for").

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics outside an application context.

<a id="method.refresh_for"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#236)

#### `pub async fn refresh_for( &self, ttl: impl Into<ZonedDateTimeArithmetic>, ) -> Result<bool, Error>`

Extend the lock to `ttl` from now, if this owner still holds it, and say whether it was extended.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails when the store can’t be written or doesn’t support locks, or when `ttl` is zero.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics outside an application context.

<a id="method.is_locked"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#251)

#### `pub async fn is_locked(&self) -> Result<bool, Error>`

Whether anyone holds the lock.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails when the store can’t be read, or when it doesn’t support locks.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics outside an application context.

<a id="method.is_owned"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#264)

#### `pub async fn is_owned(&self) -> Result<bool, Error>`

Whether this owner holds the lock.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails when the store can’t be read, or when it doesn’t support locks.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#47)

### `impl Clone for Lock`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#47)

#### `fn clone(&self) -> Lock`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Lock"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#373)

### `impl Debug for Lock`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#374)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
