> Laravel Rust 0.1.4 · `laravel::mail::Attachment` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.Attachment.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#40)

[laravel](../index.md)::[mail](index.md)

# Struct Attachment 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#40)

``` rust
pub struct Attachment { /* private fields */ }
```

A file attached to an email.

An attachment can come from bytes you already have, an upload, a file on a storage disk, a file that ships with the application, or a URL.

``` rust
use laravel::mail::{Attachment, Message};

let message = Message::new()
    .attach(Attachment::from_bytes(render_pdf(), "Invoice.pdf"))
    .attach(Attachment::from_storage_disk("s3", "exports/orders.csv"))
    .attach(Attachment::from_path("resources/terms.pdf"))
    .attach(Attachment::from_url("https://cdn.example.com/brochure.pdf"));
```

Laravel reads bytes and uploads when you create the attachment. It reads storage files, local paths, and URLs when the email is sent, so a queued email carries only their location. All of an email’s attachments together may hold 25 MiB, and a send that exceeds the limit fails.

A queued email’s job holds bytes and uploads encrypted and Base64-encoded, at about 2.4 times their size. A large attachment can exceed a queue’s message limit, such as the 1 MiB limit of SQS. The queue encrypts the job but not a stored file, so a storage attachment is only as private as its disk.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Attachment"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#103)

### `impl Attachment`

<a id="method.from_bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#105)

#### `pub fn from_bytes( contents: impl Into<Bytes>, name: impl Into<String>, ) -> Attachment`

Attach bytes you already have, such as a PDF the application just rendered, under a file name.

<a id="method.from_storage"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#113)

#### `pub fn from_storage(path: impl Into<String>) -> Attachment`

Attach a file on the default storage disk, by its path on the disk.

Laravel reads the file when the email is sent. The file must still exist then, and a queue worker must be able to reach the disk.

<a id="method.from_storage_disk"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#124)

#### `pub fn from_storage_disk( disk: impl Into<String>, path: impl Into<String>, ) -> Attachment`

Attach a file on the named storage disk, by its path on the disk.

Laravel reads the file when the email is sent, as [`from_storage`](#method.from_storage "associated function laravel::mail::Attachment::from_storage") does for the default disk.

<a id="method.from_path"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#135)

#### `pub fn from_path(path: impl Into<PathBuf>) -> Attachment`

Attach a file that ships with the application, such as `resources/terms.pdf`.

When the email is sent, a relative path resolves against the application’s base path. This also holds when a queue worker sends the email.

<a id="method.from_url"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#143)

#### `pub fn from_url(url: impl Into<String>) -> Attachment`

Attach a file that is downloaded from a URL when the email is sent.

Resend downloads the file itself. Other transports download it with the HTTP client. If the URL doesn’t use HTTPS or includes credentials, the send fails.

<a id="method.from_upload"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#165)

#### `pub async fn from_upload(file: &UploadedFile) -> Result<Attachment, Error>`

Attach an uploaded file, reading it now.

The upload’s temporary file is deleted when the request finishes, so this method reads the bytes right away. The file name is the name the client sent. The content type comes from the file’s bytes, not from the type the browser reported.

``` rust
use laravel::http::UploadedFile;
use laravel::mail::Attachment;

let screenshot = Attachment::from_upload(upload).await?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the upload is larger than 25 MiB or can’t be read.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#195)

#### `pub fn name(self, name: impl Into<String>) -> Attachment`

Set the file name the recipient sees.

The default is the last segment of the attachment’s path or URL.

<a id="method.content_type"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#204)

#### `pub fn content_type(self, content_type: impl Into<String>) -> Attachment`

Set the content type, such as `application/pdf`.

By default, Laravel guesses the content type from the file name.

<a id="method.file_name"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#219)

#### `pub fn file_name(&self) -> &str`

The file name the recipient sees.

Returns the name you set, or else the last segment of the path or URL. If that segment is empty, the name is `attachment`.

<a id="method.mime_type"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#241)

#### `pub fn mime_type(&self) -> &str`

The attachment’s content type.

Returns the type you set, or else a guess from the file name. If the name doesn’t suggest a type, the content type is `application/octet-stream`.

<a id="method.content_id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#253)

#### `pub fn content_id(&self) -> Option<&str>`

The content ID that HTML uses to show an inline image, as in `<img src="cid:logo">`.

Returns `None` for an ordinary attachment.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#260)

#### `pub fn url(&self) -> Option<&str>`

The URL of an attachment made with [`from_url`](#method.from_url "associated function laravel::mail::Attachment::from_url"), for transports whose provider downloads files itself.

<a id="method.bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#278)

#### `pub async fn bytes(&self) -> Result<Bytes, Error>`

Read the attachment’s contents.

A URL attachment is downloaded with the HTTP client. When a transport receives an email, Laravel has already read every attachment except URL attachments.

The 25 MiB limit applies to this attachment alone. A transport that downloads several URL attachments counts them against the email’s total with [`Email::to_mime`](struct.Email.md#method.to_mime "method laravel::mail::Email::to_mime").

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the file can’t be read or downloaded, or is larger than 25 MiB.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Attachment"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#39)

### `impl Clone for Attachment`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#39)

#### `fn clone(&self) -> Attachment`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Attachment"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#357)

### `impl Debug for Attachment`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/attachment.rs#358)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
