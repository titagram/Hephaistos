> Laravel Rust 0.1.4 · `laravel::feature::ShareFeatures` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/struct.ShareFeatures.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#178)

[laravel](../index.md)::[feature](index.md)

# Struct ShareFeatures 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#178)

``` rust
pub struct ShareFeatures<U>(/* private fields */);
```

Middleware that shares the request’s user’s features with templates, for the `feature(name)` template function.

Add the middleware to the `web` group:

``` rust
use laravel::feature::ShareFeatures;

laravel::Application::configure().with_middleware(|middleware, _| {
    middleware.web(|web| {
        web.append(ShareFeatures::<User>::new());
    });
});
```

``` text
{% if feature("new_api") %}
    <a href="/api/docs">Try the new API</a>
{% endif %}
{% if feature("purchase-button") == "tart-orange" %} ... {% endif %}
```

On every request, the middleware loads every feature whose scope is `U`, for the user or as a guest, and every application-wide feature, with one store query, whether or not the view checks them. Later checks in the request, such as [`Features::all`](struct.Features.md#method.all "method laravel::feature::Features::all") in an Inertia `share`, reuse those values.

`feature(name)` returns the value as [`Features::all`](struct.Features.md#method.all "method laravel::feature::Features::all") lists it: `false` when the feature is inactive, or the JSON of a rich value. The render fails in these cases:

- The application doesn’t define the name. The error suggests a defined name that differs only by `-` or `_`.
- The feature has another scope type.
- A template calls `feature(..)` in a request that this middleware didn’t run for.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ShareFeatures%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#180)

### impl\<U\> [ShareFeatures](struct.ShareFeatures.md)\<U\>

where U: [Authenticatable](../auth/trait.Authenticatable.md),

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#183)

#### `pub fn new() -> ShareFeatures<U>`

Create the middleware, which shares the features of `U` users.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ShareFeatures%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#194)

### impl\<U\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [ShareFeatures](struct.ShareFeatures.md)\<U\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#195)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-ShareFeatures%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#188)

### impl\<U\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [ShareFeatures](struct.ShareFeatures.md)\<U\>

where U: [Authenticatable](../auth/trait.Authenticatable.md),

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#189)

#### `fn default() -> ShareFeatures<U>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-ShareFeatures%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#200)

### impl\<U\> [Middleware](../http/trait.Middleware.md) for [ShareFeatures](struct.ShareFeatures.md)\<U\>

where U: [Authenticatable](../auth/trait.Authenticatable.md),

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#201)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../http/trait.Middleware.md#tymethod.handle)
