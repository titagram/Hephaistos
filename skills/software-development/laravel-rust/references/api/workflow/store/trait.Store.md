> Laravel Rust 0.1.4 · `laravel::workflow::store::Store` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/trait.Store.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#617)

[laravel](../../index.md)::[workflow](../index.md)::[store](index.md)

# Trait Store 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#617)

``` rust
pub trait Store:
    Send
    + Sync
    + 'static {
    // Required methods
    fn create(
        &self,
        run: NewRun,
    ) -> impl Future<Output = Result<Created, Error>> + Send;
    fn claim(
        &self,
        id: RunId,
        lease: Duration,
    ) -> impl Future<Output = Result<Claim, Error>> + Send;
    fn record(
        &self,
        id: RunId,
        lease: &Lease,
        entry: Entry,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn wait(
        &self,
        id: RunId,
        lease: &Lease,
        token: &str,
        number: u32,
    ) -> impl Future<Output = Result<Waited, Error>> + Send;
    fn stop_waiting(
        &self,
        id: RunId,
        lease: &Lease,
        token: &str,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn resume(
        &self,
        token: &str,
        value: String,
    ) -> impl Future<Output = Result<Delivery, Error>> + Send;
    fn waiting(
        &self,
        token: &str,
    ) -> impl Future<Output = Result<Option<RunId>, Error>> + Send;
    fn set_attributes(
        &self,
        id: RunId,
        lease: &Lease,
        attributes: BTreeMap<String, String>,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn renew(
        &self,
        id: RunId,
        lease: &Lease,
        duration: Duration,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn release(
        &self,
        id: RunId,
        lease: &Lease,
        outcome: Outcome,
        now: Timestamp,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn find(
        &self,
        id: RunId,
    ) -> impl Future<Output = Result<Option<RunRecord>, Error>> + Send;
    fn entries(
        &self,
        id: RunId,
    ) -> impl Future<Output = Result<Vec<Entry>, Error>> + Send;
    fn list(
        &self,
        filter: Filter,
    ) -> impl Future<Output = Result<Vec<RunRecord>, Error>> + Send;
    fn cancel(
        &self,
        id: RunId,
        reason: Option<String>,
        now: Timestamp,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn retry(
        &self,
        id: RunId,
        now: Timestamp,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
    fn overdue(
        &self,
        now: Timestamp,
    ) -> impl Future<Output = Result<Vec<RunRecord>, Error>> + Send;
    fn prune(
        &self,
        before: Timestamp,
    ) -> impl Future<Output = Result<u64, Error>> + Send;
}
```

Keeps workflow runs: their input, their journal, and the values they wait for.

The [module](index.md "mod laravel::workflow::store") describes what a store must guarantee. A store reads the time for its leases from its own clock, so a test that moves the application’s clock doesn’t end a lease.

