> Laravel Rust 0.1.4 · `laravel::feature::RequireFeature` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/struct.RequireFeature.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#53)

[laravel](../index.md)::[feature](index.md)

# Struct RequireFeature 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#53)

``` rust
pub struct RequireFeature<F> { /* private fields */ }
```

Route middleware that responds with `400 Bad Request` unless the feature is active.

In debug mode, a JSON response names the feature. The middleware checks a user’s feature for the request’s user, and the feature is inactive for guests unless it takes `Option<&User>`. Add the middleware more than once to require several features:

``` rust
use laravel::feature::RequireFeature;

fn api(route: &mut Router) {
    route.get("/api/servers", index).middleware(RequireFeature::new(new_api));
}
```

The middleware can’t find another scope, such as a team, in the request. For a feature of another scope, write a middleware that finds the scope and calls `scope.features().active(..)`:

[ⓘ](struct.RequireFeature.md)

``` rust
#[flag]
fn billing_v2(_team: &Team) -> bool { true }

fn billing(route: &mut laravel::routing::Router) {
    route.get("/billing", index).middleware(RequireFeature::new(billing_v2));
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RequireFeature%3CF%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#58)

### impl\<F\> [RequireFeature](struct.RequireFeature.md)\<F\>

where F: [Feature](trait.Feature.md), \<F as [Feature](trait.Feature.md)\>::[Scope](trait.Feature.md#associatedtype.Scope): \_\_RequestScope,

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#65)

#### `pub fn new(feature: F) -> RequireFeature<F>`

Create the middleware for this feature.

<a id="method.otherwise"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#92)

#### `pub fn otherwise<H, T>(self, handler: H) -> RequireFeature<F>`

where H: [Handler](../routing/trait.Handler.md)\<T\>, T: 'static,

Respond with this handler instead of a `400` when the feature is inactive.

The handler works like a route’s handler, so it may take `Request`, `Inject<T>` services, and other extractors:

``` rust
use laravel::feature::RequireFeature;
use laravel::http::Redirect;

fn api(route: &mut Router) {
    route
        .get("/servers", index)
        .middleware(RequireFeature::new(new_api).otherwise(async || Redirect::to("/upgrade")));
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RequireFeature%3CF%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#52)

### impl\<F\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [RequireFeature](struct.RequireFeature.md)\<F\>

where F: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#52)

#### `fn clone(&self) -> RequireFeature<F>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RequireFeature%3CF%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#107)

### impl\<F\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [RequireFeature](struct.RequireFeature.md)\<F\>

where F: [Feature](trait.Feature.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#108)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Middleware-for-RequireFeature%3CF%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#116)

### impl\<F\> [Middleware](../http/trait.Middleware.md) for [RequireFeature](struct.RequireFeature.md)\<F\>

where F: [Feature](trait.Feature.md), \<F as [Feature](trait.Feature.md)\>::[Scope](trait.Feature.md#associatedtype.Scope): \_\_RequestScope,

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#121)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../http/trait.Middleware.md#tymethod.handle)
