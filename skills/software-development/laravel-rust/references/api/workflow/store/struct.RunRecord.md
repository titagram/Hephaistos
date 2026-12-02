> Laravel Rust 0.1.4 · `laravel::workflow::store::RunRecord` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/struct.RunRecord.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#154)

[laravel](../../index.md)::[workflow](../index.md)::[store](index.md)

# Struct RunRecord 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#154)

``` rust
#[non_exhaustive]pub struct RunRecord {
    pub id: RunId,
    pub workflow: String,
    pub input: String,
    pub context: String,
    pub connection: String,
    pub queue: String,
    pub status: Status,
    pub output: Option<String>,
    pub error: Option<String>,
    pub wake_at: Option<Timestamp>,
    pub created_at: Timestamp,
    pub finished_at: Option<Timestamp>,
    pub attributes: BTreeMap<String, String>,
    pub purge: bool,
}
```

A run as a store keeps it, without its [entries](struct.Entry.md "struct laravel::workflow::store::Entry").

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.id"></a>

[§](#structfield.id)`id: `[<code>RunId</code>](../struct.RunId.md)

The run’s ID.

<a id="structfield.workflow"></a>

[§](#structfield.workflow)`workflow: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The workflow’s registered name.

<a id="structfield.input"></a>

[§](#structfield.input)`input: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The workflow struct, as JSON.

<a id="structfield.context"></a>

[§](#structfield.context)`context: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The context values the run started with, as JSON.

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue connection the run’s jobs use.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue the run’s jobs join.

<a id="structfield.status"></a>

[§](#structfield.status)`status: `[<code>Status</code>](../enum.Status.md)

How far the run has come.

<a id="structfield.output"></a>

[§](#structfield.output)`output: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

What the workflow returned, as JSON, once the run has completed.

<a id="structfield.error"></a>

[§](#structfield.error)`error: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The error the run failed with, or the reason it was cancelled.

<a id="structfield.wake_at"></a>

[§](#structfield.wake_at)`wake_at: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)`>`

When the run next has something to do, or `None` when only a [`resume`](trait.Store.md#tymethod.resume "method laravel::workflow::store::Store::resume") moves it on.

<a id="structfield.created_at"></a>

[§](#structfield.created_at)`created_at: `[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)

When the run started.

<a id="structfield.finished_at"></a>

[§](#structfield.finished_at)`finished_at: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)`>`

When the run completed, failed, or was cancelled.

<a id="structfield.attributes"></a>

[§](#structfield.attributes)`attributes: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The run’s labels.

<a id="structfield.purge"></a>

[§](#structfield.purge)`purge: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the store deletes the run’s data when it finishes.

Once the run has finished, its input, context, output, and error are gone, and so are its entries’ outputs and errors.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RunRecord"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#189)

### `impl RunRecord`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#192)

#### `pub fn new(run: NewRun) -> RunRecord`

A pending run, as [`Store::create`](trait.Store.md#tymethod.create "method laravel::workflow::store::Store::create") first saves it.

<a id="method.end"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#214)

#### `pub fn end(&mut self, outcome: Outcome, now: Timestamp)`

Apply how an advance ended, as [`Store::release`](trait.Store.md#tymethod.release "method laravel::workflow::store::Store::release") saves it.

A run that finishes with [`purge`](#structfield.purge "field laravel::workflow::store::RunRecord::purge") set loses its data.

<a id="method.cancel"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#241)

#### `pub fn cancel(&mut self, reason: Option<String>, now: Timestamp)`

Mark the run [`Status::Cancelled`](../enum.Status.md#variant.Cancelled "variant laravel::workflow::Status::Cancelled") at `now`, with the reason, as [`Store::cancel`](trait.Store.md#tymethod.cancel "method laravel::workflow::store::Store::cancel") saves it.

A run with [`purge`](#structfield.purge "field laravel::workflow::store::RunRecord::purge") set loses its data but keeps the reason.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RunRecord"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#152)

### `impl Clone for RunRecord`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#152)

#### `fn clone(&self) -> RunRecord`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RunRecord"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#152)

### `impl Debug for RunRecord`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#152)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-RunRecord"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#152)

### `impl Eq for RunRecord`

<a id="impl-PartialEq-for-RunRecord"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#152)

### `impl PartialEq for RunRecord`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#152)

#### `fn eq(&self, other: &RunRecord) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-RunRecord"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#152)

### `impl StructuralPartialEq for RunRecord`
