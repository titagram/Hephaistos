> Laravel Rust 0.1.4 · `laravel::cache::Block` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.Block.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#390)

[laravel](../index.md)::[cache](index.md)

# Struct Block 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#390)

``` rust
pub struct Block<'a> { /* private fields */ }
```

A wait for a [`Lock`](struct.Lock.md "struct laravel::cache::Lock"), which [`Lock::block`](struct.Lock.md#method.block "method laravel::cache::Lock::block") returns. Await it to take the lock, or call [`get`](#method.get "method laravel::cache::Block::get") to run a callback while holding the lock.

Awaiting a `Block` fails with [`LockTimeout`](struct.LockTimeout.md "struct laravel::cache::LockTimeout") when the lock isn’t free within the wait, and otherwise fails as [`Lock::acquire`](struct.Lock.md#method.acquire "method laravel::cache::Lock::acquire") does. Awaiting it outside an application context panics.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#395)

### `impl Block<'_>`

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#407)

#### `pub async fn get<T, F, Fut>(self, callback: F) -> Result<T, Error>`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> Fut, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>\>,

Take the lock, run the callback, and release the lock, even when the callback fails or the caller stops waiting. Returns the callback’s value.

<a id="errors"></a>

##### [§](#errors)Errors

Fails with [`LockTimeout`](struct.LockTimeout.md "struct laravel::cache::LockTimeout"), a `423 Locked` error, when the lock isn’t free in time. Also fails as [`Lock::acquire`](struct.Lock.md#method.acquire "method laravel::cache::Lock::acquire") and [`Lock::release`](struct.Lock.md#method.release "method laravel::cache::Lock::release") do, or with the callback’s error.

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#388)

### impl\<'a\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Block](struct.Block.md)\<'a\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#388)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#447)

### impl\<'a\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [Block](struct.Block.md)\<'a\>

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#448)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#449)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<(), Error>> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#451)

#### `fn into_future(self) -> <Block<'a> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
