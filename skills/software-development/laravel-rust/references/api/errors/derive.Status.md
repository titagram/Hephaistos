> Laravel Rust 0.1.4 · `laravel::errors::Status` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/errors/derive.Status.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#47)

[laravel](../index.md)::[errors](index.md)

# Derive Macro Status 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#47)

``` rust
#[derive(Status)]
{
    // Attributes available to this derive:
    #[status]
}
```

Give an error type a response status with `#[status(..)]`, or give each variant of an enum its own status. When `?` converts an error of the type, the error responds with that status, as with [`Errors::status`](struct.Errors.md#method.status "method laravel::errors::Errors::status"). A status set with [`Errors::status`](struct.Errors.md#method.status "method laravel::errors::Errors::status") takes precedence.

``` rust
use laravel::errors::Status;

#[derive(Debug, thiserror::Error, Status)]
#[error("This time slot is already booked")]
#[status(409)]
pub struct BookingConflict;

#[derive(Debug, thiserror::Error, Status)]
pub enum PaymentError {
    #[error("The card was declined: {reason}")]
    #[status(402)]
    Declined { reason: String },

    #[error("The amount {0} is below the minimum")]
    #[status(422)]
    BelowMinimum(u64),

    // No status, so a `500`...
    #[error("the payment provider failed")]
    Provider,
}
```

On an enum, a `#[status(..)]` on the type applies to the variants that don’t set their own. The status is a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode"). The derive doesn’t support generic types.

A number that isn’t a valid status code fails to compile:

[ⓘ](derive.Status.md)

``` rust
#[derive(Debug, laravel::errors::Status)]
#[status(42)]
struct NotAStatus;
```
