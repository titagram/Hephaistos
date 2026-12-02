> Laravel Rust 0.1.4 · `laravel::config::filesystems` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/filesystems/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#20)

[laravel](../../index.md)::[config](../index.md)

# Module filesystems 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#20)

The `filesystems` configuration section, which holds the named local, S3, Laravel Cloud, and read-through disks.

<a id="structs"></a>

## Structs

[Filesystems](struct.Filesystems.md)  
File storage: the default disk and the named disks.

[LaravelCloudDisk](struct.LaravelCloudDisk.md)  
A disk that stores files in a Laravel Cloud Object Storage bucket.

[LocalDisk](struct.LocalDisk.md)  
A disk that stores files in a directory on the server.

[ReadThroughDisk](struct.ReadThroughDisk.md)  
A disk that reads from a fallback disk while you move files to a primary disk.

[S3Credentials](struct.S3Credentials.md)  
The credentials that an S3 or Laravel Cloud disk signs its requests with. The `Debug` output never includes them.

[S3Disk](struct.S3Disk.md)  
A disk that stores files in an S3-compatible bucket.

<a id="enums"></a>

## Enums

[DiskConfig](enum.DiskConfig.md)  
Where a named disk stores its files.

[Promotion](enum.Promotion.md)  
Whether a read-through disk copies a file that it reads from its fallback to its primary.
