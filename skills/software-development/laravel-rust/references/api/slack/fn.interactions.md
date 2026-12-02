> Laravel Rust 0.1.4 · `laravel::slack::interactions` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/fn.interactions.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#215)

[laravel](../index.md)::[slack](index.md)

# Function interactions 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#215)

``` rust
pub async fn interactions(
    headers: HeaderMap,
    body: Bytes,
) -> Result<StatusCode, Error>
```

Handle Slack’s interaction requests.

Register this handler in your `api` routes, and point your Slack app’s **Request URL** at the route:

``` rust
use laravel::routing::Router;
use laravel::slack;

pub fn routes(route: &mut Router) {
    route.post("/slack/interactions", slack::interactions);
}
```

The handler checks each request’s signature with `SLACK_SIGNING_SECRET` and refuses requests that are more than five minutes old. It dispatches the [`Action`](trait.Action.md "trait laravel::slack::Action") behind the button or menu as a queued job and answers right away, because Slack waits only three seconds for a response.

A click that has no action, such as a click on a link button, gets an answer and nothing else. The handler answers the same way when the action is no longer registered or its fields no longer decode, and also logs a warning.

<a id="errors"></a>

## [§](#errors)Errors

Returns a `401` for a request that Slack didn’t sign and a `400` for a malformed request. It returns a `500` when `SLACK_SIGNING_SECRET` isn’t set or the job can’t be dispatched.
