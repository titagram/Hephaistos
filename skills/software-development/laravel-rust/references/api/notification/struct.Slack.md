> Laravel Rust 0.1.4 · `laravel::notification::Slack` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.Slack.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#136)

[laravel](../index.md)::[notification](index.md)

# Struct Slack 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#136)

``` rust
pub struct Slack;
```

The Slack channel.

A notification posts to Slack with a `slack` method in its [`#[notification]`](https://docs.rs/laravel-rust/0.1.4/laravel/notification/macro@crate::notification) impl. The method returns a [`slack::Message`](../slack/struct.Message.md "struct laravel::slack::Message"), and the notifiables implement [`ReceivesSlack`](trait.ReceivesSlack.md "trait laravel::notification::ReceivesSlack").

A queued Slack message is retried when Slack is rate limiting or unavailable. When Slack refuses the message for any other reason, such as `channel_not_found`, the delivery fails at once.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Channel-for-Slack"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

### `impl Channel for Slack`

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

#### `const NAME: &'static str = "laravel.slack.deliver.v1"`

The name that the queue stores the channel’s delivery jobs under. [Read more](trait.Channel.md#associatedconstant.NAME)

<a id="associatedtype.Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

#### `type Route = Route`

Where one notifiable receives the channel.

<a id="associatedtype.Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

#### `type Message = Message`

What the channel sends to a route.

<a id="method.send"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

#### `fn send( __laravel_route: <Slack as Channel>::Route, __laravel_message: <Slack as Channel>::Message, ) -> impl Future<Output = Result<(), Error>> + Send`

Send the message to the route. [Read more](trait.Channel.md#tymethod.send)

<a id="method.check"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/slack.rs#7)

#### `fn check(__laravel_message: &<Slack as Channel>::Message) -> Result<(), Error>`

Check a message before anything is sent, such as against the provider’s limits. [Read more](trait.Channel.md#method.check)

<a id="impl-Clone-for-Slack"></a>



### `impl Clone for Slack`

<a id="method.clone"></a>



#### `fn clone(&self) -> Slack`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Slack"></a>



### `impl Copy for Slack`

<a id="impl-Debug-for-Slack"></a>



### `impl Debug for Slack`

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Receives%3CSlack%3E-for-N"></a>



### impl\<N\> [Receives](trait.Receives.md)\<[Slack](struct.Slack.md)\> for N

where N: [ReceivesSlack](trait.ReceivesSlack.md),

<a id="method.route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#288)

#### `fn route(&self) -> Option<Route>`

Where this notifiable receives the channel. [Read more](trait.Receives.md#tymethod.route)
