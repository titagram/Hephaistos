> Laravel Rust 0.1.4 · `laravel::crypt::decrypt_string` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/fn.decrypt_string.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#51)

[laravel](../index.md)::[crypt](index.md)

# Function decrypt_string 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#51)

``` rust
pub fn decrypt_string(payload: &str) -> Result<String, Error>
```

Decrypts a string encrypted with [`encrypt_string`](fn.encrypt_string.md "fn laravel::crypt::encrypt_string"), trying the current key, then each previous key.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the application has no valid key, or when the payload can’t be decrypted, as [`Encrypter::decrypt_string`](struct.Encrypter.md#method.decrypt_string "method laravel::crypt::Encrypter::decrypt_string") describes.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application. See [`Context`](../context/struct.Context.md "struct laravel::context::Context").
