> Laravel Rust 0.1.4 · `laravel::mail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/mail.rs#1)

[laravel](../index.md)

# Module mail 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/mail.rs#1)

Send email through Resend, Amazon SES, or a transport of your own.

Most applications email their users, with an order confirmation or a password reset link. A [`Mailable`](trait.Mailable.md "trait laravel::mail::Mailable") builds a [`Message`](struct.Message.md "struct laravel::mail::Message"). `mail::to` names the recipients, and `send`, `queue`, or `send_background` sends it:

``` rust
use laravel::mail::{self, Mailable, Message};
use laravel::view::{data, view};

struct OrderShipped { order_id: u64 }

impl Mailable for OrderShipped {
    fn build(&self) -> laravel::Result<Message> {
        Ok(Message::new()
            .subject(format!("Order #{} has shipped", self.order_id))
            .view(view("mail.order-shipped", data! { order_id => self.order_id })))
    }
}

mail::to("taylor@laravel.com").send(OrderShipped { order_id: 42 }).await?;
mail::to("taylor@laravel.com").queue(OrderShipped { order_id: 42 }).await?;
mail::to("taylor@laravel.com").send_background(OrderShipped { order_id: 42 })?;
```

Each send renders the message into an [`Email`](struct.Email.md "struct laravel::mail::Email") before it returns, so a view that fails to render or an invalid address fails the send. Named mailers choose the transport. The `MAIL_MAILER` variable selects the default. The [mail guide](../../manual/mail.md) covers configuration, mail views, and testing with [`fake`](fn.fake.md "fn laravel::mail::fake").

<a id="tracing"></a>

## [§](#tracing)Tracing

Laravel traces mail for every transport:

| Span                                                                     | Attributes                                                                                                                                                                        |
|--------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mail.render`, for each `send`, `send_background`, `queue`, and `render` | `mail.mailable`, the mailable’s type name, and `mail.message.id`                                                                                                                  |
| `mail.send`, for each transport call                                     | `mail.mailer`, `mail.transport`, `mail.message.id`, `mail.recipients` as a count, and `mail.provider.message_id` when the provider returns one. An error marks the span as failed |

Spans carry IDs and counts, not addresses, subjects, or bodies. A failover mailer adds a `mail.send` span for each mailer it tries. Each successful send also writes a `debug` line under the `laravel::mail` target, with the mailer, the email’s ID, and the provider’s message ID.

<a id="modules"></a>

## Modules

[resend](resend/index.md)  
Options that only the Resend transport reads: hosted templates and topics.

<a id="structs"></a>

## Structs

[Address](struct.Address.md)  
An email address, with an optional display name.

[Attachment](struct.Attachment.md)  
A file attached to an email.

[Body](struct.Body.md)  
An email body, either a view that renders with the email or text that is sent as it is.

[Drivers](struct.Drivers.md)  
Mail transport factories, registered before the application boots.

[Email](struct.Email.md)  
A rendered and checked email, which transports send and [`fake`](fn.fake.md "fn laravel::mail::fake") records.

[MailFake](struct.MailFake.md)  
The email that [`fake()`](fn.fake.md "fn laravel::mail::fake") recorded, with assertions by mailable type.

[MailerDefinition](struct.MailerDefinition.md)  
The name and configuration of the mailer that a driver’s factory creates a transport for.

[Message](struct.Message.md)  
The sender, recipients, subject, bodies, and attachments of an email before Laravel renders it.

[PendingMail](struct.PendingMail.md)  
The recipients and mailer of an email that is waiting for its mailable.

[PendingQueue](struct.PendingQueue.md)  
A mailable that is queued when you await it.

[PendingSend](struct.PendingSend.md)  
A mailable that is sent when you await it.

[QueuedEmail](struct.QueuedEmail.md)  
A queued email that [`MailFake`](struct.MailFake.md "struct laravel::mail::MailFake") recorded, with the mailable that built it.

[SentEmail](struct.SentEmail.md)  
A sent email that [`MailFake`](struct.MailFake.md "struct laravel::mail::MailFake") recorded, with the mailable that built it.

[SentMessage](struct.SentMessage.md)  
What a transport reports after the provider accepts an email.

<a id="traits"></a>

## Traits

[Mailable](trait.Mailable.md)  
An email the application sends, defined as a type that builds a [`Message`](struct.Message.md "struct laravel::mail::Message").

[Recipients](trait.Recipients.md)  
One or more recipients of an email.

[Transport](trait.Transport.md)  
Sends rendered email through a provider.

[TransportOption](trait.TransportOption.md)  
A transport’s own option, which [`Message::with`](struct.Message.md#method.with "method laravel::mail::Message::with") attaches and [`Email::option`](struct.Email.md#method.option "method laravel::mail::Email::option") reads back.

<a id="functions"></a>

## Functions

[fake](fn.fake.md)  
Record email instead of sending it, for tests.

[mailer](fn.mailer.md)  
Start an email that the named mailer sends instead of the default mailer.

[queue](fn.queue.md)  
Queue a mailable that sets its own recipients for a worker to send.

[render](fn.render.md)  
Render a mailable into the [`Email`](struct.Email.md "struct laravel::mail::Email") a transport would receive, without sending it. Use it to preview an email or test a mailable on its own.

[send](fn.send.md)  
Send a mailable that sets its own recipients now, and wait for the provider.

[send_background](fn.send_background.md)  
Send a mailable that sets its own recipients in the background, without waiting for the provider.

[to](fn.to.md)  
Start an email to these recipients.

<a id="derives"></a>

## Derive Macros

[Mailable](derive.Mailable.md)  
Derive [`Mailable`](trait.Mailable.md "trait laravel::mail::Mailable") for a struct whose fields are its view’s data.
