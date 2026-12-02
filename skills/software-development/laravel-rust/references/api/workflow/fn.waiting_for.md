> Laravel Rust 0.1.4 · `laravel::workflow::waiting_for` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.waiting_for.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#327)

[laravel](../index.md)::[workflow](index.md)

# Function waiting_for 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#327)

``` rust
pub fn waiting_for(
    token: impl AsRef<str>,
) -> impl Future<Output = Result<Option<RunInfo>, Error>> + Send + 'static
```

Find the run that’s waiting for a value of `token` now.

The run waits with [`Run::wait_for`](struct.Run.md#method.wait_for "method laravel::workflow::Run::wait_for") or an [`Inbox`](struct.Run.md#method.inbox_for "method laravel::workflow::Run::inbox_for"). A run that owns the token but hasn’t reached its wait yet isn’t returned. A route may check the run before it resumes the token, such as to confirm that the signed-in user may decide on the expense the run is for.

``` rust
use laravel::prelude::*;
use laravel::workflow;

pub async fn decision(Params(expense_id): Params<i64>) -> laravel::Result<Json<workflow::RunInfo>> {
    let run = workflow::waiting_for(format!("expenses.{expense_id}.decision"))
        .await?
        .or_abort(404)?;

    Ok(Json(run))
}
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the store fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
