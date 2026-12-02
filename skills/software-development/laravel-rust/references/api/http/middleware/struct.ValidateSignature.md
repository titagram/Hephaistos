> Laravel Rust 0.1.4 · `laravel::http::middleware::ValidateSignature` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.ValidateSignature.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#26)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct ValidateSignature 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#26)

``` rust
pub struct ValidateSignature;
```

Rejects requests whose URL isn’t [signed](../../url/fn.signed_route.md "fn laravel::url::signed_route"), or whose signature has expired, with a `403 Forbidden`.

``` rust
use laravel::http::middleware::ValidateSignature;

route.get("/unsubscribe/{user}", unsubscribe).middleware(ValidateSignature);
```

To allow specific query parameters to be added or changed, such as `utm_source`, use [`ValidateSignature::ignore`](#method.ignore "associated function laravel::http::middleware::ValidateSignature::ignore").

The error is an [`InvalidSignature`](../../url/enum.InvalidSignature.md "enum laravel::url::InvalidSignature"), which says whether the link expired or was never valid. When the link expired, you may render a page that offers a new one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ValidateSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#28)

### `impl ValidateSignature`

<a id="method.ignore"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#45)

#### `pub fn ignore<I, S>(parameters: I) -> ValidateSignatureIgnoring`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Allow these query parameters to be added or changed, such as the `utm_source` that an email service adds to links. Your handler can’t trust their values. The middleware always validates `expires`, even when you list it.

``` rust
use laravel::http::middleware::ValidateSignature;

route
    .get("/unsubscribe/{user}", unsubscribe)
    .middleware(ValidateSignature::ignore(["utm_source", "utm_campaign"]));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ValidateSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#25)

### `impl Clone for ValidateSignature`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#25)

#### `fn clone(&self) -> ValidateSignature`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-ValidateSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#25)

### `impl Copy for ValidateSignature`

<a id="impl-Debug-for-ValidateSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#25)

### `impl Debug for ValidateSignature`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#25)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-ValidateSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#25)

### `impl Default for ValidateSignature`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#25)

#### `fn default() -> ValidateSignature`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-ValidateSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#56)

### `impl Middleware for ValidateSignature`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#57)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
