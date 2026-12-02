> Laravel Rust 0.1.4 · `laravel::routing::Router` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.Router.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#65)

[laravel](../index.md)::[routing](index.md)

# Struct Router 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#65)

``` rust
pub struct Router { /* private fields */ }
```

Registers routes. Each route file is a function that receives a `Router`:

``` rust
use laravel::routing::Router;

async fn home() -> &'static str { "Welcome" }
async fn show_user() -> &'static str { "A user" }
async fn dashboard() -> &'static str { "Dashboard" }

pub fn routes(route: &mut Router) {
    route.get("/", home);
    route.get("/users/{user}", show_user);

    route.prefix("/admin").group(|route| {
        route.get("/", dashboard);
    });
}
```

Handlers are async functions whose arguments are extractors, such as [`Request`](../http/struct.Request.md "struct laravel::http::Request"), and which return a response. A route’s handler identifies the route, so [`route(show_user, 1)`](../url/fn.route.md "fn laravel::url::route") is the URL of the route that `show_user` handles.

Write URIs as readable text. The router percent-encodes their static text as browsers do, so `/café` matches `/caf%C3%A9`, and links use the encoded form. To match literal braces, write `{{` and `}}`, so `/{{draft}}` matches `/%7Bdraft%7D`.

A parameter must end its segment, though text may come before it. So `/users/user-{id}` is a valid URI, and `/posts/{post}.html` isn’t. Routing ignores a request’s trailing slash, so `/users/` reaches the `/users` route.

A parameter that binds a [model](../model/index.md) may name the field to find the model by, after a colon, as `/posts/{post:slug}` does. The parameter is still named `post`, and a model fills it with its `slug` when you build the URL.

Optional parameters, such as `{page?}`, must be whole segments at the end of the URI. A route with optional parameters counts as one route for URL generation and `route:list`, so registering another route for one of its paths with the same method is an error.

The application checks its routes when it starts. It fails to start if two routes share a method, domain, and URI, or if the router can’t tell two URIs apart.

