> Laravel Rust 0.1.4 · `laravel::sms::PendingSend` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.PendingSend.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#129)

[laravel](../index.md)::[sms](index.md)

# Struct PendingSend 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#129)

``` rust
pub struct PendingSend { /* private fields */ }
```

A text message that is sent when you await it.

[`PendingSms::send`](struct.PendingSms.md#method.send "method laravel::sms::PendingSms::send") returns it and describes what awaiting it does.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingSend"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#128)

### `impl Debug for PendingSend`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#128)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingSend"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#135)

### `impl IntoFuture for PendingSend`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#136)

#### `type Output = Result<SentSms, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#137)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingSend as IntoFuture>::Output> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#139)

#### `fn into_future(self) -> <PendingSend as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
