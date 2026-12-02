> Laravel Rust 0.1.4 · `laravel::http::middleware::TrimStrings` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.TrimStrings.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#29)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct TrimStrings 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#29)

``` rust
pub struct TrimStrings { /* private fields */ }
```

Trims leading and trailing whitespace and NUL bytes from string input, except passwords and the fields you name. Validation skips most rules on a string of only those characters, as Laravel does, so trimming them keeps such a string from reaching a handler unchecked.

`TrimStrings` is in the default global middleware. It trims the input when the handler reads it, including strings inside arrays and nested objects, and it never reads the body only to trim it.

``` rust
use laravel::http::MiddlewareConfig;
use laravel::http::middleware::TrimStrings;

fn configure(middleware: &mut MiddlewareConfig) {
    middleware.replace(TrimStrings::except(["signature"]));
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TrimStrings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#33)

### `impl TrimStrings`

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#38)

#### `pub fn except<I, S>(fields: I) -> TrimStrings`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Trim every field except these, named by dot-notation path, such as `address.line_1`.

The top-level `password`, `password_confirmation`, and `current_password` fields are always left untrimmed as well.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TrimStrings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#28)

### `impl Clone for TrimStrings`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#28)

#### `fn clone(&self) -> TrimStrings`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TrimStrings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#28)

### `impl Debug for TrimStrings`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#28)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-TrimStrings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#70)

### `impl Default for TrimStrings`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#72)

#### `fn default() -> TrimStrings`

Trim every field except the top-level password fields.

<a id="impl-Middleware-for-TrimStrings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#77)

### `impl Middleware for TrimStrings`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#78)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
