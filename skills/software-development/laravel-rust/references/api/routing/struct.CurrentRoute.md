> Laravel Rust 0.1.4 · `laravel::routing::CurrentRoute` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.CurrentRoute.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#41)

[laravel](../index.md)::[routing](index.md)

# Struct CurrentRoute 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#41)

``` rust
pub struct CurrentRoute { /* private fields */ }
```

The route that matched the current request. Middleware and handlers read it with [`Request::current_route`](../http/struct.Request.md#method.current_route "method laravel::http::Request::current_route").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CurrentRoute"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#59)

### `impl CurrentRoute`

<a id="method.handler"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#64)

#### `pub fn handler(&self) -> &str`

The path of the route’s handler, such as `app::http::handlers::users::show`. A route without a handler describes its target instead, such as `view about` or `redirect 302 Found → /posts`.

<a id="method.is"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#70)

#### `pub fn is<H, T>(&self, handler: H) -> bool`

where H: [RouteHandler](trait.RouteHandler.md)\<T\>,

Whether the given handler handles the route, as in `route.is(users::show)`.

<a id="method.uri"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#79)

#### `pub fn uri(&self) -> &str`

The URI pattern, such as `/users/{user}`.

<a id="method.domain"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#97)

#### `pub fn domain(&self) -> Option<&str>`

The domain pattern, such as `{account}.example.com`, or `None` for a route on any host.

``` rust
use laravel::http::Request;

async fn show(request: Request) -> String {
    request
        .current_route()
        .and_then(|route| route.domain())
        .unwrap_or("any host")
        .to_owned()
}
```

<a id="method.param"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#104)

#### `pub fn param(&self, name: &str) -> Option<&str>`

The value of the parameter `name`, as it appeared in the request. Returns `None` when the route has no such parameter, or when the request left out an optional parameter.

<a id="method.params"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#114)

#### `pub fn params(&self) -> &[(String, String)]`

The request’s parameter names and values. Domain parameters come first, followed by path parameters in URI order.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CurrentRoute"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#40)

### `impl Clone for CurrentRoute`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#40)

#### `fn clone(&self) -> CurrentRoute`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CurrentRoute"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#40)

### `impl Debug for CurrentRoute`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#40)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
