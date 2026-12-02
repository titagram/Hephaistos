> Laravel Rust 0.1.4 · `laravel::notification::Channel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.Channel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#223)

[laravel](../index.md)::[notification](index.md)

# Trait Channel 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#223)

``` rust
pub trait Channel:
    Copy
    + Send
    + Sync
    + 'static {
    type Route: Serialize + DeserializeOwned + Send + Sync + 'static;
    type Message: Serialize + DeserializeOwned + Send + Sync + 'static;

    const NAME: &'static str;

    // Required method
    fn send(
        route: Self::Route,
        message: Self::Message,
    ) -> impl Future<Output = Result<(), Error>> + Send;

    // Provided method
    fn check(message: &Self::Message) -> Result<(), Error> { ... }
}
```

A notification channel that a package adds, such as Discord.

Implement it with [`#[notification::channel]`](attr.channel.md "attr laravel::notification::channel") on the channel’s `impl`. The attribute also registers the channel’s queued delivery job.

The channel sends a [`Message`](#associatedtype.Message "associated type laravel::notification::Channel::Message") to a [`Route`](#associatedtype.Route "associated type laravel::notification::Channel::Route"). The route says where one notifiable receives the channel, such as a webhook URL. Notifications build the message with [`ToChannel`](trait.ToChannel.md "trait laravel::notification::ToChannel"), and notifiables return the route from [`Receives`](trait.Receives.md "trait laravel::notification::Receives").

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#228)

#### `const NAME: &'static str`

The name that the queue stores the channel’s delivery jobs under.

The name comes from `#[notification::channel(name = "..")]`, or else from the type’s path. If you rename it, workers can no longer run deliveries that are already queued.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#231)

#### `type Route: Serialize + DeserializeOwned + Send + Sync + 'static`

Where one notifiable receives the channel.

<a id="associatedtype.Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#234)

#### `type Message: Serialize + DeserializeOwned + Send + Sync + 'static`

What the channel sends to a route.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.send"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#243)

#### `fn send( route: Self::Route, message: Self::Message, ) -> impl Future<Output = Result<(), Error>> + Send`

Send the message to the route.

<a id="errors"></a>

##### [§](#errors)Errors

Return the error that kept the message from being sent. A queued delivery retries the message, unless the error carries an HTTP client response with a 4xx status other than 408, 409, or 429.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.check"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#254)

#### `fn check(message: &Self::Message) -> Result<(), Error>`

Check a message before anything is sent, such as against the provider’s limits.

A message that the provider would refuse then fails the send in the code that sends it. A `#[notification::channel]` impl adds this check with its own `fn check(message: &Message)`. Without that function, every message passes.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Return what’s wrong with the message. The send fails with it, before any message is sent.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Channel-for-Slack"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

### `impl Channel for Slack`

<a id="associatedconstant.NAME-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

#### `const NAME: &'static str = "laravel.slack.deliver.v1"`

<a id="associatedtype.Route-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

#### `type Route = Route`

<a id="associatedtype.Message-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

#### `type Message = Message`
