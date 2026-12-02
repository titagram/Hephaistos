> Laravel Rust 0.1.4 · `laravel::storage::FakeDisk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.FakeDisk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#20)

[laravel](../index.md)::[storage](index.md)

# Struct FakeDisk 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#20)

``` rust
pub struct FakeDisk(/* private fields */);
```

A fake disk for tests, which [`storage::fake`](fn.fake.md "fn laravel::storage::fake") returns. It is a [`Disk`](struct.Disk.md "struct laravel::storage::Disk") in a temporary directory, with assertions about its files.

Every clone, and every handle that the application resolves, keeps the directory alive.

``` rust
let disk = laravel::storage::fake("public")?;

// Upload an avatar through the application...

disk.assert_exists("avatars/1.png").await;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-FakeDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#29)

### `impl FakeDisk`

<a id="method.assert_exists"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#35)

#### `pub async fn assert_exists(&self, path: &str)`

Asserts that a file exists.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the file is absent or the existence check fails.

<a id="method.assert_missing"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#48)

#### `pub async fn assert_missing(&self, path: &str)`

Asserts that a file is missing.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the file exists or the existence check fails.

<a id="method.assert_contents"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#61)

#### `pub async fn assert_contents(&self, path: &str, expected: impl AsRef<[u8]>)`

Asserts that a file’s contents are exactly `expected`. Reads up to 8 MiB.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the file can’t be read or its contents differ.

<a id="deref-methods-Disk"></a>

## Methods from [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html)\<Target = [Disk](struct.Disk.md)\>

<a id="deref-methods-Disk-1"></a>

<a id="method.read_stream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#138)

#### `pub fn read_stream( &self, path: &str, ) -> impl Future<Output = Result<ReadFile, Error>> + Send`

Opens a file for streaming, with no limit on its size. On a read-through disk, a file read from the fallback is copied to the primary before `read_stream` returns, as the disk’s promotion setting specifies.

<a id="errors"></a>

##### [§](#errors)Errors

Fails with [`NotFound`](struct.NotFound.md "struct laravel::storage::NotFound") when the file doesn’t exist, with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, or when the disk can’t be read. With [`Promotion::Required`](../config/filesystems/enum.Promotion.md#variant.Required "variant laravel::config::filesystems::Promotion::Required"), also fails when the copy to the primary fails.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

On a local disk, panics outside an application context.

<a id="method.write_stream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#213)

#### `pub fn write_stream<S, E>( &self, path: &str, stream: S, ) -> impl Future<Output = Result<(), Error>> + Send`

where S: [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html)\<Item = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[Bytes](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.Bytes.html), E\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Error](../struct.Error.md)\> + 'static,

Writes a stream to `path`, replacing any file there. A local disk replaces the file only after the whole stream is written. A read-through disk writes to its primary.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, with the stream’s error, or when the disk can’t be written.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

On a local disk, panics outside an application context.

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#232)

#### `pub fn put( &self, path: &str, contents: impl Contents, ) -> impl Future<Output = Result<(), Error>> + Send`

Writes `contents` to `path`, replacing any file there.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, or when the disk can’t be written.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

On a local disk, panics outside an application context.

<a id="method.put_file"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#260)

#### `pub fn put_file( &self, directory: &str, file: &UploadedFile, ) -> impl Future<Output = Result<String, Error>> + Send`

