> Laravel Rust 0.1.4 · `laravel::queue::IntoMiddleware` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.IntoMiddleware.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#143)

[laravel](../index.md)::[queue](index.md)

# Trait IntoMiddleware 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#143)

``` rust
pub trait IntoMiddleware {
    // Required method
    fn into_group(self) -> MiddlewareGroup;
}
```

A type that a job’s `middleware` method may return.

The supported types are a [`Middleware`](trait.Middleware.md "trait laravel::queue::Middleware"), a [`MiddlewareGroup`](struct.MiddlewareGroup.md "struct laravel::queue::MiddlewareGroup"), an `Option` of either, and a tuple of these.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#145)

#### `fn into_group(self) -> MiddlewareGroup`

Convert the value into a middleware group.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#194)

### impl\<A, B, C, D, E, F, G, H, I, K, L, M\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E, F, G, H, I, K, L, M)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md), F: [IntoMiddleware](trait.IntoMiddleware.md), G: [IntoMiddleware](trait.IntoMiddleware.md), H: [IntoMiddleware](trait.IntoMiddleware.md), I: [IntoMiddleware](trait.IntoMiddleware.md), K: [IntoMiddleware](trait.IntoMiddleware.md), L: [IntoMiddleware](trait.IntoMiddleware.md), M: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#194)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#193)

### impl\<A, B, C, D, E, F, G, H, I, K, L\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E, F, G, H, I, K, L)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md), F: [IntoMiddleware](trait.IntoMiddleware.md), G: [IntoMiddleware](trait.IntoMiddleware.md), H: [IntoMiddleware](trait.IntoMiddleware.md), I: [IntoMiddleware](trait.IntoMiddleware.md), K: [IntoMiddleware](trait.IntoMiddleware.md), L: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-1"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#193)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#192)

### impl\<A, B, C, D, E, F, G, H, I, K\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E, F, G, H, I, K)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md), F: [IntoMiddleware](trait.IntoMiddleware.md), G: [IntoMiddleware](trait.IntoMiddleware.md), H: [IntoMiddleware](trait.IntoMiddleware.md), I: [IntoMiddleware](trait.IntoMiddleware.md), K: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-2"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#192)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#191)

### impl\<A, B, C, D, E, F, G, H, I\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E, F, G, H, I)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md), F: [IntoMiddleware](trait.IntoMiddleware.md), G: [IntoMiddleware](trait.IntoMiddleware.md), H: [IntoMiddleware](trait.IntoMiddleware.md), I: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-3"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#191)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#190)

### impl\<A, B, C, D, E, F, G, H\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md), F: [IntoMiddleware](trait.IntoMiddleware.md), G: [IntoMiddleware](trait.IntoMiddleware.md), H: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-4"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#190)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#189)

### impl\<A, B, C, D, E, F, G\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md), F: [IntoMiddleware](trait.IntoMiddleware.md), G: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-5"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#189)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#188)

### impl\<A, B, C, D, E, F\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md), F: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-6"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#188)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#187)

### impl\<A, B, C, D, E\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-7"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#187)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#186)

### impl\<A, B, C, D\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-8"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#186)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#185)

### impl\<A, B, C\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-9"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#185)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#184)

### impl\<A, B\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-10"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#184)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#183)

### impl\<A\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-11"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#183)

#### `fn into_group(self) -> MiddlewareGroup`

<a id="impl-IntoMiddleware-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#165)

### impl\<T\> [IntoMiddleware](trait.IntoMiddleware.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-12"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#166)

#### `fn into_group(self) -> MiddlewareGroup`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoMiddleware-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#159)

### `impl IntoMiddleware for MiddlewareGroup`

<a id="impl-IntoMiddleware-for-M"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#148)

### impl\<M\> [IntoMiddleware](trait.IntoMiddleware.md) for M

where M: [Middleware](trait.Middleware.md),
