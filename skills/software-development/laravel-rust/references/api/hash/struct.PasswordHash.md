> Laravel Rust 0.1.4 · `laravel::hash::PasswordHash` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/hash/struct.PasswordHash.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#191)

[laravel](../index.md)::[hash](index.md)

# Struct PasswordHash 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#191)

``` rust
pub struct PasswordHash(/* private fields */);
```

A stored password hash, such as the value of a user’s `password` column.

The debug output is `PasswordHash([redacted])`, and the type doesn’t implement `Serialize`, so a struct that holds a hash can’t put it in a JSON response or a log line by accident. With the `database` feature, a `PasswordHash` binds and decodes as text.

``` rust
use laravel::hash::PasswordHash;

let hash = PasswordHash::from("$2y$12$L6Bc/AlTQHyd9liGgGEZyOFLPHNgyxeEPfgYfBCVxJ7JIlwxyVU3u");

assert_eq!(format!("{hash:?}"), "PasswordHash([redacted])");
assert!(hash.as_str().starts_with("$2y$12$"));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#193)

### `impl PasswordHash`

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#196)

#### `pub fn as_str(&self) -> &str`

Returns the hash as it’s stored.

<a id="method.into_string"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#202)

#### `pub fn into_string(self) -> String`

Returns the hash as an owned string.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-AsRef%3Cstr%3E-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#213)

### `impl AsRef<str> for PasswordHash`

<a id="method.as_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#214)

#### `fn as_ref(&self) -> &str`

Converts this type into a shared reference of the (usually inferred) input type.

<a id="impl-Clone-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#190)

### `impl Clone for PasswordHash`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#190)

#### `fn clone(&self) -> PasswordHash`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#207)

### `impl Debug for PasswordHash`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#208)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Decode-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### `impl Decode for PasswordHash`

<a id="method.decode"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

#### `fn decode(row: &AnyRow, index: usize) -> Result<PasswordHash, Error>`

Decode the column at the zero-based position `index`. [Read more](../db/trait.Decode.md#tymethod.decode)

<a id="associatedconstant.NULLABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#324)

#### `const NULLABLE: bool = false`

Whether SQL NULL decodes into this type, as it does into `Option<T>`. When `false`, `AnyRow::try_get` fails on NULL without calling [`Decode::decode`](../db/trait.Decode.md#tymethod.decode "associated function laravel::db::Decode::decode").

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#332)

### impl\<'r, DB\> [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\> for [PasswordHash](struct.PasswordHash.md)

where DB: [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html), [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html): [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\>,

<a id="method.decode-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#332)

#### `fn decode( value: <DB as Database>::ValueRef<'r>, ) -> Result<PasswordHash, Box<dyn Error + Send + Sync>>`

Decode a new value of this type using a raw value from the database.

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#332)

### impl\<'q, DB\> [Encode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Encode.html)\<'q, DB\> for [PasswordHash](struct.PasswordHash.md)

where DB: [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html), [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html): [Encode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Encode.html)\<'q, DB\>,

<a id="method.encode_by_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#332)

#### `fn encode_by_ref( &self, buffer: &mut <DB as Database>::ArgumentBuffer, ) -> Result<IsNull, Box<dyn Error + Send + Sync>>`

Writes the value of `self` into `buf` without moving `self`. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Encode.html#tymethod.encode_by_ref)

<a id="method.encode"></a>

[Source](https://docs.rs/sqlx-core/0.9.0/x86_64-unknown-linux-gnu/src/sqlx_core/encode.rs.html#32-34)

#### `fn encode( self, buf: &mut <DB as Database>::ArgumentBuffer, ) -> Result<IsNull, Box<dyn Error + Send + Sync>>`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Writes the value of `self` into `buf` in the expected format for the database.

<a id="method.produces"></a>

[Source](https://docs.rs/sqlx-core/0.9.0/x86_64-unknown-linux-gnu/src/sqlx_core/encode.rs.html#48)

#### `fn produces(&self) -> Option<<DB as Database>::TypeInfo>`

<a id="method.size_hint"></a>

[Source](https://docs.rs/sqlx-core/0.9.0/x86_64-unknown-linux-gnu/src/sqlx_core/encode.rs.html#55)

#### `fn size_hint(&self) -> usize`

<a id="impl-Eq-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#190)

### `impl Eq for PasswordHash`

<a id="impl-FillValue%3CPasswordHash%3E-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for String`

<a id="method.fill"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CPasswordHash%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for &str`

<a id="method.fill-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CPasswordHash%3E-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for &String`

<a id="method.fill-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CPasswordHash%3E-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for Password`

<a id="method.fill-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CPasswordHash%3E-for-%26Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for &Password`

<a id="method.fill-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [PasswordHash](struct.PasswordHash.md)\> for [Value](../db/enum.Value.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

#### `fn from(value: &&'a PasswordHash) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [PasswordHash](struct.PasswordHash.md)\> for [Value](../db/enum.Value.md)\<'a\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

#### `fn from(value: &'a PasswordHash) -> Value<'a>`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#225)

### `impl From<&str> for PasswordHash`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#226)

#### `fn from(hash: &str) -> PasswordHash`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### `impl From<PasswordHash> for Value<'_>`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

#### `fn from(value: PasswordHash) -> Value<'_>`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#219)

### `impl From<String> for PasswordHash`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#220)

#### `fn from(hash: String) -> PasswordHash`

Converts to this type from the input type.

<a id="impl-Nullable-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### `impl Nullable for PasswordHash`

<a id="method.null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

#### `fn null() -> Value<'static>`

SQL NULL with this type’s encoding.

<a id="impl-PartialEq-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#190)

### `impl PartialEq for PasswordHash`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#190)

#### `fn eq(&self, other: &PasswordHash) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#190)

### `impl StructuralPartialEq for PasswordHash`

<a id="impl-Type%3CDB%3E-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#332)

### impl\<DB\> [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\> for [PasswordHash](struct.PasswordHash.md)

where DB: [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html), [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html): [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\>,

<a id="method.type_info"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#332)

#### `fn type_info() -> <DB as Database>::TypeInfo`

Returns the canonical SQL type for this Rust type. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html#tymethod.type_info)

<a id="method.compatible"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#332)

#### `fn compatible(ty: &<DB as Database>::TypeInfo) -> bool`

Determines if this Rust type is compatible with the given SQL type. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html#method.compatible)
