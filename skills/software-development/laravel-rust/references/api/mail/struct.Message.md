> Laravel Rust 0.1.4 · `laravel::mail::Message` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.Message.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#90)

[laravel](../index.md)::[mail](index.md)

# Struct Message 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#90)

``` rust
pub struct Message { /* private fields */ }
```

The sender, recipients, subject, bodies, and attachments of an email before Laravel renders it.

The builder methods never fail. When you send or queue the email, Laravel renders its views and checks its addresses, headers, tags, and attachments. The send fails on the first problem it finds, and each inline image must have its own content ID.

A send needs at least one recipient. It doesn’t need a body, because a Resend template can supply one. If you don’t set a sender, the email comes from `MAIL_FROM_ADDRESS`. If you don’t set a subject, the subject is empty.

``` rust
use laravel::mail::{Attachment, Message};
use laravel::view::{data, view};

let message = Message::new()
    .subject("Your invoice")
    .reply_to("billing@example.com")
    .view(view("mail.invoice", data! { total => "$42.00" }))
    .text("Your invoice is attached.")
    .attach(Attachment::from_storage("invoices/42.pdf"))
    .tag("category", "invoice");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#113)

### `impl Message`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#115)

#### `pub fn new() -> Message`

Create an empty message.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#120)

#### `pub fn from(self, address: impl Into<Address>) -> Message`

Set the sender instead of `MAIL_FROM_ADDRESS`.

<a id="method.reply_to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#126)

#### `pub fn reply_to(self, recipients: impl Recipients) -> Message`

Add addresses that receive replies to the email.

<a id="method.to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#132)

#### `pub fn to(self, recipients: impl Recipients) -> Message`

Add recipients, in addition to any that `mail::to` names.

<a id="method.cc"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#138)

#### `pub fn cc(self, recipients: impl Recipients) -> Message`

Add recipients to the email’s `Cc` header.

<a id="method.bcc"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#144)

#### `pub fn bcc(self, recipients: impl Recipients) -> Message`

Add blind carbon copy recipients, whom the other recipients don’t see.

<a id="method.subject"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#150)

#### `pub fn subject(self, subject: impl Into<String>) -> Message`

Set the subject.

<a id="method.html"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#158)

#### `pub fn html(self, body: impl Into<Body>) -> Message`

Set the HTML body to a [`View`](../view/struct.View.md "struct laravel::view::View") or to a string of markup.

This body replaces the HTML body that [`view`](#method.view "method laravel::mail::Message::view") sets.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#167)

#### `pub fn text(self, body: impl Into<Body>) -> Message`

Set the plain text body to a string or a [`View`](../view/struct.View.md "struct laravel::view::View").

This body replaces the text body that [`view`](#method.view "method laravel::mail::Message::view") generates. A view passed here shows its data without escaping HTML, so `Q&A` stays `Q&A`.

<a id="method.view"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#195)

#### `pub fn view(self, view: View) -> Message`

Set the HTML body to a view, and generate the plain text body from the same view.

The view renders twice. The first render becomes the HTML body. During the second render, the template global `mail_text` is true, so the components in `laravel::mail.components` produce simpler markup. Laravel converts the second render to text. Paragraphs are separated by blank lines, links become `text: url`, headings are underlined, and data tables become rows. A text body set with [`text`](#method.text "method laravel::mail::Message::text") takes precedence, whether you call it before or after this method.

Mail views render without the current request. They don’t receive the session, a form’s validation errors, or data that [`view::share`](../view/fn.share.md "fn laravel::view::share") added for the request. Data that the application shares with every view still applies.

``` rust
use laravel::mail::Message;
use laravel::view::{data, view};

let message = Message::new()
    .subject("Your order shipped")
    .view(view("mail.order-shipped", data! { url }));
```

<a id="method.attach"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#204)

#### `pub fn attach(self, attachment: Attachment) -> Message`

Attach a file to the email.

<a id="method.embed"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#218)

#### `pub fn embed(self, content_id: impl Into<String>, image: Attachment) -> Message`

Attach an image the HTML shows inline, as `<img src="cid:logo">`.

``` rust
use laravel::mail::{Attachment, Message};

let message = Message::new()
    .embed("logo", Attachment::from_path("resources/images/logo.png"))
    .html(r#"<img src="cid:logo" alt="Acme">"#);
```

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#227)

#### `pub fn header( self, name: impl Into<String>, value: impl Into<String>, ) -> Message`

Add a header, such as `List-Unsubscribe`.

The name must be printable ASCII without spaces or colons. A header that the message’s own fields set, such as `From` or `Subject`, fails the send.

<a id="method.tag"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#236)

#### `pub fn tag(self, name: impl Into<String>, value: impl Into<String>) -> Message`

Add a tag that the provider stores with the email, for filtering and webhooks.

Each name and value must be 1 to 256 ASCII letters, digits, `_`, or `-`. Any other tag fails the send.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#254)

#### `pub fn with<T>(self, option: T) -> Message`

where T: [TransportOption](trait.TransportOption.md),

Add an option that one transport reads, such as a Resend template.

Other transports ignore the option.

``` rust
use laravel::mail::{Message, resend};

let message = Message::new().with(resend::Topic::new("product-updates"));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#88)

### `impl Clone for Message`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#88)

#### `fn clone(&self) -> Message`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#317)

### `impl Debug for Message`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#318)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#88)

### `impl Default for Message`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#88)

#### `fn default() -> Message`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-IntoResponse-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#57)

### `impl IntoResponse for Message`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#58)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"). [Read more](../http/trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](../http/trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](../http/trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](../http/trait.IntoResponse.md#method.without_cookie)

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#111)

#### `fn with_header<K, V>(self, name: K, value: V) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="method.with_headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#122)

#### `fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, each replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="impl-Mailable-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#51)

### `impl Mailable for Message`

<a id="method.build"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#52)

#### `fn build(&self) -> Result<Message, Error>`

Build the message to send. [Read more](trait.Mailable.md#tymethod.build)
