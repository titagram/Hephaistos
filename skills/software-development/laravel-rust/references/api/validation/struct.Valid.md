> Laravel Rust 0.1.4 · `laravel::validation::Valid` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.Valid.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3076)

[laravel](../index.md)::[validation](index.md)

# Struct Valid 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3076)

``` rust
pub struct Valid<T>(pub T)
where
    T: ValidatesRequest;
```

Request input decoded and validated before the handler runs.

Take `Valid<T>` as the handler’s last argument, because it reads the request body. It dereferences to `T`, so you can read fields directly as `form.email`, or destructure `Valid(form): Valid<T>` (or call [`into_inner`](../prelude/struct.Valid.md#method.into_inner "method laravel::prelude::Valid::into_inner")) when you need the owned value. When the input is invalid, a JSON or API request gets a `422` response, and a browser form gets a redirect back with the errors and old input. To render the form yourself instead, call [`Request::validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate") and match its error.

<a id="fields"></a>

## Tuple Fields

<a id="structfield.0"></a>

[§](#structfield.0)`0: T`

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Valid%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3078)

### impl\<T\> [Valid](../prelude/struct.Valid.md)\<T\>

where T: [ValidatesRequest](trait.ValidatesRequest.md),

<a id="method.into_inner"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3080)

#### `pub fn into_inner(self) -> T`

Returns the validated input by value.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Valid%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3075)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Valid](../prelude/struct.Valid.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + [ValidatesRequest](trait.ValidatesRequest.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3075)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-Valid%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3085)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Valid](../prelude/struct.Valid.md)\<T\>

where T: [ValidatesRequest](trait.ValidatesRequest.md),

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3086)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3088)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-DerefMut-for-Valid%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3093)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [Valid](../prelude/struct.Valid.md)\<T\>

where T: [ValidatesRequest](trait.ValidatesRequest.md),

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3094)

#### `fn deref_mut(&mut self) -> &mut T`

Mutably dereferences the value.

<a id="impl-FromRequest%3CS%3E-for-Valid%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3099)

### impl\<S, T\> [FromRequest](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequest.html)\<S\> for [Valid](../prelude/struct.Valid.md)\<T\>

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [ValidatesRequest](trait.ValidatesRequest.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3104)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#3106)

#### `async fn from_request( request: Request<Body>, state: &S, ) -> Result<Valid<T>, Error>`

Perform the extraction.
