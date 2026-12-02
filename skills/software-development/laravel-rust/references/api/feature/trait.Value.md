> Laravel Rust 0.1.4 · `laravel::feature::Value` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/trait.Value.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#202)

[laravel](../index.md)::[feature](index.md)

# Trait Value 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#202)

``` rust
pub trait Value:
    Clone
    + Send
    + Sync
    + 'static
    + Sealed { }
```

A feature’s value, which is `bool`, or `Option<T>` for a rich value such as a button color.

`false` and `None` are inactive, and the store keeps both as JSON `false`. The store keeps `Some(value)` as the value’s JSON. When a stored value no longer decodes, such as an enum variant you removed, Laravel resolves the feature again and replaces the stored value.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Value-for-bool"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#204)

### `impl Value for bool`

<a id="impl-Value-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#206)

### impl\<T\> [Value](trait.Value.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
