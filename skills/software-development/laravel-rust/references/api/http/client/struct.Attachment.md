> Laravel Rust 0.1.4 · `laravel::http::client::Attachment` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.Attachment.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#24)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct Attachment 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#24)

``` rust
pub struct Attachment { /* private fields */ }
```

A file to [attach](struct.PendingRequest.md#method.attach "method laravel::http::client::PendingRequest::attach") to a request, which sends it in a multipart form.

The test client’s [`attach`](../../testing/struct.TestRequest.md#method.attach) also takes an attachment. Unless you set the content type with [`mime`](#method.mime "method laravel::http::client::Attachment::mime"), the request guesses it from the file name. A file that the application received converts into an attachment, so you may forward it as it is.

``` rust
use laravel::http::client::Attachment;

let report = Attachment::from_path("storage/app/reports/q3.pdf");
let photo = Attachment::from_data(vec![0x89, 0x50, 0x4e, 0x47], "taylor.png");
let thumbnail = Attachment::from_data(vec![0x52, 0x49, 0x46, 0x46], "thumbnail")
    .mime("image/webp");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Attachment"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#37)

### `impl Attachment`

<a id="method.from_path"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#43)

#### `pub fn from_path(path: impl AsRef<Path>) -> Attachment`

A file on disk.

The request streams the file as it’s sent, rather than reading it into memory first, and reads it again for each retry. A relative path resolves against the application’s base path. The request sends the file with the path’s file name.

<a id="method.from_data"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#57)

#### `pub fn from_data( contents: impl Into<Bytes>, file_name: impl Into<String>, ) -> Attachment`

A file whose contents are in memory, sent with this file name.

<a id="method.fake"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#83)

#### `pub fn fake(file_name: impl Into<String>, kilobytes: usize) -> Attachment`

A file of this many kilobytes, of 1,024 bytes each, for testing an upload’s size, such as with the `max_kilobytes` rule.

The file’s bytes are all zeros, so the application detects no content type from them. To test a rule that checks what a file contains, upload a real file or a [`fake_image`](#method.fake_image "associated function laravel::http::client::Attachment::fake_image").

``` rust
use laravel::http::client::Attachment;

app.post("/documents")
    .attach("document", Attachment::fake("report.pdf", 6_000))
    .await
    .assert_invalid(&["document"]);
```

<a id="method.fake_image"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#108)

#### `pub fn fake_image( file_name: impl Into<String>, width: u32, height: u32, ) -> Attachment`

A PNG image with this width and height in pixels.

Use it to test image uploads, such as with the `image` rule, or code that reads an image’s dimensions.

``` rust
use laravel::http::client::Attachment;

app.post("/avatar")
    .attach("avatar", Attachment::fake_image("taylor.png", 640, 480))
    .await
    .assert_ok();
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the file name doesn’t end in `.png`, since the image is a PNG.

<a id="method.named"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#124)

#### `pub fn named(self, file_name: impl Into<String>) -> Attachment`

Send the file with this file name instead.

A name with a line break or another control character fails the request with [`Error::Invalid`](enum.Error.md#variant.Invalid "variant laravel::http::client::Error::Invalid").

<a id="method.mime"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#130)

#### `pub fn mime(self, mime: impl Into<String>) -> Attachment`

Send the file with this content type, rather than a type guessed from its file name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Attachment"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#22)

### `impl Clone for Attachment`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#22)

#### `fn clone(&self) -> Attachment`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Attachment"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#155)

### `impl Debug for Attachment`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/attachment.rs#156)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26UploadedFile%3E-for-Attachment"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#490)

### `impl From<&UploadedFile> for Attachment`

Attach an uploaded file to an outgoing request. The client streams the file from its temporary path and sends it with its original name. When the file’s bytes are in a recognized format, the client also sends the content type detected from them.

``` rust
use laravel::http::{UploadedFile, client};

async fn forward(photo: &UploadedFile) -> laravel::Result<&'static str> {
    client::post("https://example.com/photos")
        .attach("photo", photo)
        .ensure_successful()
        .await?;

    Ok("stored")
}
```

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#491)

#### `fn from(file: &UploadedFile) -> Attachment`

Converts to this type from the input type.
