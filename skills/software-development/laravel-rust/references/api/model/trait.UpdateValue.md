> Laravel Rust 0.1.4 · `laravel::model::UpdateValue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.UpdateValue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#269)

[laravel](../index.md)::[model](index.md)

# Trait UpdateValue 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#269)

``` rust
pub trait UpdateValue<T>: Send { }
```

A value for a column of type `T`, which an update’s setters accept.

An update accepts every value that [`FillValue`](trait.FillValue.md "trait laravel::model::FillValue") accepts. In `update!`, it also accepts `+=` and `-=` on a number, or on a `Newtype` that implements `Add` and `Sub`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-UpdateValue%3CT%3E-for-V"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#276)

### impl\<T, V\> [UpdateValue](trait.UpdateValue.md)\<T\> for V

where V: [FillValue](trait.FillValue.md)\<T\>,
