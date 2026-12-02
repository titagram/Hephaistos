> Laravel Rust 0.1.4 · `laravel::mail::SentEmail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.SentEmail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#253)

[laravel](../index.md)::[mail](index.md)

# Struct SentEmail 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#253)

``` rust
pub struct SentEmail<M> { /* private fields */ }
```

A sent email that [`MailFake`](struct.MailFake.md "struct laravel::mail::MailFake") recorded, with the mailable that built it.

`SentEmail` dereferences to the [`Email`](struct.Email.md "struct laravel::mail::Email").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SentEmail%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#258)

### impl\<M\> [SentEmail](struct.SentEmail.md)\<M\>

<a id="method.mailable"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#261)

#### `pub fn mailable(&self) -> &M`

The mailable that built the email, as it was when sent.

<a id="deref-methods-Email"></a>

## Methods from [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html)\<Target = [Email](struct.Email.md)\>

<a id="deref-methods-Email-1"></a>

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#82)

#### `pub fn id(&self) -> &str`

The email’s ID, a time-ordered UUID that stays the same across a queued email’s retries. Transports can send it as an idempotency key.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#88)

#### `pub fn from(&self) -> &Address`

The email’s sender.

<a id="method.reply_to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#94)

#### `pub fn reply_to(&self) -> &[Address]`

The addresses that receive replies to the email.

<a id="method.to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#100)

#### `pub fn to(&self) -> &[Address]`

The recipients in the `To` header.

<a id="method.cc"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#106)

#### `pub fn cc(&self) -> &[Address]`

The recipients in the `Cc` header.

<a id="method.bcc"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#112)

#### `pub fn bcc(&self) -> &[Address]`

The blind carbon copy recipients.

<a id="method.subject"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#118)

#### `pub fn subject(&self) -> &str`

The subject, or an empty string when the message set none.

<a id="method.html"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#124)

#### `pub fn html(&self) -> Option<&str>`

The rendered HTML body, if the message has one.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#130)

#### `pub fn text(&self) -> Option<&str>`

The plain text body, if the message has one or generates one from its view.

<a id="method.attachments"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#136)

#### `pub fn attachments(&self) -> &[Attachment]`

The attachments and inline images, in the order the message added them.

<a id="method.headers"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#142)

#### `pub fn headers(&self) -> &[(String, String)]`

The custom headers, as names and values.

<a id="method.tags"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#148)

#### `pub fn tags(&self) -> &[(String, String)]`

The tags, as names and values.

<a id="method.option"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#158)

#### `pub fn option<T>(&self) -> Result<Option<T>, Error>`

where T: [TransportOption](trait.TransportOption.md),

The option of type `T` that the message added with [`Message::with`](struct.Message.md#method.with "method laravel::mail::Message::with"), or `None` when it added none.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the stored option doesn’t deserialize as `T`.

<a id="method.has_to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#173)

#### `pub fn has_to(&self, email: &str) -> bool`

Whether this address is one of the `To` recipients, ignoring case.

An internationalized domain matches in either form, so `bücher.de` also matches `xn--bcher-kva.de`.

<a id="method.has_cc"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#182)

#### `pub fn has_cc(&self, email: &str) -> bool`

Whether this address is one of the `Cc` recipients, ignoring case.

An internationalized domain matches in either form, so `bücher.de` also matches `xn--bcher-kva.de`.

<a id="method.has_bcc"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#191)

#### `pub fn has_bcc(&self, email: &str) -> bool`

Whether this address is one of the blind carbon copy recipients, ignoring case.

An internationalized domain matches in either form, so `bücher.de` also matches `xn--bcher-kva.de`.

<a id="method.to_mime"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#211)

#### `pub async fn to_mime(&self) -> Result<Vec<u8>, Error>`

The email as an RFC 5322 message, for transports that send raw MIME, such as SMTP.

The message has no `Bcc` header, so pass [`bcc`](struct.Email.md#method.bcc "method laravel::mail::Email::bcc") to the transport’s envelope. Inline images go in a `multipart/related` part with the HTML. When the email has no HTML, they become ordinary attachments. The HTTP client downloads URL attachments, and their size counts toward the 25 MiB limit for all of the email’s attachments together. The `Message-ID` is the email’s ID at the sender’s domain, so it stays the same across retries.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when an attachment can’t be read or downloaded, or the attachments together are larger than 25 MiB.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SentEmail%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#266)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [SentEmail](struct.SentEmail.md)\<M\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#267)

#### `fn clone(&self) -> SentEmail<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SentEmail%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#252)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [SentEmail](struct.SentEmail.md)\<M\>

where M: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#252)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-SentEmail%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#275)

### impl\<M\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [SentEmail](struct.SentEmail.md)\<M\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#276)

#### `type Target = Email`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#278)

#### `fn deref(&self) -> &Email`

Dereferences the value.
