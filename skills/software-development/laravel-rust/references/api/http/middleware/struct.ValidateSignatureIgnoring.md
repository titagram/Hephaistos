> Laravel Rust 0.1.4 · `laravel::http::middleware::ValidateSignatureIgnoring` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.ValidateSignatureIgnoring.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#69)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct ValidateSignatureIgnoring 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#69)

``` rust
pub struct ValidateSignatureIgnoring { /* private fields */ }
```

Validates signed URLs while ignoring specific query parameters. See [`ValidateSignature::ignore`](struct.ValidateSignature.md#method.ignore "associated function laravel::http::middleware::ValidateSignature::ignore").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ValidateSignatureIgnoring"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#73)

### `impl ValidateSignatureIgnoring`

<a id="method.ignore"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#76)

#### `pub fn ignore<I, S>(self, parameters: I) -> ValidateSignatureIgnoring`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Allow additional query parameters to be added or changed.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ValidateSignatureIgnoring"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#68)

### `impl Clone for ValidateSignatureIgnoring`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#68)

#### `fn clone(&self) -> ValidateSignatureIgnoring`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ValidateSignatureIgnoring"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#68)

### `impl Debug for ValidateSignatureIgnoring`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#68)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-ValidateSignatureIgnoring"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#68)

### `impl Default for ValidateSignatureIgnoring`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#68)

#### `fn default() -> ValidateSignatureIgnoring`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-ValidateSignatureIgnoring"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#86)

### `impl Middleware for ValidateSignatureIgnoring`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#87)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