A request that matches no route and no file in `public/` reaches the [`fallback`](../prelude/struct.Router.md#method.fallback "method laravel::prelude::Router::fallback"), or else gets a `404`. A request with the wrong method for a route gets a `405` with an `Allow` header that lists the route’s methods. An `OPTIONS` request to a route that doesn’t handle `OPTIONS` gets a `200` with that `Allow` header.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Router"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#1039)

### `impl Router`

<a id="method.inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#1054)

#### `pub fn inertia(&mut self, uri: &str, component: &str) -> &mut Route`

Renders an [Inertia](../inertia/index.md "mod laravel::inertia") page for `GET` and `HEAD` requests, for a page that needs no handler of its own. The page receives only the shared props.

``` rust
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route.inertia("/about", "About");
}
```

Like a redirect route, the route has no handler, so [`url::route`](../url/fn.route.md "fn laravel::url::route") can’t link to it.

<a id="impl-Router-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#94)

### `impl Router`

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#97)

#### `pub fn get<H, T>(&mut self, uri: &str, handler: H) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Register a route for `GET` and `HEAD` requests.

<a id="method.post"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#107)

#### `pub fn post<H, T>(&mut self, uri: &str, handler: H) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Register a route for `POST` requests.

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#117)

#### `pub fn put<H, T>(&mut self, uri: &str, handler: H) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Register a route for `PUT` requests.

<a id="method.patch"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#127)

#### `pub fn patch<H, T>(&mut self, uri: &str, handler: H) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Register a route for `PATCH` requests.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#137)

#### `pub fn delete<H, T>(&mut self, uri: &str, handler: H) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Register a route for `DELETE` requests.

<a id="method.options"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#147)

#### `pub fn options<H, T>(&mut self, uri: &str, handler: H) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Register a route for `OPTIONS` requests.

<a id="method.any"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#157)

#### `pub fn any<H, T>(&mut self, uri: &str, handler: H) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Register a route for `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, and `OPTIONS` requests.

<a id="method.on"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#171)

#### `pub fn on<H, T>( &mut self, methods: &[Method], uri: &str, handler: H, ) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Register a route for the given methods.

The router supports `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `TRACE`, and `CONNECT`. The application fails to start if `methods` is empty or holds any other method.

<a id="method.resource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#201)

#### `pub fn resource(&mut self, name: &str, resource: Resource) -> ResourceRoutes<'_>`

Register a [resource](struct.Resource.md "struct laravel::routing::Resource")’s routes under its name, such as `photos`, or `photos.comments` for the comments on a photo.

Each action the resource handles gets its conventional route. The [`resource!`](macro.resource.md "macro laravel::routing::resource") macro calls this method with a module’s handlers:

``` rust
use laravel::routing::{Resource, Router};

fn routes(route: &mut Router) {
    // GET /photos and GET /photos/{photo}...
    route.resource("photos", Resource::new().index(photos::list).show(photos::view));
}
```

The parameter that names one item of the resource is the singular of its segment, such as `{photo}` for `photos`.

<a id="method.redirect"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#249)

#### `pub fn redirect(&mut self, from: &str, to: &str) -> &mut Route`

Redirect one URI to another with a `302 Found`, for any method.

The redirect fills each parameter that the destination names with the request’s value for that parameter, wherever it appears, and percent-encodes each value. A wildcard such as `{*slug}` keeps its slashes. In an absolute destination, only the path, query string, and fragment take parameters.

``` rust
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route.redirect("/articles/{post}", "/posts/{post}.html");
    route.redirect("/tags/{tag}", "/search?tag={tag}");
    route.redirect("/old/{page?}", "/posts/{page?}");
}
```

Write a parameter that’s optional in the route as `{name?}` in the destination too. When the request leaves the parameter out, the redirect drops a placeholder that is a whole segment, along with its slash, so `/old` redirects to `/posts`. A placeholder within a segment or in the query string becomes empty.

The application fails to start if the destination names a parameter the route doesn’t have, names an optional parameter without `?`, or fills in a segment after a segment that may be left out.

<a id="method.permanent_redirect"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#256)

#### `pub fn permanent_redirect(&mut self, from: &str, to: &str) -> &mut Route`

Redirect one URI to another with a `301 Moved Permanently`, as [`redirect`](../prelude/struct.Router.md#method.redirect "method laravel::prelude::Router::redirect") does.

<a id="method.fallback"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#298)

#### `pub fn fallback<H, T>(&mut self, handler: H) -> &mut Route`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Handle requests that match no route and no file in `public/`, instead of responding with a `404`.

In a group with a prefix, the fallback handles the URIs under that prefix, so a fallback in `src/routes/api.rs` handles `/api/...`. The longest matching prefix wins. A later fallback for the same domain and prefix replaces an earlier one, so the application’s fallback takes the place of a package’s. A fallback accepts the same methods as [`any`](../prelude/struct.Router.md#method.any "method laravel::prelude::Router::any").

Like other routes, a fallback can add middleware or opt out of it. A fallback has no URL of its own, so [`url::route`](../url/fn.route.md "fn laravel::url::route") doesn’t link to it.

``` rust
use laravel::http::middleware::PreventRequestForgery;
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route
        .fallback(|| async { laravel::abort(404) })
        .without_middleware::<PreventRequestForgery>();
}
```

<a id="method.prefix"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#309)

#### `pub fn prefix(&mut self, prefix: &str) -> RouteGroup<'_>`

Start a group of routes whose URIs share a prefix.

<a id="method.domain"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#333)

#### `pub fn domain(&mut self, domain: &str) -> RouteGroup<'_>`

Start a group of routes on a host, optionally capturing labels such as `{account}`.

A pattern is a host without a scheme or port. Matching ignores letter case and the port, and uses the host that [trusted proxies](../http/struct.MiddlewareConfig.md#method.trust_proxies "method laravel::http::MiddlewareConfig::trust_proxies") report. Each parameter matches exactly one nonempty label, so `{account}.example.com` doesn’t match `example.com` or `a.b.example.com`. Captured labels are lowercase. Parameter names must be distinct across the domain and the path.

Routes with a domain take precedence over routes without one, which answer on every trusted host. Among routes with a domain, the route registered first wins.

``` rust
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route.domain("{account}.example.com").group(|route| {
        route.get("/dashboard", || async { "Dashboard" });
    });
}
```

<a id="method.middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#338)

#### `pub fn middleware(&mut self, middleware: impl IntoMiddleware) -> RouteGroup<'_>`

Start a group of routes that share middleware.

<a id="method.with_head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#343)

#### `pub fn with_head(&mut self, head: Head) -> RouteGroup<'_>`

Start a group of routes that share head metadata, as [`RouteGroup::with_head`](struct.RouteGroup.md#method.with_head "method laravel::routing::RouteGroup::with_head") describes.

<a id="method.without_middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#349)

#### `pub fn without_middleware<M>(&mut self) -> RouteGroup<'_>`

where M: 'static,

Start a group of routes that opt out of middleware of the given type, as [`RouteGroup::without_middleware`](struct.RouteGroup.md#method.without_middleware "method laravel::routing::RouteGroup::without_middleware") describes.

<a id="method.scope_bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#355)

#### `pub fn scope_bindings(&mut self) -> RouteGroup<'_>`

Start a group of routes that scope every nested model binding to its parent, as [`RouteGroup::scope_bindings`](struct.RouteGroup.md#method.scope_bindings "method laravel::routing::RouteGroup::scope_bindings") describes.

<a id="method.without_scoped_bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#361)

#### `pub fn without_scoped_bindings(&mut self) -> RouteGroup<'_>`

Start a group of routes that bind models without scoping them to their parents, as [`RouteGroup::without_scoped_bindings`](struct.RouteGroup.md#method.without_scoped_bindings "method laravel::routing::RouteGroup::without_scoped_bindings") describes.

<a id="method.group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#373)

#### `pub fn group(&mut self, routes: impl FnOnce(&mut Router))`

Group routes that share only the attributes of the enclosing group.

To add attributes, start the group with [`prefix`](../prelude/struct.Router.md#method.prefix "method laravel::prelude::Router::prefix"), [`domain`](../prelude/struct.Router.md#method.domain "method laravel::prelude::Router::domain"), [`middleware`](../prelude/struct.Router.md#method.middleware "method laravel::prelude::Router::middleware"), [`without_middleware`](../prelude/struct.Router.md#method.without_middleware "method laravel::prelude::Router::without_middleware"), [`scope_bindings`](../prelude/struct.Router.md#method.scope_bindings "method laravel::prelude::Router::scope_bindings"), [`without_scoped_bindings`](../prelude/struct.Router.md#method.without_scoped_bindings "method laravel::prelude::Router::without_scoped_bindings"), or [`with_head`](../prelude/struct.Router.md#method.with_head "method laravel::prelude::Router::with_head") instead.

<a id="impl-Router-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/routes.rs#5)

### `impl Router`

<a id="method.view"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/routes.rs#20)

#### `pub fn view(&mut self, uri: &str, name: &str) -> &mut Route`

Renders a [view](../fn.view.md "fn laravel::view") for `GET` and `HEAD` requests, for a page that needs no handler of its own. The view receives only the data shared with every view.

``` rust
use laravel::routing::Router;

fn routes(route: &mut Router) {
    route.view("/about", "about");
}
```

Like a redirect route, the route has no handler, so [`url::route`](../url/fn.route.md "fn laravel::url::route") can’t link to it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Router"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#64)

### `impl Debug for Router`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#64)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Router"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#64)

### `impl Default for Router`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/router.rs#64)

#### `fn default() -> Router`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
