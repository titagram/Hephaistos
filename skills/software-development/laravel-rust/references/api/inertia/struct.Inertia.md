> Laravel Rust 0.1.4 · `laravel::inertia::Inertia` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Inertia.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#295)

[laravel](../index.md)::[inertia](index.md)

# Struct Inertia 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#295)

``` rust
pub struct Inertia(/* private fields */);
```

The current request’s Inertia handle, available as a handler extractor or from [`Request::inertia`](../http/struct.Request.md#method.inertia "method laravel::http::Request::inertia").

Clones share state, so props shared or data flashed through one clone apply to the page rendered through another.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#297)

### `impl Inertia`

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#300)

#### `pub fn config(&self) -> &Config`

The Inertia configuration for this request.

<a id="method.render"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#309)

#### `pub fn render( &self, component: impl Into<String>, props: impl IntoProps, ) -> Page`

Render a page component.

`props` may be [`Props`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Props.html "struct laravel::inertia::props::Props"), usually built with [`props!`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/macro.props.html "macro laravel::inertia::props"), any `Serialize` type that serializes to an object (such as a struct), or `()` when the page needs no props beyond your shared data.

<a id="method.share"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#314)

#### `pub fn share(&self, key: impl Into<String>, value: impl IntoProp) -> &Inertia`

Share a prop with this request’s page.

<a id="method.flash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#321)

#### `pub fn flash(&self, key: impl Into<String>, value: impl Serialize) -> &Inertia`

Flash data to the next page, in its `flash` field. Unlike props, flash data isn’t kept in the browser history, which suits notifications.

<a id="method.with_errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#327)

#### `pub fn with_errors(&self, errors: impl Into<ValidationErrors>) -> &Inertia`

Share validation errors with the next page, in the default error bag.

<a id="method.with_errors_in"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#333)

#### `pub fn with_errors_in( &self, bag: impl Into<String>, errors: impl Into<ValidationErrors>, ) -> &Inertia`

Share validation errors with the next page, in the given error bag.

<a id="method.clear_history"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#339)

#### `pub fn clear_history(&self) -> &Inertia`

Clear the browser history on the next page, so encrypted pages can’t be restored.

<a id="method.preserve_fragment"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#345)

#### `pub fn preserve_fragment(&self) -> &Inertia`

Keep the URL fragment of the current visit across the next redirect.

<a id="method.encrypt_history"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#351)

#### `pub fn encrypt_history(&self, encrypt: bool) -> &Inertia`

Encrypt this request’s page in the browser history.

<a id="method.back"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#358)

#### `pub fn back(&self) -> Response<String>`

Redirect back to the previous page (the `Referer`), or `/`.

<a id="method.back_with_errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#364)

#### `pub fn back_with_errors( &self, errors: impl Into<ValidationErrors>, ) -> Response<String>`

Share validation errors with the next page and redirect back.

<a id="method.location"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#371)

#### `pub fn location(&self, url: impl AsRef<str>) -> Response<String>`

Redirect to an external URL, or force a full page load. Inertia visits receive a `409 Conflict` with an `X-Inertia-Location` header.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#294)

### `impl Clone for Inertia`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#294)

#### `fn clone(&self) -> Inertia`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#294)

### `impl Debug for Inertia`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#294)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-FromRequestParts%3CS%3E-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#376)

### impl\<S\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Inertia](struct.Inertia.md)

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#377)

#### `type Rejection = MissingInertiaLayer`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#379)

#### `async fn from_request_parts( parts: &mut Parts, state: &S, ) -> Result<Inertia, <Inertia as FromRequestParts<S>>::Rejection>`

Perform the extraction.

<a id="impl-OptionalFromRequestParts%3CS%3E-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#386)

### impl\<S\> [OptionalFromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/option/trait.OptionalFromRequestParts.html)\<S\> for [Inertia](struct.Inertia.md)

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#387)

#### `type Rejection = !`

If the extractor fails, it will use this “rejection” type. [Read more](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/option/trait.OptionalFromRequestParts.html#associatedtype.Rejection)

<a id="method.from_request_parts-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#389)

#### `async fn from_request_parts( parts: &mut Parts, state: &S, ) -> Result<Option<Inertia>, <Inertia as OptionalFromRequestParts<S>>::Rejection>`

Perform the extraction.
