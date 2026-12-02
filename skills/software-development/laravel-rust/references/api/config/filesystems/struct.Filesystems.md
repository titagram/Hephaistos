> Laravel Rust 0.1.4 · `laravel::config::filesystems::Filesystems` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/filesystems/struct.Filesystems.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#41)

[laravel](../../index.md)::[config](../index.md)::[filesystems](index.md)

# Struct Filesystems 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#41)

``` rust
pub struct Filesystems {
    pub default: String,
    pub disks: BTreeMap<String, DiskConfig>,
}
```

File storage: the default disk and the named disks.

| Field     | Variable          | Default                                                                         |
|-----------|-------------------|---------------------------------------------------------------------------------|
| `default` | `FILESYSTEM_DISK` | `local`                                                                         |
| `disks`   |                   | `local`, `public`, and `s3`, described below, plus each bucket on Laravel Cloud |

The `local` disk stores files in `storage/app/private` and serves them from `/storage/private/local` to signed URLs only. The `public` disk stores files in `storage/app/public` and serves them to anyone from `/storage`. [`S3Disk::from_env`](struct.S3Disk.md#method.from_env "associated function laravel::config::filesystems::S3Disk::from_env") reads the `s3` disk.

Laravel Cloud sets `LARAVEL_CLOUD_DISK_CONFIG` for an environment with attached Object Storage buckets. When that variable is set, each bucket becomes a [`LaravelCloudDisk`](struct.LaravelCloudDisk.md "struct laravel::config::filesystems::LaravelCloudDisk") under the disk name chosen in Laravel Cloud, replacing any disk with that name, and the bucket marked as the default disk becomes `default`.

Neither reading the configuration nor looking up a disk contacts S3 or Laravel Cloud.

``` rust
use laravel::config::filesystems::{Filesystems, LocalDisk};
use laravel::config::{self, Env};

#[config::section]
fn filesystems(env: &Env) -> Filesystems {
    let mut filesystems = Filesystems::from_env(env);

    filesystems.add_disk("invoices", LocalDisk::new("storage/app/invoices"));

    filesystems
}
```

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the disk that the [`laravel::storage`](../../storage/index.md) helpers use when you don’t name one.

<a id="structfield.disks"></a>

[§](#structfield.disks)`disks: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>DiskConfig</code>](enum.DiskConfig.md)`>`

The disks, keyed by name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Filesystems"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#67)

### `impl Filesystems`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#71)

#### `pub fn from_env(env: &Env) -> Filesystems`

Reads the section from the environment. The default disk comes from `FILESYSTEM_DISK`, [`S3Disk::from_env`](struct.S3Disk.md#method.from_env "associated function laravel::config::filesystems::S3Disk::from_env") reads the `s3` disk, and `LARAVEL_CLOUD_DISK_CONFIG` adds Laravel Cloud’s buckets.

<a id="method.add_disk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#93)

#### `pub fn add_disk( &mut self, name: impl Into<String>, disk: impl Into<DiskConfig>, ) -> &mut Filesystems`

Adds a named disk, replacing any disk with the same name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Filesystems"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#40)

### `impl Clone for Filesystems`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#40)

#### `fn clone(&self) -> Filesystems`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Filesystems"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#40)

### `impl Debug for Filesystems`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#40)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Filesystems"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#49)

### `impl Default for Filesystems`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#50)

#### `fn default() -> Filesystems`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
