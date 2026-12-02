> Laravel Rust 0.1.4 · `laravel::head::schema::Availability` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/schema/enum.Availability.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#309)

[laravel](../../index.md)::[head](../index.md)::[schema](index.md)

# Enum Availability 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#309)

``` rust
pub enum Availability {
    InStock,
    OutOfStock,
    PreOrder,
    BackOrder,
    Discontinued,
    LimitedAvailability,
    OnlineOnly,
    SoldOut,
}
```

An offer’s availability. It serializes as its schema.org URL, such as `https://schema.org/InStock`.

<a id="variants"></a>

## Variants

<a id="variant.InStock"></a>

### InStock

`InStock`.

<a id="variant.OutOfStock"></a>

### OutOfStock

`OutOfStock`.

<a id="variant.PreOrder"></a>

### PreOrder

`PreOrder`.

<a id="variant.BackOrder"></a>

### BackOrder

`BackOrder`.

<a id="variant.Discontinued"></a>

### Discontinued

`Discontinued`.

<a id="variant.LimitedAvailability"></a>

### LimitedAvailability

`LimitedAvailability`.

<a id="variant.OnlineOnly"></a>

### OnlineOnly

`OnlineOnly`.

<a id="variant.SoldOut"></a>

### SoldOut

`SoldOut`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Availability"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

### `impl Clone for Availability`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

#### `fn clone(&self) -> Availability`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Availability"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

### `impl Copy for Availability`

<a id="impl-Debug-for-Availability"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

### `impl Debug for Availability`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Availability"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

### `impl Eq for Availability`

<a id="impl-PartialEq-for-Availability"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

### `impl PartialEq for Availability`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

#### `fn eq(&self, other: &Availability) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Availability"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#345)

### `impl Serialize for Availability`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#346)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Availability"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#308)

### `impl StructuralPartialEq for Availability`
