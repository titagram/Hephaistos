> Laravel Rust 0.1.4 · `laravel::notification::ReceivesSlack` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.ReceivesSlack.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#279)

[laravel](../index.md)::[notification](index.md)

# Trait ReceivesSlack 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#279)

``` rust
pub trait ReceivesSlack {
    // Required method
    fn slack_route(&self) -> Option<Route>;
}
```

A notifiable that receives notification Slack messages, such as a team with a channel.

``` rust
use laravel::notification::ReceivesSlack;
use laravel::slack::Route;

pub struct Team {
    pub slack_channel: Option<String>,
    pub slack_token: Option<String>,
}

impl ReceivesSlack for Team {
    fn slack_route(&self) -> Option<Route> {
        let channel = self.slack_channel.as_ref()?;

        Some(Route::channel(channel).token(self.slack_token.as_ref()?))
    }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.slack_route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#284)

#### `fn slack_route(&self) -> Option<Route>`

The [`Route`](../slack/struct.Route.md "struct laravel::slack::Route") that notification Slack messages go to, either a channel or a webhook.

Return `None` to skip Slack for this notifiable.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
