> Laravel Rust 0.1.4 · `laravel::crypt::Encrypted` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/struct.Encrypted.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#77)

[laravel](../index.md)::[crypt](index.md)

# Struct Encrypted 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#77)

``` rust
pub struct Encrypted<T> { /* private fields */ }
```

A column that the database stores encrypted with the application’s key, such as a user’s token for another service.

An `Encrypted<String>` encrypts its text. An `Encrypted<Vec<T>>`, an `Encrypted` map, or an `Encrypted` struct that derives [`db::Json`](../db/derive.Json.md "derive laravel::db::Json") encrypts its JSON. Both produce the same format as [`encrypt_string`](fn.encrypt_string.md "fn laravel::crypt::encrypt_string"). Store the column as text, and wrap the field in `Option` when the column is nullable, so NULL stays NULL.

``` rust
use laravel::crypt::Encrypted;
use laravel::model::{model, update};

#[model]
pub struct User {
    pub id: i64,
    #[serde(skip)]
    pub github_token: Option<Encrypted<String>>,
    #[serde(skip)]
    pub recovery_codes: Encrypted<Vec<String>>,
}

update!(user { github_token: "ghp_...", recovery_codes: vec!["7f3a-91c2".to_string()] }).await?;

if let Some(token) = &user.github_token {
    let token: &str = token;
    // Call GitHub with the token...
}

let remaining = user.recovery_codes.len();
```

Loading a model decrypts the column with the current key, then with each key in `APP_PREVIOUS_KEYS`, so the field holds the plain value and dereferences to it. When no key decrypts a value, the query fails with an error that names the column. A create or an update takes the plain value and encrypts it with the current key.

An update that sets the value the column already holds doesn’t write the column, unless a previous key encrypted it. In that case, the update encrypts the value again with the current key. [`uses_previous_key`](#method.uses_previous_key "method laravel::crypt::Encrypted::uses_previous_key") tells you whether a value needs this.

The debug output of an `Encrypted` is `Encrypted([redacted])`, and it implements neither `Serialize` nor `Display`, so a model can’t put the value in a JSON response or a log line by accident. `#[model]` requires `#[serde(skip)]` on the field. Two `Encrypted` values are equal when their plain values are equal.

Encrypting and decrypting use the application’s encrypter, so loading or writing the column outside an application context panics, as [`Context`](../context/struct.Context.md "struct laravel::context::Context") describes.

Each encryption produces a different ciphertext, so the database can’t compare an encrypted column with a value. The field’s typed column only checks for NULL:

[ⓘ](struct.Encrypted.md)

``` rust
let condition = User::github_token.eq("ghp_...");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#96)

### impl\<T\> [Encrypted](struct.Encrypted.md)\<T\>

<a id="method.into_inner"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#99)

#### `pub fn into_inner(self) -> T`

Return the plain value.

<a id="method.uses_previous_key"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#107)

#### `pub const fn uses_previous_key(&self) -> bool`

Return whether a key in `APP_PREVIOUS_KEYS` encrypted the value, instead of the current key.

Setting the value again in an update encrypts it with the current key.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-AsRef%3Cstr%3E-for-Encrypted%3CString%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#120)

### `impl AsRef<str> for Encrypted<String>`

<a id="method.as_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#121)

#### `fn as_ref(&self) -> &str`

Converts this type into a shared reference of the (usually inferred) input type.

<a id="impl-Clone-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#76)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Encrypted](struct.Encrypted.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#76)

#### `fn clone(&self) -> Encrypted<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#126)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Encrypted](struct.Encrypted.md)\<T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#127)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Decode-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#257)

### impl\<T\> [Decode](../db/trait.Decode.md) for [Encrypted](struct.Encrypted.md)\<T\>

where T: [Encryptable](trait.Encryptable.md),

<a id="method.decode"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#258)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Encrypted<T>, Error>`

Decode the column at the zero-based position `index`. [Read more](../db/trait.Decode.md#tymethod.decode)

<a id="associatedconstant.NULLABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#324)

#### `const NULLABLE: bool = false`

Whether SQL NULL decodes into this type, as it does into `Option<T>`. When `false`, `AnyRow::try_get` fails on NULL without calling [`Decode::decode`](../db/trait.Decode.md#tymethod.decode "associated function laravel::db::Decode::decode").

<a id="impl-Deref-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#112)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Encrypted](struct.Encrypted.md)\<T\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#113)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#115)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-Eq-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#138)

### impl\<T\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [Encrypted](struct.Encrypted.md)\<T\>

where T: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-FillValue%3CEncrypted%3CString%3E%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### `impl FillValue<Encrypted<String>> for &str`

<a id="method.fill"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Encrypted<String>, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CEncrypted%3CT%3E%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

### impl\<T\> [FillValue](../model/trait.FillValue.md)\<[Encrypted](struct.Encrypted.md)\<T\>\> for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Encryptable](trait.Encryptable.md),

<a id="method.fill-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#302)

#### `fn fill( self, ) -> impl Future<Output = Result<Encrypted<T>, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#251)

### impl\<'a, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Encrypted](struct.Encrypted.md)\<T\>\> for [Value](../db/enum.Value.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#252)

#### `fn from(value: &&'a Encrypted<T>) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#245)

### impl\<'a, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Encrypted](struct.Encrypted.md)\<T\>\> for [Value](../db/enum.Value.md)\<'a\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#246)

#### `fn from(value: &'a Encrypted<T>) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#239)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Encrypted](struct.Encrypted.md)\<T\>\> for [Value](../db/enum.Value.md)\<'\_\>

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#240)

#### `fn from(value: Encrypted<T>) -> Value<'_>`

Converts to this type from the input type.

<a id="impl-Nullable-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#233)

### impl\<T\> [Nullable](../db/trait.Nullable.md) for [Encrypted](struct.Encrypted.md)\<T\>

<a id="method.null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#234)

#### `fn null() -> Value<'static>`

SQL NULL with this type’s encoding.

<a id="impl-PartialEq-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#132)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Encrypted](struct.Encrypted.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#133)

#### `fn eq(&self, other: &Encrypted<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)
