> Laravel Rust 0.1.4 · `laravel::crypt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/crypt/mod.rs#1)

[laravel](../index.md)

# Module crypt 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/crypt/mod.rs#1)

Authenticated encryption with the application’s keys.

When you need to store a secret and read it back later, such as a user’s token for another service, encrypt it. [`encrypt_string`](fn.encrypt_string.md "fn laravel::crypt::encrypt_string") and [`decrypt_string`](fn.decrypt_string.md "fn laravel::crypt::decrypt_string") encrypt strings with the application’s `APP_KEY`, and [`encrypt`](fn.encrypt.md "fn laravel::crypt::encrypt") and [`decrypt`](fn.decrypt.md "fn laravel::crypt::decrypt") do the same for any serializable value, as JSON. Decrypting tries the current key, then each key in `APP_PREVIOUS_KEYS`, so you can rotate the key without losing data.

``` rust
let encrypted = laravel::crypt::encrypt_string(token)?;

assert_eq!(laravel::crypt::decrypt_string(&encrypted)?, token);
```

An [`Encrypter`](struct.Encrypter.md "struct laravel::crypt::Encrypter") does the work with explicit keys. It encrypts with AES, either in CBC mode with an HMAC-SHA256 MAC or in GCM mode, into a base64-encoded JSON payload.

``` rust
use laravel::crypt::{Cipher, Encrypter};

let encrypter = Encrypter::new([7; 32], Cipher::Aes256Cbc)?;
let payload = encrypter.encrypt_string("secret")?;

assert_eq!(encrypter.decrypt_string(&payload)?, "secret");
```

See [Encryption](../../manual/encryption.md).

<a id="structs"></a>

## Structs

[Encrypted](struct.Encrypted.md)  
A column that the database stores encrypted with the application’s key, such as a user’s token for another service.

[Encrypter](struct.Encrypter.md)  
Encrypts values with a current key, and decrypts them with the current key or a previous one.

<a id="enums"></a>

## Enums

[Cipher](enum.Cipher.md)  
The cipher that an [`Encrypter`](struct.Encrypter.md "struct laravel::crypt::Encrypter") uses, which `APP_CIPHER` sets. The default is AES-256-CBC.

[DecryptError](enum.DecryptError.md)  
A payload couldn’t be decrypted.

[EncryptError](enum.EncryptError.md)  
A value couldn’t be encrypted.

[KeyError](enum.KeyError.md)  
The application key is missing or invalid.

<a id="traits"></a>

## Traits

[Encryptable](trait.Encryptable.md)  
A plain value that an [`Encrypted`](struct.Encrypted.md "struct laravel::crypt::Encrypted") column can hold.

<a id="functions"></a>

## Functions

[decrypt](fn.decrypt.md)  
Decrypts a value encrypted with [`encrypt`](fn.encrypt.md "fn laravel::crypt::encrypt"), trying the current key, then each previous key.

[decrypt_string](fn.decrypt_string.md)  
Decrypts a string encrypted with [`encrypt_string`](fn.encrypt_string.md "fn laravel::crypt::encrypt_string"), trying the current key, then each previous key.

[encrypt](fn.encrypt.md)  
Encrypts a serializable value as JSON with the application’s key.

[encrypt_string](fn.encrypt_string.md)  
Encrypts a string with the application’s key, as [`Encrypter::encrypt_string`](struct.Encrypter.md#method.encrypt_string "method laravel::crypt::Encrypter::encrypt_string") does.
