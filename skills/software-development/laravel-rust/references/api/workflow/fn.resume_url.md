> Laravel Rust 0.1.4 · `laravel::workflow::resume_url` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.resume_url.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#62)

[laravel](../index.md)::[workflow](index.md)

# Function resume_url 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/url.rs#62)

``` rust
pub fn resume_url<T>(
    token: impl Into<Token<T>>,
    value: T,
) -> Result<ResumeUrl, Error>where
    T: Serialize,
```

Build a signed URL that resumes the run that owns `token` with `value`.

When anyone requests the URL with `GET` or `POST`, Laravel resumes the runs as [`resume`](fn.resume.md "fn laravel::workflow::resume") does. Put the URL in an email, such as an “Approve” link for a manager.

``` rust
use laravel::time::ToSpan;
use laravel::workflow;

#[derive(serde::Serialize, serde::Deserialize)]
enum Decision {
    Approved,
    Rejected,
}

let approve = workflow::resume_url(token, Decision::Approved)?.expires(3.days());
let link = approve.to_string();
```

Laravel signs the URL with the application’s key, so a caller can’t change its token or value. Building the URL reads nothing and records nothing, so a run that builds it again on a replay changes nothing. Laravel’s resume route responds with `202 Accepted`, or with `404 Not Found` when no unfinished run owns the token, so a webhook sender retries. To respond with a page or another response, send the URL to one of your routes with [`respond`](struct.ResumeUrl.md#method.respond "method laravel::workflow::ResumeUrl::respond").

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the value doesn’t serialize, or if there’s no `APP_KEY` to sign with.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
