> Laravel Rust 0.1.4 · `laravel::routing::Action` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/enum.Action.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#27)

[laravel](../index.md)::[routing](index.md)

# Enum Action 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#27)

``` rust
pub enum Action {
    Index,
    Create,
    Store,
    Show,
    Edit,
    Update,
    Destroy,
}
```

One of a resource’s conventional actions. The table lists each action’s method and URI, both for a resource such as `photos` and for a [single](struct.ResourceRoutes.md#method.single "method laravel::routing::ResourceRoutes::single") resource such as `profile`.

| Action    | Method         | URI                    | Single URI        |
|-----------|----------------|------------------------|-------------------|
| `Index`   | `GET`          | `/photos`              |                   |
| `Create`  | `GET`          | `/photos/create`       | `/profile/create` |
| `Store`   | `POST`         | `/photos`              | `/profile`        |
| `Show`    | `GET`          | `/photos/{photo}`      | `/profile`        |
| `Edit`    | `GET`          | `/photos/{photo}/edit` | `/profile/edit`   |
| `Update`  | `PUT`, `PATCH` | `/photos/{photo}`      | `/profile`        |
| `Destroy` | `DELETE`       | `/photos/{photo}`      | `/profile`        |

<a id="variants"></a>

## Variants

<a id="variant.Index"></a>

### Index

List the resources.

<a id="variant.Create"></a>

### Create

Show the form for creating a resource.

<a id="variant.Store"></a>

### Store

Store a new resource.

<a id="variant.Show"></a>

### Show

Show a resource.

<a id="variant.Edit"></a>

### Edit

Show the form for editing a resource.

<a id="variant.Update"></a>

### Update

Update a resource.

<a id="variant.Destroy"></a>

### Destroy

Delete a resource.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Actions-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#74)

### `impl Actions for Action`

<a id="method.into_actions"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#75)

#### `fn into_actions(self) -> Vec<Action>`

The actions, in the order given.

<a id="impl-Clone-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

### `impl Clone for Action`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

#### `fn clone(&self) -> Action`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

### `impl Copy for Action`

<a id="impl-Debug-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

### `impl Debug for Action`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

### `impl Eq for Action`

<a id="impl-Hash-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

### `impl Hash for Action`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

### `impl PartialEq for Action`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

#### `fn eq(&self, other: &Action) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#26)

### `impl StructuralPartialEq for Action`
