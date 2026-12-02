> Laravel Rust 0.1.4 · `laravel::model::ModelKey` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.ModelKey.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#272)

[laravel](../index.md)::[model](index.md)

# Trait ModelKey 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#272)

``` rust
pub trait ModelKey:
    Clone
    + Eq
    + Hash
    + Debug
    + Display
    + Decode
    + IntoExpr
    + Serialize
    + DeserializeOwned
    + Send
    + Sync
    + 'static {
    // Required method
    fn source() -> KeySource<Self>;
}
```

A type that can be a model’s key.

The database assigns integer keys. When a create doesn’t set the key, it generates a version 7 [`Uuid`](https://docs.rs/laravel-rust/0.1.4/laravel/str/struct.Uuid.html "struct laravel::str::Uuid") or a [`Ulid`](https://docs.rs/laravel-rust/0.1.4/laravel/str/struct.Ulid.html "struct laravel::str::Ulid"). A create must always set a `String` key.

A `Newtype` over one of these types can also be a key, and gets its value the same way as the type it wraps. The newtype must also implement `Eq`, `Hash`, `Display`, and `Deserialize`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.source"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#276)

#### `fn source() -> KeySource<Self>`

Returns where `create` gets a new row’s key when the create doesn’t set one.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-ModelKey-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#315)

### `impl ModelKey for String`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#316)

#### `fn source() -> KeySource<String>`

<a id="impl-ModelKey-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

### `impl ModelKey for i16`

<a id="method.source-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

#### `fn source() -> KeySource<i16>`

<a id="impl-ModelKey-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

### `impl ModelKey for i32`

<a id="method.source-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

#### `fn source() -> KeySource<i32>`

<a id="impl-ModelKey-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

### `impl ModelKey for i64`

<a id="method.source-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

#### `fn source() -> KeySource<i64>`

<a id="impl-ModelKey-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

### `impl ModelKey for u16`

<a id="method.source-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

#### `fn source() -> KeySource<u16>`

<a id="impl-ModelKey-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

### `impl ModelKey for u32`

<a id="method.source-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

#### `fn source() -> KeySource<u32>`

<a id="impl-ModelKey-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

### `impl ModelKey for u64`

<a id="method.source-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#300)

#### `fn source() -> KeySource<u64>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-ModelKey-for-Ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#309)

### `impl ModelKey for Ulid`

<a id="impl-ModelKey-for-Uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#303)

### `impl ModelKey for Uuid`

A version 7 UUID, which sorts by creation time.
