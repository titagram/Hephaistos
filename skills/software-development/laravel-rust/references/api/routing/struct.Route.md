> Laravel Rust 0.1.4 · `laravel::routing::Route` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.Route.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#537)

[laravel](../index.md)::[routing](index.md)

# Struct Route 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#537)

``` rust
pub struct Route { /* private fields */ }
```

A registered route. The [`Router`](../prelude/struct.Router.md "struct laravel::routing::Router") methods that register a route return it, so you can chain route-specific settings onto it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#591)

### `impl Route`

<a id="method.middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#593)

#### `pub fn middleware(&mut self, middleware: impl IntoMiddleware) -> &mut Route`

Add middleware to the route.

<a id="method.with_head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#613)

#### `pub fn with_head(&mut self, head: Head) -> &mut Route`

Merge head metadata into the route’s metadata, over the metadata of its groups.

``` rust
use laravel::head::Head;
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route
        .view("/contact", "contact")
        .with_head(Head::new().title("Contact Us").description("Get in touch."));
}
```

Handlers and middleware may merge their own metadata over the route’s with [`head::merge`](../head/fn.merge.md "fn laravel::head::merge").

<a id="method.without_middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#620)

#### `pub fn without_middleware<M>(&mut self) -> &mut Route`

where M: 'static,

Opt the route out of middleware of type `M`, even when the middleware comes from a group. For example, a webhook route may opt out of `PreventRequestForgery`.

<a id="method.scope_bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#639)

#### `pub fn scope_bindings(&mut self) -> &mut Route`

Scope every nested model binding to the model of the parameter before it, through a relationship between the two models. For example, `/users/{user}/posts/{post}` then finds only the user’s posts. By default, only a binding with a custom key, such as `{post:slug}`, is scoped.

``` rust
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route.get("/users/{user}/posts/{post}", show_post).scope_bindings();
}
```

<a id="method.without_scoped_bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#657)

#### `pub fn without_scoped_bindings(&mut self) -> &mut Route`

Bind each model by its own parameter alone, even a parameter with a custom key. For example, `/users/{user}/posts/{post:slug}` then finds any post with that slug.

``` rust
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route
        .get("/users/{user}/posts/{post:slug}", show_post)
        .without_scoped_bindings();
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#536)

### `impl Debug for Route`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#536)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
