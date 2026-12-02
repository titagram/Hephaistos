> Laravel Rust 0.1.4 · `laravel::model::without_events` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/fn.without_events.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#425)

[laravel](../index.md)::[model](index.md)

# Function without_events 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#425)

``` rust
pub fn without_events<F>(
    future: F,
) -> impl Future<Output = <F as Future>::Output>where
    F: Future,
```

Runs `future` without dispatching model events, such as to seed rows without sending email.

Hooks still run.

``` rust
use laravel::model::{self, create};

model::without_events(async {
    create!(User { name: "Taylor" }).await?;
    create!(User { name: "Abigail" }).await?;
    Ok::<_, laravel::Error>(())
})
.await?;
```

Work that `future` spawns with `tokio::spawn` still dispatches events.
