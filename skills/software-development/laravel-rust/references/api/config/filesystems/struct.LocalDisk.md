> Laravel Rust 0.1.4 · `laravel::config::filesystems::LocalDisk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/filesystems/struct.LocalDisk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#127)

[laravel](../../index.md)::[config](../index.md)::[filesystems](index.md)

# Struct LocalDisk 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#127)

``` rust
pub struct LocalDisk {
    pub root: PathBuf,
    pub mount: Option<String>,
    pub public: bool,
}
```

A disk that stores files in a directory on the server.

A relative root resolves against the application’s [base path](../app/struct.App.md#structfield.base_path "field laravel::config::app::App::base_path"). The application doesn’t serve the files of a disk without a mount over HTTP.

``` rust
use laravel::config::filesystems::LocalDisk;

let images = LocalDisk::new("storage/app/images").mount("/images").public();
```

<a id="fields"></a>

## Fields

<a id="structfield.root"></a>

[§](#structfield.root)`root: `[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)

The directory that holds the disk’s files.

<a id="structfield.mount"></a>

[§](#structfield.mount)`mount: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The URL path that the application serves the disk’s files from, or `None` to not serve them.

<a id="structfield.public"></a>

[§](#structfield.public)`public: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether anyone may download the files from the mount. When `false`, only signed temporary URLs can download them.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-LocalDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#138)

### `impl LocalDisk`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#140)

#### `pub fn new(root: impl Into<PathBuf>) -> LocalDisk`

Returns a private disk in `root`, without a mount.

<a id="method.mount"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#154)

#### `pub fn mount(self, mount: impl Into<String>) -> LocalDisk`

Sets the URL path where the application serves the disk’s files.

Each mount needs its own path, and the path can’t be `/`. The longest matching mount wins, so `/storage/private/local/invoice.pdf` belongs to a disk mounted at `/storage/private/local`, not to a disk mounted at `/storage`. Generating a URL that would point into another disk’s mount fails. When an application route and a mount match the same path, the route wins.

<a id="method.public"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#159)

#### `pub fn public(self) -> LocalDisk`

Lets anyone download the disk’s files from its mount, without a signed URL.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-LocalDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#125)

### `impl Clone for LocalDisk`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#125)

#### `fn clone(&self) -> LocalDisk`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-LocalDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#125)

### `impl Debug for LocalDisk`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#125)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CLocalDisk%3E-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#432)

### `impl From<LocalDisk> for DiskConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#433)

#### `fn from(value: LocalDisk) -> DiskConfig`

Converts to this type from the input type.
