> Laravel Rust 0.1.4 · `laravel::testing::prelude` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/prelude/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/prelude.rs#1)

[laravel](../../index.md)::[testing](../index.md)

# Module prelude 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/prelude.rs#1)

The imports most tests need.

This module re-exports the [prelude](../../prelude/index.md "mod laravel::prelude"), the traits that give an [`Application`](../../foundation/struct.Application.md "struct laravel::foundation::Application") its test methods, and `serde_json`’s [`json!`](https://docs.rs/laravel-rust/0.1.4/laravel/testing/prelude/macro.json.html "macro laravel::testing::prelude::json") macro. With one import, a test can send requests, run commands, jobs, and workflows, and check the database:

``` rust
use laravel::testing::prelude::*;

let app = Application::configure().replace_env(laravel::config::Env::default()).create();

app.get("/missing").await.assert_not_found();
app.post("/missing").json(json!({ "name": "Taylor" })).await.assert_not_found();
app.command("list").await.assert_successful();
```

<a id="reexports"></a>

## Re-exports

`pub use crate::queue::`[<code>Job</code>](../../queue/trait.Job.md)` as _;`

`pub use crate::testing::`[<code>InteractsWithDatabase</code>](../trait.InteractsWithDatabase.md)`;`

`pub use crate::testing::`[<code>MakesConsoleRequests</code>](../trait.MakesConsoleRequests.md)`;`

`pub use crate::testing::`[<code>MakesHttpRequests</code>](../trait.MakesHttpRequests.md)`;`

`pub use crate::testing::`[<code>RunsJobs</code>](../trait.RunsJobs.md)`;`

`pub use crate::testing::`[<code>RunsWorkflows</code>](../trait.RunsWorkflows.md)`;`

`pub use crate::`[<code>prelude</code>](../../prelude/index.md)`::*;`

<a id="macros"></a>

## Macros

[json](https://docs.rs/laravel-rust/0.1.4/laravel/testing/prelude/macro.json.html)  
Construct a `serde_json::Value` from a JSON literal.
