> Laravel Rust 0.1.4 · `laravel::notification::Receives` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.Receives.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#315)

[laravel](../index.md)::[notification](index.md)

# Trait Receives 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#315)

``` rust
pub trait Receives<C>where
    C: Channel,{
    // Required method
    fn route(&self) -> Option<<C as Channel>::Route>;
}
```

A notifiable that receives a package [`Channel`](trait.Channel.md "trait laravel::notification::Channel"), such as a user with a Discord webhook.

``` rust
use laravel::notification::Receives;

pub struct User {
    pub slack_webhook: Option<String>,
}

impl Receives<Slack> for User {
    fn route(&self) -> Option<String> {
        self.slack_webhook.clone()
    }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#319)

#### `fn route(&self) -> Option<<C as Channel>::Route>`

Where this notifiable receives the channel.

Return `None` to skip the channel for this notifiable.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Receives%3CSlack%3E-for-N"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#287)

### impl\<N\> [Receives](trait.Receives.md)\<[Slack](struct.Slack.md)\> for N

where N: [ReceivesSlack](trait.ReceivesSlack.md),
