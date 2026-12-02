> Laravel Rust 0.1.4 · `laravel::http::Layer` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Layer.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#593)

[laravel](../index.md)::[http](index.md)

# Struct Layer 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#593)

``` rust
pub struct Layer<L>(/* private fields */);
```

A tower layer used as middleware. You create one with [`layer`](fn.layer.md "fn laravel::http::layer").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Layer%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#592)

### impl\<L\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Layer](struct.Layer.md)\<L\>

where L: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#592)

#### `fn clone(&self) -> Layer<L>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Layer%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#592)

### impl\<L\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Layer](struct.Layer.md)\<L\>

where L: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#592)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoMiddleware-for-Layer%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#613)

### impl\<L\> [IntoMiddleware](trait.IntoMiddleware.md) for [Layer](struct.Layer.md)\<L\>

where L: [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[Route](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/routing/route/struct.Route.html)\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, \<L as [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[Route](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/routing/route/struct.Route.html)\>\>::[Service](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html#associatedtype.Service): [Service](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html)\<[Request](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/request/struct.Request.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>, Error = [!](https://doc.rust-lang.org/nightly/std/primitive.never.html)\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, \<\<L as [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[Route](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/routing/route/struct.Route.html)\>\>::[Service](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html#associatedtype.Service) as [Service](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html)\<[Request](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/request/struct.Request.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>\>\>::[Response](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html#associatedtype.Response): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html) + 'static, \<\<L as [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[Route](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/routing/route/struct.Route.html)\>\>::[Service](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html#associatedtype.Service) as [Service](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html)\<[Request](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/request/struct.Request.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>\>\>::[Future](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html#associatedtype.Future): [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#620)

#### `fn into_group(self) -> MiddlewareGroup`

Convert into a group.
