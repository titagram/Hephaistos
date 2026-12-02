> Laravel Rust 0.1.4 · `laravel::routing::RouteGroup` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.RouteGroup.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#407)

[laravel](../index.md)::[routing](index.md)

# Struct RouteGroup 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#407)

``` rust
pub struct RouteGroup<'a> { /* private fields */ }
```

A group of routes being configured, from [`Router::prefix`](../prelude/struct.Router.md#method.prefix "method laravel::prelude::Router::prefix") and the other group methods. You finish the group with [`RouteGroup::group`](#method.group "method laravel::routing::RouteGroup::group").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#412)

### impl\<'a\> [RouteGroup](struct.RouteGroup.md)\<'a\>

<a id="method.prefix"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#419)

#### `pub fn prefix(self, prefix: &str) -> RouteGroup<'a>`

Prefix the URIs of the group’s routes.

<a id="method.domain"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#436)

#### `pub fn domain(self, domain: &str) -> RouteGroup<'a>`

Set the group’s host pattern, replacing any domain it inherits. Parameters capture whole labels, as in `{account}.example.com`.

``` rust
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route.prefix("/admin").domain("admin.example.com").group(|route| {
        route.get("/", || async { "Admin" });
    });
}
```

<a id="method.middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#454)

#### `pub fn middleware(self, middleware: impl IntoMiddleware) -> RouteGroup<'a>`

Add middleware to the group’s routes.

<a id="method.with_head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#476)

#### `pub fn with_head(self, head: Head) -> RouteGroup<'a>`

Merge head metadata into the group’s routes. Nested groups merge from the outer group to the inner one, and a route’s own [`with_head`](struct.Route.md#method.with_head "method laravel::routing::Route::with_head") merges last.

``` rust
use laravel::head::{Head, Robots};
use laravel::routing::Router;

fn routes(route: &mut Router) {
    let private = Head::new().robots(Robots::None);

    route.with_head(private).prefix("/admin").group(|route| {
        route
            .get("/", || async { "Admin" })
            .with_head(Head::new().title("Dashboard"));
    });
}
```

<a id="method.without_middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#498)

#### `pub fn without_middleware<M>(self) -> RouteGroup<'a>`

where M: 'static,

Opt the group’s routes out of middleware of type `M`, even when the middleware comes from an enclosing group or from the `web` or `api` group. Nested groups inherit the exclusion.

``` rust
use laravel::http::middleware::PreventRequestForgery;
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route
        .prefix("/webhooks")
        .without_middleware::<PreventRequestForgery>()
        .group(|route| {
            route.post("/stripe", || async { "Received" });
            route.post("/github", || async { "Received" });
        });
}
```

<a id="method.scope_bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#507)

#### `pub fn scope_bindings(self) -> RouteGroup<'a>`

Scope every nested model binding of the group’s routes to its parent, as [`Route::scope_bindings`](struct.Route.md#method.scope_bindings "method laravel::routing::Route::scope_bindings") does. Nested groups and routes inherit the setting unless they call `without_scoped_bindings`.

<a id="method.without_scoped_bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#515)

#### `pub fn without_scoped_bindings(self) -> RouteGroup<'a>`

Bind each model of the group’s routes by its own parameter alone, even with a custom key, as [`Route::without_scoped_bindings`](struct.Route.md#method.without_scoped_bindings "method laravel::routing::Route::without_scoped_bindings") does. Nested groups and routes inherit the setting unless they call `scope_bindings`.

<a id="method.group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#521)

#### `pub fn group(self, routes: impl FnOnce(&mut Router))`

Register the group’s routes.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#405)

### impl\<'a\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [RouteGroup](struct.RouteGroup.md)\<'a\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#405)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
