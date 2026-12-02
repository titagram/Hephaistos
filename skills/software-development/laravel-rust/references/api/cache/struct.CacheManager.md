> Laravel Rust 0.1.4 · `laravel::cache::CacheManager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.CacheManager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#43)

[laravel](../index.md)::[cache](index.md)

# Struct CacheManager 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#43)

``` rust
pub struct CacheManager { /* private fields */ }
```

The application’s cache stores, looked up by name.

Looking up a store never opens its backend. Resolve the manager with [`manager`](fn.manager.md "fn laravel::cache::manager") or inject it with `Inject<CacheManager>`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CacheManager"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#135)

### `impl CacheManager`

<a id="method.store"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#149)

#### `pub fn store(&self, name: &str) -> Result<Repository, Error>`

The store with the given name. The first lookup creates the store, and later lookups share it.

``` rust
let visits: Option<i64> = cache.store("database")?.get("visits").await?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails when no store has the name, or when its configuration is invalid, such as a database store whose table name isn’t an identifier. A store whose driver needs a Cargo feature that isn’t enabled fails on its first operation instead.

<a id="method.default_store"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#185)

#### `pub fn default_store(&self) -> Result<Repository, Error>`

The default store, named by `config.cache.default`.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when no store has the default name, or when its configuration is invalid.

<a id="method.default_store_name"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#190)

#### `pub fn default_store_name(&self) -> &str`

The default store’s name.

<a id="method.store_names"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#195)

#### `pub fn store_names(&self) -> Vec<String>`

The names of every configured store in sorted order, including stores that haven’t been used yet.

<a id="method.add_store"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#215)

#### `pub fn add_store(&self, name: impl Into<String>, store: impl Store)`

Add a store under `name`, or replace the store that has that name. Repositories that were already returned keep the store they had.

``` rust
use laravel::{Application, cache::{MemoryStore, CacheManager}};

Application::configure().booted(|app| async move {
    app.resolve::<CacheManager>().await?.add_store("sessions", MemoryStore::default());
    Ok(())
});
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-CacheManagerInternals-for-CacheManager"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#93)

### `impl CacheManagerInternals for CacheManager`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#94)

#### `fn new( config: &Cache, drivers: Factories, services: Container, database: Option<fn(&Container, &DatabaseStore) -> Result<Arc<dyn ErasedStore>, Error>>, ) -> CacheManager`

Build a cache manager from the configuration, the registered drivers, and the container.

<a id="method.check_default_store"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#116)

#### `fn check_default_store(&self) -> Result<(), Error>`

Check that the configured default cache store is defined. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/cache/trait.CacheManagerInternals.html#tymethod.check_default_store)

<a id="impl-Debug-for-CacheManager"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#288)

### `impl Debug for CacheManager`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#289)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
