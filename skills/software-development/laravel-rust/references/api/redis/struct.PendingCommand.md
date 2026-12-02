> Laravel Rust 0.1.4 · `laravel::redis::PendingCommand` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/struct.PendingCommand.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#14)

[laravel](../index.md)::[redis](index.md)

# Struct PendingCommand 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#14)

``` rust
pub struct PendingCommand<T> { /* private fields */ }
```

A command that [`Connection::command`](struct.Connection.md#method.command "method laravel::redis::Connection::command") is building. Add arguments with [`arg`](#method.arg "method laravel::redis::PendingCommand::arg"), then `.await` it for the reply, decoded as `T`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingCommand%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#28)

### impl\<T\> [PendingCommand](struct.PendingCommand.md)\<T\>

<a id="method.arg"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#38)

#### `pub fn arg(self, arg: impl ToRedisArgs) -> PendingCommand<T>`

Add an argument. A collection, such as a `Vec`, adds one argument per item.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingCommand%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#20)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingCommand](struct.PendingCommand.md)\<T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#21)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingCommand%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#44)

### impl\<T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingCommand](struct.PendingCommand.md)\<T\>

where T: [FromRedisValue](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/trait.FromRedisValue.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#45)

#### `type Output = Result<T, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#46)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<T, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/pending.rs#48)

#### `fn into_future(self) -> <PendingCommand<T> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
