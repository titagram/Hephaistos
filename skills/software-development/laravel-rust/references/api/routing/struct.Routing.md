> Laravel Rust 0.1.4 · `laravel::routing::Routing` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.Routing.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#15)

[laravel](../index.md)::[routing](index.md)

# Struct Routing 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#15)

``` rust
pub struct Routing { /* private fields */ }
```

The application’s route files, which [`ApplicationBuilder::with_routing`](../foundation/struct.ApplicationBuilder.md#method.with_routing) passes to its closure.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Routing"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#463)

### `impl Routing`

<a id="method.channels"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#471)

#### `pub fn channels( &mut self, register: impl FnOnce(&mut Channels) + 'static, ) -> &mut Routing`

Registers broadcast channel authorization at `POST /broadcasting/auth`, in the `web` group with scoped model bindings.

Each channel’s handler decides who may join the channel. Nested model captures such as `teams.{team}.orders.{order}` scope the child model to its parent. The endpoint denies a channel that no handler’s pattern matches with a `403`. To use a custom path, middleware, or connection, register [`Channels`](../broadcast/struct.Channels.md "struct laravel::broadcast::Channels") as an ordinary `POST` handler instead.

<a id="impl-Routing-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#24)

### `impl Routing`

<a id="method.web"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#26)

#### `pub fn web( &mut self, routes: impl FnOnce(&mut Router) + 'static, ) -> &mut Routing`

Register web routes, such as pages and forms, which run within the `web` middleware group.

<a id="method.api"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#33)

#### `pub fn api( &mut self, routes: impl FnOnce(&mut Router) + 'static, ) -> &mut Routing`

Register API routes, which are prefixed with `/api` and run within the `api` middleware group.

<a id="method.routes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#39)

#### `pub fn routes( &mut self, routes: impl FnOnce(&mut Router) + 'static, ) -> &mut Routing`

Register routes without a middleware group.

<a id="method.assets"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#56)

#### `pub fn assets(&mut self, namespace: &str, files: Embedded) -> &mut Routing`

Serve a package’s assets, embedded with [`embed!`](../macro.embed.md), at `/vendor/<namespace>/<path>`. To link to them, use [`url::vendor_asset`](../url/fn.vendor_asset.md "fn laravel::url::vendor_asset").

A file in the application’s `public/vendor/<namespace>` directory takes the place of the package’s file with the same path. Registering a namespace again replaces its assets.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the namespace isn’t a plain name such as `inspire`, for example when it contains a `/`.

<a id="method.health"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#72)

#### `pub fn health(&mut self, path: &str) -> &mut Routing`

Answer health checks, such as a load balancer’s, at `path`. The response is `200 OK` once the application has booted, and `503 Service Unavailable` if it can’t boot.

The health check runs before any middleware, because load balancers often probe by IP address. The application logs each check at the `debug` level, so frequent probes don’t hide other requests in the log. The application fails to start if the path hides a registered route.

<a id="method.api_prefix"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#78)

#### `pub fn api_prefix(&mut self, prefix: &str) -> &mut Routing`

Change the prefix of API routes. The default prefix is `/api`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Routing"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#105)

### `impl Debug for Routing`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#106)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Routing"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#14)

### `impl Default for Routing`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/files.rs#14)

#### `fn default() -> Routing`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
