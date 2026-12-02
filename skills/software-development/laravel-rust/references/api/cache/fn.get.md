> Laravel Rust 0.1.4 · `laravel::cache::get` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.get.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#347)

[laravel](../index.md)::[cache](index.md)

# Function get 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#347)

``` rust
pub async fn get<T>(key: &str) -> Result<Option<T>, Error>where
    T: DeserializeOwned,
```

The value of a key in the default store. See [`Repository::get`](struct.Repository.md#method.get "method laravel::cache::Repository::get").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be read, or when the value can’t be read as a `T`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
