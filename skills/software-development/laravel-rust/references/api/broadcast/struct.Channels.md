> Laravel Rust 0.1.4 · `laravel::broadcast::Channels` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/struct.Channels.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#109)

[laravel](../index.md)::[broadcast](index.md)

# Struct Channels 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#109)

``` rust
pub struct Channels { /* private fields */ }
```

The handlers that decide who may subscribe to private and presence channels.

Register them with [`Routing::channels`](../routing/struct.Routing.md#method.channels "method laravel::routing::Routing::channels"), which adds `POST /broadcasting/auth` to the `web` group with scoped model bindings, where sessions and CSRF protection apply. Your handlers check the user and decide whether they may subscribe. To use another path, other middleware, or another broadcast connection, route a `Channels` as an ordinary `POST` handler instead (chain [`scope_bindings`](../routing/struct.Route.md#method.scope_bindings "method laravel::routing::Route::scope_bindings") on that route if your channels use nested model bindings).

Patterns leave out the `private-` or `presence-` prefix. A pattern must match the whole channel name, and matching is case-sensitive. A `{parameter}` matches one nonempty segment between dots, and `Params` reads the channel name’s captures, not the endpoint’s. A handler that takes a model binds it by the capture named after the model, as a route handler does. The endpoint denies unregistered, unsupported, and encrypted channels with a `403`. It also denies channels whose model has no row or whose capture doesn’t parse.

The endpoint accepts `socket_id` and `channel_name` as form fields or JSON. It returns a `400` for a malformed channel name or socket ID before any handler runs. The server builds and signs each response and sends it with `Cache-Control: no-store, private`, so member data that the client submits can’t change the response. Authorization requests keep the session’s flash data for the next page.

``` rust
use laravel::{broadcast::Channels, routing::Params};

fn channels(channel: &mut Channels) {
    channel.private("orders.{order}", |Params(order): Params<u64>| async move {
        Ok(order == 42)
    });
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Channels"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#124)

### `impl Channels`

<a id="method.private"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#137)

#### `pub fn private<H, T>(&mut self, pattern: &str, handler: H) -> &mut Channels`

where H: ChannelHandler\<T, [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html)\>, T: 'static,

Authorizes subscriptions to private channels that match `pattern`, such as `orders.{order}`. The handler returns `bool` or `laravel::Result<bool>`, and `true` allows the subscription.

Handlers take the same extractors that route handlers take, such as `Params`, `Inject`, config sections, and `Request`. An extractor that reads the body must come last. The first pattern that matches decides, so a denial doesn’t fall through to a later pattern.

<a id="panics"></a>

##### [§](#panics)Panics

Panics for an invalid pattern or a duplicate pattern of the same channel kind.

<a id="method.presence"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#167)

#### `pub fn presence<H, T>(&mut self, pattern: &str, handler: H) -> &mut Channels`

where H: ChannelHandler\<T, [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Member](struct.Member.md)\>\>, T: 'static,

Authorizes subscriptions to presence channels that match `pattern`. The handler returns `Option<Member>` or `laravel::Result<Option<Member>>`. Return the [`Member`](struct.Member.md "struct laravel::broadcast::Member") that joins, or `None` to deny the subscription. Reverb tracks who is subscribed. Handlers take the same extractors as [`private`](#method.private "method laravel::broadcast::Channels::private") handlers.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics for an invalid pattern or a duplicate pattern of the same channel kind.

<a id="method.via"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#190)

#### `pub fn via(&mut self, connection: impl Into<String>) -> &mut Channels`

Signs subscription grants with this broadcast connection’s credentials instead of the default connection’s. The client can’t choose the connection.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Channels"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#108)

### `impl Clone for Channels`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#108)

#### `fn clone(&self) -> Channels`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Channels"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#114)

### `impl Debug for Channels`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#115)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Channels"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#108)

### `impl Default for Channels`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#108)

#### `fn default() -> Channels`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#329)

### `impl Handler<(Channels,), ()> for Channels`

<a id="associatedtype.Future"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#330)

#### `type Future = Pin<Box<dyn Future<Output = Response<Body>> + Send>>`

The type of future calling this handler returns.

<a id="method.call"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#332)

#### `fn call( self, request: Request<Body>, _: (), ) -> <Channels as Handler<(Channels,), ()>>::Future`

Call the handler with the given request.

<a id="method.layer"></a>

[Source](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/src/axum/handler/mod.rs.html#189-192)

#### `fn layer<L>(self, layer: L) -> Layered<L, Self, T, S>`

where L: [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[HandlerService](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/handler/service/struct.HandlerService.html)\<Self, T, S\>\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), \<L as [Layer](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html)\<[HandlerService](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/handler/service/struct.HandlerService.html)\<Self, T, S\>\>\>::[Service](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html#associatedtype.Service): [Service](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html)\<[Request](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/request/struct.Request.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>\>,

Apply a [`tower::Layer`](https://docs.rs/tower-layer/0.3.3/x86_64-unknown-linux-gnu/tower_layer/trait.Layer.html "trait tower_layer::Layer") to the handler. [Read more](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/handler/trait.Handler.html#method.layer)

<a id="method.with_state"></a>

[Source](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/src/axum/handler/mod.rs.html#202)

#### `fn with_state(self, state: S) -> HandlerService<Self, T, S>`

Convert the handler into a [`Service`](https://docs.rs/tower-service/0.3.3/x86_64-unknown-linux-gnu/tower_service/trait.Service.html "trait tower_service::Service") by providing the state

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#323)

### `impl Handler<(Channels,)> for Channels`
