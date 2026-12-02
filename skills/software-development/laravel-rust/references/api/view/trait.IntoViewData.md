> Laravel Rust 0.1.4 · `laravel::view::IntoViewData` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/trait.IntoViewData.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#394)

[laravel](../index.md)::[view](index.md)

# Trait IntoViewData 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#394)

``` rust
pub trait IntoViewData {
    // Required method
    fn into_view_data(self) -> ViewData;
}
```

Conversion into a view’s [`ViewData`](struct.ViewData.md "struct laravel::view::ViewData"), for [`view`](../fn.view.md "fn laravel::prelude::view")’s data argument.

Every `Serialize` type implements it. A value that doesn’t serialize to a map, such as a number, fails when the view renders.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_view_data"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#396)

#### `fn into_view_data(self) -> ViewData`

Converts the value into view data.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoViewData-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#399)

### impl\<T\> [IntoViewData](trait.IntoViewData.md) for T

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),
