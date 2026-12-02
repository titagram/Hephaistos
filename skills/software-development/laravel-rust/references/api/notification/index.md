> Laravel Rust 0.1.4 · `laravel::notification` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/notification.rs#1)

[laravel](../index.md)

# Module notification 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/notification.rs#1)

Notify users by email, text message, Slack, and package [channels](trait.Channel.md "trait laravel::notification::Channel").

When something happens that a user should hear about, such as a paid invoice, a notification tells them on each channel they use. A notification is a struct with [`#[notification]`](../attr.notification.md "attr laravel::notification") on the impl holding its `mail`, `sms`, `slack`, and `#[via(Channel)]` methods. The attribute implements [`Notification`](trait.Notification.md "trait laravel::notification::Notification"), [`ToMail`](trait.ToMail.md "trait laravel::notification::ToMail"), [`ToSms`](trait.ToSms.md "trait laravel::notification::ToSms"), and [`ToChannel`](trait.ToChannel.md "trait laravel::notification::ToChannel") from them. `notification::to` names the notifiables, and `send` or `queue` delivers the notification to each of them:

``` rust
use laravel::mail::{Address, Mailable};
use laravel::notification;
use laravel::notification::{ReceivesMail, ReceivesSms};
use laravel::sms::PhoneNumber;

pub struct User { pub name: String, pub email: String, pub phone: Option<String> }

impl ReceivesMail for User {
    fn mail_address(&self) -> Option<Address> {
        Some(Address::new(&self.email).with_name(&self.name))
    }
}

impl ReceivesSms for User {
    fn sms_number(&self) -> Option<PhoneNumber> {
        self.phone.as_deref().map(PhoneNumber::new)
    }
}

#[derive(Mailable)]
#[mail(subject = "Invoice #{invoice_id} is paid")]
pub struct InvoicePaidEmail { pub name: String, pub invoice_id: u64 }

pub struct InvoicePaid { pub invoice_id: u64 }

#[notification]
impl InvoicePaid {
    fn mail(&self, user: &User) -> impl Mailable {
        InvoicePaidEmail { name: user.name.clone(), invoice_id: self.invoice_id }
    }

    fn sms(&self, _user: &User) -> String {
        format!("Invoice #{} is paid.", self.invoice_id)
    }
}

notification::to(&user).send(InvoicePaid { invoice_id: 42 }).await?;
notification::to(&team).queue(InvoicePaid { invoice_id: 42 }).await?;
```

A method that can fail to build its message, such as one that links to a route, returns a `laravel::Result` of it instead. The traits always return a `Result`, and the attribute wraps the message of a method that doesn’t. The [notifications guide](../../manual/notifications.md) covers notifiables, choosing channels for each notifiable, package channels, and testing with [`fake`](fn.fake.md "fn laravel::notification::fake").

<a id="structs"></a>

## Structs

[Mail](struct.Mail.md)  
The email channel.

[NotificationFake](struct.NotificationFake.md)  
The notifications that [`fake()`](fn.fake.md "fn laravel::notification::fake") recorded, with assertions by notification type.

[PendingNotification](struct.PendingNotification.md)  
The notifiables of a notification that is waiting to be sent.

[PendingQueue](struct.PendingQueue.md)  
A notification that is queued when you await it.

[PendingSend](struct.PendingSend.md)  
A notification that is sent when you await it.

[Selected](struct.Selected.md)  
The channels that one notifiable receives, as [`Notification::channels`](trait.Notification.md#method.channels "method laravel::notification::Notification::channels") picks them.

[SentNotification](struct.SentNotification.md)  
A notification that [`NotificationFake`](struct.NotificationFake.md "struct laravel::notification::NotificationFake") recorded for one notifiable.

[Slack](struct.Slack.md)  
The Slack channel.

[Sms](struct.Sms.md)  
The text message channel.

<a id="traits"></a>

## Traits

[Channel](trait.Channel.md)  
A notification channel that a package adds, such as Discord.

[Channels](trait.Channels.md)  
The channels that a notification lists in [`Notification::Channels`](trait.Notification.md#associatedtype.Channels "associated type laravel::notification::Notification::Channels").

[Delivers](trait.Delivers.md)  
A channel that delivers notification `T` to notifiable `N`.

[Notifiables](trait.Notifiables.md)  
One or more notifiables.

[Notification](trait.Notification.md)  
Something the application tells a notifiable about, such as a paid invoice.

[NotifiedBy](trait.NotifiedBy.md)  
A notifiable that notification `T` can reach, for [`NotificationFake::assert_sent_to`](struct.NotificationFake.md#method.assert_sent_to "method laravel::notification::NotificationFake::assert_sent_to").

[Receives](trait.Receives.md)  
A notifiable that receives a package [`Channel`](trait.Channel.md "trait laravel::notification::Channel"), such as a user with a Discord webhook.

[ReceivesMail](trait.ReceivesMail.md)  
A notifiable that receives notification email, such as a user.

[ReceivesSlack](trait.ReceivesSlack.md)  
A notifiable that receives notification Slack messages, such as a team with a channel.

[ReceivesSms](trait.ReceivesSms.md)  
A notifiable that receives notification text messages, such as a user.

[ToChannel](trait.ToChannel.md)  
A notification’s message on a package [`Channel`](trait.Channel.md "trait laravel::notification::Channel") for one notifiable.

[ToMail](trait.ToMail.md)  
A notification’s email for one notifiable.

[ToSms](trait.ToSms.md)  
A notification’s text message for one notifiable.

<a id="functions"></a>

## Functions

[fake](fn.fake.md)  
Record notifications instead of sending them, for tests.

[to](fn.to.md)  
Start a notification to these notifiables.

<a id="attributes"></a>

## Attribute Macros

[channel](attr.channel.md)  
Implement a package notification [`Channel`](trait.Channel.md "trait laravel::notification::Channel") from the impl that holds its async `send` function.