Stores an upload in `directory` under a random 40-character name, and returns its path. The name ends with the [extension](../http/struct.UploadedFile.md#method.extension "method laravel::http::UploadedFile::extension") of the upload’s content, when it has one. An empty `directory` stores the file at the disk’s root.

``` rust
let path = laravel::storage::disk("public")?.put_file("avatars", &avatar).await?;
```

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid directory, when the upload can’t be read, or when the disk can’t be written.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

On a local disk, panics outside an application context.

<a id="method.put_file_as"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#286)

#### `pub fn put_file_as( &self, directory: &str, file: &UploadedFile, name: &str, ) -> impl Future<Output = Result<String, Error>> + Send`

Stores an upload as `directory/name`, and returns its path.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid directory or name, when the upload can’t be read, or when the disk can’t be written.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

On a local disk, panics outside an application context.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#320)

#### `pub fn get( &self, path: &str, ) -> impl Future<Output = Result<Bytes, Error>> + Send`

Reads a file of up to 8 MiB into memory. For larger files, use [`get_with_limit`](struct.Disk.md#method.get_with_limit "method laravel::storage::Disk::get_with_limit") or [`read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream").

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails with [`NotFound`](struct.NotFound.md "struct laravel::storage::NotFound") when the file doesn’t exist, with [`TooLarge`](struct.TooLarge.md "struct laravel::storage::TooLarge") when it’s over 8 MiB, or when [`read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream") fails.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

On a local disk, panics outside an application context.

<a id="method.get_with_limit"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#337)

#### `pub fn get_with_limit( &self, path: &str, limit: u64, ) -> impl Future<Output = Result<Bytes, Error>> + Send`

Reads a file of up to `limit` bytes into memory. The limit also applies to the bytes actually read, so a file that grows during the read can’t exceed it.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails with [`NotFound`](struct.NotFound.md "struct laravel::storage::NotFound") when the file doesn’t exist, with [`TooLarge`](struct.TooLarge.md "struct laravel::storage::TooLarge") when it’s over `limit`, or when [`read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream") fails.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

On a local disk, panics outside an application context.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#365)

#### `pub fn json<T>( &self, path: &str, ) -> impl Future<Output = Result<T, Error>> + Send`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

Reads a JSON file of up to 8 MiB as a `T`.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails when [`get`](struct.Disk.md#method.get "method laravel::storage::Disk::get") fails, or when the file isn’t JSON that matches `T`.

<a id="panics-10"></a>

##### [§](#panics-10)Panics

On a local disk, panics outside an application context.

<a id="method.metadata"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#382)

#### `pub fn metadata( &self, path: &str, ) -> impl Future<Output = Result<Metadata, Error>> + Send`

Returns a file’s size, MIME type, and modification time. A read-through disk reads them from the primary when the primary has the file, and otherwise from the fallback, without copying the file.

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Fails with [`NotFound`](struct.NotFound.md "struct laravel::storage::NotFound") when the file doesn’t exist, with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, or when the disk can’t be read.

<a id="panics-11"></a>

##### [§](#panics-11)Panics

On a local disk, panics outside an application context.

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#412)

#### `pub fn exists( &self, path: &str, ) -> impl Future<Output = Result<bool, Error>> + Send`

Whether a file exists. A read-through disk checks its primary, then its fallback.

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, or when the disk can’t be read. A disk that can’t be read is an error, not a missing file.

<a id="panics-12"></a>

##### [§](#panics-12)Panics

On a local disk, panics outside an application context.

<a id="method.missing"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#432)

#### `pub fn missing( &self, path: &str, ) -> impl Future<Output = Result<bool, Error>> + Send`

Whether a file is missing. See [`exists`](struct.Disk.md#method.exists "method laravel::storage::Disk::exists").

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Fails when [`exists`](struct.Disk.md#method.exists "method laravel::storage::Disk::exists") fails.

<a id="panics-13"></a>

##### [§](#panics-13)Panics

On a local disk, panics outside an application context.

<a id="method.size"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#445)

#### `pub fn size( &self, path: &str, ) -> impl Future<Output = Result<u64, Error>> + Send`

Returns a file’s size in bytes, from [`metadata`](struct.Disk.md#method.metadata "method laravel::storage::Disk::metadata").

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Fails when [`metadata`](struct.Disk.md#method.metadata "method laravel::storage::Disk::metadata") fails.

<a id="panics-14"></a>

##### [§](#panics-14)Panics

On a local disk, panics outside an application context.

<a id="method.last_modified"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#459)

#### `pub fn last_modified( &self, path: &str, ) -> impl Future<Output = Result<Option<SystemTime>, Error>> + Send`

Returns a file’s modification time, or `None` when the disk doesn’t report it, from [`metadata`](struct.Disk.md#method.metadata "method laravel::storage::Disk::metadata").

<a id="errors-12"></a>

##### [§](#errors-12)Errors

Fails when [`metadata`](struct.Disk.md#method.metadata "method laravel::storage::Disk::metadata") fails.

<a id="panics-15"></a>

##### [§](#panics-15)Panics

On a local disk, panics outside an application context.

<a id="method.mime_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#473)

#### `pub fn mime_type( &self, path: &str, ) -> impl Future<Output = Result<Option<String>, Error>> + Send`

Returns a file’s MIME type, or `None` when the disk doesn’t know it, from [`metadata`](struct.Disk.md#method.metadata "method laravel::storage::Disk::metadata").

<a id="errors-13"></a>

##### [§](#errors-13)Errors

Fails when [`metadata`](struct.Disk.md#method.metadata "method laravel::storage::Disk::metadata") fails.

<a id="panics-16"></a>

##### [§](#panics-16)Panics

On a local disk, panics outside an application context.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#489)

#### `pub fn delete( &self, path: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Deletes a file. Deleting a missing file succeeds. A read-through disk deletes the file from its fallback, then from its primary.

<a id="errors-14"></a>

##### [§](#errors-14)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, or when the disk can’t be written.

<a id="panics-17"></a>

##### [§](#panics-17)Panics

On a local disk, panics outside an application context.

<a id="method.copy"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#521)

#### `pub fn copy( &self, path: &str, destination: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Copies a file to `destination` on this disk, replacing any file there.

<a id="errors-15"></a>

##### [§](#errors-15)Errors

Fails with [`NotFound`](struct.NotFound.md "struct laravel::storage::NotFound") when the file doesn’t exist, with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path or a copy onto itself, or when the disk can’t be read or written.

<a id="panics-18"></a>

##### [§](#panics-18)Panics

On a local disk, panics outside an application context.

<a id="method.move_to"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#546)

#### `pub fn move_to( &self, path: &str, destination: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Moves a file to `destination` on this disk, replacing any file there. A local disk renames the file. Other disks copy the file and then delete the original.

<a id="errors-16"></a>

##### [§](#errors-16)Errors

Fails when [`copy`](struct.Disk.md#method.copy "method laravel::storage::Disk::copy") fails, or when the original can’t be deleted. A failed deletion leaves both files in place.

<a id="panics-19"></a>

##### [§](#panics-19)Panics

On a local disk, panics outside an application context.

<a id="method.copy_to_disk"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#591)

#### `pub fn copy_to_disk( &self, destination: &Disk, path: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Copies a file to the same path on another disk, such as another S3 bucket. Use [`copy_to_disk_as`](struct.Disk.md#method.copy_to_disk_as "method laravel::storage::Disk::copy_to_disk_as") to store the file at a different path.

``` rust
use laravel::storage;

let local = storage::disk("local")?;
local.copy_to_disk(&storage::disk("s3")?, "reports/monthly.csv").await?;
```

<a id="errors-17"></a>

##### [§](#errors-17)Errors

Fails when [`copy_to_disk_as`](struct.Disk.md#method.copy_to_disk_as "method laravel::storage::Disk::copy_to_disk_as") fails.

<a id="panics-20"></a>

##### [§](#panics-20)Panics

On a local disk, panics outside an application context.

<a id="method.copy_to_disk_as"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#607)

#### `pub fn copy_to_disk_as( &self, destination: &Disk, path: &str, destination_path: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Copies a file to `destination_path` on another disk. Between S3 disks, S3 copies the object itself when it can. Other transfers stream the bytes from one disk to the other.

<a id="errors-18"></a>

##### [§](#errors-18)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, or for a transfer onto the file itself, which includes S3 disks with the same bucket name and key, even on other endpoints. Also fails when the file can’t be read or written.

<a id="panics-21"></a>

##### [§](#panics-21)Panics

On a local disk, panics outside an application context.

<a id="method.move_to_disk"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#627)

#### `pub fn move_to_disk( &self, destination: &Disk, path: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Moves a file to the same path on another disk, then deletes the original. Use [`move_to_disk_as`](struct.Disk.md#method.move_to_disk_as "method laravel::storage::Disk::move_to_disk_as") to store the file at a different path. Another process may see the file on both disks before the original is deleted.

<a id="errors-19"></a>

##### [§](#errors-19)Errors

Fails when [`move_to_disk_as`](struct.Disk.md#method.move_to_disk_as "method laravel::storage::Disk::move_to_disk_as") fails.

<a id="panics-22"></a>

##### [§](#panics-22)Panics

On a local disk, panics outside an application context.

<a id="method.move_to_disk_as"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#644)

#### `pub fn move_to_disk_as( &self, destination: &Disk, path: &str, destination_path: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Moves a file to `destination_path` on another disk, then deletes the original. A move within one local root renames the file. Between S3 disks, S3 copies the object itself when it can. Other transfers stream the bytes. Another process may see the file on both disks before the original is deleted.

<a id="errors-20"></a>

##### [§](#errors-20)Errors

Fails when [`copy_to_disk_as`](struct.Disk.md#method.copy_to_disk_as "method laravel::storage::Disk::copy_to_disk_as") fails, or when the original can’t be deleted.

<a id="panics-23"></a>

##### [§](#panics-23)Panics

On a local disk, panics outside an application context.

<a id="method.files"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#697)

#### `pub fn files( &self, path: &str, ) -> Pin<Box<dyn Stream<Item = Result<String, Error>> + Send>>`

Lists the files directly in the directory at `path`, relative to the disk’s root. An empty `path` lists the root. A read-through disk lists its primary. For an invalid path, the stream yields an error.

<a id="method.all_files"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#704)

#### `pub fn all_files( &self, path: &str, ) -> Pin<Box<dyn Stream<Item = Result<String, Error>> + Send>>`

Lists the files in the directory at `path` and its subdirectories, relative to the disk’s root. An empty `path` lists the root. A read-through disk lists its primary. For an invalid path, the stream yields an error.

<a id="method.directories"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#711)

#### `pub fn directories( &self, path: &str, ) -> Pin<Box<dyn Stream<Item = Result<String, Error>> + Send>>`

Lists the directories directly in the directory at `path`, relative to the disk’s root. An empty `path` lists the root. A read-through disk lists its primary. For an invalid path, the stream yields an error.

<a id="method.all_directories"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#718)

#### `pub fn all_directories( &self, path: &str, ) -> Pin<Box<dyn Stream<Item = Result<String, Error>> + Send>>`

Lists the directories in the directory at `path` and its subdirectories, relative to the disk’s root. An empty `path` lists the root. A read-through disk lists its primary. For an invalid path, the stream yields an error.

<a id="method.make_directory"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#743)

#### `pub fn make_directory( &self, path: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Creates a directory and any missing parent directories. Succeeds when the directory already exists. A read-through disk creates the directory on its primary. S3 has no directories, only shared path prefixes, so an S3 disk writes an empty object named after the directory with a trailing `/`.

<a id="errors-21"></a>

##### [§](#errors-21)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, or when the disk can’t be written.

<a id="panics-24"></a>

##### [§](#panics-24)Panics

On a local disk, panics outside an application context.

<a id="method.directory_exists"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#760)

#### `pub fn directory_exists( &self, path: &str, ) -> impl Future<Output = Result<bool, Error>> + Send`

Whether a directory exists. A read-through disk checks its primary, then its fallback.

<a id="errors-22"></a>

##### [§](#errors-22)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, or when the disk can’t be read.

<a id="panics-25"></a>

##### [§](#panics-25)Panics

On a local disk, panics outside an application context.

<a id="method.delete_directory"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#783)

#### `pub fn delete_directory( &self, path: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Deletes a directory and everything in it. A read-through disk deletes the directory from its fallback, then from its primary.

<a id="errors-23"></a>

##### [§](#errors-23)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path, including the disk’s root, or when the disk can’t be written.

<a id="panics-26"></a>

##### [§](#panics-26)Panics

On a local disk, panics outside an application context.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#186)

#### `pub fn url( &self, path: &str, ) -> impl Future<Output = Result<String, Error>> + Send`

Returns a public URL for a file. A public local disk’s URL is under its mount, and an S3 disk’s URL is under its public URL or bucket URL. A Laravel Cloud disk’s URL is under its bucket’s public URL. A read-through disk uses whichever disk has the file, without copying it.

``` rust
let url = laravel::storage::disk("public")?.url("avatars/1.png").await?;
```

<a id="errors-24"></a>

##### [§](#errors-24)Errors

Fails when the disk has no public URL, such as a local disk that isn’t public, has no mount, or came from [`storage::build`](fn.build.md "fn laravel::storage::build"). Also fails when the path is invalid, or when a read-through disk can’t check its primary.

<a id="panics-27"></a>

##### [§](#panics-27)Panics

On a local disk, panics outside an application context.

<a id="method.temporary_url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#220)

#### `pub fn temporary_url( &self, path: &str, expiration: impl Into<Moment>, ) -> impl Future<Output = Result<String, Error>> + Send`

Returns a URL that downloads a file until `expiration`, which is a time or a span from now, such as `5.minutes()`. A local disk needs a mount, and the application signs the URL with its key. An S3 or Laravel Cloud disk returns a presigned URL to its bucket, which lasts at most seven days on Laravel Cloud.

<a id="errors-25"></a>

##### [§](#errors-25)Errors

Fails when the path is invalid, when a local disk has no mount, or when the URL can’t be signed.

<a id="panics-28"></a>

##### [§](#panics-28)Panics

On a local disk, panics outside an application context.

<a id="method.temporary_upload_url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#247)

#### `pub fn temporary_upload_url( &self, path: &str, expiration: impl Into<Moment>, ) -> impl Future<Output = Result<SignedRequest, Error>> + Send`

Returns a signed request that uploads a file to `path` until `expiration`, which is a time or a span from now. Send the request’s URL, method, and headers from the client unchanged. A read-through disk uploads to its primary.

<a id="errors-26"></a>

##### [§](#errors-26)Errors

Fails when the path is invalid, when a local disk has no mount, or when the request can’t be signed.

<a id="panics-29"></a>

##### [§](#panics-29)Panics

On a local disk, panics outside an application context.

<a id="method.download"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#269)

#### `pub fn download(&self, path: &str) -> Result<FileResponse, Error>`

Returns a response that sends a file as a download, named after the last segment of its path. The response reads the file after the handler returns, as [`FileResponse`](struct.FileResponse.md "struct laravel::storage::FileResponse") describes.

<a id="errors-27"></a>

##### [§](#errors-27)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path. A file that can’t be read fails the response instead.

<a id="method.response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#283)

#### `pub fn response(&self, path: &str) -> Result<FileResponse, Error>`

Returns a response that shows a file in the browser rather than downloading it. Otherwise, it works like [`download`](struct.Disk.md#method.download "method laravel::storage::Disk::download").

<a id="errors-28"></a>

##### [§](#errors-28)Errors

Fails with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath") for an invalid path. A file that can’t be read fails the response instead.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FakeDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#19)

### `impl Clone for FakeDisk`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#19)

#### `fn clone(&self) -> FakeDisk`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FakeDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#19)

### `impl Debug for FakeDisk`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#19)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-FakeDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#22)

### `impl Deref for FakeDisk`

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#23)

#### `type Target = Disk`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/testing.rs#24)

#### `fn deref(&self) -> &Disk`

Dereferences the value.
