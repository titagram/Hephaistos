> Laravel Rust 0.1.4 · `laravel::validation::ValidRequest` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.ValidRequest.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3134)

[laravel](../index.md)::[validation](index.md)

# Struct ValidRequest 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3134)

``` rust
pub struct ValidRequest<T>where
    T: ValidatesRequest,{ /* private fields */ }
```

Validated input together with the request it came from.

Like [`Valid<T>`](../prelude/struct.Valid.md "struct laravel::prelude::Valid"), `ValidRequest<T>` validates `T` before the handler runs and reads the request body, so take it as the handler’s last argument. It dereferences to `T`, and [`request`](#method.request "method laravel::validation::ValidRequest::request") returns the request. Use it in a handler that needs both, such as one that also reads the client’s IP address.

``` rust
use laravel::validation::{ValidRequest, Validate};

#[derive(serde::Deserialize, Validate)]
#[validate(anyone)]
struct Login {
    #[validate(required, email)]
    email: String,
}

async fn login(login: ValidRequest<Login>) -> String {
    format!("{}|{}", login.email, login.request().ip())
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ValidRequest%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3139)

### impl\<T\> [ValidRequest](struct.ValidRequest.md)\<T\>

where T: [ValidatesRequest](trait.ValidatesRequest.md),

<a id="method.request"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3141)

#### `pub const fn request(&self) -> &Request`

Returns the request the input came from.

<a id="method.into_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3146)

#### `pub fn into_parts(self) -> (T, Request)`

Returns the validated input and the request, by value.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ValidRequest%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3133)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [ValidRequest](struct.ValidRequest.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + [ValidatesRequest](trait.ValidatesRequest.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3133)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-ValidRequest%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3151)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [ValidRequest](struct.ValidRequest.md)\<T\>

where T: [ValidatesRequest](trait.ValidatesRequest.md),

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3152)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3154)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-DerefMut-for-ValidRequest%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3159)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [ValidRequest](struct.ValidRequest.md)\<T\>

where T: [ValidatesRequest](trait.ValidatesRequest.md),

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3160)

#### `fn deref_mut(&mut self) -> &mut T`

Mutably dereferences the value.

<a id="impl-FromRequest%3CS%3E-for-ValidRequest%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3165)

### impl\<S, T\> [FromRequest](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequest.html)\<S\> for [ValidRequest](struct.ValidRequest.md)\<T\>

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [ValidatesRequest](trait.ValidatesRequest.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3170)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3172)

#### `async fn from_request( request: Request<Body>, state: &S, ) -> Result<ValidRequest<T>, Error>`

Perform the extraction.
