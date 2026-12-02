> Laravel Rust 0.1.4 · `laravel::notification::PendingSend` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.PendingSend.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#618)

[laravel](../index.md)::[notification](index.md)

# Struct PendingSend 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#618)

``` rust
pub struct PendingSend<'a, N, T> { /* private fields */ }
```

A notification that is sent when you await it.

[`PendingNotification::send`](struct.PendingNotification.md#method.send "method laravel::notification::PendingNotification::send") returns it and describes what awaiting it does.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#646)

### impl\<N, T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingSend](struct.PendingSend.md)\<'\_, N, T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#647)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#624)

### impl\<'a, N, T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingSend](struct.PendingSend.md)\<'a, N, T\>

where N: [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [Notification](trait.Notification.md)\<N\>,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#625)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#626)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingSend<'a, N, T> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#628)

#### `fn into_future(self) -> <PendingSend<'a, N, T> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
