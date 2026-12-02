> Laravel Rust 0.1.4 · `laravel::crypt::Encryptable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/crypt/trait.Encryptable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#150)

[laravel](../index.md)::[crypt](index.md)

# Trait Encryptable 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#150)

``` rust
pub trait Encryptable:
    Clone
    + Send
    + Sync
    + 'static { }
```

A plain value that an [`Encrypted`](struct.Encrypted.md "struct laravel::crypt::Encrypted") column can hold.

A `String` is encrypted as its text. A `Vec`, a `HashMap` or `BTreeMap`, a `serde_json::Value`, a social login [`Token`](../auth/social/struct.Token.md), and a type that derives [`db::Json`](../db/derive.Json.md "derive laravel::db::Json") are encrypted as JSON.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Encryptable-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#163)

### `impl Encryptable for String`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#220)

### impl\<K, V\> [Encryptable](trait.Encryptable.md) for [BTreeMap](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)\<K, V\>

where K: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, V: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#220)

### impl\<K, V\> [Encryptable](trait.Encryptable.md) for [HashMap](https://doc.rust-lang.org/nightly/std/collections/hash/map/struct.HashMap.html)\<K, V\>

where K: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, V: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="impl-Encryptable-for-Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#220)

### impl\<T\> [Encryptable](trait.Encryptable.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Encryptable-for-Token"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#239)

### `impl Encryptable for Token`

Available on **crate feature `database`** only.

<a id="impl-Encryptable-for-Value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#220)

### `impl Encryptable for Value`
