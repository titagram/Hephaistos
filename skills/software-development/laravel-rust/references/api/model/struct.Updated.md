> Laravel Rust 0.1.4 · `laravel::model::Updated` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Updated.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#386)

[laravel](../index.md)::[model](index.md)

# Struct Updated 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#386)

``` rust
pub struct Updated<M> {
    pub model: M,
    pub changes: Changes<M>,
}
```

The event that an update dispatches after writing changes.

An update that changes nothing doesn’t dispatch the event. In a queued listener, `model` is the row as the worker reads it, and `changes` holds only the names of the changed columns.

<a id="fields"></a>

## Fields

<a id="structfield.model"></a>

[§](#structfield.model)`model: M`

The model with its changes.

<a id="structfield.changes"></a>

[§](#structfield.changes)`changes: `[<code>Changes</code>](struct.Changes.md)`<M>`

The columns whose values changed, including `updated_at` when the update set it. A queued listener gets only the columns’ names.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Updated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#385)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Updated](struct.Updated.md)\<M\>

where M: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#385)

#### `fn clone(&self) -> Updated<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Updated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#385)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Updated](struct.Updated.md)\<M\>

where M: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#385)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Queueable-for-Updated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/models.rs#141)

### impl\<M\> [Queueable](../queue/trait.Queueable.md) for [Updated](struct.Updated.md)\<M\>

where M: [Model](trait.Model.md),

Stored as `{"model": 42, "changes": ["email", "updated_at"]}`, with the names of the changed columns but not their values. The worker reads the row again.
