> Laravel Rust 0.1.4 · `laravel::config::slack::Slack` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/slack/struct.Slack.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#32)

[laravel](../../index.md)::[config](../index.md)::[slack](index.md)

# Struct Slack 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#32)

``` rust
pub struct Slack {
    pub bot_token: Option<String>,
    pub signing_secret: Option<String>,
    pub client_id: Option<String>,
    pub client_secret: Option<String>,
    pub timeout: ExactDuration,
}
```

The application’s Slack credentials and request timeout.

| Field            | Variable                                                             | Default |
|------------------|----------------------------------------------------------------------|---------|
| `bot_token`      | `SLACK_BOT_TOKEN`, or `SLACK_BOT_USER_OAUTH_TOKEN` when it isn’t set | None    |
| `signing_secret` | `SLACK_SIGNING_SECRET`                                               | None    |
| `client_id`      | `SLACK_CLIENT_ID`                                                    | None    |
| `client_secret`  | `SLACK_CLIENT_SECRET`                                                | None    |

A [route](../../slack/struct.Route.md) with its own token, such as one from a workspace that installed your app, uses that token instead of `bot_token`. The `Debug` output never includes `bot_token`, `signing_secret`, or `client_secret`.

``` rust
use laravel::config::Env;
use laravel::config::slack::Slack;

let slack = Slack::from_env(&Env::from_iter([("SLACK_BOT_TOKEN", "xoxb-1")]));

assert_eq!(slack.bot_token.as_deref(), Some("xoxb-1"));
```

<a id="fields"></a>

## Fields

<a id="structfield.bot_token"></a>

[§](#structfield.bot_token)`bot_token: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The bot token that posts messages to channel routes that don’t have their own token.

<a id="structfield.signing_secret"></a>

[§](#structfield.signing_secret)`signing_secret: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The secret that [`slack::interactions`](../../slack/fn.interactions.md) uses to check each request’s signature.

<a id="structfield.client_id"></a>

[§](#structfield.client_id)`client_id: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

Your Slack app’s OAuth client ID, used by [`slack::authorize_url`](../../slack/fn.authorize_url.md) and [`slack::install`](../../slack/fn.install.md).

<a id="structfield.client_secret"></a>

[§](#structfield.client_secret)`client_secret: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

Your Slack app’s OAuth client secret, used by [`slack::install`](../../slack/fn.install.md).

<a id="structfield.timeout"></a>

[§](#structfield.timeout)`timeout: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long one request to Slack may take. The default is ten seconds.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Slack"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#31)

### `impl Slack`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#31)

#### `pub fn from_env(env: &Env) -> Slack`

Read the section from the environment, starting from its defaults.

| Field            | Variable                                             | Default                                       |
|------------------|------------------------------------------------------|-----------------------------------------------|
| `bot_token`      | `SLACK_BOT_TOKEN`, then `SLACK_BOT_USER_OAUTH_TOKEN` | none                                          |
| `signing_secret` | `SLACK_SIGNING_SECRET`                               | none                                          |
| `client_id`      | `SLACK_CLIENT_ID`                                    | none                                          |
| `client_secret`  | `SLACK_CLIENT_SECRET`                                | none                                          |
| `timeout`        |                                                      | `ExactDuration::new(Duration::from_secs(10))` |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Slack"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#31)

### `impl Clone for Slack`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#31)

#### `fn clone(&self) -> Slack`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Slack"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#52)

### `impl Debug for Slack`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#53)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Slack"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#31)

### `impl Default for Slack`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/slack.rs#31)

#### `fn default() -> Slack`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
