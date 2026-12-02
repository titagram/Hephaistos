> Laravel Rust 0.1.4 · `laravel::db::JsonElement` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.JsonElement.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#12)

[laravel](../index.md)::[db](index.md)

# Trait JsonElement 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#12)

``` rust
pub trait JsonElement: Serialize { }
```

A type whose `Vec`, slice, or array binds as a JSON array.

Primitives, strings, decimals, UUIDs, ULIDs, and IP addresses implement it, and `#[derive(db::Json)]` and `#[derive(Enum)]` implement it for your types. `u8` doesn’t, because a `Vec<u8>` binds as binary bytes.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-JsonElement-for-IpAddr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for IpAddr`

<a id="impl-JsonElement-for-Ipv4Addr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for Ipv4Addr`

<a id="impl-JsonElement-for-Ipv6Addr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for Ipv6Addr`

<a id="impl-JsonElement-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for String`

<a id="impl-JsonElement-for-bool"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for bool`

<a id="impl-JsonElement-for-f32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for f32`

<a id="impl-JsonElement-for-f64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for f64`

<a id="impl-JsonElement-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for i8`

<a id="impl-JsonElement-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for i16`

<a id="impl-JsonElement-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for i32`

<a id="impl-JsonElement-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for i64`

<a id="impl-JsonElement-for-str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for str`

<a id="impl-JsonElement-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for u16`

<a id="impl-JsonElement-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for u32`

<a id="impl-JsonElement-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for u64`

<a id="impl-JsonElement-for-usize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for usize`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#45)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [JsonElement](trait.JsonElement.md) for [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html), [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="impl-JsonElement-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#41)

### impl\<T\> [JsonElement](trait.JsonElement.md) for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [JsonElement](trait.JsonElement.md) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="impl-JsonElement-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#42)

### impl\<T\> [JsonElement](trait.JsonElement.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="impl-JsonElement-for-Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#43)

### impl\<T\> [JsonElement](trait.JsonElement.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="impl-JsonElement-for-%5BT%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#44)

### impl\<T\> [JsonElement](trait.JsonElement.md) for [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-JsonElement-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for Decimal`

<a id="impl-JsonElement-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#147)

### `impl JsonElement for Provider`

<a id="impl-JsonElement-for-Ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for Ulid`

<a id="impl-JsonElement-for-Uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for Uuid`

<a id="impl-JsonElement-for-Value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for Value`
