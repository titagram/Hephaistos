> Laravel Rust 0.1.4 · `laravel::storage::json` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.json.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#442)

[laravel](../index.md)::[storage](index.md)

# Function json 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#442)

``` rust
pub fn json<T>(path: &str) -> impl Future<Output = Result<T, Error>> + Sendwhere
    T: DeserializeOwned,
```

Reads a JSON file of up to 8 MiB on the default disk as a `T`. See [`Disk::json`](struct.Disk.md#method.json "method laravel::storage::Disk::json").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, when the file can’t be read, or when the file isn’t JSON that matches `T`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
