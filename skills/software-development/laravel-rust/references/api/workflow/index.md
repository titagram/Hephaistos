> Laravel Rust 0.1.4 · `laravel::workflow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/workflow.rs#1)

[laravel](../index.md)

# Module workflow 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/workflow.rs#1)

Durable workflows: a flow of steps written as one async function, which survives deploys, worker crashes, and sleeps of days in between.

A workflow is a [`Queueable`](../queue/trait.Queueable.md "trait laravel::queue::Queueable") struct with a [`#[workflow]`](attr.workflow.md "attr laravel::workflow::workflow") impl. Its `handle` takes a [`&Run`](struct.Run.md "struct laravel::workflow::Run"), and every durable operation is a method on the run. Each step runs once, and the framework records its result in a [store](store/trait.Store.md "trait laravel::workflow::store::Store"), so a run that stops for any reason continues from the last recorded step:

``` rust
use laravel::queue::Queueable;
use laravel::time::ToSpan;
use laravel::workflow::{Run, workflow};

#[derive(Queueable)]
pub struct OnboardUser {
    pub user_id: i64,
}

#[workflow]
impl OnboardUser {
    async fn handle(self, run: &Run) -> laravel::Result<()> {
        run.step("send welcome email", self.send_welcome_email()).await?;

        run.sleep(3.days()).await?;

        run.step("send tips", self.send_tips()).await
    }
}

impl OnboardUser {
    async fn send_welcome_email(&self) -> laravel::Result<()> {
        // ...
        Ok(())
    }

    async fn send_tips(&self) -> laravel::Result<()> {
        // ...
        Ok(())
    }
}

let run_id = OnboardUser { user_id: 42 }.start().await?;
```

Each advance of a run is a job on the application’s queue, so runs need a queue worker. The [workflows guide](../../manual/workflows.md) describes replays, determinism rules, and testing.

<a id="modules"></a>

## Modules

[events](events/index.md)  
Events that a workflow run dispatches when it ends.

[store](store/index.md)  
Where workflow runs are kept: the [`Store`](store/trait.Store.md "trait laravel::workflow::store::Store") trait, and the values a store saves and hands out.

<a id="macros"></a>

## Macros

[tables](macro.tables.md)  
Define a migration’s `migrate` function to create the `database` workflow store’s tables.

<a id="structs"></a>

## Structs

[CurrentStep](struct.CurrentStep.md)  
The step whose work is running, as [`current_step`](fn.current_step.md "fn laravel::workflow::current_step") returns it.

[Drivers](struct.Drivers.md)  
Workflow store factories, configured before the application boots.

