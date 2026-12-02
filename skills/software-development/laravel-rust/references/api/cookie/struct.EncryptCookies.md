> Laravel Rust 0.1.4 · `laravel::cookie::EncryptCookies` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cookie/struct.EncryptCookies.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/cookie/mod.rs#37)

[laravel](../index.md)::[cookie](index.md)

# Struct EncryptCookies 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/cookie/mod.rs#37)

``` rust
pub struct EncryptCookies { /* private fields */ }
```

Encrypts the cookies on outgoing responses and decrypts the cookies the browser sends back, except the cookies you name. `EncryptCookies` is the first middleware in the `web` group.

Each encrypted value is bound to its cookie’s name, so it can’t be moved to another cookie. The middleware drops values that fail to decrypt, as if the browser hadn’t sent them. It doesn’t encrypt cookies that middleware outside it add to the response.

``` rust
use laravel::cookie::EncryptCookies;
use laravel::http::MiddlewareConfig;

fn configure(middleware: &mut MiddlewareConfig) {
    middleware.replace(EncryptCookies::except(["analytics_consent"]));
}
```

When the application has no valid encryption key, every request that passes through `EncryptCookies` fails with that error.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-EncryptCookies"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/cookie/mod.rs#72)

### `impl EncryptCookies`

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/cookie/mod.rs#74)

#### `pub fn except<I, S>(names: I) -> EncryptCookies`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Encrypt every cookie except the ones with these names, which pass through unchanged.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-EncryptCookies"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/cookie/mod.rs#36)

### `impl Clone for EncryptCookies`

<a id="method.clone"></a>



#### `fn clone(&self) -> EncryptCookies`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-EncryptCookies"></a>



### `impl Debug for EncryptCookies`

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-EncryptCookies"></a>



### `impl Default for EncryptCookies`

<a id="method.default"></a>



#### `fn default() -> EncryptCookies`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-EncryptCookies"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/cookie/mod.rs#175)

### `impl Middleware for EncryptCookies`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/cookie/mod.rs#176)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../http/trait.Middleware.md#tymethod.handle)
