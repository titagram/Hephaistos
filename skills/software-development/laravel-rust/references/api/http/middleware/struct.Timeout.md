> Laravel Rust 0.1.4 · `laravel::http::middleware::Timeout` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.Timeout.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#274)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct Timeout 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#274)

``` rust
pub struct Timeout(/* private fields */);
```

How long a route’s handler may take to return its response.

The default is 30 seconds. When time runs out, Laravel drops the handler’s future, responds with `503 Service Unavailable`, and reports a [`TimedOut`](struct.TimedOut.md "struct laravel::http::middleware::TimedOut") error. The timeout stops once the handler returns, so a streamed response may keep streaming after the timeout. As with [`LimitBody`](struct.LimitBody.md "struct laravel::http::middleware::LimitBody"), the timeout closest to the route wins.

``` rust
use laravel::http::middleware::Timeout;
use laravel::time::ToSpan;

route.get("/reports/export", export).middleware(Timeout::after(2.minutes()));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#276)

### `impl Timeout`

<a id="method.after"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#281)

#### `pub fn after(duration: impl Into<ZonedDateTimeArithmetic>) -> Timeout`

Time out after the given length of time, such as `2.minutes()`.

<a id="method.none"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#291)

#### `pub const fn none() -> Timeout`

Never time out, such as for a long poll.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

### `impl Clone for Timeout`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

#### `fn clone(&self) -> Timeout`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

### `impl Copy for Timeout`

<a id="impl-Debug-for-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

### `impl Debug for Timeout`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

### `impl Eq for Timeout`

<a id="impl-IntoMiddleware-for-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#296)

### `impl IntoMiddleware for Timeout`

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#297)

#### `fn into_group(self) -> MiddlewareGroup`

Convert into a group.

<a id="impl-PartialEq-for-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

### `impl PartialEq for Timeout`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

#### `fn eq(&self, other: &Timeout) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#273)

### `impl StructuralPartialEq for Timeout`
