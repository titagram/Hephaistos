> Laravel Rust 0.1.4 · `laravel::notification::Notification` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.Notification.html)

[laravel](../index.md)::[notification](index.md)

# Trait Notification 



``` rust
pub trait Notification<N>:
    Sized
    + Send
    + Sync
    + 'static {
    type Channels: Channels<Self, N>;

    // Provided method
    fn channels(&self, notifiable: &N, channels: &mut Selected<Self, N>) { ... }
}
```

Something the application tells a notifiable about, such as a paid invoice.

`Channels` lists the channels each notifiable receives. It is either one channel, such as [`Mail`](struct.Mail.md "struct laravel::notification::Mail"), or a tuple, such as `(Mail, Sms)`. The notification implements a trait for each listed channel: [`ToMail`](trait.ToMail.md "trait laravel::notification::ToMail") for `Mail`, [`ToSms`](trait.ToSms.md "trait laravel::notification::ToSms") for `Sms`, and [`ToChannel`](trait.ToChannel.md "trait laravel::notification::ToChannel") for a package [`Channel`](trait.Channel.md "trait laravel::notification::Channel"). The notifiable implements the matching [`ReceivesMail`](trait.ReceivesMail.md "trait laravel::notification::ReceivesMail"), [`ReceivesSms`](trait.ReceivesSms.md "trait laravel::notification::ReceivesSms"), or [`Receives`](trait.Receives.md "trait laravel::notification::Receives") trait. If either implementation is missing, the `impl` fails to compile.

``` rust
use laravel::mail::{Address, Message};
use laravel::notification::{Mail, Notification, ReceivesMail, ToMail};

pub struct Deployed {
    pub sha: String,
}

impl Notification<User> for Deployed {
    type Channels = Mail;
}

impl ToMail<User> for Deployed {
    fn mail(&self, _user: &User) -> laravel::Result<impl laravel::mail::Mailable> {
        Ok(Message::new().subject("Deployed").text(format!("Deployed {}.", self.sha)))
    }
}
```

The notifiable type is a parameter, so one notification may have one implementation for users and another for teams. A notification owns its data, so a [notification fake](fn.fake.md "fn laravel::notification::fake") can keep the notification and a test can assert on its fields.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Channels"></a>



#### `type Channels: Channels<Self, N>`

The channels each notifiable receives, unless [`channels`](#method.channels "method laravel::notification::Notification::channels") picks others.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.channels"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#106)

#### `fn channels(&self, notifiable: &N, channels: &mut Selected<Self, N>)`

Pick the channels this notifiable receives.

If you don’t implement this method, every notifiable receives every channel in [`Channels`](#associatedtype.Channels "associated type laravel::notification::Notification::Channels").

``` rust
use laravel::mail::{Address, Message};
use laravel::notification::{Mail, Notification, ReceivesMail, ReceivesSms, Selected, Sms, ToMail, ToSms};
use laravel::sms::{self, PhoneNumber};

pub struct User { pub email: String, pub phone: String, pub sms_alerts: bool }
pub struct InvoicePaid { pub amount: u64 }

impl Notification<User> for InvoicePaid {
    type Channels = (Mail, Sms);

    fn channels(&self, user: &User, channels: &mut Selected<Self, User>) {
        channels.add(Mail);

        if user.sms_alerts && self.amount >= 10_000 {
            channels.add(Sms);
        }
    }
}
```

The method runs once for each notifiable, in the code that sends the notification, before any message is built. It can’t wait or fail. Read preferences from the notifiable or the notification, and load them before you send.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
