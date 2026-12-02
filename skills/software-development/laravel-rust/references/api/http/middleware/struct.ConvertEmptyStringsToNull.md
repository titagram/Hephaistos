> Laravel Rust 0.1.4 · `laravel::http::middleware::ConvertEmptyStringsToNull` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.ConvertEmptyStringsToNull.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#90)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct ConvertEmptyStringsToNull 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#90)

``` rust
pub struct ConvertEmptyStringsToNull { /* private fields */ }
```

Turns empty string input into `null`, except the fields you name.

`ConvertEmptyStringsToNull` is in the default global middleware, after [`TrimStrings`](struct.TrimStrings.md "struct laravel::http::middleware::TrimStrings"), so a field that holds only whitespace also becomes `null`. Like `TrimStrings`, it converts the input when the handler reads it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ConvertEmptyStringsToNull"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#94)

### `impl ConvertEmptyStringsToNull`

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#96)

#### `pub fn except<I, S>(fields: I) -> ConvertEmptyStringsToNull`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Convert every field except these, named by dot-notation path, such as `address.line_2`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ConvertEmptyStringsToNull"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#89)

### `impl Clone for ConvertEmptyStringsToNull`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#89)

#### `fn clone(&self) -> ConvertEmptyStringsToNull`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ConvertEmptyStringsToNull"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#89)

### `impl Debug for ConvertEmptyStringsToNull`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#89)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-ConvertEmptyStringsToNull"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#119)

### `impl Default for ConvertEmptyStringsToNull`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#120)

#### `fn default() -> ConvertEmptyStringsToNull`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-ConvertEmptyStringsToNull"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#125)

### `impl Middleware for ConvertEmptyStringsToNull`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#126)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
