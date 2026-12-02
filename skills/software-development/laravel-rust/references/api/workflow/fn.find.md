> Laravel Rust 0.1.4 · `laravel::workflow::find` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.find.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#294)

[laravel](../index.md)::[workflow](index.md)

# Function find 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#294)

``` rust
pub fn find(
    id: RunId,
) -> impl Future<Output = Result<Option<RunInfo>, Error>> + Send + 'static
```

Find a run and its steps by the run’s ID.

Returns `None` if no run has the ID. [`RunInfo`](struct.RunInfo.md "struct laravel::workflow::RunInfo") serializes, so a route may return it for a progress page.

``` rust
use laravel::prelude::*;
use laravel::workflow::{self, RunId, RunInfo};

pub async fn show(Params(run_id): Params<RunId>) -> laravel::Result<Json<RunInfo>> {
    let run = workflow::find(run_id).await?.or_abort(404)?;

    Ok(Json(run))
}
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the store fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
