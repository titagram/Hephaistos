> Laravel Rust 0.1.4 · `laravel::process::Output` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.Output.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#510)

[laravel](../index.md)::[process](index.md)

# Struct Output 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#510)

``` rust
pub struct Output { /* private fields */ }
```

A chunk of output, as the process wrote it.

A chunk ends where a read ended, so it may hold part of a line or several lines. Chunks never split a UTF-8 character, so [`text`](#method.text "method laravel::process::Output::text") returns complete characters for a process that writes valid UTF-8.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#515)

### `impl Output`

<a id="method.kind"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#524)

#### `pub fn kind(&self) -> OutputKind`

Which stream the chunk came from.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#529)

#### `pub fn text(&self) -> Cow<'_, str>`

The chunk as text, with invalid UTF-8 replaced.

<a id="method.bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#534)

#### `pub fn bytes(&self) -> &[u8] ⓘ`

The chunk’s bytes, exactly as written.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#509)

### `impl Clone for Output`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#509)

#### `fn clone(&self) -> Output`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#509)

### `impl Debug for Output`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#509)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#509)

### `impl Eq for Output`

<a id="impl-PartialEq-for-Output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#509)

### `impl PartialEq for Output`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#509)

#### `fn eq(&self, other: &Output) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#509)

### `impl StructuralPartialEq for Output`
