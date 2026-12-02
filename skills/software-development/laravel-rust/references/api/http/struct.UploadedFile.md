> Laravel Rust 0.1.4 · `laravel::http::UploadedFile` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.UploadedFile.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#53)

[laravel](../index.md)::[http](index.md)

# Struct UploadedFile 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#53)

``` rust
pub struct UploadedFile(/* private fields */);
```

A file uploaded with a `multipart/form-data` form. You get one as a field of a [validated struct](../validation/index.md "mod laravel::validation"), with the file’s validation rules on that field.

``` rust
use laravel::http::UploadedFile;
use laravel::validation::{Valid, Validate};

#[derive(serde::Deserialize, Validate)]
#[validate(anyone)]
struct UpdateAvatar {
    #[validate(required, max_kilobytes(2048))]
    avatar: UploadedFile,
}

async fn update_avatar(Valid(form): Valid<UpdateAvatar>) -> String {
    let avatar = form.avatar;
    let image = avatar.content_type().is_some_and(|kind| kind.starts_with("image/"));
    let name = avatar.client_name();

    format!("{name} ({} bytes, an image: {image})", avatar.size())
}
```

Laravel writes the upload to a temporary file as it arrives, rather than keeping it in memory. Clones share that file, and Laravel deletes it once the request and every clone are done with it. To keep the upload, copy it to a storage disk with [`store`](#method.store "method laravel::http::UploadedFile::store").

Temporary files go in the system’s temporary directory, which you may change with the `TMPDIR` environment variable. Some containers keep that directory in memory, so make sure it has room for the largest uploads.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-UploadedFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#63)

### `impl UploadedFile`

<a id="method.store"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#87)

#### `pub fn store(&self, directory: impl Into<String>) -> PendingStore<'_>`

Copy this upload into a directory of the default disk, under a random name. The name gets an [`extension`](#method.extension "method laravel::http::UploadedFile::extension") when the file’s contents are a recognized format.

To use another disk, call `.disk("s3")` before awaiting. Awaiting returns the file’s path relative to the disk’s root, such as `avatars/7kQ2...x9.png`.

``` rust
use laravel::http::UploadedFile;

async fn store_avatar(avatar: &UploadedFile) -> laravel::Result<String> {
    avatar.store("avatars").disk("public").await
}
```

<a id="errors"></a>

##### [§](#errors)Errors

Awaiting fails when the disk isn’t configured, the path is invalid, the upload can’t be read, or the disk can’t be written.

<a id="panics"></a>

##### [§](#panics)Panics

Awaiting panics outside an application context.

<a id="method.store_as"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#108)

#### `pub fn store_as( &self, directory: impl Into<String>, name: impl Into<String>, ) -> PendingStore<'_>`

Copy this upload into a directory of the default disk, under the name you give. To use another disk, call `.disk("s3")` before awaiting.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails as [`store`](#method.store "method laravel::http::UploadedFile::store") does.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics as [`store`](#method.store "method laravel::http::UploadedFile::store") does.

<a id="method.client_name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#119)

#### `pub fn client_name(&self) -> &str`

The file’s name on the user’s computer. It’s the part of the name the browser sent after the last `/` or `\`, so it’s never a path into another directory. The user still chooses the name, and it may be `..`, so never use it as a file name without changing it.

<a id="method.client_extension"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#125)

#### `pub fn client_extension(&self) -> Option<&str>`

The extension of the file’s name on the user’s computer, if it has one.

<a id="method.client_content_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#134)

#### `pub fn client_content_type(&self) -> Option<&str>`

The content type the browser sent, which the user controls. For the type detected from the file’s bytes, use [`content_type`](#method.content_type "method laravel::http::UploadedFile::content_type").

<a id="method.content_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#142)

#### `pub fn content_type(&self) -> Option<&str>`

The file’s content type, detected from its bytes, such as `image/png`. Returns `None` unless the bytes are in a recognized format, such as an image, audio, video, archive, or document. Plain text isn’t a recognized format.

<a id="method.extension"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#149)

#### `pub fn extension(&self) -> Option<&str>`

The extension for the file’s content, detected from its bytes, such as `png`, whatever name the user gave the file. Returns `None` when [`content_type`](#method.content_type "method laravel::http::UploadedFile::content_type") does.

<a id="method.size"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#155)

#### `pub fn size(&self) -> u64`

The file’s size, in bytes.

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#162)

#### `pub fn path(&self) -> &Path`

The temporary file’s path. Laravel deletes the file once the request and every clone are done with it.

<a id="method.bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#171)

#### `pub async fn bytes(&self) -> Result<Vec<u8>, Error>`

The file’s contents.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the file can’t be read.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-UploadedFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#52)

### `impl Clone for UploadedFile`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#52)

#### `fn clone(&self) -> UploadedFile`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-UploadedFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#222)

### `impl Debug for UploadedFile`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#223)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#202)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [UploadedFile](struct.UploadedFile.md)

Only [`Request::validate`](struct.Request.md#method.validate "method laravel::http::Request::validate") and the extractors that call it can decode a file, directly from an [`InputValue::File`](../validation/enum.InputValue.md#variant.File "variant laravel::validation::InputValue::File") node.

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#203)

#### `fn deserialize<D>( deserializer: D, ) -> Result<UploadedFile, <D as Deserializer<'de>>::Error>`

where D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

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

<a id="impl-From%3CUploadedFile%3E-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#214)

### `impl From<UploadedFile> for InputValue`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#215)

#### `fn from(file: UploadedFile) -> InputValue`

Converts to this type from the input type.

<a id="impl-Project-for-UploadedFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1219)

### `impl Project for UploadedFile`

<a id="method.project"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1220)

#### `fn project<'a>( &'a self, _: Option<&'a InputValue>, _: &str, _: &ProjectContext, ) -> Decoded<'a>`

<a id="associatedconstant.HAS_TRANSFORM"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1093)

#### `const HAS_TRANSFORM: bool = false`

<a id="method.transform"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1097)

#### `fn transform(&mut self)`
