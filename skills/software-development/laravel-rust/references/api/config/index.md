> Laravel Rust 0.1.4 · `laravel::config` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/config.rs#1)

[laravel](../index.md)

# Module config 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/config.rs#1)

Typed configuration sections, read from the environment.

Your application needs different settings on your machine and in production. For example, you might use the memory cache locally and Redis on the server. [`Config`](struct.Config.md "struct laravel::config::Config") holds every setting as a typed field, with one section per subsystem, so a misspelled setting doesn’t compile. Read the configuration from anywhere in the application with [`config()`](../fn.config.md "fn laravel::config").

Each section’s `from_env` constructor starts from the section’s [`Default`](https://doc.rust-lang.org/nightly/core/default/trait.Default.html "trait core::default::Default") and overrides the fields whose environment variables are set in the [`Env`](struct.Env.md "struct laravel::config::Env"). To change a section in code, write a config file. A config file is a function marked [`#[config::section]`](attr.section.md "attr laravel::config::section") that returns the section:

``` rust
use laravel::config::session::{Driver, Session};
use laravel::config::{self, Env};

#[config::section]
fn session(env: &Env) -> Session {
    Session {
        driver: env.get("SESSION_DRIVER").unwrap_or(Driver::File),
        ..Session::from_env(env)
    }
}
```

Your application’s own sections, such as the credentials of third-party services, are types that derive [`Section`](derive.Section.md "derive laravel::config::Section"). Read them with [`Config::section`](struct.Config.md#method.section "method laravel::config::Config::section"), or take a [`Section`](struct.Section.md "struct laravel::config::Section") argument in a handler.

When a variable is set to a value that doesn’t parse, the field keeps its default and the application refuses to start. The startup error lists every invalid variable at once. To learn more, check out the [configuration guide](../../manual/configuration.md).

<a id="modules"></a>

## Modules

[app](app/index.md)  
The `app` configuration section.

[broadcasting](broadcasting/index.md)  
The `broadcasting` configuration section, which holds the named broadcast connections and the queue that delivers broadcast events.

[cache](cache/index.md)  
The `cache` configuration section, which holds the named cache stores and their key prefix.

[cloud](cloud/index.md)  
The `cloud` configuration section, which [Laravel Cloud](https://cloud.laravel.com) sets.

[cors](cors/index.md)  
The `cors` configuration section. The section reads no environment variables, so change it in a config file.

[database](database/index.md)  
The `database` configuration section, which holds the named database connections and their pool settings.

[features](features/index.md)  
The `features` configuration section, which says where feature flag values are stored.

[filesystems](filesystems/index.md)  
The `filesystems` configuration section, which holds the named local, S3, Laravel Cloud, and read-through disks.

[hashing](hashing/index.md)  
The `hashing` configuration section.

[inertia](inertia/index.md)  
The `inertia` configuration section.

[logging](logging/index.md)  
The `logging` configuration section.

[mail](mail/index.md)  
The `mail` configuration section, which holds the named mailers, the default sender, and the queue that delivers queued email.

[opentelemetry](opentelemetry/index.md)  
The `opentelemetry` configuration section. Needs the `opentelemetry` feature.

[queue](queue/index.md)  
The `queue` configuration section, which holds the named connections that keep queued jobs, and says where failed jobs are kept.

[redis](redis/index.md)  
The `redis` configuration section, which holds the named Redis connections.

[reverb](reverb/index.md)  
The `reverb` configuration section, which holds the address the `reverb:start` server listens on and the applications it accepts connections for.

[search](search/index.md)  
The `search` configuration section, which chooses the search engine and how the index syncs.

[server](server/index.md)  
The `server` configuration section.

[session](session/index.md)  
The `session` configuration section.

[slack](slack/index.md)  
The `slack` configuration section, which holds your Slack app’s bot token, signing secret, and OAuth client credentials.

[sms](sms/index.md)  
The `sms` configuration section, which holds the named SMS senders, the default `from` number, and the queue that delivers queued messages.

[social](social/index.md)  
The `social` configuration section, which holds the OAuth clients that [social login](../auth/social/index.md) uses for each provider.

[workflow](workflow/index.md)  
The `workflow` configuration section, which holds the named stores that keep workflow runs.

<a id="structs"></a>

## Structs

[Config](struct.Config.md)  
The application’s configuration.

[DriverSettings](struct.DriverSettings.md)  
A custom driver’s settings, stored as a type that the driver defines.

[Env](struct.Env.md)  
The environment variables that configuration is read from.

[InvalidEnv](struct.InvalidEnv.md)  
The error that [`Env::validate`](struct.Env.md#method.validate "method laravel::config::Env::validate") returns.

[Section](struct.Section.md)  
A config section, taken as a handler argument.

[UnknownValue](struct.UnknownValue.md)  
The error returned when a configuration value isn’t one of the known options, such as a log format, a `SameSite` value, or an empty driver name.

<a id="functions"></a>

## Functions

[config](fn.config.md)  
Returns the application’s configuration, from anywhere in the application.

<a id="attributes"></a>

## Attribute Macros

[section](attr.section.md)  
Marks a config file: a function whose return value replaces one of the framework’s sections, such as [`Cache`](cache/struct.Cache.md "struct laravel::config::cache::Cache").

<a id="derives"></a>

## Derive Macros

[Section](derive.Section.md)  
Derives a config section whose fields read environment variables and fall back to declared defaults.
