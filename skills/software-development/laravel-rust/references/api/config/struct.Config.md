> Laravel Rust 0.1.4 · `laravel::config::Config` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/struct.Config.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

[laravel](../index.md)::[config](index.md)

# Struct Config 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

``` rust
pub struct Config {
    pub app: App,
    pub broadcasting: Broadcasting,
    pub session: Session,
    pub cache: Cache,
    pub cloud: Cloud,
    pub filesystems: Filesystems,
    pub database: Database,
    pub cors: Cors,
    pub features: Features,
    pub hashing: Hashing,
    pub inertia: Inertia,
    pub logging: Logging,
    pub mail: Mail,
    pub opentelemetry: OpenTelemetry,
    pub queue: Queue,
    pub redis: Redis,
    pub reverb: Reverb,
    pub server: Server,
    pub slack: Slack,
    pub sms: Sms,
    pub social: Social,
    pub workflow: Workflow,
    /* private fields */
}
```

The application’s configuration.

`Config` has a field for each of the framework’s sections, and stores the application’s own sections by type.

<a id="fields"></a>

## Fields

<a id="structfield.app"></a>

[§](#structfield.app)`app: `[<code>App</code>](app/struct.App.md)

The application’s name, environment, URL, and encryption key.

<a id="structfield.broadcasting"></a>

[§](#structfield.broadcasting)`broadcasting: `[<code>Broadcasting</code>](broadcasting/struct.Broadcasting.md)

The named broadcast connections, and the queue that delivers broadcast events.

<a id="structfield.session"></a>

[§](#structfield.session)`session: `[<code>Session</code>](session/struct.Session.md)

Where sessions are stored, how long they last, and the session cookie’s attributes.

<a id="structfield.cache"></a>

[§](#structfield.cache)`cache: `[<code>Cache</code>](cache/struct.Cache.md)

The named cache stores.

<a id="structfield.cloud"></a>

[§](#structfield.cloud)`cloud: `[<code>Cloud</code>](cloud/struct.Cloud.md)

Where the application sends Laravel Cloud its log lines and errors.

<a id="structfield.filesystems"></a>

[§](#structfield.filesystems)`filesystems: `[<code>Filesystems</code>](filesystems/struct.Filesystems.md)

The named local, S3, and read-through disks.

<a id="structfield.database"></a>

[§](#structfield.database)`database: `[<code>Database</code>](database/struct.Database.md)

The named database connections.

<a id="structfield.cors"></a>

[§](#structfield.cors)`cors: `[<code>Cors</code>](cors/struct.Cors.md)

Cross-origin resource sharing (CORS) for the paths that allow it.

<a id="structfield.features"></a>

[§](#structfield.features)`features: `[<code>Features</code>](features/struct.Features.md)

Where feature flag values are stored.

<a id="structfield.hashing"></a>

[§](#structfield.hashing)`hashing: `[<code>Hashing</code>](hashing/struct.Hashing.md)

The cost of password hashing.

<a id="structfield.inertia"></a>

[§](#structfield.inertia)`inertia: `[<code>Inertia</code>](inertia/struct.Inertia.md)

Inertia server-side rendering.

<a id="structfield.logging"></a>

[§](#structfield.logging)`logging: `[<code>Logging</code>](logging/struct.Logging.md)

The default log level and format, and the channels that receive each line.

<a id="structfield.mail"></a>

[§](#structfield.mail)`mail: `[<code>Mail</code>](mail/struct.Mail.md)

The named mailers and the default sender.

<a id="structfield.opentelemetry"></a>

[§](#structfield.opentelemetry)`opentelemetry: `[<code>OpenTelemetry</code>](opentelemetry/struct.OpenTelemetry.md)

Where and how the application exports traces to OpenTelemetry.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>Queue</code>](queue/struct.Queue.md)

The named queue connections.

<a id="structfield.redis"></a>

[§](#structfield.redis)`redis: `[<code>Redis</code>](redis/struct.Redis.md)

The named Redis connections.

<a id="structfield.reverb"></a>

[§](#structfield.reverb)`reverb: `[<code>Reverb</code>](reverb/struct.Reverb.md)

The address the `reverb:start` server listens on, and the applications it serves.

<a id="structfield.server"></a>

[§](#structfield.server)`server: `[<code>Server</code>](server/struct.Server.md)

The address the server listens on, its request limits, and how it shuts down.

<a id="structfield.slack"></a>

[§](#structfield.slack)`slack: `[<code>Slack</code>](slack/struct.Slack.md)

The Slack bot token and signing secret.

<a id="structfield.sms"></a>

[§](#structfield.sms)`sms: `[<code>Sms</code>](sms/struct.Sms.md)

The named SMS senders and the default `from` number.

<a id="structfield.social"></a>

[§](#structfield.social)`social: `[<code>Social</code>](social/struct.Social.md)

The OAuth clients for social login.

<a id="structfield.workflow"></a>

[§](#structfield.workflow)`workflow: `[<code>Workflow</code>](workflow/struct.Workflow.md)

The stores that keep workflow runs.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Config"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

### `impl Config`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

#### `pub fn from_env(env: &Env) -> Config`

Reads every framework section from the environment, starting from each section’s defaults.

A field whose variable has an invalid value keeps its default, and `env` records the problem for [`Env::validate`](struct.Env.md#method.validate "method laravel::config::Env::validate"). `from_env` doesn’t read the application’s own sections. [`Config::discover`](#method.discover "method laravel::config::Config::discover") reads those.

<a id="impl-Config-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#308)

### `impl Config`

<a id="method.set"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#341)

#### `pub fn set<T>(&mut self, section: T) -> &mut Config`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Sets a section, replacing any section of the same type, and returns `self` so you can chain more calls.

`set` adds or replaces one of the application’s own sections, or replaces one of the framework’s. The application already sets sections that [derive `Section`](derive.Section.md "derive laravel::config::Section"), so use `set` for a section you build in code, such as in a service provider’s [`config`](../foundation/trait.ServiceProvider.md#method.config) method:

``` rust
use laravel::config::{Config, Env};
use laravel::foundation::ServiceProvider;

pub struct Services {
    pub stripe_key: String,
    pub mailgun_domain: Option<String>,
}

pub struct ServicesProvider;

impl ServiceProvider for ServicesProvider {
    fn config(&self, config: &mut Config, env: &Env) {
        config.set(Services {
            stripe_key: env.require("STRIPE_KEY"),
            mailgun_domain: env.get("MAILGUN_DOMAIN"),
        });
    }
}
```

When `set` replaces a derived section, it also drops the invalid and missing variables that were recorded while reading that section, so they no longer stop the application from starting.

<a id="method.discover"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#373)

#### `pub fn discover(&mut self, crate_name: &str, env: &Env) -> &mut Config`

Reads every [derived](derive.Section.md "derive laravel::config::Section") section in the named crate from the environment, and sets them.

The application discovers its own `app` crate after every service provider’s `config` method has run. A package calls `discover` from its provider’s [`config`](../foundation/trait.ServiceProvider.md#method.config) method instead. Because the application’s config files run later, they can still change the sections the package sets:

``` rust
use laravel::config::{Config, Env};
use laravel::foundation::ServiceProvider;

struct InspireServiceProvider;

impl ServiceProvider for InspireServiceProvider {
    fn config(&self, config: &mut Config, env: &Env) {
        config.discover(env!("CARGO_CRATE_NAME"), env);
    }
}
```

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#393)

#### `pub fn get<T>(&self) -> Option<&T>`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Returns the section of type `T`, or `None` when no such section is set.

`T` may be one of the application’s own sections or one of the framework’s. For a framework section, `get` returns the same value as the matching field.

<a id="method.section"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#414)

#### `pub fn section<T>(&self) -> &T`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Returns the section of type `T`, which may be one of the application’s own sections or one of the framework’s.

``` rust
let key = &laravel::config().section::<Services>().stripe_key;
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the section isn’t [set](#method.set "method laravel::config::Config::set"). Use [`get`](#method.get "method laravel::config::Config::get") for a section that may be missing.

<a id="method.get_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#427)

#### `pub fn get_mut<T>(&mut self) -> Option<&mut T>`

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Returns a mutable reference to the section of type `T`, or `None` when no such section is set.

`T` may be one of the application’s own sections or one of the framework’s. For a framework section, `get_mut` returns the matching field.

<a id="method.section_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#458)

#### `pub fn section_mut<T>(&mut self) -> &mut T`

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Returns a mutable reference to the section of type `T`.

Use it to change one setting of a section, such as a package’s, and leave the other settings as the package set them:

``` rust
Application::configure().with_config(|config, _env| {
    config.section_mut::<InspireConfig>().header = false;
});
```

Clones of a `Config` share their sections. If another clone shares the section, `section_mut` copies it first, so the other clones don’t see the change. While the application is being configured, nothing else holds its configuration, so the section changes in place.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the section isn’t [set](#method.set "method laravel::config::Config::set").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Config"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

### `impl Clone for Config`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

#### `fn clone(&self) -> Config`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Config"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

### `impl Debug for Config`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Config"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

### `impl Default for Config`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#258)

#### `fn default() -> Config`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
