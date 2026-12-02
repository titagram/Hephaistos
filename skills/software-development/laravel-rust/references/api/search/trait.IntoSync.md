> Laravel Rust 0.1.4 · `laravel::search::IntoSync` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/trait.IntoSync.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#140)

[laravel](../index.md)::[search](index.md)

# Trait IntoSync 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#140)

``` rust
pub trait IntoSync<M>where
    M: Searchable,{ }
```

The rows that [`sync`](fn.sync.md "fn laravel::search::sync") takes: a model, a list of models, or a model query.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoSync%3CM%3E-for-%26M"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#159)

### impl\<M\> [IntoSync](trait.IntoSync.md)\<M\> for [&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where M: [Searchable](trait.Searchable.md),

<a id="impl-IntoSync%3CM%3E-for-%26Vec%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#177)

### impl\<M\> [IntoSync](trait.IntoSync.md)\<M\> for &[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<M\>

where M: [Searchable](trait.Searchable.md),

<a id="impl-IntoSync%3CM%3E-for-%26%5BM%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#171)

### impl\<M\> [IntoSync](trait.IntoSync.md)\<M\> for &[[M]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where M: [Searchable](trait.Searchable.md),

<a id="impl-IntoSync%3CM%3E-for-Vec%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#165)

### impl\<M\> [IntoSync](trait.IntoSync.md)\<M\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<M\>

where M: [Searchable](trait.Searchable.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoSync%3CM%3E-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#183)

### impl\<M\> [IntoSync](trait.IntoSync.md)\<M\> for [Builder](../db/struct.Builder.md)\<M\>

where M: [Searchable](trait.Searchable.md),

<a id="impl-IntoSync%3CM%3E-for-M"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#153)

### impl\<M\> [IntoSync](trait.IntoSync.md)\<M\> for M

where M: [Searchable](trait.Searchable.md),
