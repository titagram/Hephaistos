> Laravel Rust 0.1.4 · `laravel::notification::Delivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.Delivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#419)

[laravel](../index.md)::[notification](index.md)

# Trait Delivers 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#419)

``` rust
pub trait Delivers<T, N>: Channel<T, N> { }
```

A channel that delivers notification `T` to notifiable `N`.

[`Mail`](struct.Mail.md "struct laravel::notification::Mail") implements it when `T` implements [`ToMail<N>`](trait.ToMail.md "trait laravel::notification::ToMail") and `N` implements [`ReceivesMail`](trait.ReceivesMail.md "trait laravel::notification::ReceivesMail"). [`Sms`](struct.Sms.md "struct laravel::notification::Sms") implements it when `T` implements [`ToSms<N>`](trait.ToSms.md "trait laravel::notification::ToSms") and `N` implements [`ReceivesSms`](trait.ReceivesSms.md "trait laravel::notification::ReceivesSms"). A package [`Channel`](trait.Channel.md "trait laravel::notification::Channel") `C` implements it when `T` implements [`ToChannel<C, N>`](trait.ToChannel.md "trait laravel::notification::ToChannel") and `N` implements [`Receives<C>`](trait.Receives.md "trait laravel::notification::Receives").

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#425)

### impl\<C, T, N\> [Delivers](trait.Delivers.md)\<T, N\> for C

where C: [Channel](trait.Channel.md), T: [ToChannel](trait.ToChannel.md)\<C, N\>, N: [Receives](trait.Receives.md)\<C\>,

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#421)

### impl\<T, N\> [Delivers](trait.Delivers.md)\<T, N\> for [Mail](struct.Mail.md)

where T: [ToMail](trait.ToMail.md)\<N\>, N: [ReceivesMail](trait.ReceivesMail.md),

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#423)

### impl\<T, N\> [Delivers](trait.Delivers.md)\<T, N\> for [Sms](struct.Sms.md)

where T: [ToSms](trait.ToSms.md)\<N\>, N: [ReceivesSms](trait.ReceivesSms.md),
