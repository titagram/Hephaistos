> Laravel Rust 0.1.4 · `laravel::storage::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#84)

[laravel](../index.md)::[storage](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#84)

``` rust
pub fn fake(name: &str) -> Result<FakeDisk, Error>
```

Replaces a disk with a [`FakeDisk`](struct.FakeDisk.md "struct laravel::storage::FakeDisk") for this application. Call it before the application resolves any disk. [`StorageManager::fake`](struct.StorageManager.md#method.fake "method laravel::storage::StorageManager::fake") describes the fake.

<a id="errors"></a>

## [§](#errors)Errors

Fails when any disk has been resolved, when no disk has the name, or when the temporary directory can’t be created.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
