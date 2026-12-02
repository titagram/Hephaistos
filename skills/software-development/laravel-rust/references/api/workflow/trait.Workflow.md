> Laravel Rust 0.1.4 · `laravel::workflow::Workflow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/trait.Workflow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/registration.rs#20)

[laravel](../index.md)::[workflow](index.md)

# Trait Workflow 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/registration.rs#20)

``` rust
pub trait Workflow: Queueable {
    type Output: Serialize + DeserializeOwned + Send + 'static;

    const NAME: &'static str;

    // Required method
    fn handle(
        self,
        run: &Run,
    ) -> impl Future<Output = Result<Self::Output, Error>> + Send;

    // Provided methods
    fn queue() -> Option<&'static str> { ... }
    fn failed(
        self,
        error: &Error,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
    fn start(self) -> PendingStart<Self> { ... }
}
```

A durable workflow: a [`Queueable`](../queue/trait.Queueable.md "trait laravel::queue::Queueable") struct with a `handle` method that takes a [`&Run`](struct.Run.md "struct laravel::workflow::Run").

Implement it with [`#[workflow]`](attr.workflow.md "attr laravel::workflow::workflow") on the struct’s `impl` block. The attribute names the workflow, resolves the handler’s services, and registers the workflow. The struct’s fields are the run’s input, which the store keeps from the start of the run until it ends.

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/registration.rs#26)

#### `const NAME: &'static str`

The name that the store saves and finds runs under.

The name defaults to the type’s path, so moving or renaming the type orphans runs in progress unless `#[workflow(name = "..")]` keeps the old name. Names must be unique, and an application with two workflows of the same name doesn’t start.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/registration.rs#29)

#### `type Output: Serialize + DeserializeOwned + Send + 'static`

What `handle` returns, which the store keeps as the run’s output.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/registration.rs#43)

#### `fn handle( self, run: &Run, ) -> impl Future<Output = Result<Self::Output, Error>> + Send`

Run the workflow from the top.

Each advance of the run calls `handle` again, and the run returns the recorded results of the steps it already passed.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/registration.rs#35)

#### `fn queue() -> Option<&'static str>`

The queue for the run’s jobs, unless the start names another queue.

Returns `None` by default, which uses the connection’s default queue.

<a id="method.failed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/registration.rs#48)

#### `fn failed(self, error: &Error) -> impl Future<Output = Result<(), Error>> + Send`

Clean up after the run has failed for good.

`self` is a copy of the workflow restored from the run’s input.

<a id="method.start"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/registration.rs#57)

#### `fn start(self) -> PendingStart<Self>`

Start a run of this workflow.

Await the returned [`PendingStart`](struct.PendingStart.md "struct laravel::workflow::PendingStart") to save the run and queue its first advance.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
