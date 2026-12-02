> Laravel Rust 0.1.4 · `laravel::redis::PendingScript` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/struct.PendingScript.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#56)

[laravel](../index.md)::[redis](index.md)

# Struct PendingScript 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#56)

``` rust
pub struct PendingScript<T> { /* private fields */ }
```

A Lua script that [`Connection::eval`](struct.Connection.md#method.eval "method laravel::redis::Connection::eval") is building. Add keys with [`key`](#method.key "method laravel::redis::PendingScript::key") and other values with [`arg`](#method.arg "method laravel::redis::PendingScript::arg"), then `.await` it for the script’s return value, decoded as `T`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingScript%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#73)

### impl\<T\> [PendingScript](struct.PendingScript.md)\<T\>

<a id="method.key"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#85)

#### `pub fn key(self, key: impl ToRedisArgs) -> PendingScript<T>`

Add a key, which the script reads from `KEYS`. A collection, such as a `Vec`, adds one key per item.

<a id="method.arg"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#91)

#### `pub fn arg(self, arg: impl ToRedisArgs) -> PendingScript<T>`

Add a value, which the script reads from `ARGV`. A collection, such as a `Vec`, adds one value per item.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingScript%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#64)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingScript](struct.PendingScript.md)\<T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#65)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingScript%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#97)

### impl\<T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingScript](struct.PendingScript.md)\<T\>

where T: [FromRedisValue](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/trait.FromRedisValue.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#98)

#### `type Output = Result<T, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#99)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<T, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#101)

#### `fn into_future(self) -> <PendingScript<T> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
