> Laravel Rust 0.1.4 · `laravel::schedule::FilterResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/trait.FilterResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/callback.rs#9)

[laravel](../index.md)::[schedule](index.md)

# Trait FilterResult 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/callback.rs#9)

``` rust
pub trait FilterResult: Filter { }
```

What a [`Task::when`](struct.Task.md#method.when "method laravel::schedule::Task::when") or [`Task::skip`](struct.Task.md#method.skip "method laravel::schedule::Task::skip") predicate may return: `bool` or `laravel::Result<bool>`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/callback.rs#21)

### `impl FilterResult for Result<bool, Error>`

<a id="impl-FilterResult-for-bool"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/callback.rs#15)

### `impl FilterResult for bool`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
