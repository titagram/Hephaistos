> Laravel Rust 0.1.4 · `laravel::db::Nullable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.Nullable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#452)

[laravel](../index.md)::[db](index.md)

# Trait Nullable 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#452)

``` rust
pub trait Nullable {
    // Required method
    fn null() -> Value<'static>;
}
```

A type whose `Option` binds as a typed SQL NULL.

Implement it alongside `From<T> for Value` so `Option<T>` binds too. Return the NULL of the variant that `T` encodes as. For a struct with one field, derive `Newtype` instead.

``` rust
use laravel::db::{Nullable, Value};

struct Email(String);

impl From<Email> for Value<'_> {
    fn from(email: Email) -> Self {
        email.0.into()
    }
}

impl Nullable for Email {
    fn null() -> Value<'static> {
        Value::Text(None)
    }
}

let missing: Value = None::<Email>.into();
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#454)

#### `fn null() -> Value<'static>`

SQL NULL with this type’s encoding.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Nullable-for-IpAddr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl Nullable for IpAddr`

<a id="method.null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-Ipv4Addr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl Nullable for Ipv4Addr`

<a id="method.null-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-Ipv6Addr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl Nullable for Ipv6Addr`

<a id="method.null-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

### `impl Nullable for String`

<a id="method.null-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-Vec%3Cu8%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

### `impl Nullable for Vec<u8>`

<a id="method.null-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-%5Bu8%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

### `impl Nullable for [u8]`

<a id="method.null-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-bool"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#254)

### `impl Nullable for bool`

<a id="method.null-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#254)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-f32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#264)

### `impl Nullable for f32`

<a id="method.null-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#264)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-f64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#265)

### `impl Nullable for f64`

<a id="method.null-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#265)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#255)

### `impl Nullable for i8`

<a id="method.null-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#255)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#256)

### `impl Nullable for i16`

<a id="method.null-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#256)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#257)

### `impl Nullable for i32`

<a id="method.null-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#257)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#258)

### `impl Nullable for i64`

<a id="method.null-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#258)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

### `impl Nullable for str`

<a id="method.null-13"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#259)

### `impl Nullable for u8`

<a id="method.null-14"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#259)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#260)

### `impl Nullable for u16`

<a id="method.null-15"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#260)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#261)

### `impl Nullable for u32`

<a id="method.null-16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#261)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#262)

### `impl Nullable for u64`

<a id="method.null-17"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#262)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-usize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#263)

### `impl Nullable for usize`

<a id="method.null-18"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#263)

#### `fn null() -> Value<'static>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#63)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [Nullable](trait.Nullable.md) for [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where T: [JsonElement](trait.JsonElement.md), [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.null-19"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#63)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#457)

### impl\<T\> [Nullable](trait.Nullable.md) for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Nullable](trait.Nullable.md) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="method.null-20"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#458)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#61)

### impl\<T\> [Nullable](trait.Nullable.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [JsonElement](trait.JsonElement.md), [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.null-21"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#61)

#### `fn null() -> Value<'static>`

<a id="impl-Nullable-for-%5BT%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#62)

### impl\<T\> [Nullable](trait.Nullable.md) for [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where T: [JsonElement](trait.JsonElement.md), [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.null-22"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#62)

#### `fn null() -> Value<'static>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#506)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [Nullable](trait.Nullable.md) for \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

<a id="method.null-23"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#507)

#### `fn null() -> Value<'static>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Nullable-for-Date"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#266)

### `impl Nullable for Date`

<a id="impl-Nullable-for-DateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#268)

### `impl Nullable for DateTime`

<a id="impl-Nullable-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#351)

### `impl Nullable for Decimal`

<a id="impl-Nullable-for-PasswordHash"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### `impl Nullable for PasswordHash`

<a id="impl-Nullable-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#149)

### `impl Nullable for Provider`

<a id="impl-Nullable-for-RememberToken"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### `impl Nullable for RememberToken`

<a id="impl-Nullable-for-RunId"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/id.rs#51)

### `impl Nullable for RunId`

<a id="impl-Nullable-for-Time"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#267)

### `impl Nullable for Time`

<a id="impl-Nullable-for-Timestamp"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#269)

### `impl Nullable for Timestamp`

<a id="impl-Nullable-for-Ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#271)

### `impl Nullable for Ulid`

<a id="impl-Nullable-for-Uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#270)

### `impl Nullable for Uuid`

<a id="impl-Nullable-for-Value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#80)

### `impl Nullable for Value`

<a id="impl-Nullable-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#375)

### `impl Nullable for Vector`

<a id="impl-Nullable-for-ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#274)

### `impl Nullable for ZonedDateTime`

A `ZonedDateTime`, such as `laravel::now()`, binds as its instant.

<a id="impl-Nullable-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#216)

### impl\<E\> [Nullable](trait.Nullable.md) for [MorphType](../model/struct.MorphType.md)\<E\>

<a id="impl-Nullable-for-Encrypted%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#233)

### impl\<T\> [Nullable](trait.Nullable.md) for [Encrypted](../crypt/struct.Encrypted.md)\<T\>

<a id="impl-Nullable-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#104)

### impl\<T\> [Nullable](trait.Nullable.md) for [Json](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Json.html)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),
