> Laravel Rust 0.1.4 · `laravel::queue::Catch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.Catch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#43)

[laravel](../index.md)::[queue](index.md)

# Trait Catch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#43)

``` rust
pub trait Catch: Callback { }
```

A callback with a `catch` method.

A batch calls the method when the first of its jobs fails for good, and a chain calls it when any of its jobs fails for good.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
