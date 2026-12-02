> Laravel Rust 0.1.4 · `laravel::workflow::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#38)

[laravel](../index.md)::[workflow](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#38)

``` rust
pub fn fake() -> WorkflowFake
```

Record the runs that start instead of starting them, for tests.

``` rust
use laravel::workflow;

let workflows = workflow::fake();

OnboardUser { user_id: 42 }.start().await?;

workflows.assert_started_where::<OnboardUser>(|run| run.user_id == 42);
```

The fake doesn’t save a recorded run, and `start` returns an ID that no store knows. The fake decodes each run from its input, with its models as they were when the run started. Dropping the handle restores the enclosing fake. Every request and scope in the application shares the fake, but other applications don’t.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
