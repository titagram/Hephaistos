> Laravel Rust 0.1.4 · `laravel::db::Decode` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.Decode.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#321)

[laravel](../index.md)::[db](index.md)

# Trait Decode 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#321)

``` rust
pub trait Decode: Sized {
    const NULLABLE: bool = false;

    // Required method
    fn decode(row: &AnyRow, index: usize) -> Result<Self, Error>;
}
```

A type that [`AnyRow::try_get`](enum.AnyRow.md#method.try_get "method laravel::db::AnyRow::try_get") can read a column as.

Primitives, strings, bytes, dates and times, decimals, JSON, UUIDs, ULIDs, IP addresses, and `Option` of each implement it.

Implement it for your own column types, usually by decoding a supported type and converting it. For a struct with one field, derive `Newtype` instead. `AnyRow::try_get` rejects SQL NULL before calling `decode`, and `Option<T>` decodes NULL as `None` for every `T: Decode`. A type that implements `Decode` also maps a one-column row with [`FromRow`](trait.FromRow.md "trait laravel::db::FromRow"), so it works as a `FromRow` field and with `pluck` and `value`.

``` rust
use std::net::SocketAddr;

use laravel::db::{AnyRow, Decode};

struct Email(String);

impl Decode for Email {
    fn decode(row: &AnyRow, index: usize) -> laravel::Result<Self> {
        String::decode(row, index).map(Email)
    }
}

struct Endpoint(SocketAddr);

impl Decode for Endpoint {
    fn decode(row: &AnyRow, index: usize) -> laravel::Result<Self> {
        Ok(Endpoint(String::decode(row, index)?.parse()?))
    }
}
```

<a id="provided-associated-consts"></a>

## Provided Associated Constants

<a id="associatedconstant.NULLABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#324)

#### `const NULLABLE: bool = false`

Whether SQL NULL decodes into this type, as it does into `Option<T>`. When `false`, `AnyRow::try_get` fails on NULL without calling [`Decode::decode`](#tymethod.decode "associated function laravel::db::Decode::decode").

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.decode"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#331)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Self, Error>`

Decode the column at the zero-based position `index`.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the column’s value can’t be converted into this type.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Decode-for-IpAddr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#486)

### `impl Decode for IpAddr`

<a id="method.decode"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#486)

#### `fn decode(row: &AnyRow, index: usize) -> Result<IpAddr, Error>`

<a id="impl-Decode-for-Ipv4Addr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#486)

### `impl Decode for Ipv4Addr`

<a id="method.decode-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#486)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Ipv4Addr, Error>`

<a id="impl-Decode-for-Ipv6Addr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#486)

### `impl Decode for Ipv6Addr`

<a id="method.decode-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#486)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Ipv6Addr, Error>`

<a id="impl-Decode-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#460)

### `impl Decode for String`

A PostgreSQL `uuid` reads as text too, as MySQL and SQLite store it.

<a id="method.decode-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#461)

#### `fn decode(row: &AnyRow, index: usize) -> Result<String, Error>`

<a id="impl-Decode-for-Vec%3Cu8%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#457)

### `impl Decode for Vec<u8>`

<a id="method.decode-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#457)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Vec<u8>, Error>`

<a id="impl-Decode-for-bool"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#457)

### `impl Decode for bool`

<a id="method.decode-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#457)

#### `fn decode(row: &AnyRow, index: usize) -> Result<bool, Error>`

<a id="impl-Decode-for-f32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#457)

### `impl Decode for f32`

<a id="method.decode-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#457)

#### `fn decode(row: &AnyRow, index: usize) -> Result<f32, Error>`

<a id="impl-Decode-for-f64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#433)

### `impl Decode for f64`

<a id="method.decode-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#434)

#### `fn decode(row: &AnyRow, index: usize) -> Result<f64, Error>`

<a id="impl-Decode-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#407)

### `impl Decode for i8`

<a id="method.decode-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#407)

#### `fn decode(row: &AnyRow, index: usize) -> Result<i8, Error>`

<a id="impl-Decode-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#407)

### `impl Decode for i16`

<a id="method.decode-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#407)

#### `fn decode(row: &AnyRow, index: usize) -> Result<i16, Error>`

<a id="impl-Decode-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#407)

### `impl Decode for i32`

<a id="method.decode-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#407)

#### `fn decode(row: &AnyRow, index: usize) -> Result<i32, Error>`

<a id="impl-Decode-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#348)

### `impl Decode for i64`

<a id="method.decode-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#349)

#### `fn decode(row: &AnyRow, index: usize) -> Result<i64, Error>`

<a id="impl-Decode-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#431)

### `impl Decode for u8`

<a id="method.decode-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#431)

#### `fn decode(row: &AnyRow, index: usize) -> Result<u8, Error>`

<a id="impl-Decode-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#431)

### `impl Decode for u16`

<a id="method.decode-13"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#431)

#### `fn decode(row: &AnyRow, index: usize) -> Result<u16, Error>`

<a id="impl-Decode-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#431)

### `impl Decode for u32`

<a id="method.decode-14"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#431)

#### `fn decode(row: &AnyRow, index: usize) -> Result<u32, Error>`

<a id="impl-Decode-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#409)

### `impl Decode for u64`

<a id="method.decode-15"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#410)

#### `fn decode(row: &AnyRow, index: usize) -> Result<u64, Error>`

<a id="impl-Decode-for-usize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#431)

### `impl Decode for usize`

<a id="method.decode-16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#431)

#### `fn decode(row: &AnyRow, index: usize) -> Result<usize, Error>`

<a id="impl-Decode-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#725)

### impl\<T\> [Decode](trait.Decode.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [Decode](trait.Decode.md),

<a id="associatedconstant.NULLABLE-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#726)

#### `const NULLABLE: bool = true`

<a id="method.decode-17"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#728)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Option<T>, Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Decode-for-Date"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#613)

### `impl Decode for Date`

<a id="impl-Decode-for-DateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#623)

### `impl Decode for DateTime`

<a id="impl-Decode-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#655)

### `impl Decode for Decimal`

<a id="impl-Decode-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### `impl Decode for PasswordHash`

<a id="impl-Decode-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#173)

### `impl Decode for Provider`

<a id="impl-Decode-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### `impl Decode for RememberToken`

<a id="impl-Decode-for-RunId"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/id.rs#69)

### `impl Decode for RunId`

<a id="impl-Decode-for-Time"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#614)

### `impl Decode for Time`

<a id="impl-Decode-for-Timestamp"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#641)

### `impl Decode for Timestamp`

<a id="impl-Decode-for-Ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#562)

### `impl Decode for Ulid`

<a id="impl-Decode-for-Uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#500)

### `impl Decode for Uuid`

<a id="impl-Decode-for-Value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#494)

### `impl Decode for Value`

<a id="impl-Decode-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#514)

### `impl Decode for Vector`

pgvector sends a vector as its dimension count, an unused word, and big-endian floats, and MariaDB as packed little-endian floats.

<a id="impl-Decode-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#191)

### impl\<E\> [Decode](trait.Decode.md) for [MorphType](../model/struct.MorphType.md)\<E\>

where E: [Morph](../model/trait.Morph.md),

<a id="impl-Decode-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#257)

### impl\<T\> [Decode](trait.Decode.md) for [Encrypted](../crypt/struct.Encrypted.md)\<T\>

where T: [Encryptable](../crypt/trait.Encryptable.md),

<a id="impl-Decode-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#488)

### impl\<T\> [Decode](trait.Decode.md) for [Json](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Json.html)\<T\>

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),
