> Laravel Rust 0.1.4 · `laravel::routing::ResourceRoutes` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.ResourceRoutes.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#234)

[laravel](../index.md)::[routing](index.md)

# Struct ResourceRoutes 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#234)

``` rust
pub struct ResourceRoutes<'a> { /* private fields */ }
```

A resource’s routes. [`Router::resource`](../prelude/struct.Router.md#method.resource "method laravel::prelude::Router::resource") and [`resource!`](macro.resource.md "macro laravel::routing::resource") return them so you can configure them further.

Laravel registers the routes when this value drops, at the end of the statement that registers the resource:

``` rust
use laravel::http::middleware::PreventRequestForgery;
use laravel::routing::{Action, Router, resource};

fn routes(route: &mut Router) {
    resource!(photos::comments)
        .shallow()
        .middleware_for([Action::Store, Action::Destroy], authenticate)
        .without_middleware_for::<PreventRequestForgery>(Action::Store);
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#253)

### impl\<'a\> [ResourceRoutes](struct.ResourceRoutes.md)\<'a\>

<a id="method.middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#271)

#### `pub fn middleware( &mut self, middleware: impl IntoMiddleware, ) -> &mut ResourceRoutes<'a>`

Add middleware to every action’s route.

<a id="method.with_head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#284)

#### `pub fn with_head(&mut self, head: Head) -> &mut ResourceRoutes<'a>`

Merge head metadata into every action’s route, as [`Route::with_head`](struct.Route.md#method.with_head "method laravel::routing::Route::with_head") does.

<a id="method.middleware_for"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#294)

#### `pub fn middleware_for( &mut self, actions: impl Actions, middleware: impl IntoMiddleware, ) -> &mut ResourceRoutes<'a>`

Add middleware to the routes of some actions, such as `.middleware_for(Action::Show, authenticate)` or `.middleware_for([Action::Store, Action::Update], authenticate)`.

<a id="method.without_middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#304)

#### `pub fn without_middleware<M>(&mut self) -> &mut ResourceRoutes<'a>`

where M: 'static,

Opt every action’s route out of middleware of type `M`, even when the middleware comes from a group.

<a id="method.without_middleware_for"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#313)

#### `pub fn without_middleware_for<M>( &mut self, actions: impl Actions, ) -> &mut ResourceRoutes<'a>`

where M: 'static,

Opt the routes of some actions out of middleware of type `M`, even when the middleware comes from a group, such as `.without_middleware_for::<PreventRequestForgery>(Action::Store)`.

<a id="method.scope_bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#322)

#### `pub fn scope_bindings(&mut self) -> &mut ResourceRoutes<'a>`

Scope every nested model binding of every action’s route to its parent, as [`Route::scope_bindings`](struct.Route.md#method.scope_bindings "method laravel::routing::Route::scope_bindings") does.

<a id="method.without_scoped_bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#331)

#### `pub fn without_scoped_bindings(&mut self) -> &mut ResourceRoutes<'a>`

Bind each model of every action’s route by its own parameter alone, even a parameter with a custom key, as [`Route::without_scoped_bindings`](struct.Route.md#method.without_scoped_bindings "method laravel::routing::Route::without_scoped_bindings") does.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#341)

#### `pub fn name(&mut self, name: &str) -> &mut ResourceRoutes<'a>`

Name the resource instead of naming it after its module’s path. For example, `.name("photos.comments")` names the comments on a photo, with URIs such as `/photos/{photo}/comments`.

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#348)

#### `pub fn except(&mut self, actions: impl Actions) -> &mut ResourceRoutes<'a>`

Leave out some of the module’s actions, such as `.except(Action::Destroy)` or `.except([Action::Create, Action::Edit])`.

<a id="method.single"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#371)

#### `pub fn single(&mut self) -> &mut ResourceRoutes<'a>`

Make this a single resource, such as the user’s `profile`, whose URIs don’t name an instance, such as `/profile` and `/profile/edit`. A single resource can’t have an `index` action.

``` rust
use laravel::routing::{Router, resource};

fn routes(route: &mut Router) {
    // GET /profile, GET /profile/edit, and PUT and PATCH /profile...
    resource!(profile).single();
}
```

<a id="method.shallow"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#380)

#### `pub fn shallow(&mut self) -> &mut ResourceRoutes<'a>`

For a nested resource, such as `photos.comments`, register the actions on one existing item without the parent in the URI. The routes use `/comments/{comment}` rather than `/photos/{photo}/comments/{comment}`. The `index`, `create`, and `store` actions keep the parent.

<a id="method.parameters"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#392)

#### `pub fn parameters<'n>( &mut self, names: impl IntoIterator<Item = (&'n str, &'n str)>, ) -> &mut ResourceRoutes<'a>`

Name the parameters of some of the resource’s segments, instead of using each segment’s singular. For example, `.parameters([("users", "admin_user")])` routes `/users/{admin_user}`. Write a segment as its module name or as its URI, such as `blog_posts` or `blog-posts`. The application fails to start if a segment isn’t one of the resource’s segments.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#482)

### `impl Debug for ResourceRoutes<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#483)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#472)

### `impl Drop for ResourceRoutes<'_>`

<a id="method.drop"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#473)

#### `fn drop(&mut self)`

Executes the destructor for this type. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop)

<a id="method.pin_drop"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/ops/drop.rs.html#267)

#### `fn pin_drop(self: Pin<&mut Self>)`

🔬This is a nightly-only experimental API. (`pin_ergonomics`)

Execute the destructor for this type, but different to [`Drop::drop`](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop "method core::ops::drop::Drop::drop"), it requires `self` to be pinned. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.pin_drop)
