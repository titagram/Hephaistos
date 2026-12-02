> Laravel Rust 0.1.4 · `laravel::redis::Connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/struct.Connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#52)

[laravel](../index.md)::[redis](index.md)

# Struct Connection 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#52)

``` rust
pub struct Connection(/* private fields */);
```

A named Redis connection: one server, or a cluster.

Clones share one multiplexed connection, which opens on the first command.

A connection is lost when its socket closes, when a command gets no response in time, or when the server answers `READONLY`, as a primary does after a failover demotes it. The next command then opens a new connection, which looks the host up again and selects the same database. A command that the demoted primary refused never ran, so it runs once more on the new connection instead of failing. After a closed socket, the command may have run, so only reads, such as `GET` and `HGETALL`, run again, and writes fail. Pipelines and transactions never run again. If the server hasn’t answered for over five seconds, the next command sends `PING` first. If the check finds that the connection is lost, the command runs on a new connection. When Redis is unreachable, opening the connection tries three more times, waiting up to a second between attempts, before the command fails.

Every command of the [`client`](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/index.html "mod laravel::redis::client") crate runs on a connection: the typed [`Commands`](https://docs.rs/laravel-rust/0.1.4/laravel/redis/trait.Commands.html "trait laravel::redis::Commands"), [pipelines](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/struct.Pipeline.html "struct laravel::redis::client::Pipeline"), and [scripts](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/struct.Script.html "struct laravel::redis::client::Script"). [`command`](#method.command "method laravel::redis::Connection::command") runs any other command, and [`eval`](#method.eval "method laravel::redis::Connection::eval") runs a Lua script.

``` rust
use laravel::redis::{self, Commands};

let mut redis = redis::default_connection()?;
redis.set("name", "Taylor").await?;
let name = redis.get("name").await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Connection"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#64)

### `impl Connection`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#87)

#### `pub fn name(&self) -> &str`

The connection’s name.

<a id="method.transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#112)

#### `pub async fn transaction<T>( &self, commands: impl FnOnce(&mut Pipeline), ) -> Result<T, Error>`

where T: [FromRedisValue](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/trait.FromRedisValue.html),

Run commands in one transaction, with `MULTI` and `EXEC`, and return their results.

