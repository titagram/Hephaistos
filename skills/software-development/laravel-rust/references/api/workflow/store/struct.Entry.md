> Laravel Rust 0.1.4 · `laravel::workflow::store::Entry` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/struct.Entry.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#352)

[laravel](../../index.md)::[workflow](../index.md)::[store](index.md)

# Struct Entry 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#352)

``` rust
#[non_exhaustive]pub struct Entry {
    pub kind: Kind,
    pub name: String,
    pub status: EntryStatus,
    pub tries: u32,
    pub output: Option<String>,
    pub error: Option<String>,
    pub wake_at: Option<Timestamp>,
    pub started_at: Timestamp,
    pub finished_at: Option<Timestamp>,
}
```

One line of a run’s journal: a step, a sleep, a wait, or an inbox value, and how far it has come.

A run’s entries differ by their kind and name.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.kind"></a>

[§](#structfield.kind)`kind: `[<code>Kind</code>](enum.Kind.md)

Whether the entry is a step, a sleep, a wait, or an inbox value.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The step’s or sleep’s name, the wait’s token, or the inbox’s token and the value’s number.

<a id="structfield.status"></a>

[§](#structfield.status)`status: `[<code>EntryStatus</code>](enum.EntryStatus.md)

How far the entry has come.

<a id="structfield.tries"></a>

[§](#structfield.tries)`tries: `[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)

How many times the step has been tried.

<a id="structfield.output"></a>

[§](#structfield.output)`output: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

What the step returned or the value that resumed the wait, as JSON.

A wait that timed out has no output.

<a id="structfield.error"></a>

[§](#structfield.error)`error: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The error from the step’s last failed try.

<a id="structfield.wake_at"></a>

[§](#structfield.wake_at)`wake_at: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)`>`

When the sleep ends, the wait times out, or the step is tried again.

<a id="structfield.started_at"></a>

[§](#structfield.started_at)`started_at: `[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)

When the run first reached the entry.

<a id="structfield.finished_at"></a>

[§](#structfield.finished_at)`finished_at: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)`>`

When the entry completed or failed.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Entry"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#350)

### `impl Clone for Entry`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#350)

#### `fn clone(&self) -> Entry`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Entry"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#350)

### `impl Debug for Entry`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#350)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Entry"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#350)

### `impl Eq for Entry`

<a id="impl-PartialEq-for-Entry"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#350)

### `impl PartialEq for Entry`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#350)

#### `fn eq(&self, other: &Entry) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Entry"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#350)

### `impl StructuralPartialEq for Entry`
