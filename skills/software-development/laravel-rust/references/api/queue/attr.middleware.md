> Laravel Rust 0.1.4 · `laravel::queue::middleware` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/attr.middleware.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#109)

[laravel](../index.md)::[queue](index.md)

# Attribute Macro middleware 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#109)

``` rust
#[middleware]
```

Turn an async function into a job [`Middleware`](trait.Middleware.md "trait laravel::queue::Middleware") struct with the function’s name.

The function takes `next: Next` and returns `laravel::Result<()>`, usually by returning `next.run().await`, which runs the rest of the job. Before `next`, the function may take [`Inject<T>`](../container/struct.Inject.md "struct laravel::container::Inject") services, [`Section<T>`](../config/struct.Section.md "struct laravel::config::Section") config sections, and an [`&Attempt`](struct.Attempt.md "struct laravel::queue::Attempt"), in any order. Any parameters after `next` become the struct’s fields, and a job passes their values when it lists the middleware:

``` rust
use laravel::container::Inject;
use laravel::queue::{Attempt, Next, job, middleware};
use laravel::time::ToSpan;

#[middleware]
pub async fn skip_inactive(
    accounts: Inject<Accounts>,
    attempt: &Attempt,
    next: Next,
    account_id: i64,
) -> laravel::Result<()> {
    if !accounts.is_active(account_id).await? {
        attempt.delete();
        return Ok(());
    }

    next.run().await
}

#[derive(laravel::queue::Queueable)]
pub struct SyncContacts {
    pub account_id: i64,
}

#[job]
impl SyncContacts {
    fn middleware(&self) -> skip_inactive {
        skip_inactive(self.account_id)
    }

    async fn handle(self) -> laravel::Result<()> {
        // ...
        Ok(())
    }
}
```