No other client’s command runs between them. Redis runs them only once it receives the whole transaction, so one command can’t use another’s result. When it needs to, use a [script](#method.eval "method laravel::redis::Connection::eval") instead. A command marked with `ignore` leaves its result out of the returned value.

``` rust
use laravel::redis;

let (user_visits, total_visits): (i64, i64) = redis::default_connection()?
    .transaction(|tx| {
        tx.incr("user_visits", 1).incr("total_visits", 1);
    })
    .await?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails when a command fails, or the results don’t decode as `T`.

<a id="method.pipeline"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#140)

#### `pub async fn pipeline<T>( &self, commands: impl FnOnce(&mut Pipeline), ) -> Result<T, Error>`

where T: [FromRedisValue](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/trait.FromRedisValue.html),

Send commands in one round trip, and return their results. Redis runs them in order, but may run other clients’ commands between them. A command marked with `ignore` leaves its result out of the returned value.

``` rust
use laravel::redis;

let () = redis::default_connection()?
    .pipeline(|pipe| {
        for i in 0..1000 {
            pipe.set(format!("key:{i}"), i).ignore();
        }
    })
    .await?;
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when a command fails, or the results don’t decode as `T`.

<a id="method.command"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#162)

#### `pub fn command<T>(&self, name: &str) -> PendingCommand<T>`

Build a command that has no [`Commands`](https://docs.rs/laravel-rust/0.1.4/laravel/redis/trait.Commands.html "trait laravel::redis::Commands") method, then `.await` it for the reply.

``` rust
use laravel::redis;

let redis = redis::default_connection()?;
let info: String = redis.command("CLIENT").arg("INFO").await?;
let () = redis.command("CLIENT").arg("SETNAME").arg("worker").await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Awaiting it fails when the command fails, or the reply doesn’t decode as `T`.

<a id="method.eval"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#187)

#### `pub fn eval<T>(&self, script: &str) -> PendingScript<T>`

Build a call to a Lua script, then `.await` it for the script’s return value.

The script runs on the server as one atomic operation, and reads its keys from `KEYS` and other values from `ARGV`. Each call sends the script’s SHA-1 hash, and sends the whole script only when the server hasn’t cached it yet.

``` rust
use laravel::redis;

let visits: i64 = redis::default_connection()?
    .eval("return redis.call('INCRBY', KEYS[1], ARGV[1])")
    .key("visits")
    .arg(5)
    .await?;
```

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Awaiting it fails when the script fails, or its return value doesn’t decode as `T`.

<a id="method.publish"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#209)

#### `pub async fn publish( &self, channel: &str, message: impl Serialize, ) -> Result<usize, Error>`

Publish a message on a channel, and return how many subscribers received it.

`publish` sends strings, numbers, booleans, and fieldless enum variants as they are. It sends structs, maps, and collections as JSON, which [`Message::json`](struct.Message.md#method.json "method laravel::redis::Message::json") reads.

``` rust
use laravel::redis;

redis::default_connection()?.publish("orders", OrderShipped { id: 42 }).await?;
redis::default_connection()?.publish("news", "We're open").await?;
```

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the message doesn’t serialize, or the command fails.

<a id="method.dedicated"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#237)

#### `pub async fn dedicated(&self) -> Result<MultiplexedConnection, Error>`

Open a dedicated connection for commands that would hold up the shared connection, such as `BLPOP`, or that keep state on it, such as `WATCH`.

The dedicated connection selects the same database, has no response timeout, and closes when it’s dropped. It doesn’t reconnect, so a lost connection fails the next command instead of silently dropping a `WATCH`.

``` rust
use laravel::redis::{self, Commands};

let mut worker = redis::default_connection()?.dedicated().await?;
let job = worker.blpop("queue:default", 5.0).await?;
```

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails when the connection can’t be opened, or when it’s a cluster.

<a id="method.subscribe"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#269)

#### `pub async fn subscribe( &self, channels: impl ToRedisArgs, ) -> Result<Subscription, Error>`

Subscribe to channels on a dedicated connection, and receive their [messages](struct.Message.md "struct laravel::redis::Message") as a stream. Dropping the stream unsubscribes. After a lost connection, the subscription reconnects for up to 30 seconds, as [`Subscription`](struct.Subscription.md "struct laravel::redis::Subscription") describes.

``` rust
use laravel::stream::StreamExt;
use laravel::redis;

let mut messages = redis::default_connection()?.subscribe(&["orders", "refunds"]).await?;
while let Some(message) = messages.next().await {
    let order: OrderShipped = message.json()?;
}
```

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails when the connection can’t be opened, or when it’s a cluster.

<a id="method.psubscribe"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#280)

#### `pub async fn psubscribe( &self, patterns: impl ToRedisArgs, ) -> Result<Subscription, Error>`

Subscribe to every channel that matches one of the patterns, such as `users.*`, as [`subscribe`](#method.subscribe "method laravel::redis::Connection::subscribe") does. Each message’s [`pattern`](struct.Message.md#method.pattern "method laravel::redis::Message::pattern") is the pattern it matched.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails when the connection can’t be opened, or when it’s a cluster.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Connection"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#51)

### `impl Clone for Connection`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#51)

#### `fn clone(&self) -> Connection`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-ConnectionLike-for-Connection"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#301)

### `impl ConnectionLike for Connection`

<a id="method.req_packed_command"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#302)

#### `fn req_packed_command<'a>( &'a mut self, cmd: &'a Cmd, ) -> Pin<Box<dyn Future<Output = Result<Value, RedisError>> + Send + 'a>>`

Sends an already encoded (packed) command into the TCP socket and reads the single response from it.

<a id="method.get_db"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#328)

#### `fn get_db(&self) -> i64`

Returns the database this connection is bound to. Note that this information might be unreliable because it’s initially cached and also might be incorrect if the connection like object is not actually connected.

<a id="impl-Debug-for-Connection"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#336)

### `impl Debug for Connection`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/connection.rs#337)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
