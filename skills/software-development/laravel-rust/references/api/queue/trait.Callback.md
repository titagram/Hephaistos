> Laravel Rust 0.1.4 · `laravel::queue::Callback` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.Callback.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#23)

[laravel](../index.md)::[queue](index.md)

# Trait Callback 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#23)

``` rust
pub trait Callback: Queueable {
    const NAME: &'static str;
    const FAIL_WHEN_MISSING_MODELS: bool = false;
}
```

A [`Queueable`](trait.Queueable.md "trait laravel::queue::Queueable") struct with `then`, `catch`, or `finally` methods that a batch or chain calls directly, without queueing them, when it reaches each method’s point.

Implement this trait with [`#[callback]`](attr.callback.md "attr laravel::queue::callback") on the struct’s `impl` block. The batch or chain stores the struct’s fields until the callback runs, and the worker reads the callback’s models again before calling it.

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#25)

#### `const NAME: &'static str`

The name that the batch or chain stores the callback under and finds it by.

<a id="provided-associated-consts"></a>

## Provided Associated Constants

<a id="associatedconstant.FAIL_WHEN_MISSING_MODELS"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#29)

#### `const FAIL_WHEN_MISSING_MODELS: bool = false`

Whether the callback reports a [`MissingModels`](struct.MissingModels.md "struct laravel::queue::MissingModels") error, rather than being skipped, when the row of one of its models is gone.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
