> Laravel Rust 0.1.4 · `laravel::workflow::retry_after` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.retry_after.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1177)

[laravel](../index.md)::[workflow](index.md)

# Function retry_after 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1177)

``` rust
pub fn retry_after(when: impl Into<Moment>, error: impl Into<Error>) -> Error
```

Mark a step’s error with the time to try the step again, in place of its backoff.

Use it when an API’s rate limit says when to come back. `when` is a span from now, such as `30.seconds()`, or a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"). The failed try still counts against the step’s [`tries`](struct.Step.md#method.tries "method laravel::workflow::Step::tries").

``` rust
use laravel::time::ToSpan;
use laravel::workflow;

async fn sync_contacts() -> laravel::Result<()> {
    sync().await.map_err(|error| {
        let wait = i64::from(error.retry_after).seconds();

        workflow::retry_after(wait, error)
    })
}
```
