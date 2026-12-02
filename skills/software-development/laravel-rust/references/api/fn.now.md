> Laravel Rust 0.1.4 · `laravel::now` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/fn.now.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/clock.rs#35)

[laravel](index.md)

# Function now 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/clock.rs#35)

``` rust
pub fn now() -> ZonedDateTime
```

The current time in UTC.

It’s the system’s time, unless a test has traveled to another.

Signed URLs and sessions read the time through `now`. Read it the same way in your code, so tests can move the time instead of waiting.

The result is a [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime"), from [`laravel::time`](time/index.md "mod laravel::time"), which formats, compares and does calendar math:

``` rust
use laravel::time::ToSpan;

let next_week = laravel::now().checked_add(1.week())?;
let today = laravel::now().strftime("%B %-d").to_string();
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application, such as in a task spawned without its [`Context`](context/struct.Context.md "struct laravel::context::Context"). A test can’t move the time in such a task.
