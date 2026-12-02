> Laravel Rust 0.1.4 · `laravel::model::FillValue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.FillValue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#97)

[laravel](../index.md)::[model](index.md)

# Trait FillValue 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#97)

``` rust
pub trait FillValue<T>: Send {
    // Required method
    fn fill(self) -> impl Future<Output = Result<T, Error>> + Send + 'static;
}
```

A value for a column of type `T`, which a create’s setters and [`Fill`](trait.Fill.md "trait laravel::model::Fill") fields accept.

Every column accepts a `T` or a reference to one. Some column types accept other values too:

- A `String` column accepts a `&str` or a `Cow<str>`, and a `Vec<u8>` column accepts a `&[u8]`.
- A `Timestamp` column accepts a `ZonedDateTime`, such as `laravel::now()`, or a `&ZonedDateTime`.
- A [`PasswordHash`](../hash/struct.PasswordHash.md "struct laravel::hash::PasswordHash") column accepts a `String`, `&str`, `&String`, [`Password`](../hash/struct.Password.md "struct laravel::hash::Password"), or `&Password`, and stores its hash.
- A [`RememberToken`](../auth/struct.RememberToken.md "struct laravel::auth::RememberToken") column accepts a `String`, `&str`, or `&String`.
- An [`Encrypted`](../crypt/struct.Encrypted.md "struct laravel::crypt::Encrypted") column accepts the plain value or a reference to one, and stores its ciphertext. An `Encrypted<String>` column also accepts a `&str`.

An `Option<T>` column accepts each of these. It also accepts an `Option` of a reference to a `T`, a `&str`, a `&[u8]`, or a `ZonedDateTime`, such as `profile.nickname.as_deref()` or `verified.then(laravel::now)`. Because of these choices, a bare `None` needs its type, as in `None::<Timestamp>`. In `create!` and `update!`, the macro gives `None` the column’s type.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.fill"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#103)

#### `fn fill(self) -> impl Future<Output = Result<T, Error>> + Send + 'static`

Resolves the column’s value.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the value can’t be prepared, such as when hashing a password fails.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-FillValue%3CEncrypted%3CString%3E%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### `impl FillValue<Encrypted<String>> for &str`

<a id="method.fill"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Encrypted<String>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CEncrypted%3CString%3E%3E%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### `impl FillValue<Option<Encrypted<String>>> for &str`

<a id="method.fill-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<Encrypted<String>>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CEncrypted%3CString%3E%3E%3E-for-Option%3C%26str%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### `impl FillValue<Option<Encrypted<String>>> for Option<&str>`

<a id="method.fill-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<Encrypted<String>>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CPasswordHash%3E%3E-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<Option<PasswordHash>> for &String`

<a id="method.fill-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<PasswordHash>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CPasswordHash%3E%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<Option<PasswordHash>> for &str`

<a id="method.fill-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<PasswordHash>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CPasswordHash%3E%3E-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<Option<PasswordHash>> for String`

<a id="method.fill-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<PasswordHash>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CRememberToken%3E%3E-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<Option<RememberToken>> for &String`

<a id="method.fill-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<RememberToken>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CRememberToken%3E%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<Option<RememberToken>> for &str`

<a id="method.fill-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<RememberToken>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CRememberToken%3E%3E-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<Option<RememberToken>> for String`

<a id="method.fill-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<RememberToken>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CString%3E%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

### `impl FillValue<Option<String>> for &str`

<a id="method.fill-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<String>, Error>> + Send + 'static`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#182)

### `impl FillValue<Option<String>> for Cow<'_, str>`

<a id="method.fill-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#183)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<String>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CString%3E%3E-for-Option%3C%26str%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

### `impl FillValue<Option<String>> for Option<&str>`

<a id="method.fill-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<String>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CTimestamp%3E%3E-for-Option%3CZonedDateTime%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#253)

### `impl FillValue<Option<Timestamp>> for Option<ZonedDateTime>`

<a id="method.fill-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#254)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<Timestamp>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CVec%3Cu8%3E%3E%3E-for-%26%5Bu8%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

### `impl FillValue<Option<Vec<u8>>> for &[u8]`

<a id="method.fill-13"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<Vec<u8>>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CVec%3Cu8%3E%3E%3E-for-Option%3C%26%5Bu8%5D%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

### `impl FillValue<Option<Vec<u8>>> for Option<&[u8]>`

<a id="method.fill-14"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<Vec<u8>>, Error>> + Send + 'static`

<a id="impl-FillValue%3CPasswordHash%3E-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for &String`

<a id="method.fill-15"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

<a id="impl-FillValue%3CPasswordHash%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for &str`

<a id="method.fill-16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

<a id="impl-FillValue%3CPasswordHash%3E-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for String`

<a id="method.fill-17"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

