> Laravel Rust 0.1.4 · `laravel::config::queue::SqsOverflow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.SqsOverflow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#596)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct SqsOverflow 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#596)

``` rust
pub struct SqsOverflow {
    pub store: Option<String>,
    pub always: bool,
}
```

The cache store where an SQS connection keeps payloads that are too large for an SQS message.

An SQS message holds at most 1 MiB. A larger payload goes into the cache, and the message carries the payload’s cache key instead. The worker reads the payload back from the cache, and removes it when the job is finished. Use a store that every process shares, such as `database` or `redis`. The cache keeps a payload for 14 days after dispatch, so a job that hasn’t finished by then fails for good.

``` rust
use laravel::config::queue::{SqsOverflow, SqsQueue};

let queue = SqsQueue::new()
    .queue("exports")
    .overflow(SqsOverflow::new().store("redis"));
```

<a id="fields"></a>

## Fields

<a id="structfield.store"></a>

[§](#structfield.store)`store: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The cache store, or `None` for the default store.

<a id="structfield.always"></a>

[§](#structfield.always)`always: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether every payload goes into the cache, not only the payloads too large for SQS.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SqsOverflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#603)

### `impl SqsOverflow`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#606)

#### `pub fn new() -> SqsOverflow`

Returns an overflow that keeps payloads too large for SQS in the default cache store.

<a id="method.store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#612)

#### `pub fn store(self, store: impl Into<String>) -> SqsOverflow`

Sets the cache store.

<a id="method.always"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#619)

#### `pub const fn always(self) -> SqsOverflow`

Keeps every payload in the cache, not only the payloads too large for SQS.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SqsOverflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

### `impl Clone for SqsOverflow`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

#### `fn clone(&self) -> SqsOverflow`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SqsOverflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

### `impl Debug for SqsOverflow`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SqsOverflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

### `impl Default for SqsOverflow`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

#### `fn default() -> SqsOverflow`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-SqsOverflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

### `impl Eq for SqsOverflow`

<a id="impl-PartialEq-for-SqsOverflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

### `impl PartialEq for SqsOverflow`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

#### `fn eq(&self, other: &SqsOverflow) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-SqsOverflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#595)

### `impl StructuralPartialEq for SqsOverflow`
