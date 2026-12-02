> Laravel Rust 0.1.4 · `laravel::workflow::resume` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.resume.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#221)

[laravel](../index.md)::[workflow](index.md)

# Function resume 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#221)

``` rust
pub fn resume<T>(
    token: impl Into<Token<T>>,
    value: T,
) -> impl Future<Output = Result<Resumed, Error>> + Send + 'staticwhere
    T: Serialize,
```

Give `value` to the run that owns `token`, and report whether one did.

A run owns a token from when it first waits for the token with [`Run::wait_for`](struct.Run.md#method.wait_for "method laravel::workflow::Run::wait_for") or an [`Inbox`](struct.Run.md#method.inbox_for "method laravel::workflow::Run::inbox_for"), or from its start when the start [claims](struct.PendingStart.md#method.claim "method laravel::workflow::PendingStart::claim") the token, until it completes, fails, or is cancelled. The token is a string, or a [`Token<T>`](struct.Token.md "struct laravel::workflow::Token") whose `T` must be the value’s type.

The run keeps the values it’s given in the order they arrived: a wait takes the first, and an inbox reads them all. When no unfinished run owns the token, such as after the run moved on and finished, `resume` keeps nothing and returns [`Resumed::NotFound`](enum.Resumed.md#variant.NotFound "variant laravel::workflow::Resumed::NotFound"), so a value never reaches a run it wasn’t sent to.

Inside a database transaction, the resume happens when the transaction commits. If the transaction rolls back, the resume doesn’t happen.

``` rust
use laravel::workflow;

#[derive(serde::Serialize, serde::Deserialize)]
struct Subscribed {
    plan: String,
}

let token = format!("users.{user_id}.subscribed");
let resumed = workflow::resume(token, Subscribed { plan: "pro".into() }).await?;

if resumed == workflow::Resumed::NotFound {
    tracing::info!("no run is waiting for the subscription");
}
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the value doesn’t serialize, or if the store or the queue fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