``` rust
use std::collections::BTreeMap;
use std::time::Duration;

use laravel::time::Timestamp;
use laravel::workflow::RunId;
use laravel::workflow::store::{
    Claim, Created, Delivery, Entry, Filter, Lease, NewRun, Outcome, RunRecord, Store, Waited,
};

pub struct DynamoStore {
    pub table: String,
}

impl Store for DynamoStore {
    async fn create(&self, run: NewRun) -> laravel::Result<Created> {
        // Save `RunRecord::new(run)` owning `run.tokens`, unless an unfinished run holds
        // `run.unique` or owns one of the tokens...
        Ok(Created::Saved)
    }

    async fn claim(&self, id: RunId, lease: Duration) -> laravel::Result<Claim> {
        // Take the run's lease with a fresh `Lease` token if no one holds it, and return the
        // run with its entries...
        Ok(Claim::Ended)
    }

    async fn record(&self, id: RunId, lease: &Lease, entry: Entry) -> laravel::Result<bool> {
        // Save the entry, in place of the run's entry of the same kind and name, while `lease`
        // is still held...
        Ok(true)
    }

    async fn wait(&self, id: RunId, lease: &Lease, token: &str, number: u32) -> laravel::Result<Waited> {
        // Claim the token while `lease` is held unless another unfinished run owns it, note
        // that the run waits for its value with this number, and return the value if it has
        // arrived...
        Ok(Waited::Waiting)
    }

    async fn stop_waiting(&self, id: RunId, lease: &Lease, token: &str) -> laravel::Result<bool> {
        Ok(true)
    }

    async fn resume(&self, token: &str, value: String) -> laravel::Result<Delivery> {
        // Add the value to the list the token's owner keeps, and say whether the owner waits for it...
        Ok(Delivery::NotFound)
    }

    async fn waiting(&self, token: &str) -> laravel::Result<Option<RunId>> {
        Ok(None)
    }

    async fn set_attributes(
        &self,
        id: RunId,
        lease: &Lease,
        attributes: BTreeMap<String, String>,
    ) -> laravel::Result<bool> {
        Ok(true)
    }

    async fn renew(&self, id: RunId, lease: &Lease, duration: Duration) -> laravel::Result<bool> {
        // Extend the lease while `lease` is still held...
        Ok(true)
    }

    async fn release(
        &self,
        id: RunId,
        lease: &Lease,
        outcome: Outcome,
        now: Timestamp,
    ) -> laravel::Result<bool> {
        // Save how the advance ended and give up the lease while `lease` is still held...
        Ok(true)
    }

    async fn find(&self, id: RunId) -> laravel::Result<Option<RunRecord>> {
        Ok(None)
    }

    async fn entries(&self, id: RunId) -> laravel::Result<Vec<Entry>> {
        Ok(Vec::new())
    }

    async fn list(&self, filter: Filter) -> laravel::Result<Vec<RunRecord>> {
        Ok(Vec::new())
    }

    async fn cancel(&self, id: RunId, reason: Option<String>, now: Timestamp) -> laravel::Result<bool> {
        Ok(false)
    }

    async fn retry(&self, id: RunId, now: Timestamp) -> laravel::Result<bool> {
        Ok(false)
    }

    async fn overdue(&self, now: Timestamp) -> laravel::Result<Vec<RunRecord>> {
        Ok(Vec::new())
    }

    async fn prune(&self, before: Timestamp) -> laravel::Result<u64> {
        Ok(0)
    }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.create"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#626)

#### `fn create( &self, run: NewRun, ) -> impl Future<Output = Result<Created, Error>> + Send`

Save a new run as [`Status::Pending`](../enum.Status.md#variant.Pending "variant laravel::workflow::Status::Pending"), owning its [`tokens`](struct.NewRun.md#structfield.tokens "field laravel::workflow::store::NewRun::tokens"). [`RunRecord::new`](struct.RunRecord.md#method.new "associated function laravel::workflow::store::RunRecord::new") builds the record to save.

When [`unique`](struct.NewRun.md#structfield.unique "field laravel::workflow::store::NewRun::unique") is set and an unfinished run already holds that key, the store saves nothing and returns [`Created::Existing`](enum.Created.md#variant.Existing "variant laravel::workflow::store::Created::Existing"). Of two calls with one key, only one may save its run. A run holds its key until it completes, fails, or is cancelled. When an unfinished run owns one of the tokens, the store saves nothing and returns [`Created::Taken`](enum.Created.md#variant.Taken "variant laravel::workflow::store::Created::Taken").

<a id="tymethod.claim"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#634)

#### `fn claim( &self, id: RunId, lease: Duration, ) -> impl Future<Output = Result<Claim, Error>> + Send`

Take the run’s lease for `lease`, mark the run [`Status::Running`](../enum.Status.md#variant.Running "variant laravel::workflow::Status::Running"), mint a distinct [`Lease`](struct.Lease.md "struct laravel::workflow::store::Lease") fencing token, and return the run with its entries and lease.

A lease that has run out counts as given up.

Of two calls for one run, only one may get [`Claim::Claimed`](enum.Claim.md#variant.Claimed "variant laravel::workflow::store::Claim::Claimed").

<a id="tymethod.record"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#641)

#### `fn record( &self, id: RunId, lease: &Lease, entry: Entry, ) -> impl Future<Output = Result<bool, Error>> + Send`

Save an entry, in place of the run’s entry of the same kind and name.

Returns `false`, and saves nothing, if the run isn’t [`Status::Running`](../enum.Status.md#variant.Running "variant laravel::workflow::Status::Running") or `lease` is no longer the run’s current lease, such as after a [`cancel`](#tymethod.cancel "method laravel::workflow::store::Store::cancel") or another worker claiming the run after the lease ran out. The advance then stops before its next step.

<a id="tymethod.wait"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#652)

#### `fn wait( &self, id: RunId, lease: &Lease, token: &str, number: u32, ) -> impl Future<Output = Result<Waited, Error>> + Send`

Claim the token for the run, note that the run waits for its value numbered `number`, and return that value if it has arrived.

Returns [`Waited::Lost`](enum.Waited.md#variant.Lost "variant laravel::workflow::store::Waited::Lost"), and changes nothing, if the run isn’t [`Status::Running`](../enum.Status.md#variant.Running "variant laravel::workflow::Status::Running") or `lease` is no longer the run’s current lease. When another unfinished run owns the token, the store changes nothing and returns [`Waited::Taken`](enum.Waited.md#variant.Taken "variant laravel::workflow::store::Waited::Taken"). Values are numbered from 1 in the order they arrived. A run that gets its value no longer waits for the token, but still owns it. A run waits for one value of a token at a time, so a later `wait` for the same token replaces the number it waits for.

<a id="tymethod.stop_waiting"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#659)

#### `fn stop_waiting( &self, id: RunId, lease: &Lease, token: &str, ) -> impl Future<Output = Result<bool, Error>> + Send`

Note that the run no longer waits for `token`, because its wait timed out. The run still owns the token.

Returns `false`, and changes nothing, if the run isn’t [`Status::Running`](../enum.Status.md#variant.Running "variant laravel::workflow::Status::Running") or `lease` is no longer the run’s current lease.

<a id="tymethod.resume"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#669)

#### `fn resume( &self, token: &str, value: String, ) -> impl Future<Output = Result<Delivery, Error>> + Send`

Add `value` to the end of the list that the token’s owner keeps for the token, numbered one past the last.

Returns [`Delivery::Due`](enum.Delivery.md#variant.Due "variant laravel::workflow::store::Delivery::Due") when the owner waits for a number up to the value’s, [`Delivery::Queued`](enum.Delivery.md#variant.Queued "variant laravel::workflow::store::Delivery::Queued") when it doesn’t, and [`Delivery::NotFound`](enum.Delivery.md#variant.NotFound "variant laravel::workflow::store::Delivery::NotFound"), without keeping the value, when no unfinished run owns the token.

A `resume` and a [`wait`](#tymethod.wait "method laravel::workflow::store::Store::wait") for one token can’t miss each other.

<a id="tymethod.waiting"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#672)

#### `fn waiting( &self, token: &str, ) -> impl Future<Output = Result<Option<RunId>, Error>> + Send`

Return the run that owns `token` and waits for a value of it now.

<a id="tymethod.set_attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#678)

#### `fn set_attributes( &self, id: RunId, lease: &Lease, attributes: BTreeMap<String, String>, ) -> impl Future<Output = Result<bool, Error>> + Send`

Replace the run’s attributes.

Returns `false`, and saves nothing, if the run isn’t [`Status::Running`](../enum.Status.md#variant.Running "variant laravel::workflow::Status::Running") or `lease` is no longer the run’s current lease.

<a id="tymethod.renew"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#689)

#### `fn renew( &self, id: RunId, lease: &Lease, duration: Duration, ) -> impl Future<Output = Result<bool, Error>> + Send`

Extend the run’s lease to `duration` from now, while an advance is still running.

Returns `false`, and changes nothing, if the run isn’t [`Status::Running`](../enum.Status.md#variant.Running "variant laravel::workflow::Status::Running") or `lease` is no longer the run’s current lease.

<a id="tymethod.release"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#704)

#### `fn release( &self, id: RunId, lease: &Lease, outcome: Outcome, now: Timestamp, ) -> impl Future<Output = Result<bool, Error>> + Send`

Save how an advance ended at `now` and give up the lease. [`RunRecord::end`](struct.RunRecord.md#method.end "method laravel::workflow::store::RunRecord::end") applies the outcome.

A run that ends no longer waits, and gives up its [`unique`](struct.NewRun.md#structfield.unique "field laravel::workflow::store::NewRun::unique") key and its tokens. A completed run loses its values. A failed run keeps them, so a [`retry`](#tymethod.retry "method laravel::workflow::store::Store::retry") continues reading where it stopped once it claims each token again.

When a run with [`purge`](struct.RunRecord.md#structfield.purge "field laravel::workflow::store::RunRecord::purge") set completes or fails, it loses its data as [`RunRecord::end`](struct.RunRecord.md#method.end "method laravel::workflow::store::RunRecord::end") applies it, and its entries lose their outputs and errors. The run loses its values even when it failed, because it can’t be retried.

Returns `false`, and saves nothing, if the run isn’t [`Status::Running`](../enum.Status.md#variant.Running "variant laravel::workflow::Status::Running") or `lease` is no longer the run’s current lease.

<a id="tymethod.find"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#713)

#### `fn find( &self, id: RunId, ) -> impl Future<Output = Result<Option<RunRecord>, Error>> + Send`

Return the run with this ID, or `None` if no run has it.

<a id="tymethod.entries"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#716)

#### `fn entries( &self, id: RunId, ) -> impl Future<Output = Result<Vec<Entry>, Error>> + Send`

Return the run’s entries, in the order the run first reached them.

<a id="tymethod.list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#719)

#### `fn list( &self, filter: Filter, ) -> impl Future<Output = Result<Vec<RunRecord>, Error>> + Send`

Return the runs that a filter selects, newest first.

<a id="tymethod.cancel"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#727)

#### `fn cancel( &self, id: RunId, reason: Option<String>, now: Timestamp, ) -> impl Future<Output = Result<bool, Error>> + Send`

Mark a run [`Status::Cancelled`](../enum.Status.md#variant.Cancelled "variant laravel::workflow::Status::Cancelled") with the reason, finished at `now`, as [`RunRecord::cancel`](struct.RunRecord.md#method.cancel "method laravel::workflow::store::RunRecord::cancel") applies it, and give up its [`unique`](struct.NewRun.md#structfield.unique "field laravel::workflow::store::NewRun::unique") key.

The run gives up its tokens and loses its values, and loses its data if [`purge`](struct.RunRecord.md#structfield.purge "field laravel::workflow::store::RunRecord::purge") is set, as [`release`](#tymethod.release "method laravel::workflow::store::Store::release") does for a completed run. Returns `false` if the run doesn’t exist or has already completed, failed, or been cancelled.

<a id="tymethod.retry"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#733)

#### `fn retry( &self, id: RunId, now: Timestamp, ) -> impl Future<Output = Result<bool, Error>> + Send`

Mark a failed run [`Status::Pending`](../enum.Status.md#variant.Pending "variant laravel::workflow::Status::Pending") again, due at `now`, without its error and without its failed entries.

Returns `false` if the run hasn’t failed or has lost its data.

<a id="tymethod.overdue"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#740)

#### `fn overdue( &self, now: Timestamp, ) -> impl Future<Output = Result<Vec<RunRecord>, Error>> + Send`

Return the runs that should have advanced by `now` and haven’t.

These are pending and waiting runs whose `wake_at` has passed, waiting runs whose [`wait`](#tymethod.wait "method laravel::workflow::store::Store::wait") a [`resume`](#tymethod.resume "method laravel::workflow::store::Store::resume") has answered, and running runs whose lease has run out.

<a id="tymethod.prune"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#745)

#### `fn prune( &self, before: Timestamp, ) -> impl Future<Output = Result<u64, Error>> + Send`

Delete the runs that finished before `before`, with their entries and values.

Returns how many runs the store deleted.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Store-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store/database.rs#321)

### `impl Store for DatabaseStore`
