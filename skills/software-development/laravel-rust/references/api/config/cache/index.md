> Laravel Rust 0.1.4 · `laravel::config::cache` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cache/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#10)

[laravel](../../index.md)::[config](../index.md)

# Module cache 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#10)

The `cache` configuration section, which holds the named cache stores and their key prefix.

<a id="structs"></a>

## Structs

[Cache](struct.Cache.md)  
The named cache stores, each using a built-in or registered driver.

[CustomStore](struct.CustomStore.md)  
A store that uses a driver the application or a package registers by name.

[DatabaseStore](struct.DatabaseStore.md)  
A store that keeps values in one database table and locks in another, with the `database` driver.

[FailoverStore](struct.FailoverStore.md)  
A store that uses other stores in order, with the `failover` driver.

[RedisStore](struct.RedisStore.md)  
A store that keeps values and locks in Redis, with the `redis` driver.

<a id="enums"></a>

## Enums

[StoreConfig](enum.StoreConfig.md)  
Where a named store keeps its values.
