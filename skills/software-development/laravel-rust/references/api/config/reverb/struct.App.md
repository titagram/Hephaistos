> Laravel Rust 0.1.4 · `laravel::config::reverb::App` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/reverb/struct.App.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#76)

[laravel](../../index.md)::[config](../index.md)::[reverb](index.md)

# Struct App 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#76)

``` rust
#[non_exhaustive]pub struct App {
    pub id: String,
    pub key: String,
    pub secret: String,
    pub allowed_origins: Vec<String>,
    pub ping_interval: ExactDuration,
    pub activity_timeout: ExactDuration,
    pub max_message_size: usize,
    pub max_connections: Option<usize>,
    pub max_channels_per_connection: usize,
    pub client_events: ClientEvents,
    pub rate_limit: Option<RateLimit>,
}
```

An application that connects to the Reverb server: its credentials and the limits on its connections.

The `Debug` output never includes the secret.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.id"></a>

[§](#structfield.id)`id: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The ID the application publishes events with.

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The key browsers connect with.

<a id="structfield.secret"></a>

[§](#structfield.secret)`secret: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The secret that signs published events and channel authorizations.

<a id="structfield.allowed_origins"></a>

[§](#structfield.allowed_origins)`allowed_origins: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The hosts browsers may connect from, matched against the host of each connection’s `Origin` header. `*` matches any part of a host, as in `*.example.com`, and `["*"]`, the default, allows every origin.

<a id="structfield.ping_interval"></a>

[§](#structfield.ping_interval)`ping_interval: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long a connection may stay silent before the server pings it. A connection that stays silent for as long again after the ping is closed. The default is 60 seconds.

<a id="structfield.activity_timeout"></a>

[§](#structfield.activity_timeout)`activity_timeout: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long browsers wait without hearing from the server before they ping it. The default is 30 seconds.

<a id="structfield.max_message_size"></a>

[§](#structfield.max_message_size)`max_message_size: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

The largest message a browser may send, in bytes. The default is 10,000.

<a id="structfield.max_connections"></a>

[§](#structfield.max_connections)`max_connections: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)`>`

How many connections the application may hold open at once. `None`, the default, sets no limit.

<a id="structfield.max_channels_per_connection"></a>

[§](#structfield.max_channels_per_connection)`max_channels_per_connection: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

How many channels one connection may subscribe to. The default is 1,000.

<a id="structfield.client_events"></a>

[§](#structfield.client_events)`client_events: `[<code>ClientEvents</code>](enum.ClientEvents.md)

Which browsers may send client events, such as whispers.

<a id="structfield.rate_limit"></a>

[§](#structfield.rate_limit)`rate_limit: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>RateLimit</code>](struct.RateLimit.md)`>`

How many messages each connection may send, if limited. The default is no limit.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#106)

### `impl App`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#115)

#### `pub fn new( id: impl Into<String>, key: impl Into<String>, secret: impl Into<String>, ) -> App`

Returns an application with the given credentials and the default limits.

``` rust
use laravel::config::reverb::{App, ClientEvents};

let mut app = App::new("my-app", "my-key", "my-secret");
app.client_events = ClientEvents::None;
```

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#147)

#### `pub fn from_env(env: &Env) -> App`

Reads the application from the environment:

| Variable                                               | Field                                        | Default   |
|--------------------------------------------------------|----------------------------------------------|-----------|
| `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET` | `id`, `key`, `secret`                        | Empty     |
| `REVERB_APP_ALLOWED_ORIGINS`                           | `allowed_origins`, separated by commas       | `*`       |
| `REVERB_APP_PING_INTERVAL`                             | `ping_interval`, in seconds                  | `60`      |
| `REVERB_APP_ACTIVITY_TIMEOUT`                          | `activity_timeout`, in seconds               | `30`      |
| `REVERB_APP_MAX_MESSAGE_SIZE`                          | `max_message_size`                           | `10000`   |
| `REVERB_APP_MAX_CONNECTIONS`                           | `max_connections`                            | No limit  |
| `REVERB_APP_MAX_CHANNELS_PER_CONNECTION`               | `max_channels_per_connection`                | `1000`    |
| `REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM`                 | `client_events`: `all`, `members`, or `none` | `members` |
| `REVERB_APP_RATE_LIMITING_ENABLED`                     | Whether `rate_limit` is set                  | `false`   |
| `REVERB_APP_RATE_LIMIT_MAX_ATTEMPTS`                   | `rate_limit.max_attempts`                    | `60`      |
| `REVERB_APP_RATE_LIMIT_DECAY_SECONDS`                  | `rate_limit.decay`, in seconds               | `60`      |
| `REVERB_APP_RATE_LIMIT_TERMINATE`                      | `rate_limit.terminate`                       | `false`   |

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#74)

### `impl Clone for App`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#74)

#### `fn clone(&self) -> App`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#185)

### `impl Debug for App`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#186)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