<a id="impl-FillValue%3CRememberToken%3E-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<RememberToken> for &String`

<a id="method.fill-18"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<RememberToken, Error>> + Send + 'static`

<a id="impl-FillValue%3CRememberToken%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<RememberToken> for &str`

<a id="method.fill-19"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<RememberToken, Error>> + Send + 'static`

<a id="impl-FillValue%3CRememberToken%3E-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<RememberToken> for String`

<a id="method.fill-20"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<RememberToken, Error>> + Send + 'static`

<a id="impl-FillValue%3CString%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

### `impl FillValue<String> for &str`

<a id="method.fill-21"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

#### `fn fill(self) -> impl Future<Output = Result<String, Error>> + Send + 'static`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#176)

### `impl FillValue<String> for Cow<'_, str>`

<a id="method.fill-22"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#177)

#### `fn fill(self) -> impl Future<Output = Result<String, Error>> + Send + 'static`

<a id="impl-FillValue%3CVec%3Cu8%3E%3E-for-%26%5Bu8%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

### `impl FillValue<Vec<u8>> for &[u8]`

<a id="method.fill-23"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#174)

#### `fn fill(self) -> impl Future<Output = Result<Vec<u8>, Error>> + Send + 'static`

<a id="impl-FillValue%3CEncrypted%3CT%3E%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Encrypted](../crypt/struct.Encrypted.md)\<T\>\> for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Encryptable](../crypt/trait.Encryptable.md),

<a id="method.fill-24"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Encrypted<T>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CEncrypted%3CT%3E%3E%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Encrypted](../crypt/struct.Encrypted.md)\<T\>\>\> for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Encryptable](../crypt/trait.Encryptable.md),

<a id="method.fill-25"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<Encrypted<T>>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CEncrypted%3CT%3E%3E%3E-for-Option%3C%26T%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Encrypted](../crypt/struct.Encrypted.md)\<T\>\>\> for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\>

where T: [Encryptable](../crypt/trait.Encryptable.md),

<a id="method.fill-26"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<Encrypted<T>>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CEncrypted%3CT%3E%3E%3E-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Encrypted](../crypt/struct.Encrypted.md)\<T\>\>\> for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [Encryptable](../crypt/trait.Encryptable.md),

<a id="method.fill-27"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<Encrypted<T>>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CT%3E%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#124)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="method.fill-28"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#125)

#### `fn fill(self) -> impl Future<Output = Result<Option<T>, Error>> + Send + 'static`

<a id="impl-FillValue%3COption%3CT%3E%3E-for-Option%3C%26T%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#130)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="method.fill-29"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#131)

#### `fn fill(self) -> impl Future<Output = Result<Option<T>, Error>> + Send + 'static`

<a id="impl-FillValue%3CT%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#112)

### impl\<T\> [FillValue](trait.FillValue.md)\<T\> for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="method.fill-30"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#113)

#### `fn fill(self) -> impl Future<Output = Result<T, Error>> + Send + 'static`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-FillValue%3COption%3CPasswordHash%3E%3E-for-%26Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<Option<PasswordHash>> for &Password`

<a id="impl-FillValue%3COption%3CPasswordHash%3E%3E-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<Option<PasswordHash>> for Password`

<a id="impl-FillValue%3COption%3CTimestamp%3E%3E-for-%26ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#247)

### `impl FillValue<Option<Timestamp>> for &ZonedDateTime`

<a id="impl-FillValue%3COption%3CTimestamp%3E%3E-for-ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#235)

### `impl FillValue<Option<Timestamp>> for ZonedDateTime`

<a id="impl-FillValue%3CPasswordHash%3E-for-%26Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for &Password`

<a id="impl-FillValue%3CPasswordHash%3E-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for Password`

<a id="impl-FillValue%3CTimestamp%3E-for-%26ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#241)

### `impl FillValue<Timestamp> for &ZonedDateTime`

<a id="impl-FillValue%3CTimestamp%3E-for-ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#229)

### `impl FillValue<Timestamp> for ZonedDateTime`

<a id="impl-FillValue%3CEncrypted%3CT%3E%3E-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Encrypted](../crypt/struct.Encrypted.md)\<T\>\> for T

where T: [Encryptable](../crypt/trait.Encryptable.md),

<a id="impl-FillValue%3COption%3CEncrypted%3CT%3E%3E%3E-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Encrypted](../crypt/struct.Encrypted.md)\<T\>\>\> for T

where T: [Encryptable](../crypt/trait.Encryptable.md),

<a id="impl-FillValue%3COption%3CT%3E%3E-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#118)

### impl\<T\> [FillValue](trait.FillValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for T

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="impl-FillValue%3CT%3E-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#106)

### impl\<T\> [FillValue](trait.FillValue.md)\<T\> for T

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,
