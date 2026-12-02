> Laravel Rust 0.1.4 · `laravel::task::background` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/fn.background.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#283)

[laravel](../index.md)::[task](index.md)

# Function background 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#283)

``` rust
pub fn background(
    future: impl Future<Output = Result<(), Error>> + Send + 'static,
) -> Result<(), Error>
```

Starts best-effort async work and reports its errors and unwind panics.

The work starts right away and shares the caller’s context and tracing span. `Ok` means that the work started, not that it finished. The error handler reports the work’s error or panic.

During graceful shutdown, the server waits for work that has started, and `Application::run` waits once its console command finishes. Both cancel the work at the shutdown deadline. Nested command invocations, test command invocations, and custom runtimes don’t wait for the work.

The work doesn’t wait until the response is sent, and it isn’t durable. Nothing retries it, and nothing runs it after the process exits. For work that must happen, dispatch a [queued job](../queue/index.md) instead.

<a id="errors"></a>

## [§](#errors)Errors

Fails without a Tokio runtime, and when the application has begun to shut down.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.

``` rust
async fn example() -> laravel::Result<()> {
    laravel::task::background(async {
        let url = laravel::url::to("/users");
        tracing::info!(%url, "background work");

        Ok(())
    })?;

    Ok(())
}
```
