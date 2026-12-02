> Laravel Rust 0.1.4 · `laravel::slack::install` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/fn.install.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#146)

[laravel](../index.md)::[slack](index.md)

# Function install 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#146)

``` rust
pub async fn install(code: &str) -> Result<Installation, Error>
```

Exchanges an OAuth authorization code from Slack’s consent screen for a workspace [`Installation`](struct.Installation.md "struct laravel::slack::Installation") via `oauth.v2.access`.

``` rust
use laravel::slack;

let installation = slack::install(code).await?;
let _token = installation.bot_token;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if `SLACK_CLIENT_ID` or `SLACK_CLIENT_SECRET` isn’t configured, if the HTTP request fails, if Slack responds with a non-2xx status or `ok: false`, or if the response cannot be decoded.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
