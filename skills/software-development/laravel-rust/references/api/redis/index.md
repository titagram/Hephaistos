> Laravel Rust 0.1.4 · `laravel::redis` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/redis.rs#1)

[laravel](../index.md)

# Module redis 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/redis.rs#1)

Talk to Redis for counters, queues, pub/sub, and anything else you keep in memory across processes.

This module gives you named Redis connections from `config.redis`. A [`Connection`](struct.Connection.md "struct laravel::redis::Connection") runs any command of the [`client`](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/index.html "mod laravel::redis::client") crate: its typed [`Commands`](https://docs.rs/laravel-rust/0.1.4/laravel/redis/trait.Commands.html "trait laravel::redis::Commands"), pipelines, and scripts. Looking up a connection never opens it. The connection’s first command opens it.

TLS connections use rustls. Building the application installs rustls’s `ring` crypto provider for the whole process, unless the application installed one first. To use another provider, such as `aws-lc-rs`, install it in `main` before the application starts.

``` rust
use laravel::prelude::*;
use laravel::redis::{self, Commands};

redis::set_ex("user:1:name", "Taylor", 1.minute()).await?;
let name = redis::get("user:1:name").await?;
let visits = redis::connection("cache")?.incr("visits", 1).await?;
```

To learn about configuration, clusters, pipelines, scripts, and pub/sub, check out the [Redis guide](../../manual/redis.md).

<a id="modules"></a>

## Modules

[client](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/index.html)  
The `redis` crate, re-exported so applications use the framework’s version of its pipelines, scripts, values, and errors. redis-rs is a Rust implementation of a client library for Redis. It exposes a general purpose interface to Redis and also provides specific helpers for commonly used functionality.

<a id="structs"></a>

## Structs

[Connection](struct.Connection.md)  
A named Redis connection: one server, or a cluster.

[Message](struct.Message.md)  
A message received on a [subscription](struct.Connection.md#method.subscribe "method laravel::redis::Connection::subscribe").

[PendingCommand](struct.PendingCommand.md)  
A command that [`Connection::command`](struct.Connection.md#method.command "method laravel::redis::Connection::command") is building. Add arguments with [`arg`](struct.PendingCommand.md#method.arg "method laravel::redis::PendingCommand::arg"), then `.await` it for the reply, decoded as `T`.

[PendingScript](struct.PendingScript.md)  
A Lua script that [`Connection::eval`](struct.Connection.md#method.eval "method laravel::redis::Connection::eval") is building. Add keys with [`key`](struct.PendingScript.md#method.key "method laravel::redis::PendingScript::key") and other values with [`arg`](struct.PendingScript.md#method.arg "method laravel::redis::PendingScript::arg"), then `.await` it for the script’s return value, decoded as `T`.

[RedisManager](struct.RedisManager.md)  
The application’s Redis connections, by name. Registration and lookup never open a connection.

[Subscription](struct.Subscription.md)  
The [messages](struct.Message.md "struct laravel::redis::Message") of a subscription, as a [`Stream`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html "trait laravel::stream::Stream"). The subscription has its own connection, and dropping the subscription closes that connection.

<a id="traits"></a>

## Traits

[Commands](https://docs.rs/laravel-rust/0.1.4/laravel/redis/trait.Commands.html)  
Typed methods for Redis commands, such as `get`, `set_ex`, `incr`, and `hgetall`, on any [`Connection`](struct.Connection.md "struct laravel::redis::Connection").

<a id="functions"></a>

## Functions

[connection](fn.connection.md)  
Get a connection by name, without opening it. See [`RedisManager::connection`](struct.RedisManager.md#method.connection "method laravel::redis::RedisManager::connection").

[decr](fn.decr.md)  
Decrement the integer stored at `key` by `delta` on the default Redis connection and return the new value.

[default_connection](fn.default_connection.md)  
Get the default connection, named by `config.redis.default`, without opening it.

[del](fn.del.md)  
Delete one or more keys on the default Redis connection, and return how many were removed.

[exists](fn.exists.md)  
Return whether one or more keys exist on the default Redis connection.

[expire](fn.expire.md)  
Make `key` expire after `ttl` (such as `5.minutes()`) on the default Redis connection, and return `true` when the key exists.

[get](fn.get.md)  
Get the string value of `key` on the default Redis connection, or `None` when the key doesn’t exist.

[hdel](fn.hdel.md)  
Remove one or more fields from the hash at `key` on the default Redis connection, and return how many were removed.

[hget](fn.hget.md)  
Get the value of `field` in the hash at `key` on the default Redis connection, or `None` when the field is missing.

[hgetall](fn.hgetall.md)  
Get all fields and values in the hash at `key` on the default Redis connection.

[hset](fn.hset.md)  
Set `field` to `value` in the hash at `key` on the default Redis connection, and return how many new fields were added.

[incr](fn.incr.md)  
Increment the integer stored at `key` by `delta` on the default Redis connection and return the new value.

[llen](fn.llen.md)  
Return the length of the list at `key` on the default Redis connection.

[lpop](fn.lpop.md)  
Remove and return the first element of the list at `key` on the default Redis connection, or `None` when the list is empty.

[lpush](fn.lpush.md)  
Prepend one or more values to the list at `key` on the default Redis connection, and return the list’s new length.

[lrange](fn.lrange.md)  
Get the elements of the list at `key` from `start` through `stop` on the default Redis connection. Negative indexes count from the end of the list.

[manager](fn.manager.md)  
Resolve the application’s Redis manager from its context.

[rpop](fn.rpop.md)  
Remove and return the last element of the list at `key` on the default Redis connection, or `None` when the list is empty.

[rpush](fn.rpush.md)  
Append one or more values to the list at `key` on the default Redis connection, and return the list’s new length.

[sadd](fn.sadd.md)  
Add one or more members to the set at `key` on the default Redis connection, and return how many new members were added.

[set](fn.set.md)  
Set `key` to `value` on the default Redis connection.

[set_ex](fn.set_ex.md)  
Set `key` to `value` on the default Redis connection, expiring after `ttl` (such as `5.minutes()`).

[set_nx](fn.set_nx.md)  
Set `key` to `value` on the default Redis connection only if `key` doesn’t already exist. Returns `true` when the key was set.

[sismember](fn.sismember.md)  
Return whether `member` belongs to the set at `key` on the default Redis connection.

[smembers](fn.smembers.md)  
Return all members of the set at `key` on the default Redis connection.

[srem](fn.srem.md)  
Remove one or more members from the set at `key` on the default Redis connection, and return how many were removed.

[ttl](fn.ttl.md)  
Return the remaining lifetime of `key` in seconds on the default Redis connection.

[zadd](fn.zadd.md)  
Add `member` with `score` to the sorted set at `key` on the default Redis connection, or update the score of an existing member, and return how many new members were added.

[zrange](fn.zrange.md)  
Return the members of the sorted set at `key` from rank `start` through rank `stop` on the default Redis connection, ordered by score from lowest to highest.

[zrem](fn.zrem.md)  
Remove one or more members from the sorted set at `key` on the default Redis connection, and return how many were removed.

[zscore](fn.zscore.md)  
Return the score of `member` in the sorted set at `key` on the default Redis connection, or `None` when the member is missing.
