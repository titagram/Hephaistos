> Laravel Rust 0.1.4 · `laravel::workflow::Resume` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.Resume.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#245)

[laravel](../index.md)::[workflow](index.md)

# Struct Resume 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#245)

``` rust
#[non_exhaustive]pub struct Resume<T> {
    pub value: T,
    pub outcome: Resumed,
}
```

The last argument of a handler that a [`ResumeUrl`](struct.ResumeUrl.md "struct laravel::workflow::ResumeUrl") responds with.

Extracting a `Resume<T>` checks the URL’s signature, resumes the run that owns its token, and gives the handler the value. Extraction fails with a `403` when the signature is wrong or has expired, and with a `405` for a `HEAD` request, so a link checker resumes nothing. When the body sent to a [webhook URL](fn.webhook_url.md "fn laravel::workflow::webhook_url") isn’t JSON or doesn’t decode as `T`, extraction fails with a `400` and resumes nothing.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.value"></a>

[§](#structfield.value)`value: T`

The value that resumed the runs.

<a id="structfield.outcome"></a>

[§](#structfield.outcome)`outcome: `[<code>Resumed</code>](enum.Resumed.md)

Whether a run took the value.

When someone clicks a link after the run finished, the outcome is [`Resumed::NotFound`](enum.Resumed.md#variant.NotFound "variant laravel::workflow::Resumed::NotFound").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Resume%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#243)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Resume](struct.Resume.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#243)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-FromRequest%3CS%3E-for-Resume%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#254)

### impl\<S, T\> [FromRequest](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequest.html)\<S\> for [Resume](struct.Resume.md)\<T\>

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#255)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#257)

#### `async fn from_request( request: Request<Body>, state: &S, ) -> Result<Resume<T>, Error>`

Perform the extraction.
