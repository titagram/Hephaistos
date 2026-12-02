> Laravel Rust 0.1.4 · `laravel::mail::Mailable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/derive.Mailable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#49)

[laravel](../index.md)::[mail](index.md)

# Derive Macro Mailable 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#49)

``` rust
#[derive(Mailable)]
{
    // Attributes available to this derive:
    #[mail]
}
```

Derive [`Mailable`](trait.Mailable.md "trait laravel::mail::Mailable") for a struct whose fields are its view’s data.

``` rust
use laravel::mail::{self, Attachment, Mailable};

#[derive(Mailable)]
#[mail(subject = "Order #{order_id} has shipped")]
pub struct OrderShipped {
    pub order_id: u64,
    pub tracking_url: String,
    #[mail(attach)]
    pub invoice: Attachment,
}

let tracking_url = "https://acme.test/track/42".to_owned();

mail::to("taylor@laravel.com")
    .queue(OrderShipped { order_id: 42, tracking_url, invoice })
    .await?;
```

The message’s view is `mail.order-shipped`, named after the struct in kebab case. The view receives each field under its name, as `{{ order_id }}` and `{{ tracking_url }}`, so every field type must implement `Serialize`. The derive passes the view to [`Message::view`](struct.Message.md#method.view "method laravel::mail::Message::view"), which renders the HTML body and generates the text body.

These options go on the struct, in `#[mail(..)]`:

| Option                          | Sets                                                                                                                                                                                           | Default                                             |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| `view = "mail.shipped"`         | The view                                                                                                                                                                                       | `mail.` and the struct’s name in kebab case         |
| `text = "mail.shipped-text"`    | A view for the text body. Without `view`, the message has no HTML body                                                                                                                         | Text generated from the view                        |
| `subject = "Order #{order_id}"` | The subject. Each `{field}` placeholder shows that field with `Display`, and accepts format specs such as `{total:.2}`. It names a field of the struct itself, not a path such as `{order.id}` | The struct’s name as words, such as `Order Shipped` |

These options go on a field:

| Option                                 | Adds the field as                                                          | The view receives it |
|----------------------------------------|----------------------------------------------------------------------------|----------------------|
| `#[mail(to)]`, `cc`, `bcc`, `reply_to` | Recipients, such as a `User` with `From<&User> for Address`                | Yes                  |
| `#[mail(attach)]`                      | An [`Attachment`](struct.Attachment.md "struct laravel::mail::Attachment") | No                   |

When a send names recipients, as `mail::to(&user)` does, the email goes to them and to the recipients from the fields. Compute values such as URLs in a constructor. The constructor runs in the sender’s context, as `build` does. To set tags, headers, or other message fields, implement [`Mailable`](trait.Mailable.md "trait laravel::mail::Mailable") yourself.
