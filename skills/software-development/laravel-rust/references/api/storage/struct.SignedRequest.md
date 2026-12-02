> Laravel Rust 0.1.4 · `laravel::storage::SignedRequest` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.SignedRequest.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#21)

[laravel](../index.md)::[storage](index.md)

# Struct SignedRequest 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#21)

``` rust
#[non_exhaustive]pub struct SignedRequest {
    pub url: String,
    pub method: Method,
    pub headers: HeaderMap,
}
```

A temporary upload URL that [`Disk::temporary_upload_url`](struct.Disk.md#method.temporary_upload_url "method laravel::storage::Disk::temporary_upload_url") returns, along with the method and headers that the client must send with it unchanged.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.url"></a>

[§](#structfield.url)`url: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The signed URL to upload to. For an S3 or Laravel Cloud disk, the URL points at the bucket’s endpoint.

<a id="structfield.method"></a>

[§](#structfield.method)`method: `[<code>Method</code>](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Method.html)

The method to send, which is always `PUT`.

<a id="structfield.headers"></a>

[§](#structfield.headers)`headers: `[<code>HeaderMap</code>](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderMap.html)

The headers to send, which the signature covers.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SignedRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#19)

### `impl Clone for SignedRequest`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#19)

#### `fn clone(&self) -> SignedRequest`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SignedRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#19)

### `impl Debug for SignedRequest`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#19)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
