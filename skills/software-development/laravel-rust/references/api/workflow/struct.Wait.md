> Laravel Rust 0.1.4 · `laravel::workflow::Wait` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.Wait.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#871)

[laravel](../index.md)::[workflow](index.md)

# Struct Wait 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#871)

``` rust
pub struct Wait<'r, T> { /* private fields */ }
```

A wait for a token’s value, built by [`Run::wait_for`](struct.Run.md#method.wait_for "method laravel::workflow::Run::wait_for"), [`Run::wait`](struct.Run.md#method.wait "method laravel::workflow::Run::wait"), or [`Inbox::next`](struct.Inbox.md#method.next "method laravel::workflow::Inbox::next").

Await the wait to suspend the run until [`workflow::resume`](fn.resume.md "fn laravel::workflow::resume") gives the token a value.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#882)

### impl\<'r, T\> [Wait](struct.Wait.md)\<'r, T\>

<a id="method.token"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#886)

#### `pub const fn token(&self) -> &Token<T>`

The token that the wait is for, which [`workflow::resume`](fn.resume.md "fn laravel::workflow::resume") resumes with a `T`.

<a id="method.resume_url"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#896)

#### `pub fn resume_url(&self, value: impl Into<T>) -> Result<ResumeUrl, Error>`

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

Build a [resume URL](fn.resume_url.md "fn laravel::workflow::resume_url") that resumes this wait with `value`.

<a id="errors"></a>

##### [§](#errors)Errors

Returns the same errors as [`workflow::resume_url`](fn.resume_url.md "fn laravel::workflow::resume_url").

<a id="method.webhook_url"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#910)

#### `pub fn webhook_url(&self) -> Result<ResumeUrl, Error>`

Build a [webhook URL](fn.webhook_url.md "fn laravel::workflow::webhook_url") that resumes this wait with a request’s JSON body.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns the same errors as [`workflow::webhook_url`](fn.webhook_url.md "fn laravel::workflow::webhook_url").

<a id="method.timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#918)

#### `pub fn timeout( self, span: impl Into<ZonedDateTimeArithmetic>, ) -> TimedWait<'r, T>`

Stop waiting after `span`, such as `11.days()`.

The wait returns `Some(value)` if a resume comes first, and `None` if the time passes first.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#869)

### impl\<'r, T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Wait](struct.Wait.md)\<'r, T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#869)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#926)

### impl\<'r, T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [Wait](struct.Wait.md)\<'r, T\>

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'r,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#927)

#### `type Output = Result<T, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#928)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<T, Error>> + Send + 'r>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#930)

#### `fn into_future(self) -> <Wait<'r, T> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
