> Laravel Rust 0.1.4 · `laravel::queue::QueueSizes` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.QueueSizes.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#163)

[laravel](../index.md)::[queue](index.md)

# Struct QueueSizes 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#163)

``` rust
pub struct QueueSizes {
    pub pending: u64,
    pub delayed: u64,
    pub reserved: u64,
    pub oldest_pending: Option<Timestamp>,
    pub approximate: bool,
}
```

How many jobs a queue holds in each state, as [`QueueManager::sizes`](struct.QueueManager.md#method.sizes "method laravel::queue::QueueManager::sizes") reports them.

A driver builds `QueueSizes` from its defaults, so that fields added later don’t break the driver:

``` rust
use laravel::queue::QueueSizes;

let sizes = QueueSizes {
    pending: 12,
    reserved: 2,
    ..QueueSizes::default()
};

assert_eq!(sizes.total(), 14);
```

<a id="fields"></a>

## Fields

<a id="structfield.pending"></a>

[§](#structfield.pending)`pending: `[<code>u64</code>](https://doc.rust-lang.org/nightly/std/primitive.u64.html)

The jobs a worker can take now, including jobs whose reservation lapsed.

<a id="structfield.delayed"></a>

[§](#structfield.delayed)`delayed: `[<code>u64</code>](https://doc.rust-lang.org/nightly/std/primitive.u64.html)

The jobs waiting out a delay from their dispatch or a release.

<a id="structfield.reserved"></a>

[§](#structfield.reserved)`reserved: `[<code>u64</code>](https://doc.rust-lang.org/nightly/std/primitive.u64.html)

The jobs a worker has reserved and is running.

<a id="structfield.oldest_pending"></a>

[§](#structfield.oldest_pending)`oldest_pending: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)`>`

When the next pending job was dispatched, or `None` if the backend doesn’t know.

<a id="structfield.approximate"></a>

[§](#structfield.approximate)`approximate: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the backend only estimates the counts, as SQS does.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-QueueSizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#176)

### `impl QueueSizes`

<a id="method.total"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#179)

#### `pub const fn total(&self) -> u64`

The number of jobs on the queue, counting pending, delayed, and reserved jobs.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-QueueSizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

### `impl Clone for QueueSizes`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

#### `fn clone(&self) -> QueueSizes`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-QueueSizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

### `impl Copy for QueueSizes`

<a id="impl-Debug-for-QueueSizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

### `impl Debug for QueueSizes`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-QueueSizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

### `impl Default for QueueSizes`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

#### `fn default() -> QueueSizes`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-QueueSizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

### `impl Eq for QueueSizes`

<a id="impl-PartialEq-for-QueueSizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

### `impl PartialEq for QueueSizes`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

#### `fn eq(&self, other: &QueueSizes) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-QueueSizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#162)

### `impl StructuralPartialEq for QueueSizes`
