> Laravel Rust 0.1.4 · `laravel::config::filesystems::LaravelCloudDisk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/filesystems/struct.LaravelCloudDisk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#310)

[laravel](../../index.md)::[config](../index.md)::[filesystems](index.md)

# Struct LaravelCloudDisk 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#310)

``` rust
pub struct LaravelCloudDisk {
    pub bucket: String,
    pub endpoint: String,
    pub region: String,
    pub credentials: S3Credentials,
    pub public_url: Option<String>,
}
```

A disk that stores files in a Laravel Cloud Object Storage bucket.

On Laravel Cloud, [`Filesystems::from_env`](struct.Filesystems.md#method.from_env "associated function laravel::config::filesystems::Filesystems::from_env") adds a disk for each bucket attached to the environment, so applications rarely build one. To reach a bucket from elsewhere, such as your own machine, copy the bucket’s name, endpoint, and access key from the Laravel Cloud dashboard. A public bucket’s files are served from the public URL that Laravel Cloud shows for it, and a private bucket’s files only through temporary URLs.

The disk talks to the bucket’s S3-compatible API directly, without the AWS SDK, so it needs no Cargo feature. Its requests use path-style URLs and send no ACL, because buckets set the visibility of all of their files.

``` rust
use laravel::config::filesystems::LaravelCloudDisk;

let avatars = LaravelCloudDisk::new(
    "avatars",
    "https://0123456789abcdef.r2.cloudflarestorage.com",
    "access-key-id",
    "access-key-secret",
)
.public_url("https://avatars.laravel.cloud");
```

<a id="fields"></a>

## Fields

<a id="structfield.bucket"></a>

[§](#structfield.bucket)`bucket: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The bucket’s name.

<a id="structfield.endpoint"></a>

[§](#structfield.endpoint)`endpoint: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The bucket’s S3-compatible endpoint, without the bucket’s name.

<a id="structfield.region"></a>

[§](#structfield.region)`region: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The region that requests are signed for, which is `auto` unless Laravel Cloud says otherwise.

<a id="structfield.credentials"></a>

[§](#structfield.credentials)`credentials: `[<code>S3Credentials</code>](struct.S3Credentials.md)

The access key that signs the disk’s requests.

<a id="structfield.public_url"></a>

[§](#structfield.public_url)`public_url: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The base of the disk’s public URLs, or `None` for a private bucket.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-LaravelCloudDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#324)

### `impl LaravelCloudDisk`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#326)

#### `pub fn new( bucket: impl Into<String>, endpoint: impl Into<String>, access_key: impl Into<String>, secret_key: impl Into<String>, ) -> LaravelCloudDisk`

Returns a disk for a private bucket, signed with the given access key.

<a id="method.public_url"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#346)

#### `pub fn public_url(self, url: impl Into<String>) -> LaravelCloudDisk`

Sets the base URL of a public bucket’s files.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-LaravelCloudDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#308)

### `impl Clone for LaravelCloudDisk`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#308)

#### `fn clone(&self) -> LaravelCloudDisk`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-LaravelCloudDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#308)

### `impl Debug for LaravelCloudDisk`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#308)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CLaravelCloudDisk%3E-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#442)

### `impl From<LaravelCloudDisk> for DiskConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#443)

#### `fn from(value: LaravelCloudDisk) -> DiskConfig`

Converts to this type from the input type.
