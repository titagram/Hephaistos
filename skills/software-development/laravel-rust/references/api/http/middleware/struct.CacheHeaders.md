> Laravel Rust 0.1.4 · `laravel::http::middleware::CacheHeaders` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.CacheHeaders.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#45)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct CacheHeaders 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#45)

``` rust
pub struct CacheHeaders { /* private fields */ }
```

Sets `Cache-Control` on the responses of the routes it’s attached to. With [`etag`](#method.etag "method laravel::http::middleware::CacheHeaders::etag"), it also tags responses so browsers and CDNs can revalidate them with a `304 Not Modified`.

``` rust
use laravel::http::middleware::CacheHeaders;
use laravel::time::ToSpan;

route
    .get("/pricing", pricing)
    .middleware(CacheHeaders::new().public().max_age(5.minutes()).etag());
```

The middleware changes only successful responses to `GET` and `HEAD` requests, so error pages are never cached. A `Cache-Control` header that the handler sets itself wins.

With `etag`, a `200` response whose body is in memory and at most 1 MB gets an `ETag` computed from its contents, unless it already has one. A request whose `If-None-Match` header lists that tag gets a `304 Not Modified` response with no body. An Inertia page gets its tag once it’s rendered. Streamed responses and files get no tag.

The `web` group sets cookies on its responses, such as the session cookie, and shared caches shouldn’t keep a response that sets cookies. Use `public` only on routes outside the `web` group.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CacheHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#62)

### `impl CacheHeaders`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#65)

#### `pub fn new() -> CacheHeaders`

Cache headers with no directives. Until you add a directive, the middleware sets no `Cache-Control` header.

<a id="method.public"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#71)

#### `pub fn public(self) -> CacheHeaders`

Add `public`, so shared caches such as CDNs may keep the response. Replaces [`private`](#method.private "method laravel::http::middleware::CacheHeaders::private").

<a id="method.private"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#78)

#### `pub fn private(self) -> CacheHeaders`

Add `private`, so only the user’s own browser may keep the response. Replaces [`public`](#method.public "method laravel::http::middleware::CacheHeaders::public").

<a id="method.no_cache"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#84)

#### `pub fn no_cache(self) -> CacheHeaders`

Add `no-cache`, so caches must check with the server before using a kept response.

<a id="method.no_store"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#90)

#### `pub fn no_store(self) -> CacheHeaders`

Add `no-store`, so caches must not keep the response at all.

<a id="method.must_revalidate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#96)

#### `pub fn must_revalidate(self) -> CacheHeaders`

Add `must-revalidate`, so caches must check with the server once the response is stale.

<a id="method.immutable"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#103)

#### `pub fn immutable(self) -> CacheHeaders`

Add `immutable`, for a response that never changes while it’s fresh, such as a versioned asset.

<a id="method.max_age"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#110)

#### `pub fn max_age(self, age: impl Into<ZonedDateTimeArithmetic>) -> CacheHeaders`

Set `max-age`, how long the response stays fresh, such as `5.minutes()`. The header holds whole seconds, rounded down. When you call this more than once, the last age wins.

<a id="method.s_maxage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#117)

#### `pub fn s_maxage(self, age: impl Into<ZonedDateTimeArithmetic>) -> CacheHeaders`

Set `s-maxage`, how long the response stays fresh in shared caches such as CDNs. The header holds whole seconds, rounded down. When you call this more than once, the last age wins.

<a id="method.etag"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#124)

#### `pub const fn etag(self) -> CacheHeaders`

Give responses an `ETag` computed from their contents, and answer a request whose `If-None-Match` header lists that tag with a `304 Not Modified`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CacheHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#43)

### `impl Clone for CacheHeaders`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#43)

#### `fn clone(&self) -> CacheHeaders`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CacheHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#43)

### `impl Debug for CacheHeaders`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#43)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-CacheHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#43)

### `impl Default for CacheHeaders`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#43)

#### `fn default() -> CacheHeaders`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-CacheHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#163)

### `impl Middleware for CacheHeaders`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#164)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
