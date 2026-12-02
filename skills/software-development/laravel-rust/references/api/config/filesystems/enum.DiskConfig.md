> Laravel Rust 0.1.4 · `laravel::config::filesystems::DiskConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/filesystems/enum.DiskConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#102)

[laravel](../../index.md)::[config](../index.md)::[filesystems](index.md)

# Enum DiskConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#102)

``` rust
pub enum DiskConfig {
    Local(LocalDisk),
    S3(S3Disk),
    LaravelCloud(LaravelCloudDisk),
    ReadThrough(ReadThroughDisk),
}
```

Where a named disk stores its files.

<a id="variants"></a>

## Variants

<a id="variant.Local"></a>

### Local([LocalDisk](struct.LocalDisk.md))

Stores files in a directory on the server. Paths can’t reach outside the disk’s root.

<a id="variant.S3"></a>

### S3([S3Disk](struct.S3Disk.md))

Stores files in an S3-compatible bucket. Needs the `s3` feature.

<a id="variant.LaravelCloud"></a>

### LaravelCloud([LaravelCloudDisk](struct.LaravelCloudDisk.md))

Stores files in a Laravel Cloud Object Storage bucket.

<a id="variant.ReadThrough"></a>

### ReadThrough([ReadThroughDisk](struct.ReadThroughDisk.md))

Stores files on a primary disk, and reads from a fallback disk for files that the primary doesn’t have.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#101)

### `impl Clone for DiskConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#101)

#### `fn clone(&self) -> DiskConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#101)

### `impl Debug for DiskConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#101)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CLaravelCloudDisk%3E-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#442)

### `impl From<LaravelCloudDisk> for DiskConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#443)

#### `fn from(value: LaravelCloudDisk) -> DiskConfig`

Converts to this type from the input type.

<a id="impl-From%3CLocalDisk%3E-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#432)

### `impl From<LocalDisk> for DiskConfig`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#433)

#### `fn from(value: LocalDisk) -> DiskConfig`

Converts to this type from the input type.

<a id="impl-From%3CReadThroughDisk%3E-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#447)

### `impl From<ReadThroughDisk> for DiskConfig`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#448)

#### `fn from(value: ReadThroughDisk) -> DiskConfig`

Converts to this type from the input type.

<a id="impl-From%3CS3Disk%3E-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#437)

### `impl From<S3Disk> for DiskConfig`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#438)

#### `fn from(value: S3Disk) -> DiskConfig`

Converts to this type from the input type.
