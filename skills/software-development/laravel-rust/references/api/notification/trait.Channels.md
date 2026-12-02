> Laravel Rust 0.1.4 · `laravel::notification::Channels` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.Channels.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#430)

[laravel](../index.md)::[notification](index.md)

# Trait Channels 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#430)

``` rust
pub trait Channels<T, N>: Channels<T, N> { }
```

The channels that a notification lists in [`Notification::Channels`](trait.Notification.md#associatedtype.Channels "associated type laravel::notification::Notification::Channels").

The list is either one channel or a tuple of up to four channels.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#432)

### impl\<T, N, C\> [Channels](trait.Channels.md)\<T, N\> for C

where C: Channels\<T, N\>,
