> Laravel Rust 0.1.4 · `laravel::slack::authorize_url` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/fn.authorize_url.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#101)

[laravel](../index.md)::[slack](index.md)

# Function authorize_url 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#101)

``` rust
pub fn authorize_url<S>(
    state: &str,
    scopes: impl IntoIterator<Item = S>,
) -> Result<String, Error>where
    S: AsRef<str>,
```

Builds Slack’s OAuth consent URL for the requested bot scopes.

After the user approves your app, Slack redirects back to your app’s redirect URL with `state` and an authorization code to pass to [`install`](fn.install.md "fn laravel::slack::install"). Pass a random `state` value stored in the session and verify it in your callback to prevent CSRF.

``` rust
use laravel::prelude::*;
use laravel::slack;

pub async fn connect(session: Session) -> laravel::Result<Redirect> {
    let state = laravel::str::random(40);

    session.put("slack_state", &state);

    Ok(Redirect::to(slack::authorize_url(
        &state,
        ["chat:write", "incoming-webhook"],
    )?))
}
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if `SLACK_CLIENT_ID` isn’t configured or is empty.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
