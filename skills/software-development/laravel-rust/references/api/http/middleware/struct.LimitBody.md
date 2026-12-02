> Laravel Rust 0.1.4 · `laravel::http::middleware::LimitBody` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.LimitBody.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#52)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct LimitBody 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#52)

``` rust
pub struct LimitBody(/* private fields */);
```

The largest request body, in bytes, that Laravel reads into memory. The limit applies to JSON, URL-encoded forms, and raw bodies.

The default is 2 MB, because parsed JSON takes several times its size in memory. When a body’s `Content-Length` is larger, the request fails with `413 Content Too Large` before the route’s middleware and handler run, whether or not they read the body. When a body arrives without a length, the request fails once the input, an extractor such as `Json`, or a middleware reads past the limit.

Multipart forms, whose files stream to disk, are held to [`LimitUploads`](struct.LimitUploads.md "struct laravel::http::middleware::LimitUploads") instead. A multipart form’s text fields are read into memory, though, so those fields together are also held to `LimitBody`.

A limit’s position among the middleware doesn’t matter. The limit on a route, or on its group, applies to everything that reads the body, including group middleware such as [`PreventRequestForgery`](struct.PreventRequestForgery.md "struct laravel::http::middleware::PreventRequestForgery"). Global middleware run before routing, so they only know the global limit.

``` rust
use laravel::http::middleware::LimitBody;

route.post("/imports", store).middleware(LimitBody::megabytes(10));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#54)

### `impl LimitBody`

<a id="method.bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#59)

#### `pub const fn bytes(bytes: usize) -> LimitBody`

Allow bodies of up to this many bytes.

<a id="method.megabytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#65)

#### `pub const fn megabytes(megabytes: usize) -> LimitBody`

Allow bodies of up to this many megabytes, of 1,048,576 bytes each.

<a id="method.none"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#71)

#### `pub const fn none() -> LimitBody`

Allow bodies of any size, such as for a route that reads its body as a stream.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

### `impl Clone for LimitBody`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

#### `fn clone(&self) -> LimitBody`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

### `impl Copy for LimitBody`

<a id="impl-Debug-for-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

### `impl Debug for LimitBody`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

### `impl Eq for LimitBody`

<a id="impl-IntoMiddleware-for-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#76)

### `impl IntoMiddleware for LimitBody`

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#77)

#### `fn into_group(self) -> MiddlewareGroup`

Convert into a group.

<a id="impl-PartialEq-for-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

### `impl PartialEq for LimitBody`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

#### `fn eq(&self, other: &LimitBody) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-LimitBody"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#51)

### `impl StructuralPartialEq for LimitBody`
