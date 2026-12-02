> Laravel Rust 0.1.4 · `laravel::queue::ReservedJob` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.ReservedJob.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#189)

[laravel](../index.md)::[queue](index.md)

# Trait ReservedJob 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#189)

``` rust
pub trait ReservedJob:
    Send
    + Sync
    + 'static {
    // Required methods
    fn queue(&self) -> &str;
    fn payload(&self) -> &str;
    fn attempts(&self) -> u32;
    fn renew(&self) -> impl Future<Output = Result<Reservation, Error>> + Send;
    fn delete(&self) -> impl Future<Output = Result<Reservation, Error>> + Send;
    fn release(
        &self,
        delay: Duration,
    ) -> impl Future<Output = Result<Reservation, Error>> + Send;

    // Provided method
    fn fail(
        &self,
        error: &Error,
    ) -> impl Future<Output = Result<Failed, Error>> + Send { ... }
}
```

One reservation of a job, which a worker runs and then settles.

When the reservation has lapsed and another worker has taken the job, `renew`, `delete`, and `release` return [`Reservation::Lost`](enum.Reservation.md#variant.Lost "variant laravel::queue::Reservation::Lost"), and `fail` returns [`Failed::Lost`](enum.Failed.md#variant.Lost "variant laravel::queue::Failed::Lost"). The worker then leaves the job alone.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#191)

#### `fn queue(&self) -> &str`

The queue the job was reserved from.

<a id="tymethod.payload"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#194)

#### `fn payload(&self) -> &str`

The payload, unchanged from when it was pushed.

<a id="tymethod.attempts"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#200)

#### `fn attempts(&self) -> u32`

How many times the job has been reserved, including this time.

The count is the run’s number, starting at 1. Releases, retries, and reservations that lapsed all count.

<a id="tymethod.renew"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#208)

#### `fn renew(&self) -> impl Future<Output = Result<Reservation, Error>> + Send`

Extend the reservation to [`LEASE`](constant.LEASE.md "constant laravel::queue::LEASE") from now, and return whether the job is still this worker’s.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the backend can’t be reached.

<a id="tymethod.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#215)

#### `fn delete(&self) -> impl Future<Output = Result<Reservation, Error>> + Send`

Remove the job, and return whether it was still this worker’s.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the backend can’t be reached.

<a id="tymethod.release"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#225)

#### `fn release( &self, delay: Duration, ) -> impl Future<Output = Result<Reservation, Error>> + Send`

Put the job back on its queue to become available after `delay`, and return whether it was still this worker’s.

The released job keeps its identity and its count of attempts.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the backend can’t be reached.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.fail"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#236)

#### `fn fail( &self, error: &Error, ) -> impl Future<Output = Result<Failed, Error>> + Send`

Remove a job that failed for good with `error`, and return what became of it.

By default, this method [deletes](#tymethod.delete "method laravel::queue::ReservedJob::delete") the job, and the worker stores it with the application’s failed jobs. A driver whose backend keeps failed jobs itself, such as the Laravel Cloud driver, records the failure there and returns [`Failed::Kept`](enum.Failed.md#variant.Kept "variant laravel::queue::Failed::Kept").

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when the backend can’t be reached.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
