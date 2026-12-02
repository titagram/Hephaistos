> Laravel Rust 0.1.4 · `laravel::queue::Finally` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.Finally.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#52)

[laravel](../index.md)::[queue](index.md)

# Trait Finally 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/callback.rs#52)

``` rust
pub trait Finally: Callback { }
```

A callback with a `finally` method, which a batch calls once every one of its jobs has run.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
