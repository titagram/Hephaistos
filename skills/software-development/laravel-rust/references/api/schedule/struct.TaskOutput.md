> Laravel Rust 0.1.4 · `laravel::schedule::TaskOutput` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/struct.TaskOutput.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#353)

[laravel](../index.md)::[schedule](index.md)

# Struct TaskOutput 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#353)

``` rust
pub struct TaskOutput { /* private fields */ }
```

The output file of a scheduled task that uses [`Task::send_output_to`](struct.Task.md#method.send_output_to "method laravel::schedule::Task::send_output_to") or [`Task::append_output_to`](struct.Task.md#method.append_output_to "method laravel::schedule::Task::append_output_to").

Use [`text`](#method.text "method laravel::schedule::TaskOutput::text") or [`bytes`](#method.bytes "method laravel::schedule::TaskOutput::bytes") to read the whole file into memory, and [`stream`](#method.stream "method laravel::schedule::TaskOutput::stream") to read it in chunks, such as for a storage disk’s `write_stream`. Use [`path`](#method.path "method laravel::schedule::TaskOutput::path") to pass the file’s path on, such as to a mail attachment.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TaskOutput"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#357)

### `impl TaskOutput`

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#364)

#### `pub fn path(&self) -> &Path`

The path to the output file, resolved against the application’s base path.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#373)

#### `pub async fn text(&self) -> Result<String, Error>`

Read the output file as UTF-8 text, replacing any invalid UTF-8 sequences.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error if the output file can’t be read.

<a id="method.bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#384)

#### `pub async fn bytes(&self) -> Result<Vec<u8>, Error>`

Read the output file’s raw bytes into memory.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error if the output file can’t be read.

<a id="method.stream"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#397)

#### `pub async fn stream( &self, ) -> Result<Pin<Box<dyn Stream<Item = Result<Bytes, Error>> + Send>>, Error>`

Open the output file and return a stream of byte chunks.

Pass the stream to `storage::disk(..).write_stream(..)` to upload large output without reading the whole file into memory.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error if the output file can’t be opened. The stream yields an `io::Error` if a read fails partway through the file.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-AsRef%3CPath%3E-for-TaskOutput"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#415)

### `impl AsRef<Path> for TaskOutput`

<a id="method.as_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#416)

#### `fn as_ref(&self) -> &Path`

Converts this type into a shared reference of the (usually inferred) input type.

<a id="impl-Clone-for-TaskOutput"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#352)

### `impl Clone for TaskOutput`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#352)

#### `fn clone(&self) -> TaskOutput`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TaskOutput"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#352)

### `impl Debug for TaskOutput`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#352)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-TaskOutput"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#352)

### `impl Eq for TaskOutput`

<a id="impl-PartialEq-for-TaskOutput"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#352)

### `impl PartialEq for TaskOutput`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#352)

#### `fn eq(&self, other: &TaskOutput) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-TaskOutput"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#352)

### `impl StructuralPartialEq for TaskOutput`
