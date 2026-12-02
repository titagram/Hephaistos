> Laravel Rust 0.1.4 · `laravel::crypt::encrypt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/fn.encrypt.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#68)

[laravel](../index.md)::[crypt](index.md)

# Function encrypt 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#68)

``` rust
pub fn encrypt<T>(value: T) -> Result<String, Error>where
    T: Serialize,
```

Encrypts a serializable value as JSON with the application’s key.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the application has no valid key, when the value can’t be serialized, or when the operating system can’t provide random bytes.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application. See [`Context`](../context/struct.Context.md "struct laravel::context::Context").
