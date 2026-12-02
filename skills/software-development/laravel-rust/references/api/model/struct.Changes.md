> Laravel Rust 0.1.4 · `laravel::model::Changes` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Changes.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#169)

[laravel](../index.md)::[model](index.md)

# Struct Changes 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#169)

``` rust
pub struct Changes<M>(/* private fields */);
```

The columns that an update of model `M` changes, with the model before and after the update.

``` rust
use laravel::event::{Event, listener};
use laravel::model::Updated;

#[listener]
async fn reverify(event: Event<Updated<User>>) -> laravel::Result<()> {
    if event.changes.has(User::email) {
        let previous: &str = event.changes.old(User::email);
        // Send a verification email to the new address...
    }

    Ok(())
}
```

In a queued listener, `Changes` holds only the names of the changed columns. The `has`, `columns`, and `is_empty` methods work there, but the methods that read a value panic.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Changes%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#243)

### impl\<M\> [Changes](struct.Changes.md)\<M\>

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#246)

#### `pub fn has<T>(&self, column: Column<M, T>) -> bool`

Returns whether `column` changed.

<a id="method.columns"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#251)

#### `pub fn columns(&self) -> impl Iterator<Item = &'static str>`

Returns the names of the changed columns, in field order.

<a id="method.old"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#271)

#### `pub fn old<T>(&self, column: Column<M, T>) -> &T`

Returns the value `column` had before the update.

<a id="panics"></a>

##### [§](#panics)Panics

Panics in a queued listener, because its `Updated` event holds only the names of the changed columns.

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#287)

#### `pub fn new<T>(&self, column: Column<M, T>) -> &T`

Returns the value `column` has after the update.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics in a queued listener, because its `Updated` event holds only the names of the changed columns.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#296)

#### `pub fn is_empty(&self) -> bool`

Returns whether no column changed.

<a id="method.iter"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#308)

#### `pub fn iter(&self) -> Iter<'_, Change> ⓘ`

Returns the changed columns with their values, in field order, such as to record them in an audit log.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics in a queued listener, because its `Updated` event holds only the names of the changed columns.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Changes%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#168)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Changes](struct.Changes.md)\<M\>

where M: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#168)

#### `fn clone(&self) -> Changes<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Changes%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#349)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Changes](struct.Changes.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#350)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoIterator-for-%26Changes%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#339)

### impl\<'a, M\> [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html) for &'a [Changes](struct.Changes.md)\<M\>

<a id="associatedtype.Item"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#340)

#### `type Item = &'a Change`

The type of the elements being iterated over.

<a id="associatedtype.IntoIter"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#341)

#### `type IntoIter = Iter<'a, Change>`

Which kind of iterator are we turning this into?

<a id="method.into_iter"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#344)

#### `fn into_iter(self) -> <&'a Changes<M> as IntoIterator>::IntoIter`

Creates an iterator from a value. [Read more](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#tymethod.into_iter)
