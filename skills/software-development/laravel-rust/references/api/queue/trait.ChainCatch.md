> Laravel Rust 0.1.4 · `laravel::queue::ChainCatch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.ChainCatch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#49)

[laravel](../index.md)::[queue](index.md)

# Trait ChainCatch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#49)

``` rust
pub trait ChainCatch: Catch { }
```

A `catch` callback that doesn’t take a `&Batch`, so a chain can call it too.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
