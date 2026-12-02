> Laravel Rust 0.1.4 · `laravel::storage` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/storage.rs#1)

[laravel](../index.md)

# Module storage 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/storage.rs#1)

Keep the files your application stores, such as uploads and generated reports, on your server or in S3-compatible storage.

Files live on named disks from `config.filesystems`. The functions in this module use the default disk, which `FILESYSTEM_DISK` names, and [`disk`](fn.disk.md "fn laravel::storage::disk") picks another disk by name. A [`Disk`](struct.Disk.md "struct laravel::storage::Disk") reads and writes files, streams them to other disks, and serves them as [downloads](struct.Disk.md#method.download "method laravel::storage::Disk::download") or through [URLs](struct.Disk.md#method.url "method laravel::storage::Disk::url"). To learn how to configure disks, store uploads, and test file storage, check out the [file storage guide](../../manual/filesystem.md).

``` rust
use laravel::storage;

let invoices = storage::disk("local")?;
invoices.put("invoices/paid.txt", "Paid").await?;
assert_eq!(invoices.get("invoices/paid.txt").await?, "Paid");
```

Paths are relative to a disk’s root. Absolute paths, `..` segments, and backslashes fail with [`InvalidPath`](struct.InvalidPath.md "struct laravel::storage::InvalidPath"), and local operations can’t follow symbolic links outside the root. The `.laravel-storage-` file name prefix is reserved for the temporary files that writes use.

A local write replaces its file only after every byte is written. On Unix, it creates files with mode `0644` on public disks and `0600` on others. Once a local operation starts, cancelling its caller doesn’t stop it, so a directory deletion can finish after the caller stops waiting. S3 and Laravel Cloud writes upload large files in 8 MiB parts, at most 10,000 of them, which limits a streamed upload to about 78 GiB. A failed upload is aborted, but a crashed process can leave an unfinished upload in the bucket, which a bucket lifecycle rule can remove.

Moving a file within a local disk renames it and keeps its metadata. Other transfers copy the bytes and may not keep all of the metadata. A local disk from [`build`](fn.build.md "fn laravel::storage::build") isn’t mounted, so it can’t generate file URLs, but a handler can still return its [download responses](struct.Disk.md#method.download "method laravel::storage::Disk::download"). An S3 disk from [`build`](fn.build.md "fn laravel::storage::build") generates public and temporary URLs as usual.

<a id="read-through-disks"></a>

## [§](#read-through-disks)Read-through disks

A [read-through disk](../config/filesystems/struct.ReadThroughDisk.md "struct laravel::config::filesystems::ReadThroughDisk") reads from its primary disk, then from its fallback when the primary has no file. If the primary has the file but can’t read it, the read fails rather than trying the fallback. Other operations use these disks:

| Operation                        | Disk                                                                  |
|----------------------------------|-----------------------------------------------------------------------|
| Write                            | Primary                                                               |
| List or create a directory       | Primary only                                                          |
| Existence or metadata            | Primary, then fallback, without copying                               |
| Public or temporary download URL | Primary if the file exists there, otherwise fallback, without copying |
| Temporary upload URL             | Primary                                                               |
| Delete a file or directory       | Fallback first, then primary                                          |

If an operation fails after changing one disk, the change stays. `copy` writes to the primary without promoting the original path. If the primary has the file, `move_to` moves it. Otherwise, `move_to` copies the fallback’s file to the new path on the primary and deletes the original from the fallback. Transfers to another disk read through the source, promotion included. A range request reads and discards the bytes before the range, and with promotion, copies the whole file to the primary.

<a id="urls-and-responses"></a>

## [§](#urls-and-responses)URLs and responses

A temporary download URL can’t upload a file, and an upload URL can’t download one. Local uploads through a temporary URL stream to disk under the global [`LimitUploads`](../http/middleware/struct.LimitUploads.md "struct laravel::http::middleware::LimitUploads") limit, whatever their content type, and replace the destination only after the write succeeds. An S3 temporary URL sends the browser to the S3 endpoint, which the browser must be able to reach. Changing its hostname, such as to a CDN’s, breaks its signature.

[`download`](struct.Disk.md#method.download "method laravel::storage::Disk::download") and [`response`](struct.Disk.md#method.response "method laravel::storage::Disk::response") support `HEAD` requests and a single byte range. On S3, a request whose object changes between the size check and the read fails rather than sending bytes with wrong range headers.

A [fake](fn.fake.md "fn laravel::storage::fake") disk without a mount, such as a faked S3 disk, still generates URLs. `url` returns an application URL under the disk’s name, such as `https://example.com/s3/avatar.png`, and temporary URLs add `expires` and `operation` parameters without a signature. The application doesn’t serve these URLs.

<a id="structs"></a>

## Structs

[Bytes](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.Bytes.html)  
The contents of a file, as [`get`](fn.get.md "fn laravel::storage::get") and [`Disk::get`](struct.Disk.md#method.get "method laravel::storage::Disk::get") return them. `Bytes` is a cheaply cloned, reference-counted byte buffer that dereferences to `[u8]`. A cheaply cloneable and sliceable chunk of contiguous memory.

[Disk](struct.Disk.md)  
A named place to keep files: a local directory, an S3 or Laravel Cloud bucket, or a read-through pair of disks.

[FakeDisk](struct.FakeDisk.md)  
A fake disk for tests, which [`storage::fake`](fn.fake.md "fn laravel::storage::fake") returns. It is a [`Disk`](struct.Disk.md "struct laravel::storage::Disk") in a temporary directory, with assertions about its files.

[FileResponse](struct.FileResponse.md)  
A response that sends a file from a disk, which [`Disk::download`](struct.Disk.md#method.download "method laravel::storage::Disk::download") and [`Disk::response`](struct.Disk.md#method.response "method laravel::storage::Disk::response") return.

[InvalidPath](struct.InvalidPath.md)  
The error for a path that can’t name a file on a disk, such as a path with a `..` segment. When a handler returns it, it is reported as a server error. Match it with `error.is::<InvalidPath>()`.

[Metadata](struct.Metadata.md)  
A file’s size, MIME type, and modification time.

[NotFound](struct.NotFound.md)  
The error for a file that doesn’t exist on its disk. When a handler returns it, it is reported as a server error, because a file that the application expects is usually one it stored itself.

[ReadFile](struct.ReadFile.md)  
An open file, which [`Disk::read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream") returns. Its metadata describes the same file that the stream reads, even when another writer replaces the file while it is being read.

[SignedRequest](struct.SignedRequest.md)  
A temporary upload URL that [`Disk::temporary_upload_url`](struct.Disk.md#method.temporary_upload_url "method laravel::storage::Disk::temporary_upload_url") returns, along with the method and headers that the client must send with it unchanged.

[StorageManager](struct.StorageManager.md)  
The application’s disks, by name. Looking up a disk checks its configuration but opens no connection.

[TooLarge](struct.TooLarge.md)  
The error for a file larger than the limit of a read into memory, such as the 8 MiB limit of [`Disk::get`](struct.Disk.md#method.get "method laravel::storage::Disk::get"). Match it with `error.is::<TooLarge>()`, and read larger files with [`Disk::read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream").

<a id="traits"></a>

## Traits

[Contents](trait.Contents.md)  
What [`Disk::put`](struct.Disk.md#method.put "method laravel::storage::Disk::put") writes. Owned bytes or text are taken without copying, and a borrowed `&str`, `&String`, `&[u8]`, or `&Vec<u8>` is copied.

<a id="functions"></a>

## Functions

[all_directories](fn.all_directories.md)  
The directories in a directory and its subdirectories on the default disk. See [`Disk::all_directories`](struct.Disk.md#method.all_directories "method laravel::storage::Disk::all_directories").

[all_files](fn.all_files.md)  
The files in a directory and its subdirectories on the default disk. See [`Disk::all_files`](struct.Disk.md#method.all_files "method laravel::storage::Disk::all_files").

[build](fn.build.md)  
Creates a disk from `config` without naming it, as [`StorageManager::build`](struct.StorageManager.md#method.build "method laravel::storage::StorageManager::build") does.

[copy](fn.copy.md)  
Copies a file to `destination` on the default disk. See [`Disk::copy`](struct.Disk.md#method.copy "method laravel::storage::Disk::copy").

[default_disk](fn.default_disk.md)  
Returns the default disk, from the application context, as [`StorageManager::default_disk`](struct.StorageManager.md#method.default_disk "method laravel::storage::StorageManager::default_disk") does.

[delete](fn.delete.md)  
Deletes a file from the default disk. See [`Disk::delete`](struct.Disk.md#method.delete "method laravel::storage::Disk::delete").

[delete_directory](fn.delete_directory.md)  
Deletes a directory and everything in it from the default disk. See [`Disk::delete_directory`](struct.Disk.md#method.delete_directory "method laravel::storage::Disk::delete_directory").

[directories](fn.directories.md)  
The directories directly in a directory on the default disk. See [`Disk::directories`](struct.Disk.md#method.directories "method laravel::storage::Disk::directories").

[directory_exists](fn.directory_exists.md)  
Whether a directory exists on the default disk. See [`Disk::directory_exists`](struct.Disk.md#method.directory_exists "method laravel::storage::Disk::directory_exists").

[disk](fn.disk.md)  
Returns the disk with this name, from the application context, as [`StorageManager::disk`](struct.StorageManager.md#method.disk "method laravel::storage::StorageManager::disk") does.

[download](fn.download.md)  
Returns a response that sends a file on the default disk as a download. See [`Disk::download`](struct.Disk.md#method.download "method laravel::storage::Disk::download").

[exists](fn.exists.md)  
Whether a file exists on the default disk. See [`Disk::exists`](struct.Disk.md#method.exists "method laravel::storage::Disk::exists").

[fake](fn.fake.md)  
Replaces a disk with a [`FakeDisk`](struct.FakeDisk.md "struct laravel::storage::FakeDisk") for this application. Call it before the application resolves any disk. [`StorageManager::fake`](struct.StorageManager.md#method.fake "method laravel::storage::StorageManager::fake") describes the fake.

[files](fn.files.md)  
The files directly in a directory on the default disk. See [`Disk::files`](struct.Disk.md#method.files "method laravel::storage::Disk::files").

[get](fn.get.md)  
Reads a file of up to 8 MiB from the default disk. See [`Disk::get`](struct.Disk.md#method.get "method laravel::storage::Disk::get").

[get_with_limit](fn.get_with_limit.md)  
Reads a file of up to `limit` bytes from the default disk. See [`Disk::get_with_limit`](struct.Disk.md#method.get_with_limit "method laravel::storage::Disk::get_with_limit").

[json](fn.json.md)  
Reads a JSON file of up to 8 MiB on the default disk as a `T`. See [`Disk::json`](struct.Disk.md#method.json "method laravel::storage::Disk::json").

[last_modified](fn.last_modified.md)  
When a file on the default disk was last modified. See [`Disk::last_modified`](struct.Disk.md#method.last_modified "method laravel::storage::Disk::last_modified").

[make_directory](fn.make_directory.md)  
Creates a directory on the default disk. See [`Disk::make_directory`](struct.Disk.md#method.make_directory "method laravel::storage::Disk::make_directory").

[manager](fn.manager.md)  
Resolves the application’s storage manager from the application context.

[metadata](fn.metadata.md)  
A file’s size, MIME type, and modification time on the default disk. See [`Disk::metadata`](struct.Disk.md#method.metadata "method laravel::storage::Disk::metadata").

[mime_type](fn.mime_type.md)  
A file’s MIME type on the default disk. See [`Disk::mime_type`](struct.Disk.md#method.mime_type "method laravel::storage::Disk::mime_type").

[missing](fn.missing.md)  
Whether a file is missing from the default disk. See [`Disk::missing`](struct.Disk.md#method.missing "method laravel::storage::Disk::missing").

[move_to](fn.move_to.md)  
Moves a file to `destination` on the default disk. See [`Disk::move_to`](struct.Disk.md#method.move_to "method laravel::storage::Disk::move_to").

[put](fn.put.md)  
Writes `contents` to `path` on the default disk, replacing any file there. See [`Disk::put`](struct.Disk.md#method.put "method laravel::storage::Disk::put").

[put_file](fn.put_file.md)  
Stores an upload in `directory` on the default disk under a random name, and returns its path. See [`Disk::put_file`](struct.Disk.md#method.put_file "method laravel::storage::Disk::put_file").

[put_file_as](fn.put_file_as.md)  
Stores an upload as `directory/name` on the default disk, and returns its path. See [`Disk::put_file_as`](struct.Disk.md#method.put_file_as "method laravel::storage::Disk::put_file_as").

[read_stream](fn.read_stream.md)  
Opens a file on the default disk for streaming. See [`Disk::read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream").

[response](fn.response.md)  
Returns a response that shows a file on the default disk in the browser. See [`Disk::response`](struct.Disk.md#method.response "method laravel::storage::Disk::response").

[size](fn.size.md)  
A file’s size in bytes on the default disk. See [`Disk::size`](struct.Disk.md#method.size "method laravel::storage::Disk::size").

[temporary_upload_url](fn.temporary_upload_url.md)  
A signed request that uploads a file to the default disk until `expiration`. See [`Disk::temporary_upload_url`](struct.Disk.md#method.temporary_upload_url "method laravel::storage::Disk::temporary_upload_url").

[temporary_url](fn.temporary_url.md)  
A URL that downloads a file from the default disk until `expiration`. See [`Disk::temporary_url`](struct.Disk.md#method.temporary_url "method laravel::storage::Disk::temporary_url").

[url](fn.url.md)  
A public URL for a file on the default disk. See [`Disk::url`](struct.Disk.md#method.url "method laravel::storage::Disk::url").

[write_stream](fn.write_stream.md)  
Writes a stream to `path` on the default disk. See [`Disk::write_stream`](struct.Disk.md#method.write_stream "method laravel::storage::Disk::write_stream").

<a id="types"></a>

## Type Aliases

[ByteStream](type.ByteStream.md)  
A stream of a file’s contents, in chunks. When the read fails partway, the stream yields an error.

[EntryStream](type.EntryStream.md)  
A stream of file or directory paths, relative to the disk’s root. The disk reads the paths as the stream is polled.
