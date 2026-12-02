> Laravel Rust 0.1.4 · `laravel::context::once_for` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.once_for.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/once.rs#108)

[laravel](../index.md)::[context](index.md)

# Function once_for 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/once.rs#108)

``` rust
pub fn once_for<K, F, Fut, T>(key: K, compute: F) -> impl Future<Output = T>where
    K: Hash,
    F: FnOnce(K) -> Fut + 'static,
    Fut: Future<Output = T> + Send + 'static,
    T: Clone + Send + Sync + 'static,
```

Computes a value once per [context](struct.Context.md "struct laravel::context::Context") and key, and returns a clone of it.

Later calls from the same place with an equal key get a clone of the first call’s result. `compute` receives the key.

``` rust
pub async fn find_user(id: u64) -> laravel::Result<Option<User>> {
    laravel::once_for(id, |id| async move { Ok(laravel::resolve::<Users>().await?.find(id).await) }).await
}
```

The key holds everything the value depends on besides the context. As with [`once`](../fn.once.md "fn laravel::once"), the closure can’t capture variables:

[ⓘ](fn.once_for.md)

``` rust
pub async fn find_user(id: u64) -> laravel::Result<Option<User>> {
    // Doesn't build: every `id` would get the first one's user...
    laravel::once(move || async move { Ok(laravel::resolve::<Users>().await?.find(id).await) }).await
}
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application, and when the computation panics, as [`once`](../fn.once.md "fn laravel::once") does.
