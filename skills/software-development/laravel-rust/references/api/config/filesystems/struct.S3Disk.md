> Laravel Rust 0.1.4 · `laravel::config::filesystems::S3Disk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/filesystems/struct.S3Disk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#198)

[laravel](../../index.md)::[config](../index.md)::[filesystems](index.md)

# Struct S3Disk 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#198)

``` rust
pub struct S3Disk {
    pub bucket: String,
    pub region: String,
    pub endpoint: Option<String>,
    pub path_style: bool,
    pub credentials: Option<S3Credentials>,
    pub public_url: Option<String>,
}
```

A disk that stores files in an S3-compatible bucket.

The disk’s requests send no ACL, so the bucket’s policy decides who may download its files.

``` rust
use laravel::config::filesystems::S3Disk;

let documents = S3Disk::new("acme-documents", "eu-west-1")
    .public_url("https://documents.example.com");
```

<a id="fields"></a>

## Fields

<a id="structfield.bucket"></a>

[§](#structfield.bucket)`bucket: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The bucket’s name, read from `AWS_BUCKET`. Looking up the disk fails when the name is empty.

<a id="structfield.region"></a>

[§](#structfield.region)`region: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The region that requests are signed for, read from `AWS_DEFAULT_REGION`.

<a id="structfield.endpoint"></a>

[§](#structfield.endpoint)`endpoint: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The endpoint of an S3-compatible service other than AWS, read from `AWS_ENDPOINT`.

<a id="structfield.path_style"></a>

[§](#structfield.path_style)`path_style: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether URLs put the bucket in the path instead of the host, read from `AWS_USE_PATH_STYLE_ENDPOINT`. Some S3-compatible services need path-style URLs.

<a id="structfield.credentials"></a>

[§](#structfield.credentials)`credentials: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>S3Credentials</code>](struct.S3Credentials.md)`>`

The credentials to sign requests with, or `None` for the AWS SDK’s default credential chain.

<a id="structfield.public_url"></a>

[§](#structfield.public_url)`public_url: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The base of the disk’s public URLs, such as a CDN’s URL, read from `AWS_URL`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-S3Disk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#215)

### `impl S3Disk`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#223)

#### `pub fn from_env(env: &Env) -> S3Disk`

Reads the disk from the environment. Unless both an access key ID and a secret access key are set, the disk uses the AWS SDK’s default credential chain.

`from_env` reads `AWS_BUCKET`, `AWS_DEFAULT_REGION`, `AWS_ENDPOINT`, `AWS_URL`, `AWS_USE_PATH_STYLE_ENDPOINT`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN`. The region defaults to `us-east-1`. Looking up the disk fails when the bucket name is empty.

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#243)

#### `pub fn new(bucket: impl Into<String>, region: impl Into<String>) -> S3Disk`

Returns a disk for the given bucket and region, without reading the environment.

<a id="method.endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#255)

#### `pub fn endpoint(self, endpoint: impl Into<String>) -> S3Disk`

Sends requests to another S3-compatible endpoint, such as Cloudflare R2 or MinIO.

<a id="method.path_style"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#262)

#### `pub fn path_style(self) -> S3Disk`

Puts the bucket name in the URL path instead of the host, as MinIO and some other S3-compatible services require.

<a id="method.credentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#269)

#### `pub fn credentials( self, access_key: impl Into<String>, secret_key: impl Into<String>, ) -> S3Disk`

Signs requests with the given access key instead of the AWS SDK’s default credential chain.

<a id="method.public_url"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#279)

#### `pub fn public_url(self, url: impl Into<String>) -> S3Disk`

Sets the base URL for public file URLs, such as a CDN domain.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-S3Disk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#196)

### `impl Clone for S3Disk`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#196)

#### `fn clone(&self) -> S3Disk`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-S3Disk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#196)

### `impl Debug for S3Disk`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#196)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CS3Disk%3E-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#437)

### `impl From<S3Disk> for DiskConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#438)

#### `fn from(value: S3Disk) -> DiskConfig`

Converts to this type from the input type.
