> Laravel Rust 0.1.4 · `laravel::url::RouteParams` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/trait.RouteParams.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#215)

[laravel](../index.md)::[url](index.md)

# Trait RouteParams 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#215)

``` rust
pub trait RouteParams { }
```

Values for a route’s parameters: `()`, a single [`RouteParam`](trait.RouteParam.md "trait laravel::url::RouteParam"), a tuple of two to four parameters in order, or an array or vector of `(name, value)` pairs.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-RouteParams-for-()"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#222)

### `impl RouteParams for ()`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#263)

### impl\<A, B, C, D\> [RouteParams](trait.RouteParams.md) for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [RouteParam](trait.RouteParam.md), B: [RouteParam](trait.RouteParam.md), C: [RouteParam](trait.RouteParam.md), D: [RouteParam](trait.RouteParam.md),

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#262)

### impl\<A, B, C\> [RouteParams](trait.RouteParams.md) for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [RouteParam](trait.RouteParam.md), B: [RouteParam](trait.RouteParam.md), C: [RouteParam](trait.RouteParam.md),

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#261)

### impl\<A, B\> [RouteParams](trait.RouteParams.md) for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [RouteParam](trait.RouteParam.md), B: [RouteParam](trait.RouteParam.md),

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#283)

### impl\<K, V, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [RouteParams](trait.RouteParams.md) for &\[[(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

where K: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>, V: [RouteParam](trait.RouteParam.md),

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#265)

### impl\<K, V, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [RouteParams](trait.RouteParams.md) for \[[(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

where K: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>, V: [RouteParam](trait.RouteParam.md),

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#292)

### impl\<K, V\> [RouteParams](trait.RouteParams.md) for &[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\>

where K: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>, V: [RouteParam](trait.RouteParam.md),

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#301)

### impl\<K, V\> [RouteParams](trait.RouteParams.md) for &\[[(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\]

where K: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>, V: [RouteParam](trait.RouteParam.md),

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#274)

### impl\<K, V\> [RouteParams](trait.RouteParams.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\>

where K: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>, V: [RouteParam](trait.RouteParam.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-RouteParams-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#237)

### impl\<T\> [RouteParams](trait.RouteParams.md) for T

where T: [RouteParam](trait.RouteParam.md),
