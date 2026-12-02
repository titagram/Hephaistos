> Laravel Rust 0.1.4 · `laravel::http::RequestId` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.RequestId.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#25)

[laravel](../index.md)::[http](index.md)

# Struct RequestId 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#25)

``` rust
pub struct RequestId(/* private fields */);
```

The ID of a request. Every log line written while handling the request carries the ID, and the response returns it in the `X-Request-Id` header. A user who reports a failed request can give you the ID, and you can use it to find the request’s logs.

A request that arrives with an `X-Request-Id` header, such as one set by a load balancer, keeps that ID, so the same ID follows the request through every service. The incoming ID must be 1 to 128 ASCII letters, digits, `-`, `_`, `.`, or `:`. Otherwise, the request gets a new ID of 32 hex digits. You may take a `RequestId` as a handler argument, or read the ID with [`Request::id`](struct.Request.md#method.id "method laravel::http::Request::id").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#27)

### `impl RequestId`

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#55)

#### `pub fn as_str(&self) -> &str`

The ID as a string.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

### `impl Clone for RequestId`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

#### `fn clone(&self) -> RequestId`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

### `impl Debug for RequestId`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#70)

### `impl Display for RequestId`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#71)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

### `impl Eq for RequestId`

<a id="impl-FromRequestParts%3CS%3E-for-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#76)

### impl\<S\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [RequestId](struct.RequestId.md)

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#77)

#### `type Rejection = !`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#79)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<RequestId, <RequestId as FromRequestParts<S>>::Rejection>`

Perform the extraction.

<a id="impl-Hash-for-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

### `impl Hash for RequestId`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

### `impl PartialEq for RequestId`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

#### `fn eq(&self, other: &RequestId) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-RequestId"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request_id.rs#24)

### `impl StructuralPartialEq for RequestId`
