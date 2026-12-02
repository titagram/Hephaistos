> Laravel Rust 0.1.4 · `laravel::model::MorphOne` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.MorphOne.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

[laravel](../index.md)::[model](index.md)

# Struct MorphOne 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

``` rust
pub struct MorphOne<T> { /* private fields */ }
```

The one model whose `#[morph_to]` relation refers to this model, such as a post’s image.

Declare it with `#[morph_one]`, naming the related model’s `#[morph_to]` relation, as in `#[morph_one(Image::imageable)]`. Like [`HasOne`](struct.HasOne.md "struct laravel::model::HasOne"), the field holds the related model once `with` or `load` loads it, and derefs to it. `MorphOne<Option<Image>>` derefs to `Option<Image>`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<T\> [MorphOne](struct.MorphOne.md)\<T\>

<a id="method.count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn count(&self) -> u64`

Returns the number of related rows that `with_count` counted, which is 0 or 1.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the query didn’t count the relation.

<a id="method.try_loaded"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn try_loaded(&self) -> Option<&T>`

Returns the loaded value, or `None` when the relation isn’t loaded.

<a id="method.is_loaded"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub const fn is_loaded(&self) -> bool`

Returns whether the relation is loaded.

<a id="impl-MorphOne%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<N\> [MorphOne](struct.MorphOne.md)\<N\>

where N: [Model](trait.Model.md),

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn exists(&self) -> bool`

Returns whether a related row exists.

The method reads the value from `with_exists`, then from `with_count`, and then from the loaded models, using the first one available.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the relation is neither loaded nor checked by `with_exists` or `with_count`.

<a id="method.sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn sum<C, V>(&self, column: Column<C, V>) -> <V as Numeric>::Sum`

where V: [Numeric](trait.Numeric.md), N: [Model](trait.Model.md), C: QueryTable\<N\>,

Returns the sum of `column` over the related rows, from `with_sum`. The sum is 0 when no related row has a value.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the query didn’t sum the column.

<a id="method.max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn max<C, V>(&self, column: Column<C, V>) -> Option<<V as Ordered>::Value>`

where V: [Ordered](trait.Ordered.md), N: [Model](trait.Model.md), C: QueryTable\<N\>,

Returns the largest value of `column` among the related rows, from `with_max`, or `None` when no related row has a value.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the query didn’t call `with_max` for the column.

<a id="method.min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn min<C, V>(&self, column: Column<C, V>) -> Option<<V as Ordered>::Value>`

where V: [Ordered](trait.Ordered.md), N: [Model](trait.Model.md), C: QueryTable\<N\>,

Returns the smallest value of `column` among the related rows, from `with_min`, or `None` when no related row has a value.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the query didn’t call `with_min` for the column.

<a id="method.avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn avg<C, V>(&self, column: Column<C, V>) -> Option<f64>`

where V: [Numeric](trait.Numeric.md), N: [Model](trait.Model.md), C: QueryTable\<N\>,

Returns the average of `column` over the related rows, from `with_avg`, as a float, or `None` when no related row has a value.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the query didn’t average the column.

<a id="impl-MorphOne%3COption%3CN%3E%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<N\> [MorphOne](struct.MorphOne.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<N\>\>

where N: [Model](trait.Model.md),

<a id="method.exists-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn exists(&self) -> bool`

Returns whether a related row exists.

The method reads the value from `with_exists`, then from `with_count`, and then from the loaded models, using the first one available.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when the relation is neither loaded nor checked by `with_exists` or `with_count`.

<a id="method.sum-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn sum<C, V>(&self, column: Column<C, V>) -> <V as Numeric>::Sum`

where V: [Numeric](trait.Numeric.md), N: [Model](trait.Model.md), C: QueryTable\<N\>,

Returns the sum of `column` over the related rows, from `with_sum`. The sum is 0 when no related row has a value.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when the query didn’t sum the column.

<a id="method.max-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn max<C, V>(&self, column: Column<C, V>) -> Option<<V as Ordered>::Value>`

where V: [Ordered](trait.Ordered.md), N: [Model](trait.Model.md), C: QueryTable\<N\>,

Returns the largest value of `column` among the related rows, from `with_max`, or `None` when no related row has a value.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics when the query didn’t call `with_max` for the column.

<a id="method.min-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn min<C, V>(&self, column: Column<C, V>) -> Option<<V as Ordered>::Value>`

where V: [Ordered](trait.Ordered.md), N: [Model](trait.Model.md), C: QueryTable\<N\>,

Returns the smallest value of `column` among the related rows, from `with_min`, or `None` when no related row has a value.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

Panics when the query didn’t call `with_min` for the column.

<a id="method.avg-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `pub fn avg<C, V>(&self, column: Column<C, V>) -> Option<f64>`

where V: [Numeric](trait.Numeric.md), N: [Model](trait.Model.md), C: QueryTable\<N\>,

Returns the average of `column` over the related rows, from `with_avg`, as a float, or `None` when no related row has a value.

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics when the query didn’t average the column.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [MorphOne](struct.MorphOne.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `fn clone(&self) -> MorphOne<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [MorphOne](struct.MorphOne.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [MorphOne](struct.MorphOne.md)\<T\>

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `fn default() -> MorphOne<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [MorphOne](struct.MorphOne.md)\<T\>

Reads the loaded value.

<a id="panics-11"></a>

#### [§](#panics-11)Panics

Panics when the relation isn’t loaded, with a message that names the `with` call that loads it.

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-DerefMut-for-MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [MorphOne](struct.MorphOne.md)\<T\>

Gives mutable access to the loaded value, such as to load its own relations.

<a id="panics-12"></a>

#### [§](#panics-12)Panics

Panics when the relation isn’t loaded, the same way reading the relation does.

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `fn deref_mut(&mut self) -> &mut T`

Mutably dereferences the value.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<'a, T\> [Notifiables](../notification/trait.Notifiables.md)\<'a, T\> for &'a [MorphOne](struct.MorphOne.md)\<T\>

Converts the loaded model into notifiables, so callers can write `notification::to(&invoice.user)`.

<a id="method.into_notifiables"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `fn into_notifiables(self) -> Vec<&'a T>`

The notifiables, in order.

<a id="impl-PartialEq-for-MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [MorphOne](struct.MorphOne.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `fn eq(&self, other: &MorphOne<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Recipients-for-%26MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<'a, T\> [Recipients](../mail/trait.Recipients.md) for &'a [MorphOne](struct.MorphOne.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](../mail/struct.Address.md)\>,

Converts the loaded model into mail recipients through the model’s own `Address` conversion, so callers can write `mail::to(&order.user)`.

<a id="method.into_addresses"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

#### `fn into_addresses(self) -> Vec<Address>`

Returns the recipients’ addresses.
