> Laravel Rust 0.1.4 · `laravel::testing::RunsWorkflows` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/trait.RunsWorkflows.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#51)

[laravel](../index.md)::[testing](index.md)

# Trait RunsWorkflows 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#51)

``` rust
pub trait RunsWorkflows {
    // Required method
    fn workflow<W: Workflow>(&self, workflow: W) -> TestWorkflow<W>;
}
```

Runs a workflow in the test’s process, without a queue or a worker.

The run advances until it finishes or suspends. The test can then move the application’s time or resume a wait, and advance the run again.

``` rust
use laravel::testing::RunsWorkflows;
use laravel::time::ToSpan;
use laravel::workflow::{Run, workflow};

#[derive(laravel::queue::Queueable)]
struct Remind { user_id: i64 }

#[workflow]
impl Remind {
    async fn handle(self, run: &Run) -> laravel::Result<u32> {
        run.sleep(3.days()).await?;

        run.step("send reminder", async { Ok(1) }).await
    }
}

let app = laravel::Application::configure()
    .replace_env(laravel::config::Env::from_iter([("WORKFLOW_STORE", "memory")]))
    .create();
laravel::testing::__run(async {
    let run = app.workflow(Remind { user_id: 42 }).await;
    run.assert_sleeping();

    app.travel(3.days());
    run.advance().await;
    run.assert_completed_with(1);
});
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.workflow"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#53)

#### `fn workflow<W: Workflow>(&self, workflow: W) -> TestWorkflow<W>`

Start a run of `workflow` in the application’s workflow store, and advance it once.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-RunsWorkflows-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#56)

### `impl RunsWorkflows for Application`
