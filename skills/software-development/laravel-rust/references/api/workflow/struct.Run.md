> Laravel Rust 0.1.4 · `laravel::workflow::Run` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.Run.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#41)

[laravel](../index.md)::[workflow](index.md)

# Struct Run 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#41)

``` rust
pub struct Run { /* private fields */ }
```

One advance of a workflow run, which the workflow’s `handle` method receives.

Every durable operation is a method on the run: [`step`](#method.step "method laravel::workflow::Run::step"), [`sleep`](#method.sleep "method laravel::workflow::Run::sleep"), [`sleep_until`](#method.sleep_until "method laravel::workflow::Run::sleep_until"), [`wait_for`](#method.wait_for "method laravel::workflow::Run::wait_for"), [`wait`](#method.wait "method laravel::workflow::Run::wait"), [`inbox_for`](#method.inbox_for "method laravel::workflow::Run::inbox_for"), and [`inbox`](#method.inbox "method laravel::workflow::Run::inbox").

Each advance calls `handle` from the top. An operation that the run already recorded returns its recorded result at once, and the first operation that isn’t recorded does its work. When the run must wait for a sleep, a token, or a step’s retry, it suspends. The current advance ends, and a later advance continues from there.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Run"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#86)

### `impl Run`

<a id="method.attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#121)

#### `pub fn attributes(&self) -> BTreeMap<String, String>`

The run’s labels, set with [`PendingStart::attribute`](struct.PendingStart.md#method.attribute "method laravel::workflow::PendingStart::attribute") and [`set_attribute`](#method.set_attribute "method laravel::workflow::Run::set_attribute").

<a id="method.set_attribute"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#140)

#### `pub fn set_attribute(&self, name: impl Into<String>, value: impl Into<String>)`

Label the run, such as with the phase it has reached.

`workflow:list --attribute` finds runs by their labels, and `workflow:show` shows them. When you set the same name twice, the last value wins.

The run saves its attributes when the advance ends, whether the run suspends, completes, or fails. A replay sets each attribute again in the same order, so it ends with the same values and writes nothing.

``` rust
run.set_attribute("phase", "shipping");
```

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#152)

#### `pub const fn id(&self) -> RunId`

The run’s ID, which [`start`](trait.Workflow.md#method.start "method laravel::workflow::Workflow::start") returned.

The ID is the same in every advance, so together with a step’s name it makes a stable idempotency key.

<a id="method.started_at"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#158)

#### `pub const fn started_at(&self) -> Timestamp`

When the run started, which is the same in every advance.

<a id="method.step"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#187)

#### `pub fn step<W>(&self, name: impl Into<String>, work: W) -> Step<'_, W>`

Run `work` once and record its result under `name`.

The work is any future that returns a `laravel::Result<T>`, where `T` serializes, such as an async method call or an async block. Pass the future without `.await`. The run awaits it only when the journal has no result for the step, and otherwise returns the recorded result.

A step that fails runs again, for up to three tries. It waits 10 seconds before the second try and a minute before the third, unless the error sets another time with [`retry_after`](fn.retry_after.md "fn laravel::workflow::retry_after"). A step that returns [`fatal`](fn.fatal.md "fn laravel::workflow::fatal") or runs out of tries fails with a [`StepFailed`](struct.StepFailed.md "struct laravel::workflow::StepFailed") error. A panic in the step counts as a failed try.

``` rust
use laravel::time::ToSpan;

let receipt = run
    .step("charge card", charge())
    .tries(5)
    .backoff([10.seconds(), 1.minutes()])
    .timeout(30.seconds())
    .await?;
```

<a id="method.sleep"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#203)

#### `pub fn sleep(&self, span: impl Into<ZonedDateTimeArithmetic>) -> Sleep<'_>`

Suspend the run for `span`, such as `3.days()`.

No worker holds the run while it sleeps. The run numbers its sleeps in the order it reaches them. A sleep that overlaps another operation, such as inside `task::try_join!`, needs a name, as in `run.sleep(1.hours()).named("cooling off")`.

<a id="method.sleep_until"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#213)

#### `pub fn sleep_until(&self, time: impl Into<Timestamp>) -> Sleep<'_>`

Suspend the run until `time`, which is a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp") or a [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime").

<a id="method.wait_for"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#234)

#### `pub fn wait_for<T>(&self, token: impl Into<Token<T>>) -> Wait<'_, T>`

Suspend the run until [`workflow::resume`](fn.resume.md "fn laravel::workflow::resume") gives `token` a value, then return the value.

The token identifies the wait, so a run waits for each token once. The token is a string, or a [`Token<T>`](struct.Token.md "struct laravel::workflow::Token") that names the value’s type for the code that resumes it.

Reaching the wait claims the token, so the run owns it until the run completes, fails, or is cancelled, and [`workflow::resume`](fn.resume.md "fn laravel::workflow::resume") gives its values only to this run. If another unfinished run owns the token, the run fails with an error that names the owner. To keep the values resumed before the run reaches the wait, claim the token when the run starts with [`PendingStart::claim`](struct.PendingStart.md#method.claim "method laravel::workflow::PendingStart::claim"). To stop waiting after a while, add [`Wait::timeout`](struct.Wait.md#method.timeout "method laravel::workflow::Wait::timeout"), which returns `None` when the time passes.

<a id="method.wait"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#276)

#### `pub fn wait<T>(&self) -> Wait<'_, T>`

Wait for a token that the run generates, so a [resume URL](struct.Wait.md#method.resume_url "method laravel::workflow::Wait::resume_url") needs no token of your own.

Build the URL from the wait, send it in a step, and then await the wait:

``` rust
use laravel::time::ToSpan;

let decision = run.wait::<Decision>();
let approve = decision.resume_url(Decision::Approved)?.to_string();
let reject = decision.resume_url(Decision::Rejected)?.to_string();

run.step("email the manager", email(approve, reject)).await?;

let decision = decision.timeout(3.days()).await?;
```

The token is the run’s ID and a number, such as `0193b1a2-….1`, so every advance generates the same token. The run numbers waits and [inboxes](#method.inbox "method laravel::workflow::Run::inbox") without a token together, in the order it makes them. If you add a new wait before an existing one, the existing wait’s token changes, and a URL that a run in progress already sent no longer reaches it. When that matters, use [`wait_for`](#method.wait_for "method laravel::workflow::Run::wait_for") with a token of your own. Making a wait while another operation is running, such as inside `task::try_join!`, fails the run, because the order could change on a replay.

<a id="method.inbox_for"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#316)

#### `pub fn inbox_for<T>(&self, token: impl Into<Token<T>>) -> Inbox<'_, T>`

Open an inbox for `token`, which is a wait that takes many values.

Each call to [`next`](struct.Inbox.md#method.next "method laravel::workflow::Inbox::next") suspends the run until a value arrives, and the inbox returns the values in the order they arrived. A run can loop over approvals, replies, or webhook deliveries this way:

``` rust
use laravel::time::ToSpan;

let mut votes = run.inbox_for::<Vote>(format!("expenses.{expense_id}.votes"));
let mut approvers = HashSet::new();

while let Some(vote) = votes.next().timeout(5.days()).await? {
    if !vote.approve {
        return Ok(false);
    }

    approvers.insert(vote.approver_id);

    if approvers.len() == 2 {
        return Ok(true);
    }
}

Ok(false)
```

[`workflow::resume`](fn.resume.md "fn laravel::workflow::resume") adds a value to the token’s inbox. The first read claims the token for the run, as [`wait_for`](#method.wait_for "method laravel::workflow::Run::wait_for") does, and the inbox returns every value that arrived after the run claimed it, including values that arrived while the run wasn’t reading. A run may read one inbox at most 1,000 times.

<a id="method.inbox"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#331)

#### `pub fn inbox<T>(&self) -> Inbox<'_, T>`

Open an inbox for a token that the run generates, as [`wait`](#method.wait "method laravel::workflow::Run::wait") does for a single value.

Build the inbox’s [resume URLs](struct.Inbox.md#method.resume_url "method laravel::workflow::Inbox::resume_url") before its first read, and send them in a step.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Run"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#477)

### `impl Debug for Run`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#478)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
