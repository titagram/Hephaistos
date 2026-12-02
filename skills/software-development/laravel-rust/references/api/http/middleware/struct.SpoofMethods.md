> Laravel Rust 0.1.4 · `laravel::http::middleware::SpoofMethods` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.SpoofMethods.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#31)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct SpoofMethods 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#31)

``` rust
pub struct SpoofMethods;
```

Lets HTML forms send `PUT`, `PATCH`, and `DELETE` requests through a hidden `_method` field, even though a form can only send `GET` and `POST`:

``` text
<form method="POST" action="/posts/1">
    <input type="hidden" name="_method" value="DELETE">
</form>
```

The field may be in a URL-encoded or `multipart/form-data` body, or in the query string. JavaScript clients may send the `X-HTTP-Method-Override` header instead, and the header wins over the field. The value may be in any letter case. Only a `POST` request changes its method, and only into one of those three methods, so [`PreventRequestForgery`](struct.PreventRequestForgery.md "struct laravel::http::middleware::PreventRequestForgery") still checks the request.

`SpoofMethods` is global middleware, so it runs before routing. In a multipart form, it reads only the fields before the first file and leaves the whole body for the route, so put `_method` before the form’s file inputs. It doesn’t read `_method` from a URL-encoded body that has no `Content-Length` or is larger than the global [`LimitBody`](struct.LimitBody.md "struct laravel::http::middleware::LimitBody"), which defaults to 2 MB. For those requests, send the header, or put `_method` in the query string.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SpoofMethods"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#30)

### `impl Clone for SpoofMethods`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#30)

#### `fn clone(&self) -> SpoofMethods`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-SpoofMethods"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#30)

### `impl Copy for SpoofMethods`

<a id="impl-Debug-for-SpoofMethods"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#30)

### `impl Debug for SpoofMethods`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#30)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SpoofMethods"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#30)

### `impl Default for SpoofMethods`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#30)

#### `fn default() -> SpoofMethods`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-SpoofMethods"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#33)

### `impl Middleware for SpoofMethods`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#34)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
