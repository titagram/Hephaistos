> Laravel Rust 0.1.4 · `laravel::container::CallbackResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/container/trait.CallbackResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#52)

[laravel](../index.md)::[container](index.md)

# Trait CallbackResult 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#52)

``` rust
pub trait CallbackResult: Result { }
```

The return type of a callback that runs for its effect: `()` or `laravel::Result<()>`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-CallbackResult-for-()"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#58)

### `impl CallbackResult for ()`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#64)

### `impl CallbackResult for Result<(), Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
