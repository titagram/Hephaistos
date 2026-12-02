> Laravel Rust 0.1.4 · `laravel::crypt::Encrypter` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/struct.Encrypter.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#188)

[laravel](../index.md)::[crypt](index.md)

# Struct Encrypter 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#188)

``` rust
pub struct Encrypter { /* private fields */ }
```

Encrypts values with a current key, and decrypts them with the current key or a previous one.

Clones share the keys. The debug output shows the cipher and never the keys.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Encrypter"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#194)

### `impl Encrypter`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#211)

#### `pub fn new(key: impl AsRef<[u8]>, cipher: Cipher) -> Result<Encrypter, KeyError>`

Creates an encrypter with one key.

The key takes either form that `APP_KEY` accepts: the raw key bytes, or `base64:` followed by the encoded key, as [`generate_key`](#method.generate_key "associated function laravel::crypt::Encrypter::generate_key") returns it.

``` rust
use laravel::crypt::{Cipher, Encrypter};

let key = Encrypter::generate_key(Cipher::Aes256Gcm);
let encrypter = Encrypter::new(&key, Cipher::Aes256Gcm)?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails when a `base64:` key isn’t valid base64, or when the key isn’t the cipher’s key size.

<a id="method.from_config"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#223)

#### `pub fn from_config(app: &App) -> Result<Encrypter, KeyError>`

Creates an encrypter from the application’s key, cipher, and previous keys.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when there’s no key, or when the key or a previous key isn’t valid for the cipher.

<a id="method.generate_key"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#247)

#### `pub fn generate_key(cipher: Cipher) -> String`

Generates a random key for the cipher, written as `base64:...` for `APP_KEY`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the operating system can’t provide random bytes.

<a id="method.key"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#258)

#### `pub fn key(&self) -> &[u8] ⓘ`

Returns the current key.

<a id="method.keys"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#263)

#### `pub fn keys(&self) -> impl Iterator<Item = &[u8]>`

Returns the current key, then the previous keys.

<a id="method.cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#269)

#### `pub const fn cipher(&self) -> Cipher`

Returns the cipher.

<a id="method.encrypt_string"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#278)

#### `pub fn encrypt_string(&self, value: &str) -> Result<String, EncryptError>`

Encrypts a string.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the operating system can’t provide random bytes.

<a id="method.decrypt_string"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#289)

#### `pub fn decrypt_string(&self, payload: &str) -> Result<String, DecryptError>`

Decrypts a string encrypted with [`encrypt_string`](#method.encrypt_string "method laravel::crypt::Encrypter::encrypt_string"), trying the current key, then each previous key.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when the payload is invalid, was tampered with, was encrypted with another key, or doesn’t hold UTF-8 text.

<a id="method.encrypt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#311)

#### `pub fn encrypt<T>(&self, value: T) -> Result<String, EncryptError>`

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

Encrypts a serializable value as JSON.

To encrypt a string without encoding it as JSON, use [`encrypt_string`](#method.encrypt_string "method laravel::crypt::Encrypter::encrypt_string").

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the value can’t be serialized, or when the operating system can’t provide random bytes.

<a id="method.decrypt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#323)

#### `pub fn decrypt<T>(&self, payload: &str) -> Result<T, DecryptError>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

Decrypts a value encrypted with [`encrypt`](#method.encrypt "method laravel::crypt::Encrypter::encrypt"), trying the current key, then each previous key.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails for the same reasons as [`Encrypter::decrypt_string`](#method.decrypt_string "method laravel::crypt::Encrypter::decrypt_string"), and when the value isn’t a `T`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Encrypter"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#187)

### `impl Clone for Encrypter`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#187)

#### `fn clone(&self) -> Encrypter`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Encrypter"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#420)

### `impl Debug for Encrypter`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#421)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
