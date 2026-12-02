> Laravel Rust 0.1.4 · `laravel::queue::CallbackList` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.CallbackList.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#531)

[laravel](../index.md)::[queue](index.md)

# Struct CallbackList 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#531)

``` rust
pub struct CallbackList(/* private fields */);
```

A batch’s or chain’s callbacks, as a test sees them.

The list holds each callback’s name and the callback as you dispatched it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CallbackList"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#533)

### `impl CallbackList`

<a id="method.len"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#536)

#### `pub fn len(&self) -> usize`

The number of callbacks in the list.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#542)

#### `pub fn is_empty(&self) -> bool`

Whether the list has no callbacks.

<a id="method.names"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#548)

#### `pub fn names(&self) -> Vec<&str>`

Each callback’s name, in order, as `Callback::NAME` gives it.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#561)

#### `pub fn get<C>(&self, index: usize) -> Option<Arc<C>>`

where C: [Callback](trait.Callback.md),

The callback at `index`, decoded as a worker would read it.

Returns `None` when there’s no callback at `index` or when the callback there is of another type.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the callback at `index` is of this type but its payload doesn’t decode.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CallbackList"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#530)

### `impl Clone for CallbackList`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#530)

#### `fn clone(&self) -> CallbackList`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CallbackList"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#530)

### `impl Debug for CallbackList`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#530)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-CallbackList"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#530)

### `impl Default for CallbackList`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#530)

#### `fn default() -> CallbackList`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
