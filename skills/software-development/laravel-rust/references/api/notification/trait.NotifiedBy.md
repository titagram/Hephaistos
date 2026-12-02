> Laravel Rust 0.1.4 · `laravel::notification::NotifiedBy` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.NotifiedBy.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#475)

[laravel](../index.md)::[notification](index.md)

# Trait NotifiedBy 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#475)

``` rust
pub trait NotifiedBy<T> { }
```

A notifiable that notification `T` can reach, for [`NotificationFake::assert_sent_to`](struct.NotificationFake.md#method.assert_sent_to "method laravel::notification::NotificationFake::assert_sent_to").

Every `N` for which `T` implements `Notification<N>` implements this trait.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-NotifiedBy%3CT%3E-for-N"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#480)

### impl\<T, N\> [NotifiedBy](trait.NotifiedBy.md)\<T\> for N

where T: [Notification](trait.Notification.md)\<N\>,
