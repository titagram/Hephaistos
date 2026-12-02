> Laravel Rust 0.1.4 · `laravel::crypt::encrypt_string` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/fn.encrypt_string.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#33)

[laravel](../index.md)::[crypt](index.md)

# Function encrypt_string 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#33)

``` rust
pub fn encrypt_string(value: &str) -> Result<String, Error>
```

Encrypts a string with the application’s key, as [`Encrypter::encrypt_string`](struct.Encrypter.md#method.encrypt_string "method laravel::crypt::Encrypter::encrypt_string") does.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the application has no valid key, or when the operating system can’t provide random bytes.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application. See [`Context`](../context/struct.Context.md "struct laravel::context::Context").
