> Laravel Rust 0.1.4 · `laravel::workflow::ResumeUrl` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.ResumeUrl.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#106)

[laravel](../index.md)::[workflow](index.md)

# Struct ResumeUrl 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#106)

``` rust
pub struct ResumeUrl { /* private fields */ }
```

A signed URL that resumes a wait, built by [`resume_url`](fn.resume_url.md "fn laravel::workflow::resume_url") or [`webhook_url`](fn.webhook_url.md "fn laravel::workflow::webhook_url").

A `ResumeUrl` displays and serializes as the URL string.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ResumeUrl"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#115)

### `impl ResumeUrl`

<a id="method.expires"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#135)

#### `pub fn expires(self, expiration: impl Into<Moment>) -> ResumeUrl`

Make the URL stop working at `expiration`.

`expiration` is a span from now, such as `3.days()`, or the [`Moment`](../time/struct.Moment.md "struct laravel::time::Moment") the URL expires at.

<a id="method.respond"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#183)

#### `pub fn respond<H, T>( self, handler: H, parameters: impl RouteParams, ) -> Result<ResumeUrl, Error>`

where H: [RouteHandler](../routing/trait.RouteHandler.md)\<T\>, T: TakesResume,

Point the URL at the route that `handler` handles, so the handler’s response answers the request.

`parameters` are the route’s parameters, in the form [`url::route`](../url/fn.route.md "fn laravel::url::route") takes them. The handler takes a [`Resume<T>`](struct.Resume.md "struct laravel::workflow::Resume") as its last argument, which resumes the run before the handler runs and gives the handler the value:

``` rust
use laravel::workflow::{self, Resume, Resumed};

pub async fn decided(resume: Resume<Decision>) -> &'static str {
    match resume.outcome {
        Resumed::NotFound => "This expense was already decided.",
        _ => "Thanks, the expense is approved.",
    }
}

let approve = workflow::resume_url(token, Decision::Approved)?.respond(decided, ())?;
```

The route’s middleware run before the run resumes, so with `Authenticate` on the route, only a signed-in user can resume the run. A handler without a `Resume<T>` doesn’t compile:

[ⓘ](struct.ResumeUrl.md)

``` rust
async fn thanks() -> &'static str { "Thanks" }
let url = laravel::workflow::resume_url("expenses.7.decision", true)?.respond(thanks, ())?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Returns the same errors as [`url::route`](../url/fn.route.md "fn laravel::url::route"), such as when the handler handles no route.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if called outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ResumeUrl"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#104)

### `impl Clone for ResumeUrl`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#104)

#### `fn clone(&self) -> ResumeUrl`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ResumeUrl"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#219)

### `impl Debug for ResumeUrl`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#220)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ResumeUrl"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#201)

### `impl Display for ResumeUrl`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#202)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Serialize-for-ResumeUrl"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#230)

### `impl Serialize for ResumeUrl`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#231)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