[Inbox](struct.Inbox.md)  
A token that takes many values, built by [`Run::inbox_for`](struct.Run.md#method.inbox_for "method laravel::workflow::Run::inbox_for") or [`Run::inbox`](struct.Run.md#method.inbox "method laravel::workflow::Run::inbox").

[PendingCancel](struct.PendingCancel.md)  
A cancel that [`cancel`](fn.cancel.md "fn laravel::workflow::cancel") builds. Await it to cancel the run.

[PendingStart](struct.PendingStart.md)  
A run that hasn’t been saved yet, built by [`Workflow::start`](trait.Workflow.md#method.start "method laravel::workflow::Workflow::start").

[Resume](struct.Resume.md)  
The last argument of a handler that a [`ResumeUrl`](struct.ResumeUrl.md "struct laravel::workflow::ResumeUrl") responds with.

[ResumeUrl](struct.ResumeUrl.md)  
A signed URL that resumes a wait, built by [`resume_url`](fn.resume_url.md "fn laravel::workflow::resume_url") or [`webhook_url`](fn.webhook_url.md "fn laravel::workflow::webhook_url").

[Run](struct.Run.md)  
One advance of a workflow run, which the workflow’s `handle` method receives.

[RunId](struct.RunId.md)  
A workflow run’s unique ID, which [`start`](trait.Workflow.md#method.start "method laravel::workflow::Workflow::start") returns.

[RunInfo](struct.RunInfo.md)  
A run’s status, steps, and output or error, as [`workflow::find`](fn.find.md "fn laravel::workflow::find") reads them.

[Sleep](struct.Sleep.md)  
A sleep, built by [`Run::sleep`](struct.Run.md#method.sleep "method laravel::workflow::Run::sleep") or [`Run::sleep_until`](struct.Run.md#method.sleep_until "method laravel::workflow::Run::sleep_until").

[Step](struct.Step.md)  
A step’s work, name, and options, built by [`Run::step`](struct.Run.md#method.step "method laravel::workflow::Run::step").

[StepFailed](struct.StepFailed.md)  
The error when a step fails for good, because it ran out of tries or returned [`fatal`](fn.fatal.md "fn laravel::workflow::fatal").

[StepInfo](struct.StepInfo.md)  
One step, sleep, or wait of a [`RunInfo`](struct.RunInfo.md "struct laravel::workflow::RunInfo").

[StoreDefinition](struct.StoreDefinition.md)  
The name and configuration of the store that a driver’s factory creates.

[TimedWait](struct.TimedWait.md)  
A wait with a timeout, built by [`Wait::timeout`](struct.Wait.md#method.timeout "method laravel::workflow::Wait::timeout").

[Token](struct.Token.md)  
A token that names the type of the values it takes.

[Wait](struct.Wait.md)  
A wait for a token’s value, built by [`Run::wait_for`](struct.Run.md#method.wait_for "method laravel::workflow::Run::wait_for"), [`Run::wait`](struct.Run.md#method.wait "method laravel::workflow::Run::wait"), or [`Inbox::next`](struct.Inbox.md#method.next "method laravel::workflow::Inbox::next").

[WorkflowFake](struct.WorkflowFake.md)  
The starts that a workflow fake recorded, with assertions. [`fake()`](fn.fake.md "fn laravel::workflow::fake") returns it.

<a id="enums"></a>

## Enums

[Resumed](enum.Resumed.md)  
What [`resume`](fn.resume.md "fn laravel::workflow::resume") did with its value.

[Started](enum.Started.md)  
What a [unique](struct.PendingStart.md#method.unique "method laravel::workflow::PendingStart::unique") start did.

[Status](enum.Status.md)  
How far a run has come.

<a id="traits"></a>

## Traits

[Workflow](trait.Workflow.md)  
A durable workflow: a [`Queueable`](../queue/trait.Queueable.md "trait laravel::queue::Queueable") struct with a `handle` method that takes a [`&Run`](struct.Run.md "struct laravel::workflow::Run").

<a id="functions"></a>

## Functions

[cancel](fn.cancel.md)  
Cancel a run, so nothing advances it again, and dispatch [`RunCancelled`](events/struct.RunCancelled.md "struct laravel::workflow::events::RunCancelled").

[current_step](fn.current_step.md)  
Return the step whose work is running.

[fake](fn.fake.md)  
Record the runs that start instead of starting them, for tests.

[fatal](fn.fatal.md)  
Mark a step’s error as final, so the step fails without another try.

[find](fn.find.md)  
Find a run and its steps by the run’s ID.

[resume](fn.resume.md)  
Give `value` to the run that owns `token`, and report whether one did.

[resume_url](fn.resume_url.md)  
Build a signed URL that resumes the run that owns `token` with `value`.

[retry_after](fn.retry_after.md)  
Mark a step’s error with the time to try the step again, in place of its backoff.

[waiting_for](fn.waiting_for.md)  
Find the run that’s waiting for a value of `token` now.

[webhook_url](fn.webhook_url.md)  
Build a signed URL that resumes the run that owns `token` with a request’s JSON body.

<a id="attributes"></a>

## Attribute Macros

[workflow](attr.workflow.md)  
Make a [`Queueable`](../queue/trait.Queueable.md "trait laravel::queue::Queueable") struct a durable workflow.
