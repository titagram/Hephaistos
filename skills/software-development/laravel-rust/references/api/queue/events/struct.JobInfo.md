> Laravel Rust 0.1.4 · `laravel::queue::events::JobInfo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/events/struct.JobInfo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#31)

[laravel](../../index.md)::[queue](../index.md)::[events](index.md)

# Struct JobInfo 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#31)

``` rust
#[non_exhaustive]pub struct JobInfo {
    pub id: JobId,
    pub name: String,
    pub connection: String,
    pub queue: String,
    pub attempt: u32,
}
```

The job that an event is about, and where the job ran.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.id"></a>

[§](#structfield.id)`id: `[<code>JobId</code>](../struct.JobId.md)

The ID that the job’s dispatch returned.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The job’s registered name.

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The connection the job came from.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue the job came from.

<a id="structfield.attempt"></a>

[§](#structfield.attempt)`attempt: `[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)

The number of this run, starting at 1.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JobInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#29)

### `impl Clone for JobInfo`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#29)

#### `fn clone(&self) -> JobInfo`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-JobInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#29)

### `impl Debug for JobInfo`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#29)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-JobInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#29)

### `impl Eq for JobInfo`

<a id="impl-PartialEq-for-JobInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#29)

### `impl PartialEq for JobInfo`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#29)

#### `fn eq(&self, other: &JobInfo) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-JobInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#29)

### `impl StructuralPartialEq for JobInfo`
