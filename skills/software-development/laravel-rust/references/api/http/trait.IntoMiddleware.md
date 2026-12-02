> Laravel Rust 0.1.4 · `laravel::http::IntoMiddleware` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/trait.IntoMiddleware.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#494)

[laravel](../index.md)::[http](index.md)

# Trait IntoMiddleware 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#494)

``` rust
pub trait IntoMiddleware {
    // Required method
    fn into_group(self) -> MiddlewareGroup;
}
```

A value you can attach as middleware: a [`Middleware`](trait.Middleware.md "trait laravel::http::Middleware"), a [`MiddlewareGroup`](struct.MiddlewareGroup.md "struct laravel::http::MiddlewareGroup"), a tower layer wrapped with [`layer`](fn.layer.md "fn laravel::http::layer"), a limit such as [`LimitBody`](middleware/struct.LimitBody.md "struct laravel::http::middleware::LimitBody"), or a tuple of up to six of these. A tuple’s middleware run in order.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#496)

#### `fn into_group(self) -> MiddlewareGroup`

Convert into a group.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#655)

### impl\<A, B, C, D, E, F\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md), F: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#655)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#654)

### impl\<A, B, C, D, E\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md), E: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#654)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#653)

### impl\<A, B, C, D\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md), D: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#653)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#652)

### impl\<A, B, C\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md), C: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#652)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#651)

### impl\<A, B\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md), B: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#651)

#### `fn into_group(self) -> MiddlewareGroup`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#650)

### impl\<A\> [IntoMiddleware](trait.IntoMiddleware.md) for [(A,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoMiddleware](trait.IntoMiddleware.md),

<a id="method.into_group-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#650)

#### `fn into_group(self) -> MiddlewareGroup`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoMiddleware-for-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#76)

### `impl IntoMiddleware for LimitBody`

<a id="impl-IntoMiddleware-for-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#125)

### `impl IntoMiddleware for LimitUploads`

<a id="impl-IntoMiddleware-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#499)

### `impl IntoMiddleware for MiddlewareGroup`

<a id="impl-IntoMiddleware-for-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#296)

### `impl IntoMiddleware for Timeout`

<a id="impl-IntoMiddleware-for-Layer%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#613)

### impl\<L\> [IntoMiddleware](trait.IntoMiddleware.md) for [Layer](struct.Layer.md)\<L\>

where L: [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[Route](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/routing/route/struct.Route.html)\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, \<L as [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[Route](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/routing/route/struct.Route.html)\>\>::[Service](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html#associatedtype.Service): [Service](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html)\<[Request](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/request/struct.Request.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>, Error = [!](https://doc.rust-lang.org/nightly/std/primitive.never.html)\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, \<\<L as [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[Route](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/routing/route/struct.Route.html)\>\>::[Service](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html#associatedtype.Service) as [Service](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html)\<[Request](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/request/struct.Request.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>\>\>::[Response](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html#associatedtype.Response): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html) + 'static, \<\<L as [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[Route](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/routing/route/struct.Route.html)\>\>::[Service](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html#associatedtype.Service) as [Service](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html)\<[Request](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/request/struct.Request.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>\>\>::[Future](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html#associatedtype.Future): [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="impl-IntoMiddleware-for-Adapter%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#679)

### impl\<M\> [IntoMiddleware](trait.IntoMiddleware.md) for [Adapter](../inertia/struct.Adapter.md)\<M\>

where M: [Middleware](../inertia/trait.Middleware.md),

<a id="impl-IntoMiddleware-for-M"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#505)

### impl\<M\> [IntoMiddleware](trait.IntoMiddleware.md) for M

where M: [Middleware](trait.Middleware.md),
