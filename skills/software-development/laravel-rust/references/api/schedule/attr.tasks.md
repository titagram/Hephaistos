> Laravel Rust 0.1.4 · `laravel::schedule::tasks` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/attr.tasks.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#67)

[laravel](../index.md)::[schedule](index.md)

# Attribute Macro tasks 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#67)

``` rust
#[tasks]
```

Mark the function that defines a crate’s scheduled tasks. It takes the [`Schedule`](struct.Schedule.md "struct laravel::schedule::Schedule"), and optionally the final [`Config`](../config/struct.Config.md "struct laravel::config::Config"):

``` rust
use laravel::schedule::{self, Schedule};

#[schedule::tasks]
fn schedule(schedule: &mut Schedule) {
    schedule.command("inspire").hourly();
}
```

Laravel discovers these functions in the application’s `app` library crate, so the application doesn’t register them. They run after every provider’s tasks and before any [`with_schedule`](../foundation/struct.ApplicationBuilder.md#method.with_schedule) callbacks. A package opts in to discovery with [`Registrar::discover`](../container/struct.Registrar.md#method.discover).

The function must not be `async`:

[ⓘ](attr.tasks.md)

``` rust
#[laravel::schedule::tasks]
async fn schedule(schedule: &mut laravel::schedule::Schedule) {}
```
