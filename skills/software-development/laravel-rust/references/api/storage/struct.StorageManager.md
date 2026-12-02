> Laravel Rust 0.1.4 · `laravel::storage::StorageManager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.StorageManager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#42)

[laravel](../index.md)::[storage](index.md)

# Struct StorageManager 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#42)

``` rust
pub struct StorageManager { /* private fields */ }
```

The application’s disks, by name. Looking up a disk checks its configuration but opens no connection.

Resolve the manager with [`manager`](fn.manager.md "fn laravel::storage::manager") or inject it with `Inject<StorageManager>`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-StorageManager"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#54)

### `impl StorageManager`

<a id="method.new"></a>



#### `pub fn new(config: &Filesystems, base_path: &Path) -> StorageManager`

Creates a manager for the disks in `config`. A local disk’s relative root resolves against `base_path`.

<a id="method.disk"></a>



#### `pub fn disk(&self, name: &str) -> Result<Disk, Error>`

Returns the disk with this name. The first lookup creates the disk, and later lookups share it. A lookup never connects to a bucket or touches the disk’s root directory.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when no disk has the name, or when the disk’s configuration is invalid, such as an S3 disk without a bucket or without the `s3` feature. Also fails when a read-through disk reads through itself.

<a id="method.default_disk"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#107)

#### `pub fn default_disk(&self) -> Result<Disk, Error>`

Returns the default disk, which `config.filesystems.default` names.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when [`disk`](#method.disk "method laravel::storage::StorageManager::disk") fails for that name.

<a id="method.build"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#132)

#### `pub fn build(&self, config: impl Into<DiskConfig>) -> Result<Disk, Error>`

Creates a disk from `config` without naming it. A read-through configuration’s primary and fallback must name defined disks. The new disk has no mount, so a local disk built this way can’t generate URLs.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the configuration is invalid or names a disk that isn’t defined.

<a id="method.fake"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#195)

#### `pub fn fake(&self, name: &str) -> Result<FakeDisk, Error>`

Replaces a disk with an empty local disk in a temporary directory, for tests. The directory is deleted once the last handle to the fake is dropped.

Install fakes before the application resolves any disk, because existing handles to the real disk aren’t replaced. A fake of a local disk keeps the disk’s mount and visibility. A fake of a disk without a mount, such as an S3 disk, generates unsigned application URLs under the disk’s name.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when any disk has been resolved, when no disk has the name, or when the temporary directory can’t be created.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-StorageManager"></a>



### `impl Debug for StorageManager`

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
