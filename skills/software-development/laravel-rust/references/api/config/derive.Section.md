> Laravel Rust 0.1.4 · `laravel::config::Section` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/derive.Section.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#52)

[laravel](../index.md)::[config](index.md)

# Derive Macro Section 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#52)

``` rust
#[derive(Section)]
{
    // Attributes available to this derive:
    #[env]
    #[section]
}
```

Derives a config section whose fields read environment variables and fall back to declared defaults.

Name each field’s variable with `#[env(..)]`, and give its default with `default = ..`. The derive implements the section’s [`Default`](https://doc.rust-lang.org/nightly/core/default/trait.Default.html "trait core::default::Default") and writes a `from_env` constructor, whose documentation lists every variable the section reads:

``` rust
use laravel::config::{Env, Section};
use laravel::time::{ExactDuration, ToSpan};

#[derive(Clone, Section)]
pub struct Services {
    /// Stripe's secret key. The application won't start without it.
    #[env("STRIPE_KEY", required)]
    pub stripe_key: String,
    /// The domain Mailgun sends from, if any.
    #[env("MAILGUN_DOMAIN")]
    pub mailgun_domain: Option<String>,
    /// How long to wait for a third-party API.
    #[env("SERVICES_TIMEOUT", seconds, default = 10)]
    pub timeout: ExactDuration,
    /// Webhook sources to accept.
    #[env("WEBHOOK_SOURCES", separator = ",", default = vec!["stripe".to_owned()])]
    pub webhook_sources: Vec<String>,
}

let env = Env::from_iter([("STRIPE_KEY", "sk_test"), ("SERVICES_TIMEOUT", "30")]);
let services = Services::from_env(&env);
assert_eq!(services.timeout, 30.seconds());
assert_eq!(services.webhook_sources, ["stripe"]);
```

| `#[env(..)]` option            | Reads                                                                                                                                                                                                                                                  |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"NAME"`, `"NAME", "FALLBACK"` | The first of the named variables that is set, parsed as the field’s type. An `Option<T>` field parses it as `T`                                                                                                                                        |
| `required`                     | A single variable that must be set. The application won’t start without it                                                                                                                                                                             |
| `seconds`, `minutes`           | A whole number of seconds or minutes, as an [`ExactDuration`](../time/struct.ExactDuration.md "struct laravel::time::ExactDuration") or a [`Duration`](https://doc.rust-lang.org/nightly/core/time/struct.Duration.html "struct core::time::Duration") |
| `separator = ","`              | A list of strings. Each item is trimmed, and empty items are left out                                                                                                                                                                                  |
| `with = function`              | The value a `fn(&Env) -> Option<T>` returns, for a value computed from several variables. `None` keeps the default                                                                                                                                     |
| `default = ..`                 | The field’s default, such as `8000`. A string literal converts into the field’s type, as `"127.0.0.1"` does for a `String`                                                                                                                             |

A field without `#[env(..)]` isn’t read from the environment. Give it a default with `#[section(default = ..)]`. A field with no default of either kind uses its type’s [`Default`](https://doc.rust-lang.org/nightly/core/default/trait.Default.html "trait core::default::Default"). When `from_env` reads an invalid value or finds a required variable missing, it records the problem in the `Env`, and the application lists every problem when it refuses to start.

The application finds the derived sections in its `app` library crate, so you don’t register them. It reads them from the environment after service providers apply their config defaults and before the application’s config files run. A package opts in with [`Config::discover`](struct.Config.md#method.discover "method laravel::config::Config::discover"). Don’t derive or implement `Default` for the section, because the derive already implements it. A misspelled option doesn’t compile:

[ⓘ](derive.Section.md)

``` rust
#[derive(laravel::config::Section)]
struct Invalid {
    #[env("PORT", requird)]
    port: u16,
}
```
