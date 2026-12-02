> Laravel Rust 0.1.4 · `laravel::prelude::Json` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/struct.Json.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#34)

[laravel](../index.md)::[prelude](index.md)

# Struct Json 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#34)

``` rust
pub struct Json<T>(pub T);
```

A JSON request body deserialized into `T`, or a JSON response serialized from `T`.

As a handler argument, `Json` reads the request body, so it must be the handler’s last argument:

``` rust
use laravel::http::Json;

async fn store(Json(post): Json<Post>) -> Json<Post> {
    // Store the post...
    Json(post)
}
```

Extraction fails with a `400` when the body isn’t valid JSON, and with a `415` when the request’s `Content-Type` isn’t JSON. A body larger than its [`LimitBody`](../http/middleware/struct.LimitBody.md "struct laravel::http::middleware::LimitBody") fails with a `413`. JSON that doesn’t fit `T` fails with an [`InvalidInput`](../validation/struct.InvalidInput.md "struct laravel::validation::InvalidInput") error, a `422` that names each wrong field. The error handler renders each of these failures as it renders any other error.

As a response, a value that can’t be serialized, such as a map whose keys aren’t strings, becomes a `500` that Laravel reports.

<a id="fields"></a>

## Tuple Fields

<a id="structfield.0"></a>

[§](#structfield.0)`0: T`

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Json](../http/struct.Json.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

#### `fn clone(&self) -> Json<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

### impl\<T\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Json](../http/struct.Json.md)\<T\>

where T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

<a id="impl-Debug-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Json](../http/struct.Json.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [Json](../http/struct.Json.md)\<T\>

where T: [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html),

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

#### `fn default() -> Json<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#36)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Json](../http/struct.Json.md)\<T\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#37)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#39)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-DerefMut-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#44)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [Json](../http/struct.Json.md)\<T\>

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#45)

#### `fn deref_mut(&mut self) -> &mut T`

Mutably dereferences the value.

<a id="impl-Eq-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

### impl\<T\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [Json](../http/struct.Json.md)\<T\>

where T: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-From%3CJson%3CT%3E%3E-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#348)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Json](../http/struct.Json.md)\<T\>\> for [EventData](../http/sse/struct.EventData.md)

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#349)

#### `fn from(_: Json<T>) -> EventData`

Converts to this type from the input type.

<a id="impl-From%3CT%3E-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#50)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for [Json](../http/struct.Json.md)\<T\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#51)

#### `fn from(value: T) -> Json<T>`

Converts to this type from the input type.

<a id="impl-FromRequest%3CS%3E-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/request.rs#364)

### impl\<S, T\> [FromRequest](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequest.html)\<S\> for [Json](../http/struct.Json.md)\<T\>

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [FromInput](../validation/trait.FromInput.md),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/request.rs#365)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/request.rs#367)

#### `async fn from_request( request: Request<Body>, _state: &S, ) -> Result<Json<T>, Error>`

Perform the extraction.

<a id="impl-IntoResponse-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#56)

### impl\<T\> [IntoResponse](../http/trait.IntoResponse.md) for [Json](../http/struct.Json.md)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#57)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"). [Read more](../http/trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](../http/trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](../http/trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](../http/trait.IntoResponse.md#method.without_cookie)

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#111)

#### `fn with_header<K, V>(self, name: K, value: V) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="method.with_headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#122)

#### `fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, each replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="impl-PartialEq-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Json](../http/struct.Json.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

#### `fn eq(&self, other: &Json<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#32)

### impl\<T\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [Json](../http/struct.Json.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),
