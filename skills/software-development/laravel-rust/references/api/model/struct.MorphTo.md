> Laravel Rust 0.1.4 · `laravel::model::MorphTo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.MorphTo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#411)

[laravel](../index.md)::[model](index.md)

# Struct MorphTo 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#411)

``` rust
pub struct MorphTo<T> { /* private fields */ }
```

A model that a `#[morph_to]` relation refers to, such as the post or video that a comment belongs to.

Declare it with `#[morph_to]`, as `MorphTo<Commentable>` with a [`#[morph]`](crate::model::morph) enum. When the relation’s columns are nullable, use `MorphTo<Option<Commentable>>`.

The field holds the enum once `with` or `load` loads it, and derefs to it. Dereferencing the field before then panics, while [`try_loaded`](#method.try_loaded "method laravel::model::MorphTo::try_loaded") returns `None`. Loading a `MorphTo<Commentable>` fails when the row it refers to no longer exists.

The relation refers to one row, so `with_count` doesn’t accept it. Filter with `has` instead:

[ⓘ](struct.MorphTo.md)

``` rust
let comments = Comment::query().with_count(Comment::commentable).get().await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MorphTo%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#416)

### impl\<T\> [MorphTo](struct.MorphTo.md)\<T\>

<a id="method.try_loaded"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#424)

#### `pub fn try_loaded(&self) -> Option<&T>`

Returns the loaded value, or `None` when the relation isn’t loaded.

<a id="method.is_loaded"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#429)

#### `pub const fn is_loaded(&self) -> bool`

Returns whether the relation is loaded.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MorphTo%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#500)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [MorphTo](struct.MorphTo.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#501)

#### `fn clone(&self) -> MorphTo<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MorphTo%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#515)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [MorphTo](struct.MorphTo.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#516)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-MorphTo%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#494)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [MorphTo](struct.MorphTo.md)\<T\>

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#495)

#### `fn default() -> MorphTo<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-MorphTo%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#467)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [MorphTo](struct.MorphTo.md)\<T\>

Reads the loaded value.

<a id="panics"></a>

#### [§](#panics)Panics

Panics when the relation isn’t loaded, with a message that names the `with` call that loads it.

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#468)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#471)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-DerefMut-for-MorphTo%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#484)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [MorphTo](struct.MorphTo.md)\<T\>

Gives mutable access to the loaded value, such as to load its own relations.

<a id="panics-1"></a>

#### [§](#panics-1)Panics

Panics when the relation isn’t loaded, the same way reading the relation does.

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#486)

#### `fn deref_mut(&mut self) -> &mut T`

Mutably dereferences the value.

<a id="impl-PartialEq-for-MorphTo%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#509)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [MorphTo](struct.MorphTo.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#510)

#### `fn eq(&self, other: &MorphTo<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)
