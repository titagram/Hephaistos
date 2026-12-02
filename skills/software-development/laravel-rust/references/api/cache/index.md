> Laravel Rust 0.1.4 · `laravel::cache` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/cache/mod.rs#1)

[laravel](../index.md)

# Module cache 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/cache/mod.rs#1)

Store slow results, such as a report or an API response, and read them back on later requests.

The cache keeps typed values in named stores, each backed by a driver: `memory`, `database`, `redis`, `failover`, `discard`, or one you register with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::cache::Drivers::extend"). The functions in this module use the default store, which `CACHE_STORE` names. To use another store, pick it by name with [`store`](fn.store.md "fn laravel::cache::store"). [`lock`](fn.lock.md "fn laravel::cache::lock") gives you an atomic lock that every process using the store shares.

``` rust
use laravel::cache;
use laravel::time::ToSpan;

cache::put("user:42", &user, 5.minutes()).await?;
let user: Option<User> = cache::get("user:42").await?;

let report: Report = cache::store("reports")?
    .remember("monthly", 10.minutes(), || async { generate_report().await })
    .await?;
```

The cache manager creates each store on first use. A store connects to its backend only when it first reads or writes a value, so an unreachable database never stops the application from booting.

To learn about configuration, locks, and testing, check out the [cache guide](../../manual/cache.md).

<a id="macros"></a>

## Macros

[tables](macro.tables.md)  
Define a migration’s `migrate` function to create the `database` cache store’s tables.

<a id="structs"></a>

## Structs

[Block](struct.Block.md)  
A wait for a [`Lock`](struct.Lock.md "struct laravel::cache::Lock"), which [`Lock::block`](struct.Lock.md#method.block "method laravel::cache::Lock::block") returns. Await it to take the lock, or call [`get`](struct.Block.md#method.get "method laravel::cache::Block::get") to run a callback while holding the lock.

[CacheManager](struct.CacheManager.md)  
The application’s cache stores, looked up by name.

[DiscardStore](struct.DiscardStore.md)  
A store that keeps nothing, so every read misses. `DiscardStore` is the `discard` driver.

[Drivers](struct.Drivers.md)  
Cache driver factories, configured before the application boots.

[Lock](struct.Lock.md)  
A named lock in a cache store, held by its owner until it’s released or its duration passes.

[LockTimeout](struct.LockTimeout.md)  
The error for a lock that wasn’t free within the time [`Lock::block`](struct.Lock.md#method.block "method laravel::cache::Lock::block") waited. Match it with `error.is::<LockTimeout>()`.

[MemoryStore](struct.MemoryStore.md)  
A store that keeps values in this process’s memory. `MemoryStore` is the `memory` driver.

[Repository](struct.Repository.md)  
A named cache store that reads and writes typed values. [`laravel::cache::store`](fn.store.md "fn laravel::cache::store") returns one.

[StoreDefinition](struct.StoreDefinition.md)  
The name and configuration of the store that a driver’s factory creates.

<a id="traits"></a>

## Traits

[Store](trait.Store.md)  
A cache backend that keeps encoded values by key. Every cache driver creates one.

<a id="functions"></a>

## Functions

[add](fn.add.md)  
Store a value in the default store when the key has none. See [`Repository::add`](struct.Repository.md#method.add "method laravel::cache::Repository::add").

[decrement](fn.decrement.md)  
Subtract `by` from an integer value in the default store. See [`Repository::decrement`](struct.Repository.md#method.decrement "method laravel::cache::Repository::decrement").

[flexible](fn.flexible.md)  
The cached value of a key in the default store. A stale value is still returned while a background task refreshes it. See [`Repository::flexible`](struct.Repository.md#method.flexible "method laravel::cache::Repository::flexible").

[flush](fn.flush.md)  
Remove every value in the default store. See [`Repository::flush`](struct.Repository.md#method.flush "method laravel::cache::Repository::flush").

[forget](fn.forget.md)  
Remove a key from the default store. See [`Repository::forget`](struct.Repository.md#method.forget "method laravel::cache::Repository::forget").

[get](fn.get.md)  
The value of a key in the default store. See [`Repository::get`](struct.Repository.md#method.get "method laravel::cache::Repository::get").

[has](fn.has.md)  
Whether a key has a value in the default store. See [`Repository::has`](struct.Repository.md#method.has "method laravel::cache::Repository::has").

[increment](fn.increment.md)  
Add `by` to an integer value in the default store. See [`Repository::increment`](struct.Repository.md#method.increment "method laravel::cache::Repository::increment").

[increment_or_add](fn.increment_or_add.md)  
Add `by` to an integer value in the default store, or store `by` for `ttl` when the key is missing. See [`Repository::increment_or_add`](struct.Repository.md#method.increment_or_add "method laravel::cache::Repository::increment_or_add").

[lock](fn.lock.md)  
A lock in the default store, held for `ttl` once it’s taken. See [`Lock`](struct.Lock.md "struct laravel::cache::Lock").

[manager](fn.manager.md)  
Resolve the application’s cache manager from its context.

[many](fn.many.md)  
The values of several keys in the default store. See [`Repository::many`](struct.Repository.md#method.many "method laravel::cache::Repository::many").

[memo](fn.memo.md)  
The default store with a memo, which remembers the values it reads for the rest of the request. See [`Repository::memo`](struct.Repository.md#method.memo "method laravel::cache::Repository::memo").

[pull](fn.pull.md)  
Remove a key from the default store and return the value it had. See [`Repository::pull`](struct.Repository.md#method.pull "method laravel::cache::Repository::pull").

[put](fn.put.md)  
Store a value in the default store for `ttl`. See [`Repository::put`](struct.Repository.md#method.put "method laravel::cache::Repository::put").

[put_many](fn.put_many.md)  
Store several values in the default store for `ttl`. See [`Repository::put_many`](struct.Repository.md#method.put_many "method laravel::cache::Repository::put_many").

[remember](fn.remember.md)  
The cached value of a key in the default store, or else the callback’s value, which is then cached. See [`Repository::remember`](struct.Repository.md#method.remember "method laravel::cache::Repository::remember").

[restore_lock](fn.restore_lock.md)  
A lock in the default store that `owner` holds. See [`Repository::restore_lock`](struct.Repository.md#method.restore_lock "method laravel::cache::Repository::restore_lock").

[store](fn.store.md)  
The store with the given name, from the application’s cache manager. See [`CacheManager::store`](struct.CacheManager.md#method.store "method laravel::cache::CacheManager::store").

[touch](fn.touch.md)  
Give a value in the default store a new lifetime. See [`Repository::touch`](struct.Repository.md#method.touch "method laravel::cache::Repository::touch").
