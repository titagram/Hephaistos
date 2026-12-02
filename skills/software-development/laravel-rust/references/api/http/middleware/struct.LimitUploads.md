> Laravel Rust 0.1.4 · `laravel::http::middleware::LimitUploads` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.LimitUploads.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#101)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct LimitUploads 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#101)

``` rust
pub struct LimitUploads(/* private fields */);
```

The largest multipart form, in bytes, including the files that stream to disk.

The default is 16 MB. A larger form fails with `413 Content Too Large`. When the form’s `Content-Length` is over the limit, it fails before the route’s middleware and handler run. As with [`LimitBody`](struct.LimitBody.md "struct laravel::http::middleware::LimitBody"), the limit closest to the route wins.

``` rust
use laravel::http::middleware::LimitUploads;

route.post("/videos", store).middleware(LimitUploads::megabytes(500));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#103)

### `impl LimitUploads`

<a id="method.bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#108)

#### `pub const fn bytes(bytes: usize) -> LimitUploads`

Allow forms of up to this many bytes.

<a id="method.megabytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#114)

#### `pub const fn megabytes(megabytes: usize) -> LimitUploads`

Allow forms of up to this many megabytes, of 1,048,576 bytes each.

<a id="method.none"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#120)

#### `pub const fn none() -> LimitUploads`

Allow forms of any size.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

### `impl Clone for LimitUploads`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

#### `fn clone(&self) -> LimitUploads`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

### `impl Copy for LimitUploads`

<a id="impl-Debug-for-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

### `impl Debug for LimitUploads`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

### `impl Eq for LimitUploads`

<a id="impl-IntoMiddleware-for-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#125)

### `impl IntoMiddleware for LimitUploads`

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#126)

#### `fn into_group(self) -> MiddlewareGroup`

Convert into a group.

<a id="impl-PartialEq-for-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

### `impl PartialEq for LimitUploads`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

#### `fn eq(&self, other: &LimitUploads) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-LimitUploads"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/limits.rs#100)

### `impl StructuralPartialEq for LimitUploads`
