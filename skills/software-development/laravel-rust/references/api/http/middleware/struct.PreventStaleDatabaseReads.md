> Laravel Rust 0.1.4 · `laravel::http::middleware::PreventStaleDatabaseReads` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.PreventStaleDatabaseReads.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#25)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct PreventStaleDatabaseReads 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#25)

``` rust
pub struct PreventStaleDatabaseReads(/* private fields */);
```

Send reads on the default database connection to its writer after a write in the same session.

The default window is two seconds. A request that only reads does not extend the window. Append this middleware to the `web` group so it runs after `StartSession` and before the routes that read or write the database.

``` rust
use laravel::Application;
use laravel::http::middleware::PreventStaleDatabaseReads;

let app = Application::configure().with_middleware(|middleware, _| {
    middleware.web(|web| {
        web.append(PreventStaleDatabaseReads::default());
    });
});
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PreventStaleDatabaseReads"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#27)

### `impl PreventStaleDatabaseReads`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#38)

#### `pub fn new(window: impl Into<ZonedDateTimeArithmetic>) -> Self`

Set the window during which reads use the writer, such as `5.seconds()`. A zero window disables the middleware.

``` rust
use laravel::http::middleware::PreventStaleDatabaseReads;
use laravel::time::ToSpan;

let middleware = PreventStaleDatabaseReads::new(5.seconds());
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-PreventStaleDatabaseReads"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#24)

### `impl Clone for PreventStaleDatabaseReads`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#24)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-PreventStaleDatabaseReads"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#24)

### `impl Copy for PreventStaleDatabaseReads`

<a id="impl-Debug-for-PreventStaleDatabaseReads"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#24)

### `impl Debug for PreventStaleDatabaseReads`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#24)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-PreventStaleDatabaseReads"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#43)

### `impl Default for PreventStaleDatabaseReads`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#44)

#### `fn default() -> Self`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-PreventStaleDatabaseReads"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#49)

### `impl Middleware for PreventStaleDatabaseReads`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#50)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
