> Laravel Rust 0.1.4 · `laravel::session::StartSession` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/struct.StartSession.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#38)

[laravel](../index.md)::[session](index.md)

# Struct StartSession 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#38)

``` rust
pub struct StartSession;
```

Starts the session before the request is handled and saves it afterward, with the configured driver. The `web` group includes this middleware.

The session is saved after the handler returns and before the response body is sent, so changes made while a streamed body is sent are lost.

Browsers ignore cookies larger than 4 KB. When the `cookie` driver’s encrypted session is larger, the request fails in debug mode and in tests. Otherwise, the middleware reports the error and sends the response, and the browser keeps its previous session. The session cookie must stay encrypted, so excluding it from `EncryptCookies` makes every request fail.

To keep sessions in a store of your own, such as a package’s Memcached store, register the store as a driver with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::session::Drivers::extend") and select it with `SESSION_DRIVER`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-StartSession"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#37)

### `impl Clone for StartSession`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#37)

#### `fn clone(&self) -> StartSession`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-StartSession"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#37)

### `impl Copy for StartSession`

<a id="impl-Debug-for-StartSession"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#37)

### `impl Debug for StartSession`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#37)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-StartSession"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#37)

### `impl Default for StartSession`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#37)

#### `fn default() -> StartSession`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-StartSession"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#59)

### `impl Middleware for StartSession`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#60)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../http/trait.Middleware.md#tymethod.handle)
