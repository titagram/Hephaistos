> Laravel Rust 0.1.4 · `laravel::crypt::Cipher` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/enum.Cipher.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#106)

[laravel](../index.md)::[crypt](index.md)

# Enum Cipher 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#106)

``` rust
#[non_exhaustive]pub enum Cipher {
    Aes128Cbc,
    Aes256Cbc,
    Aes128Gcm,
    Aes256Gcm,
}
```

The cipher that an [`Encrypter`](struct.Encrypter.md "struct laravel::crypt::Encrypter") uses, which `APP_CIPHER` sets. The default is AES-256-CBC.

A `Cipher` parses from its [name](#method.name "method laravel::crypt::Cipher::name") in any case, and displays in upper case, such as `AES-256-CBC`.

``` rust
use laravel::crypt::Cipher;

let cipher: Cipher = "AES-256-GCM".parse()?;

assert_eq!(cipher, Cipher::Aes256Gcm);
assert_eq!(cipher.key_size(), 32);
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Aes128Cbc"></a>

### Aes128Cbc

AES-128 in CBC mode, with an HMAC-SHA256 MAC.

<a id="variant.Aes256Cbc"></a>

### Aes256Cbc

AES-256 in CBC mode, with an HMAC-SHA256 MAC.

<a id="variant.Aes128Gcm"></a>

### Aes128Gcm

AES-128 in GCM mode.

<a id="variant.Aes256Gcm"></a>

### Aes256Gcm

AES-256 in GCM mode.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#120)

### `impl Cipher`

<a id="method.key_size"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#123)

#### `pub const fn key_size(self) -> usize`

Returns the size of the cipher’s key, in bytes.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#132)

#### `pub const fn name(self) -> &'static str`

Returns the cipher’s name, such as `aes-256-cbc`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

### `impl Clone for Cipher`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

#### `fn clone(&self) -> Cipher`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

### `impl Copy for Cipher`

<a id="impl-Debug-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

### `impl Debug for Cipher`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

### `impl Default for Cipher`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

#### `fn default() -> Cipher`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Display-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#178)

### `impl Display for Cipher`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#179)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

### `impl Eq for Cipher`

<a id="impl-FromStr-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#167)

### `impl FromStr for Cipher`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#168)

#### `type Err = KeyError`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#170)

#### `fn from_str(name: &str) -> Result<Cipher, <Cipher as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-PartialEq-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

### `impl PartialEq for Cipher`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

#### `fn eq(&self, other: &Cipher) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Cipher"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/crypt/mod.rs#104)

### `impl StructuralPartialEq for Cipher`
