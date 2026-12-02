> Laravel Rust 0.1.4 · `laravel::mail::Email` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.Email.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#24)

[laravel](../index.md)::[mail](index.md)

# Struct Email 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#24)

``` rust
pub struct Email { /* private fields */ }
```

A rendered and checked email, which transports send and [`fake`](fn.fake.md "fn laravel::mail::fake") records.

Laravel makes an `Email` from a [`Message`](struct.Message.md "struct laravel::mail::Message") when the email is sent or queued. Its addresses are valid, and its subject, names, and headers have no line breaks, so a transport sends it without repeating those checks. A transport can’t change it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Email"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#61)

### `impl Email`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#82)

#### `pub fn id(&self) -> &str`

The email’s ID, a time-ordered UUID that stays the same across a queued email’s retries. Transports can send it as an idempotency key.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#88)

#### `pub const fn from(&self) -> &Address`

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

The message has no `Bcc` header, so pass [`bcc`](#method.bcc "method laravel::mail::Email::bcc") to the transport’s envelope. Inline images go in a `multipart/related` part with the HTML. When the email has no HTML, they become ordinary attachments. The HTTP client downloads URL attachments, and their size counts toward the 25 MiB limit for all of the email’s attachments together. The `Message-ID` is the email’s ID at the sender’s domain, so it stays the same across retries.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when an attachment can’t be read or downloaded, or the attachments together are larger than 25 MiB.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#23)

### `impl Clone for Email`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#23)

#### `fn clone(&self) -> Email`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#23)

### `impl Debug for Email`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#23)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoResponse-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#350)

### `impl IntoResponse for Email`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#351)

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
