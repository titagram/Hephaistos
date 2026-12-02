> Laravel Rust 0.1.4 · `laravel::http::middleware::Throttle` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.Throttle.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#42)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct Throttle 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#42)

``` rust
pub struct Throttle { /* private fields */ }
```

Limits how many requests each client may make, such as 60 a minute.

`Throttle` counts each logged-in user’s requests by the user’s type and ID, and each guest’s requests by IP address. A request over the limit doesn’t reach the handler. Instead, it gets a `429 Too Many Requests` response with a `Retry-After` header. The counts live in the default cache store.

``` rust
use laravel::http::middleware::Throttle;
use laravel::rate_limit::Limit;

route.post("/messages", store).middleware(Throttle::per_minute(60));

route
    .post("/exports", store)
    .middleware(Throttle::per_minute(10).and(Limit::per_day(100)));
```

Routes with equal throttles share each client’s count, unless a [`bucket`](#method.bucket "method laravel::http::middleware::Throttle::bucket") gives them separate counts. A throttle in the global middleware runs before the session starts, so it counts every client by IP address.

Each response has `X-RateLimit-Limit` and `X-RateLimit-Remaining` headers. When several throttles count a request, the headers report the throttle with the fewest requests left.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Throttle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#55)

### `impl Throttle`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#58)

#### `pub fn new(limit: Limit) -> Throttle`

Limit each client’s requests to `limit`, such as `Limit::per_minute(60)`.

<a id="method.per_second"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#73)

#### `pub fn per_second(max: u32) -> Throttle`

Limit each client to `max` requests a second.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `max` is zero.

<a id="method.per_minute"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#84)

#### `pub fn per_minute(max: u32) -> Throttle`

Limit each client to `max` requests a minute.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when `max` is zero.

<a id="method.per_hour"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#95)

#### `pub fn per_hour(max: u32) -> Throttle`

Limit each client to `max` requests an hour.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when `max` is zero.

<a id="method.per_day"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#106)

#### `pub fn per_day(max: u32) -> Throttle`

Limit each client to `max` requests a day.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when `max` is zero.

<a id="method.per"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#117)

#### `pub fn per(max: u32, span: impl Into<ZonedDateTimeArithmetic>) -> Throttle`

Limit each client to `max` requests within `span`, such as `5.minutes()`.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when `max` is zero, or `span` is shorter than a millisecond.

<a id="method.and"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#124)

#### `pub fn and(self, limit: Limit) -> Throttle`

Also limit requests to `limit`. A request must be within every limit, and a request that one limit rejects doesn’t count toward the other limits.

<a id="method.bucket"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#152)

#### `pub fn bucket(self, bucket: impl Into<String>) -> Throttle`

Count requests in this bucket, separately from equal throttles that use another bucket or no bucket. Throttles with the same bucket share counts. Each client still has its own count in the bucket, unless the throttle uses [`by`](#method.by "method laravel::http::middleware::Throttle::by") or [`global`](#method.global "method laravel::http::middleware::Throttle::global"). When a bucket’s limit changes, such as when the limit comes from a team’s plan, the share of the limit that each client has used carries over.

``` rust
use laravel::http::middleware::Throttle;

route
    .post("/uploads", store)
    .middleware(Throttle::per_minute(3).bucket("uploads"));

route
    .post("/signups", store)
    .middleware(Throttle::per_minute(1_000).bucket("signups").global());
```

<a id="method.by"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#168)

#### `pub fn by(self, key: impl Into<String>) -> Throttle`

Count requests by `key` instead of by the authenticated user or IP address.

Use `by` inside a custom middleware when a group of clients shares a limit, such as all members of a team:

``` rust
use laravel::http::middleware::Throttle;

let throttle = Throttle::per_minute(60).by("team:42");
```

<a id="method.global"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#176)

#### `pub fn global(self) -> Throttle`

Count every client’s requests together, as one limit that every route with an equal throttle shares.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Throttle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#41)

### `impl Clone for Throttle`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#41)

#### `fn clone(&self) -> Throttle`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Throttle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#41)

### `impl Debug for Throttle`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#41)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Throttle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#41)

### `impl Eq for Throttle`

<a id="impl-Middleware-for-Throttle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#215)

### `impl Middleware for Throttle`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#216)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)

<a id="impl-PartialEq-for-Throttle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#41)

### `impl PartialEq for Throttle`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#41)

#### `fn eq(&self, other: &Throttle) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Throttle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#41)

### `impl StructuralPartialEq for Throttle`
