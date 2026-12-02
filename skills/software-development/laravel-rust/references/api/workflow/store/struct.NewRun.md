> Laravel Rust 0.1.4 · `laravel::workflow::store::NewRun` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/struct.NewRun.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#46)

[laravel](../../index.md)::[workflow](../index.md)::[store](index.md)

# Struct NewRun 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#46)

``` rust
#[non_exhaustive]pub struct NewRun {
    pub id: RunId,
    pub workflow: String,
    pub input: String,
    pub context: String,
    pub connection: String,
    pub queue: String,
    pub created_at: Timestamp,
    pub wake_at: Timestamp,
    pub attributes: BTreeMap<String, String>,
    pub unique: Option<String>,
    pub purge: bool,
    pub tokens: Vec<String>,
}
```

A run to save, which [`Store::create`](trait.Store.md#tymethod.create "method laravel::workflow::store::Store::create") receives.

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

The context values the run started with, as JSON, which every advance restores.

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue connection the run’s jobs use.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue the run’s jobs join.

<a id="structfield.created_at"></a>

[§](#structfield.created_at)`created_at: `[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)

When the run started.

<a id="structfield.wake_at"></a>

[§](#structfield.wake_at)`wake_at: `[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)

When the run may first advance.

<a id="structfield.attributes"></a>

[§](#structfield.attributes)`attributes: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The labels the run started with, which [`Filter::attributes`](struct.Filter.md#structfield.attributes "field laravel::workflow::store::Filter::attributes") selects by.

<a id="structfield.unique"></a>

[§](#structfield.unique)`unique: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

A key that no other unfinished run may hold, set with [`PendingStart::unique`](../struct.PendingStart.md#method.unique "method laravel::workflow::PendingStart::unique").

<a id="structfield.purge"></a>

[§](#structfield.purge)`purge: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the store deletes the run’s data when it finishes, set with [`PendingStart::purge_when_finished`](../struct.PendingStart.md#method.purge_when_finished "method laravel::workflow::PendingStart::purge_when_finished").

<a id="structfield.tokens"></a>

[§](#structfield.tokens)`tokens: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The tokens the run owns from the start, set with [`PendingStart::claim`](../struct.PendingStart.md#method.claim "method laravel::workflow::PendingStart::claim"), so the values resumed before the run waits for them are kept for it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-NewRun"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#44)

### `impl Clone for NewRun`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#44)

#### `fn clone(&self) -> NewRun`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-NewRun"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#44)

### `impl Debug for NewRun`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#44)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-NewRun"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#44)

### `impl Eq for NewRun`

<a id="impl-PartialEq-for-NewRun"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#44)

### `impl PartialEq for NewRun`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#44)

#### `fn eq(&self, other: &NewRun) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-NewRun"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#44)

### `impl StructuralPartialEq for NewRun`
