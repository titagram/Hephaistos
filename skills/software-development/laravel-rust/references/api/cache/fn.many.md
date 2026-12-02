> Laravel Rust 0.1.4 · `laravel::cache::many` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.many.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#373)

[laravel](../index.md)::[cache](index.md)

# Function many 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#373)

``` rust
pub async fn many<T>(
    keys: impl IntoIterator<Item = impl AsRef<str>>,
) -> Result<Vec<Option<T>>, Error>where
    T: DeserializeOwned,
```

The values of several keys in the default store. See [`Repository::many`](struct.Repository.md#method.many "method laravel::cache::Repository::many").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be read, or when a value can’t be read as a `T`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
