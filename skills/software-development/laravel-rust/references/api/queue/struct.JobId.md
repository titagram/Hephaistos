> Laravel Rust 0.1.4 · `laravel::queue::JobId` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.JobId.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#206)

[laravel](../index.md)::[queue](index.md)

# Struct JobId 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#206)

``` rust
pub struct JobId(/* private fields */);
```

A dispatched job’s unique ID, which is a time-ordered UUID.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl Clone for JobId`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

#### `fn clone(&self) -> JobId`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl Copy for JobId`

<a id="impl-Debug-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl Debug for JobId`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [JobId](struct.JobId.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<JobId, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Display-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#218)

### `impl Display for JobId`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#219)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl Eq for JobId`

<a id="impl-FromStr-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#224)

### `impl FromStr for JobId`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#225)

#### `type Err = ParseIdError`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#227)

#### `fn from_str(id: &str) -> Result<JobId, <JobId as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-Hash-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl Hash for JobId`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-Ord-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl Ord for JobId`

<a id="method.cmp"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

#### `fn cmp(&self, other: &JobId) -> Ordering`

This method returns an [`Ordering`](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html "enum core::cmp::Ordering") between `self` and `other`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#tymethod.cmp)

<a id="method.max"></a>

1.21.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1098-1100)

#### `fn max(self, other: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Compares and returns the maximum of two values. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.max)

<a id="method.min"></a>

1.21.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1137-1139)

#### `fn min(self, other: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Compares and returns the minimum of two values. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.min)

<a id="method.clamp"></a>

1.50.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1163-1165)

#### `fn clamp(self, min: Self, max: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Restrict a value to a certain interval. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.clamp)

<a id="method.clamp_to"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1198-1201)

#### `fn clamp_to<R>(self, range: R) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), R: [ClampBounds](https://doc.rust-lang.org/nightly/core/cmp/clamp/trait.ClampBounds.html)\<Self\>,

🔬This is a nightly-only experimental API. (`clamp_to`)

Restrict a value to a certain range. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.clamp_to)

<a id="impl-PartialEq-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl PartialEq for JobId`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

#### `fn eq(&self, other: &JobId) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialOrd-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl PartialOrd for JobId`

<a id="method.partial_cmp"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

#### `fn partial_cmp(&self, other: &JobId) -> Option<Ordering>`

This method returns an ordering between `self` and `other` values if one exists. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#tymethod.partial_cmp)

<a id="method.lt"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1503)

#### `fn lt(&self, other: &Rhs) -> bool`

Tests less than (for `self` and `other`) and is used by the `<` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.lt)

<a id="method.le"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1521)

#### `fn le(&self, other: &Rhs) -> bool`

Tests less than or equal to (for `self` and `other`) and is used by the `<=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.le)

<a id="method.gt"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1539)

#### `fn gt(&self, other: &Rhs) -> bool`

Tests greater than (for `self` and `other`) and is used by the `>` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.gt)

<a id="method.ge"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1557)

#### `fn ge(&self, other: &Rhs) -> bool`

Tests greater than or equal to (for `self` and `other`) and is used by the `>=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.ge)

<a id="impl-Serialize-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl Serialize for JobId`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-JobId"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#204)

### `impl StructuralPartialEq for JobId`
