> Laravel Rust 0.1.4 · `laravel::workflow::Inbox` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.Inbox.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1033)

[laravel](../index.md)::[workflow](index.md)

# Struct Inbox 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1033)

``` rust
pub struct Inbox<'r, T> { /* private fields */ }
```

A token that takes many values, built by [`Run::inbox_for`](struct.Run.md#method.inbox_for "method laravel::workflow::Run::inbox_for") or [`Run::inbox`](struct.Run.md#method.inbox "method laravel::workflow::Run::inbox").

Read the values in the order they arrived with [`next`](#method.next "method laravel::workflow::Inbox::next").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1043)

### impl\<'r, T\> [Inbox](struct.Inbox.md)\<'r, T\>

<a id="method.token"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1046)

#### `pub const fn token(&self) -> &Token<T>`

The inbox’s token, which [`workflow::resume`](fn.resume.md "fn laravel::workflow::resume") resumes with a `T`.

<a id="method.resume_url"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1056)

#### `pub fn resume_url(&self, value: impl Into<T>) -> Result<ResumeUrl, Error>`

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

Build a [resume URL](fn.resume_url.md "fn laravel::workflow::resume_url") that adds `value` to the inbox on each request.

<a id="errors"></a>

##### [§](#errors)Errors

Returns the same errors as [`workflow::resume_url`](fn.resume_url.md "fn laravel::workflow::resume_url").

<a id="method.webhook_url"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1069)

#### `pub fn webhook_url(&self) -> Result<ResumeUrl, Error>`

Build a [webhook URL](fn.webhook_url.md "fn laravel::workflow::webhook_url") that adds each request’s JSON body to the inbox.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns the same errors as [`workflow::webhook_url`](fn.webhook_url.md "fn laravel::workflow::webhook_url").

<a id="method.next"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1085)

#### `pub fn next(&mut self) -> Wait<'r, T>`

Wait for the inbox’s next value.

Await the wait for the value, or add [`timeout`](struct.Wait.md#method.timeout "method laravel::workflow::Wait::timeout") to get `None` when no value arrives in time. A value that arrives after a read timed out goes to the next read.

The run records each read as the token and the read’s number, as in `expenses.7.votes #2`. Reading an inbox more than 1,000 times fails the run, so hand a long conversation to a new run instead.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1032)

### impl\<'r, T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Inbox](struct.Inbox.md)\<'r, T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1032)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
