> Laravel Rust 0.1.4 · `laravel::config::filesystems::ReadThroughDisk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/filesystems/struct.ReadThroughDisk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#389)

[laravel](../../index.md)::[config](../index.md)::[filesystems](index.md)

# Struct ReadThroughDisk 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#389)

``` rust
pub struct ReadThroughDisk {
    pub primary: String,
    pub fallback: String,
    pub promotion: Promotion,
}
```

A disk that reads from a fallback disk while you move files to a primary disk.

Reads try the primary first. Writes go to the primary, and deletes remove the file from both disks. When a read finds the file on the fallback, [`promotion`](#structfield.promotion "field laravel::config::filesystems::ReadThroughDisk::promotion") decides whether the disk copies the file to the primary.

``` rust
use laravel::config::filesystems::ReadThroughDisk;

let uploads = ReadThroughDisk::new("s3", "local");
```

<a id="fields"></a>

## Fields

<a id="structfield.primary"></a>

[§](#structfield.primary)`primary: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the disk that receives writes and promoted files.

<a id="structfield.fallback"></a>

[§](#structfield.fallback)`fallback: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the disk that reads use when the primary doesn’t have a file.

<a id="structfield.promotion"></a>

[§](#structfield.promotion)`promotion: `[<code>Promotion</code>](enum.Promotion.md)

What a read does with a file that it finds on the fallback.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ReadThroughDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#398)

### `impl ReadThroughDisk`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#400)

#### `pub fn new( primary: impl Into<String>, fallback: impl Into<String>, ) -> ReadThroughDisk`

Returns a read-through disk over two named disks, with [`Promotion::BestEffort`](enum.Promotion.md#variant.BestEffort "variant laravel::config::filesystems::Promotion::BestEffort").

<a id="method.without_promotion"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#408)

#### `pub fn without_promotion(self) -> ReadThroughDisk`

Leaves files that reads find on the fallback where they are, with [`Promotion::Disabled`](enum.Promotion.md#variant.Disabled "variant laravel::config::filesystems::Promotion::Disabled").

<a id="method.throw_on_promotion_failure"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#413)

#### `pub fn throw_on_promotion_failure(self) -> ReadThroughDisk`

Makes a read fail when copying the file to the primary fails, with [`Promotion::Required`](enum.Promotion.md#variant.Required "variant laravel::config::filesystems::Promotion::Required").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ReadThroughDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#387)

### `impl Clone for ReadThroughDisk`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#387)

#### `fn clone(&self) -> ReadThroughDisk`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ReadThroughDisk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#387)

### `impl Debug for ReadThroughDisk`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#387)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CReadThroughDisk%3E-for-DiskConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#447)

### `impl From<ReadThroughDisk> for DiskConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#448)

#### `fn from(value: ReadThroughDisk) -> DiskConfig`

Converts to this type from the input type.
