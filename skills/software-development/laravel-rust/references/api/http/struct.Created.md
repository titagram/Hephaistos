> Laravel Rust 0.1.4 · `laravel::http::Created` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Created.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#23)

[laravel](../index.md)::[http](index.md)

# Struct Created 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#23)

``` rust
pub struct Created<T>(pub T);
```

A `201 Created` response with a JSON body, usually the resource a handler just stored.

``` rust
use laravel::http::Created;

async fn store() -> Created<User> {
    // ...
    Created(User { id: 1 })
}
```

To say where the new resource lives, add a `Location` header with [`IntoResponse::with_header`](trait.IntoResponse.md#method.with_header "method laravel::http::IntoResponse::with_header").

<a id="fields"></a>

## Tuple Fields

<a id="structfield.0"></a>

[§](#structfield.0)`0: T`

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Created%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#21)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Created](struct.Created.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#21)

#### `fn clone(&self) -> Created<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Created%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#21)

### impl\<T\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Created](struct.Created.md)\<T\>

where T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

<a id="impl-Debug-for-Created%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#21)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Created](struct.Created.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#21)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Created%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#21)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [Created](struct.Created.md)\<T\>

where T: [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html),

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#21)

#### `fn default() -> Created<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-IntoResponse-for-Created%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#25)

### impl\<T\> [IntoResponse](trait.IntoResponse.md) for [Created](struct.Created.md)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#26)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](struct.Response.md "struct laravel::http::Response"). [Read more](trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](trait.IntoResponse.md#method.without_cookie)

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
