> Laravel Rust 0.1.4 · `laravel::workflow::webhook_url` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.webhook_url.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#97)

[laravel](../index.md)::[workflow](index.md)

# Function webhook_url 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#97)

``` rust
pub fn webhook_url(token: impl Into<String>) -> Result<ResumeUrl, Error>
```

Build a signed URL that resumes the run that owns `token` with a request’s JSON body.

Use it for a service that calls back when it finishes, such as a payment provider. A request without a body resumes the runs with `null`, and a request whose body isn’t JSON gets a `400` response.

``` rust
use laravel::workflow;

let callback = workflow::webhook_url(format!("scans.{run_id}"))?;
```

The run decodes the body as the type its [`wait_for`](struct.Run.md#method.wait_for "method laravel::workflow::Run::wait_for") names, and a body that doesn’t decode fails the run. Anyone with the URL can send any body. Either wait for a type that accepts what the service sends, such as `serde_json::Value`, or use [`respond`](struct.ResumeUrl.md#method.respond "method laravel::workflow::ResumeUrl::respond") with a handler whose [`Resume<T>`](struct.Resume.md "struct laravel::workflow::Resume") rejects other bodies.

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if there’s no `APP_KEY` to sign with.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
