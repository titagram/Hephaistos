> Laravel Rust 0.1.4 · `laravel::queue::Then` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.Then.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#34)

[laravel](../index.md)::[queue](index.md)

# Trait Then 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#34)

``` rust
pub trait Then: Callback { }
```

A callback with a `then` method, which a batch calls once every one of its jobs has succeeded.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
