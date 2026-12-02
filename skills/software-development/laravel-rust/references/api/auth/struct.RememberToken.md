> Laravel Rust 0.1.4 · `laravel::auth::RememberToken` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.RememberToken.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#20)

[laravel](../index.md)::[auth](index.md)

# Struct RememberToken 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#20)

``` rust
pub struct RememberToken(/* private fields */);
```

A user’s remember token, such as the value of a user’s `remember_token` column.

The session guard stores the token when a user logs in with “remember me”, and the remember cookie holds it. The debug output is `RememberToken([redacted])`, and the type implements neither `Serialize` nor `Deserialize`, so a user struct that holds a token can’t put it in a page, a JSON response, or a log line by accident. With the `database` feature, a `RememberToken` binds and decodes as text.

``` rust
use laravel::auth::RememberToken;

let token = RememberToken::from("pT4Rk0bTwqMHBYBDZnq4e1sh");

assert_eq!(format!("{token:?}"), "RememberToken([redacted])");
assert_eq!(token.as_str(), "pT4Rk0bTwqMHBYBDZnq4e1sh");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#22)

### `impl RememberToken`

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#25)

#### `pub fn as_str(&self) -> &str`

Returns the token as it’s stored.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#19)

### `impl Clone for RememberToken`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#19)

#### `fn clone(&self) -> RememberToken`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#30)

### `impl Debug for RememberToken`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#31)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Decode-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### `impl Decode for RememberToken`

<a id="method.decode"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

#### `fn decode(row: &AnyRow, index: usize) -> Result<RememberToken, Error>`

Decode the column at the zero-based position `index`. [Read more](../db/trait.Decode.md#tymethod.decode)

<a id="associatedconstant.NULLABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#324)

#### `const NULLABLE: bool = false`

Whether SQL NULL decodes into this type, as it does into `Option<T>`. When `false`, `AnyRow::try_get` fails on NULL without calling [`Decode::decode`](../db/trait.Decode.md#tymethod.decode "associated function laravel::db::Decode::decode").

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#49)

### impl\<'r, DB\> [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\> for [RememberToken](struct.RememberToken.md)

where DB: [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html), [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html): [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\>,

<a id="method.decode-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#49)

#### `fn decode( value: <DB as Database>::ValueRef<'r>, ) -> Result<RememberToken, Box<dyn Error + Send + Sync>>`

Decode a new value of this type using a raw value from the database.

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#49)

### impl\<'q, DB\> [Encode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Encode.html)\<'q, DB\> for [RememberToken](struct.RememberToken.md)

where DB: [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html), [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html): [Encode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Encode.html)\<'q, DB\>,

<a id="method.encode_by_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#49)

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

<a id="impl-Eq-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#19)

### `impl Eq for RememberToken`

<a id="impl-FillValue%3CRememberToken%3E-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<RememberToken> for String`

<a id="method.fill"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<RememberToken, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CRememberToken%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<RememberToken> for &str`

<a id="method.fill-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<RememberToken, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CRememberToken%3E-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

### `impl FillValue<RememberToken> for &String`

<a id="method.fill-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#227)

#### `fn fill( self, ) -> impl Future<Output = Result<RememberToken, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [RememberToken](struct.RememberToken.md)\> for [Value](../db/enum.Value.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

#### `fn from(value: &&'a RememberToken) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [RememberToken](struct.RememberToken.md)\> for [Value](../db/enum.Value.md)\<'a\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

#### `fn from(value: &'a RememberToken) -> Value<'a>`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#42)

### `impl From<&str> for RememberToken`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#43)

#### `fn from(token: &str) -> RememberToken`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### `impl From<RememberToken> for Value<'_>`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

#### `fn from(value: RememberToken) -> Value<'_>`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#36)

### `impl From<String> for RememberToken`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#37)

#### `fn from(token: String) -> RememberToken`

Converts to this type from the input type.

<a id="impl-Nullable-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### `impl Nullable for RememberToken`

<a id="method.null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

#### `fn null() -> Value<'static>`

SQL NULL with this type’s encoding.

<a id="impl-PartialEq-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#19)

### `impl PartialEq for RememberToken`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#19)

#### `fn eq(&self, other: &RememberToken) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#19)

### `impl StructuralPartialEq for RememberToken`

<a id="impl-Type%3CDB%3E-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#49)

### impl\<DB\> [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\> for [RememberToken](struct.RememberToken.md)

where DB: [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html), [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html): [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\>,

<a id="method.type_info"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#49)

#### `fn type_info() -> <DB as Database>::TypeInfo`

Returns the canonical SQL type for this Rust type. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html#tymethod.type_info)

<a id="method.compatible"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/auth/remember_token.rs#49)

#### `fn compatible(ty: &<DB as Database>::TypeInfo) -> bool`

Determines if this Rust type is compatible with the given SQL type. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html#method.compatible)
