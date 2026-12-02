> Laravel Rust 0.1.4 · `laravel::mail::PendingSend` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.PendingSend.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#236)

[laravel](../index.md)::[mail](index.md)

# Struct PendingSend 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#236)

``` rust
pub struct PendingSend<M> { /* private fields */ }
```

A mailable that is sent when you await it.

[`PendingMail::send`](struct.PendingMail.md#method.send "method laravel::mail::PendingMail::send") returns it and describes what awaiting it does.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingSend%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#242)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingSend](struct.PendingSend.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#243)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingSend%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#251)

### impl\<M\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingSend](struct.PendingSend.md)\<M\>

where M: [Mailable](trait.Mailable.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#252)

#### `type Output = Result<SentMessage, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#253)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingSend<M> as IntoFuture>::Output> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#255)

#### `fn into_future(self) -> <PendingSend<M> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
