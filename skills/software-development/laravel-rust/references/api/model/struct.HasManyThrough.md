> Laravel Rust 0.1.4 · `laravel::model::HasManyThrough` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.HasManyThrough.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

[laravel](../index.md)::[model](index.md)

# Struct HasManyThrough 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

``` rust
pub struct HasManyThrough<T> { /* private fields */ }
```

The models that this model reaches through intermediate models, such as a project’s deployments through its environments.

Declare it with `#[has_many_through]`, naming this model’s relation to the intermediate models and the intermediate model’s relation to the related models, as in `#[has_many_through(Project::environments, Environment::deployments)]`. Like [`HasMany`](struct.HasMany.md "struct laravel::model::HasMany"), the field holds the related models once `with` or `load` loads them, and derefs to a slice of them.

``` rust
use laravel::model::{HasMany, HasManyThrough, model};

#[model]
pub struct Project {
    pub id: i64,
    #[has_many]
    pub environments: HasMany<Environment>,
    #[has_many_through(Project::environments, Environment::deployments)]
    pub deployments: HasManyThrough<Deployment>,
}

#[model]
pub struct Environment {
    pub id: i64,
    pub project_id: i64,
    #[has_many]
    pub deployments: HasMany<Deployment>,
}

#[model]
pub struct Deployment {
    pub id: i64,
    pub environment_id: i64,
    pub commit_hash: String,
}

let project = Project::query().with(Project::deployments).find_or_fail(1).await?;

for deployment in &project.deployments {
    println!("{}", deployment.commit_hash);
}
```

The second relation must belong to the model that the first relation returns:

[ⓘ](struct.HasManyThrough.md)

``` rust
#[model]
pub struct Project {
    pub id: i64,
    #[has_many]
    pub environments: HasMany<Environment>,
    #[has_many_through(Project::environments, Server::deployments)]
    pub deployments: HasManyThrough<Deployment>,
}
```

The second relation also can’t be a `#[belongs_to]`, because that relation owns no rows:

[ⓘ](struct.HasManyThrough.md)

``` rust
#[model]
pub struct Post {
    pub id: i64,
    #[has_many]
    pub comments: HasMany<Comment>,
    #[has_many_through(Post::comments, Comment::user)]
    pub commenters: HasManyThrough<User>,
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<T\> [HasManyThrough](struct.HasManyThrough.md)\<T\>

<a id="method.try_loaded"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `pub fn try_loaded(&self) -> Option<&[T]>`

Returns the loaded models, or `None` when the relation isn’t loaded.

<a id="method.is_loaded"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `pub const fn is_loaded(&self) -> bool`

Returns whether the relation is loaded.

<a id="method.count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `pub fn count(&self) -> u64`

Returns the number of related rows that `with_count` counted, or the number of loaded models when the query didn’t count them.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the relation is neither counted nor loaded.

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `pub fn exists(&self) -> bool`

Returns whether a related row exists.

The method reads the value from `with_exists`, then from `with_count`, and then from the loaded models, using the first one available.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the relation is neither loaded nor checked by `with_exists` or `with_count`.

<a id="method.sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `pub fn sum<C, V>(&self, column: Column<C, V>) -> <V as Numeric>::Sum`

where V: [Numeric](trait.Numeric.md), T: [Model](trait.Model.md), C: QueryTable\<T\>,

Returns the sum of `column` over the related rows, from `with_sum`. The sum is 0 when no related row has a value.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the query didn’t sum the column.

<a id="method.max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `pub fn max<C, V>(&self, column: Column<C, V>) -> Option<<V as Ordered>::Value>`

where V: [Ordered](trait.Ordered.md), T: [Model](trait.Model.md), C: QueryTable\<T\>,

Returns the largest value of `column` among the related rows, from `with_max`, or `None` when no related row has a value.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the query didn’t call `with_max` for the column.

<a id="method.min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `pub fn min<C, V>(&self, column: Column<C, V>) -> Option<<V as Ordered>::Value>`

where V: [Ordered](trait.Ordered.md), T: [Model](trait.Model.md), C: QueryTable\<T\>,

Returns the smallest value of `column` among the related rows, from `with_min`, or `None` when no related row has a value.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the query didn’t call `with_min` for the column.

<a id="method.avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `pub fn avg<C, V>(&self, column: Column<C, V>) -> Option<f64>`

where V: [Numeric](trait.Numeric.md), T: [Model](trait.Model.md), C: QueryTable\<T\>,

Returns the average of `column` over the related rows, from `with_avg`, as a float, or `None` when no related row has a value.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the query didn’t average the column.

<a id="deref-methods-%5BT%5D"></a>

## Methods from [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html)\<Target = [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\>

<a id="deref-methods-%5BT%5D-1"></a>

<a id="method.len"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#118)

#### `pub fn len(&self) -> usize`

Returns the number of elements in the slice.

<a id="examples"></a>

##### [§](#examples)Examples

``` rust
let a = [1, 2, 3];
assert_eq!(a.len(), 3);
```

<a id="method.is_empty"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#138)

#### `pub fn is_empty(&self) -> bool`

Returns `true` if the slice has a length of 0.

<a id="examples-1"></a>

##### [§](#examples-1)Examples

``` rust
let a = [1, 2, 3];
assert!(!a.is_empty());

let b: &[i32] = &[];
assert!(b.is_empty());
```

<a id="method.first"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#157)

#### `pub fn first(&self) -> Option<&T>`

Returns the first element of the slice, or `None` if it is empty.

<a id="examples-2"></a>

##### [§](#examples-2)Examples

``` rust
let v = [10, 40, 30];
assert_eq!(Some(&10), v.first());

let w: &[i32] = &[];
assert_eq!(None, w.first());
```

<a id="method.first_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#180)

#### `pub fn first_mut(&mut self) -> Option<&mut T>`

Returns a mutable reference to the first element of the slice, or `None` if it is empty.

<a id="examples-3"></a>

##### [§](#examples-3)Examples

``` rust
let x = &mut [0, 1, 2];

if let Some(first) = x.first_mut() {
    *first = 5;
}
assert_eq!(x, &[5, 1, 2]);

let y: &mut [i32] = &mut [];
assert_eq!(None, y.first_mut());
```

<a id="method.split_first"></a>

1.5.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#202)

#### `pub fn split_first(&self) -> Option<(&T, &[T])>`

Returns the first and all the rest of the elements of the slice, or `None` if it is empty.

<a id="examples-4"></a>

##### [§](#examples-4)Examples

``` rust
let many = &[0, 1, 2];
assert_eq!(many.split_first(), Some((&0, &[1, 2][..])));

let one = &[42];
assert_eq!(one.split_first(), Some((&42, &[][..])));

let none: &[i32] = &[];
assert_eq!(none.split_first(), None);
```

<a id="method.split_first_mut"></a>

1.5.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#232)

#### `pub fn split_first_mut(&mut self) -> Option<(&mut T, &mut [T])>`

Returns the first and all the rest of the elements of the slice, or `None` if it is empty.

<a id="examples-5"></a>

##### [§](#examples-5)Examples

``` rust
let many = &mut [0, 1, 2];

if let Some((first, rest)) = many.split_first_mut() {
    *first = 3;
    rest[0] = 4;
    rest[1] = 5;
}
assert_eq!(many, &[3, 4, 5]);

let mut one = [42];
let (first, rest) = one.split_first_mut().unwrap();
assert_eq!(*first, 42);
assert!(rest.is_empty());

let none: &mut [i32] = &mut [];
assert!(none.split_first_mut().is_none());
```

<a id="method.split_last"></a>

1.5.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#254)

#### `pub fn split_last(&self) -> Option<(&T, &[T])>`

Returns the last and all the rest of the elements of the slice, or `None` if it is empty.

<a id="examples-6"></a>

##### [§](#examples-6)Examples

``` rust
let many = &[0, 1, 2];
assert_eq!(many.split_last(), Some((&2, &[0, 1][..])));

let one = &[42];
assert_eq!(one.split_last(), Some((&42, &[][..])));

let none: &[i32] = &[];
assert_eq!(none.split_last(), None);
```

<a id="method.split_last_mut"></a>

1.5.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#284)

#### `pub fn split_last_mut(&mut self) -> Option<(&mut T, &mut [T])>`

Returns the last and all the rest of the elements of the slice, or `None` if it is empty.

<a id="examples-7"></a>

##### [§](#examples-7)Examples

``` rust
let many = &mut [0, 1, 2];

if let Some((last, rest)) = many.split_last_mut() {
    *last = 3;
    rest[0] = 4;
    rest[1] = 5;
}
assert_eq!(many, &[4, 5, 3]);

let mut one = [42];
let (last, rest) = one.split_last_mut().unwrap();
assert_eq!(*last, 42);
assert!(rest.is_empty());

let none: &mut [i32] = &mut [];
assert!(none.split_last_mut().is_none());
```

<a id="method.last"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#303)

#### `pub fn last(&self) -> Option<&T>`

Returns the last element of the slice, or `None` if it is empty.

<a id="examples-8"></a>

##### [§](#examples-8)Examples

``` rust
let v = [10, 40, 30];
assert_eq!(Some(&30), v.last());

let w: &[i32] = &[];
assert_eq!(None, w.last());
```

<a id="method.last_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#326)

#### `pub fn last_mut(&mut self) -> Option<&mut T>`

Returns a mutable reference to the last item in the slice, or `None` if it is empty.

<a id="examples-9"></a>

##### [§](#examples-9)Examples

``` rust
let x = &mut [0, 1, 2];

if let Some(last) = x.last_mut() {
    *last = 10;
}
assert_eq!(x, &[0, 1, 10]);

let y: &mut [i32] = &mut [];
assert_eq!(None, y.last_mut());
```

<a id="method.first_chunk"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#349)

#### `pub fn first_chunk<const N: usize>(&self) -> Option<&[T; N]>`

Returns an array reference to the first `N` items in the slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-10"></a>

##### [§](#examples-10)Examples

``` rust
let u = [10, 40, 30];
assert_eq!(Some(&[10, 40]), u.first_chunk::<2>());

let v: &[i32] = &[10];
assert_eq!(None, v.first_chunk::<2>());

let w: &[i32] = &[];
assert_eq!(Some(&[]), w.first_chunk::<0>());
```

<a id="method.first_chunk_mut"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#379)

#### `pub fn first_chunk_mut<const N: usize>(&mut self) -> Option<&mut [T; N]>`

Returns a mutable array reference to the first `N` items in the slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-11"></a>

##### [§](#examples-11)Examples

``` rust
let x = &mut [0, 1, 2];

if let Some(first) = x.first_chunk_mut::<2>() {
    first[0] = 5;
    first[1] = 4;
}
assert_eq!(x, &[5, 4, 2]);

assert_eq!(None, x.first_chunk_mut::<4>());
```

<a id="method.split_first_chunk"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#409)

#### `pub fn split_first_chunk<const N: usize>(&self) -> Option<(&[T; N], &[T])>`

Returns an array reference to the first `N` items in the slice and the remaining slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-12"></a>

##### [§](#examples-12)Examples

``` rust
let x = &[0, 1, 2];

if let Some((first, elements)) = x.split_first_chunk::<2>() {
    assert_eq!(first, &[0, 1]);
    assert_eq!(elements, &[2]);
}

assert_eq!(None, x.split_first_chunk::<4>());
```

<a id="method.split_first_chunk_mut"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#439-441)

#### `pub fn split_first_chunk_mut<const N: usize>( &mut self, ) -> Option<(&mut [T; N], &mut [T])>`

Returns a mutable array reference to the first `N` items in the slice and the remaining slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-13"></a>

##### [§](#examples-13)Examples

``` rust
let x = &mut [0, 1, 2];

if let Some((first, elements)) = x.split_first_chunk_mut::<2>() {
    first[0] = 3;
    first[1] = 4;
    elements[0] = 5;
}
assert_eq!(x, &[3, 4, 5]);

assert_eq!(None, x.split_first_chunk_mut::<4>());
```

<a id="method.split_last_chunk"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#469)

#### `pub fn split_last_chunk<const N: usize>(&self) -> Option<(&[T], &[T; N])>`

Returns an array reference to the last `N` items in the slice and the remaining slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-14"></a>

##### [§](#examples-14)Examples

``` rust
let x = &[0, 1, 2];

if let Some((elements, last)) = x.split_last_chunk::<2>() {
    assert_eq!(elements, &[0]);
    assert_eq!(last, &[1, 2]);
}

assert_eq!(None, x.split_last_chunk::<4>());
```

<a id="method.split_last_chunk_mut"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#500-502)

#### `pub fn split_last_chunk_mut<const N: usize>( &mut self, ) -> Option<(&mut [T], &mut [T; N])>`

Returns a mutable array reference to the last `N` items in the slice and the remaining slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-15"></a>

##### [§](#examples-15)Examples

``` rust
let x = &mut [0, 1, 2];

if let Some((elements, last)) = x.split_last_chunk_mut::<2>() {
    last[0] = 3;
    last[1] = 4;
    elements[0] = 5;
}
assert_eq!(x, &[5, 3, 4]);

assert_eq!(None, x.split_last_chunk_mut::<4>());
```

<a id="method.last_chunk"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#531)

#### `pub fn last_chunk<const N: usize>(&self) -> Option<&[T; N]>`

Returns an array reference to the last `N` items in the slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-16"></a>

##### [§](#examples-16)Examples

``` rust
let u = [10, 40, 30];
assert_eq!(Some(&[40, 30]), u.last_chunk::<2>());

let v: &[i32] = &[10];
assert_eq!(None, v.last_chunk::<2>());

let w: &[i32] = &[];
assert_eq!(Some(&[]), w.last_chunk::<0>());
```

<a id="method.last_chunk_mut"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#561)

#### `pub fn last_chunk_mut<const N: usize>(&mut self) -> Option<&mut [T; N]>`

Returns a mutable array reference to the last `N` items in the slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-17"></a>

##### [§](#examples-17)Examples

``` rust
let x = &mut [0, 1, 2];

if let Some(last) = x.last_chunk_mut::<2>() {
    last[0] = 10;
    last[1] = 20;
}
assert_eq!(x, &[0, 10, 20]);

assert_eq!(None, x.last_chunk_mut::<4>());
```

<a id="method.get"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#594-596)

#### `pub fn get<I>(&self, index: I) -> Option<&<I as SliceIndex<[T]>>::Output>`

where I: [SliceIndex](https://doc.rust-lang.org/nightly/core/slice/index/trait.SliceIndex.html)\<[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\>,

Returns a reference to an element or subslice depending on the type of index.

- If given a position, returns a reference to the element at that position or `None` if out of bounds.
- If given a range, returns the subslice corresponding to that range, or `None` if out of bounds.

<a id="examples-18"></a>

##### [§](#examples-18)Examples

``` rust
let v = [10, 40, 30];
assert_eq!(Some(&40), v.get(1));
assert_eq!(Some(&[10, 40][..]), v.get(0..2));
assert_eq!(None, v.get(3));
assert_eq!(None, v.get(0..4));
```

<a id="method.get_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#622-624)

#### `pub fn get_mut<I>( &mut self, index: I, ) -> Option<&mut <I as SliceIndex<[T]>>::Output>`

where I: [SliceIndex](https://doc.rust-lang.org/nightly/core/slice/index/trait.SliceIndex.html)\<[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\>,

Returns a mutable reference to an element or subslice depending on the type of index (see [`get`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.get "method slice::get")) or `None` if the index is out of bounds.

<a id="examples-19"></a>

##### [§](#examples-19)Examples

``` rust
let x = &mut [0, 1, 2];

if let Some(elem) = x.get_mut(1) {
    *elem = 42;
}
assert_eq!(x, &[0, 42, 2]);
```

<a id="method.get_unchecked"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#662-664)

#### `pub unsafe fn get_unchecked<I>( &self, index: I, ) -> &<I as SliceIndex<[T]>>::Output`

where I: [SliceIndex](https://doc.rust-lang.org/nightly/core/slice/index/trait.SliceIndex.html)\<[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\>,

Returns a reference to an element or subslice, without doing bounds checking.

For a safe alternative see [`get`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.get "method slice::get").

<a id="safety"></a>

##### [§](#safety)Safety

Calling this method with an out-of-bounds index is *[undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)* even if the resulting reference is not used.

You can think of this like `.get(index).unwrap_unchecked()`. It’s UB to call `.get_unchecked(len)`, even if you immediately convert to a pointer. And it’s UB to call `.get_unchecked(..len + 1)`, `.get_unchecked(..=len)`, or similar.

<a id="examples-20"></a>

##### [§](#examples-20)Examples

``` rust
let x = &[1, 2, 4];

unsafe {
    assert_eq!(x.get_unchecked(1), &2);
}
```

<a id="method.get_unchecked_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#708-710)

#### `pub unsafe fn get_unchecked_mut<I>( &mut self, index: I, ) -> &mut <I as SliceIndex<[T]>>::Output`

where I: [SliceIndex](https://doc.rust-lang.org/nightly/core/slice/index/trait.SliceIndex.html)\<[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\>,

Returns a mutable reference to an element or subslice, without doing bounds checking.

For a safe alternative see [`get_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.get_mut "method slice::get_mut").

<a id="safety-1"></a>

##### [§](#safety-1)Safety

Calling this method with an out-of-bounds index is *[undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)* even if the resulting reference is not used.

You can think of this like `.get_mut(index).unwrap_unchecked()`. It’s UB to call `.get_unchecked_mut(len)`, even if you immediately convert to a pointer. And it’s UB to call `.get_unchecked_mut(..len + 1)`, `.get_unchecked_mut(..=len)`, or similar.

<a id="examples-21"></a>

##### [§](#examples-21)Examples

``` rust
let x = &mut [1, 2, 4];

unsafe {
    let elem = x.get_unchecked_mut(1);
    *elem = 13;
}
assert_eq!(x, &[1, 13, 4]);
```

<a id="method.as_ptr"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#750)

#### `pub fn as_ptr(&self) -> *const T`

Returns a raw pointer to the slice’s buffer.

The caller must ensure that the slice outlives the pointer this function returns, or else it will end up dangling.

The caller must also ensure that the memory the pointer (non-transitively) points to is never written to (except inside an `UnsafeCell`) using this pointer or any pointer derived from it. If you need to mutate the contents of the slice, use [`as_mut_ptr`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_mut_ptr "method slice::as_mut_ptr").

Modifying the container referenced by this slice may cause its buffer to be reallocated, which would also make any pointers to it invalid.

<a id="examples-22"></a>

##### [§](#examples-22)Examples

``` rust
let x = &[1, 2, 4];
let x_ptr = x.as_ptr();

unsafe {
    for i in 0..x.len() {
        assert_eq!(x.get_unchecked(i), &*x_ptr.add(i));
    }
}
```

<a id="method.as_mut_ptr"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#782)

#### `pub fn as_mut_ptr(&mut self) -> *mut T`

Returns an unsafe mutable pointer to the slice’s buffer.

The caller must ensure that the slice outlives the pointer this function returns, or else it will end up dangling.

Modifying the container referenced by this slice may cause its buffer to be reallocated, which would also make any pointers to it invalid.

<a id="examples-23"></a>

##### [§](#examples-23)Examples

``` rust
let x = &mut [1, 2, 4];
let x_ptr = x.as_mut_ptr();

unsafe {
    for i in 0..x.len() {
        *x_ptr.add(i) += 2;
    }
}
assert_eq!(x, &[3, 4, 6]);
```

<a id="method.as_ptr_range"></a>

1.48.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#818)

#### `pub fn as_ptr_range(&self) -> Range<*const T> ⓘ`

Returns the two raw pointers spanning the slice.

The returned range is half-open, which means that the end pointer points *one past* the last element of the slice. This way, an empty slice is represented by two equal pointers, and the difference between the two pointers represents the size of the slice.

See [`as_ptr`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_ptr "method slice::as_ptr") for warnings on using these pointers. The end pointer requires extra caution, as it does not point to a valid element in the slice.

This function is useful for interacting with foreign interfaces which use two pointers to refer to a range of elements in memory, as is common in C++.

It can also be useful to check if a pointer to an element refers to an element of this slice:

``` rust
let a = [1, 2, 3];
let x = &a[1] as *const _;
let y = &5 as *const _;

assert!(a.as_ptr_range().contains(&x));
assert!(!a.as_ptr_range().contains(&y));
```

<a id="method.as_mut_ptr_range"></a>

1.48.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#861)

#### `pub fn as_mut_ptr_range(&mut self) -> Range<*mut T> ⓘ`

Returns the two unsafe mutable pointers spanning the slice.

The returned range is half-open, which means that the end pointer points *one past* the last element of the slice. This way, an empty slice is represented by two equal pointers, and the difference between the two pointers represents the size of the slice.

See [`as_mut_ptr`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_mut_ptr "method slice::as_mut_ptr") for warnings on using these pointers. The end pointer requires extra caution, as it does not point to a valid element in the slice.

This function is useful for interacting with foreign interfaces which use two pointers to refer to a range of elements in memory, as is common in C++.

<a id="method.as_array"></a>

1.93.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#875)

#### `pub fn as_array<const N: usize>(&self) -> Option<&[T; N]>`

Gets a reference to the underlying array.

If `N` is not exactly equal to the length of `self`, then this method returns `None`.

<a id="method.as_mut_array"></a>

1.93.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#894)

#### `pub fn as_mut_array<const N: usize>(&mut self) -> Option<&mut [T; N]>`

Gets a mutable reference to the slice’s underlying array.

If `N` is not exactly equal to the length of `self`, then this method returns `None`.

<a id="method.swap"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#930)

#### `pub fn swap(&mut self, a: usize, b: usize)`

Swaps two elements in the slice.

If `a` equals `b`, it’s guaranteed that elements won’t change value.

<a id="arguments"></a>

##### [§](#arguments)Arguments

- a - The index of the first element
- b - The index of the second element

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics if `a` or `b` are out of bounds.

<a id="examples-24"></a>

##### [§](#examples-24)Examples

``` rust
let mut v = ["a", "b", "c", "d", "e"];
v.swap(2, 4);
assert!(v == ["a", "b", "e", "d", "c"]);
```

<a id="method.swap_unchecked"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#969)

#### `pub unsafe fn swap_unchecked(&mut self, a: usize, b: usize)`

🔬This is a nightly-only experimental API. (`slice_swap_unchecked`)

Swaps two elements in the slice, without doing bounds checking.

For a safe alternative see [`swap`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.swap "method slice::swap").

<a id="arguments-1"></a>

##### [§](#arguments-1)Arguments

- a - The index of the first element
- b - The index of the second element

<a id="safety-2"></a>

##### [§](#safety-2)Safety

Calling this method with an out-of-bounds index is *[undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)*. The caller has to ensure that `a < self.len()` and `b < self.len()`.

<a id="examples-25"></a>

##### [§](#examples-25)Examples

``` rust
#![feature(slice_swap_unchecked)]

let mut v = ["a", "b", "c", "d"];
// SAFETY: we know that 1 and 3 are both indices of the slice
unsafe { v.swap_unchecked(1, 3) };
assert!(v == ["a", "d", "c", "b"]);
```

<a id="method.reverse"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#999)

#### `pub fn reverse(&mut self)`

Reverses the order of elements in the slice, in place.

<a id="examples-26"></a>

##### [§](#examples-26)Examples

``` rust
let mut v = [1, 2, 3];
v.reverse();
assert!(v == [3, 2, 1]);
```

<a id="method.iter"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1061)

#### `pub fn iter(&self) -> Iter<'_, T> ⓘ`

Returns an iterator over the slice.

The iterator yields all items from start to end.

<a id="examples-27"></a>

##### [§](#examples-27)Examples

``` rust
let x = &[1, 2, 4];
let mut iterator = x.iter();

assert_eq!(iterator.next(), Some(&1));
assert_eq!(iterator.next(), Some(&2));
assert_eq!(iterator.next(), Some(&4));
assert_eq!(iterator.next(), None);
```

<a id="method.iter_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1081)

#### `pub fn iter_mut(&mut self) -> IterMut<'_, T> ⓘ`

Returns an iterator that allows modifying each value.

The iterator yields all items from start to end.

<a id="examples-28"></a>

##### [§](#examples-28)Examples

``` rust
let x = &mut [1, 2, 4];
for elem in x.iter_mut() {
    *elem += 2;
}
assert_eq!(x, &[3, 4, 6]);
```

<a id="method.windows"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1136)

#### `pub fn windows(&self, size: usize) -> Windows<'_, T> ⓘ`

Returns an iterator over all contiguous windows of length `size`. The windows overlap. If the slice is shorter than `size`, the iterator returns no values.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics if `size` is zero.

<a id="examples-29"></a>

##### [§](#examples-29)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.windows(3);
assert_eq!(iter.next().unwrap(), &['l', 'o', 'r']);
assert_eq!(iter.next().unwrap(), &['o', 'r', 'e']);
assert_eq!(iter.next().unwrap(), &['r', 'e', 'm']);
assert!(iter.next().is_none());
```

If the slice is shorter than `size`:

``` rust
let slice = ['f', 'o', 'o'];
let mut iter = slice.windows(4);
assert!(iter.next().is_none());
```

Because the [Iterator](https://doc.rust-lang.org/nightly/core/iter/traits/iterator/trait.Iterator.html "trait core::iter::traits::iterator::Iterator") trait cannot represent the required lifetimes, there is no `windows_mut` analog to `windows`; `[0,1,2].windows_mut(2).collect()` would violate [the rules of references](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#the-rules-of-references) (though a [LendingIterator](https://blog.rust-lang.org/2022/10/28/gats-stabilization.html) analog is possible). You can sometimes use [`Cell::as_slice_of_cells`](https://doc.rust-lang.org/nightly/core/cell/struct.Cell.html#method.as_slice_of_cells "method core::cell::Cell::as_slice_of_cells") in conjunction with `windows` instead:

``` rust
use std::cell::Cell;

let mut array = ['R', 'u', 's', 't', ' ', '2', '0', '1', '5'];
let slice = &mut array[..];
let slice_of_cells: &[Cell<char>] = Cell::from_mut(slice).as_slice_of_cells();
for w in slice_of_cells.windows(3) {
    Cell::swap(&w[0], &w[2]);
}
assert_eq!(array, ['s', 't', ' ', '2', '0', '1', '5', 'u', 'R']);
```

<a id="method.chunks"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1176)

#### `pub fn chunks(&self, chunk_size: usize) -> Chunks<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the beginning of the slice.

The chunks are slices and do not overlap. If `chunk_size` does not divide the length of the slice, then the last chunk will not have length `chunk_size`.

See [`chunks_exact`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_exact "method slice::chunks_exact") for a variant of this iterator that returns chunks of always exactly `chunk_size` elements, and [`rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks "method slice::rchunks") for the same iterator but starting at the end of the slice.

If your `chunk_size` is a constant, consider using [`as_chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_chunks "method slice::as_chunks") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics if `chunk_size` is zero.

<a id="examples-30"></a>

##### [§](#examples-30)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.chunks(2);
assert_eq!(iter.next().unwrap(), &['l', 'o']);
assert_eq!(iter.next().unwrap(), &['r', 'e']);
assert_eq!(iter.next().unwrap(), &['m']);
assert!(iter.next().is_none());
```

<a id="method.chunks_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1220)

#### `pub fn chunks_mut(&mut self, chunk_size: usize) -> ChunksMut<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the beginning of the slice.

The chunks are mutable slices, and do not overlap. If `chunk_size` does not divide the length of the slice, then the last chunk will not have length `chunk_size`.

See [`chunks_exact_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_exact_mut "method slice::chunks_exact_mut") for a variant of this iterator that returns chunks of always exactly `chunk_size` elements, and [`rchunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks_mut "method slice::rchunks_mut") for the same iterator but starting at the end of the slice.

If your `chunk_size` is a constant, consider using [`as_chunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_chunks_mut "method slice::as_chunks_mut") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

Panics if `chunk_size` is zero.

<a id="examples-31"></a>

##### [§](#examples-31)Examples

``` rust
let v = &mut [0, 0, 0, 0, 0];
let mut count = 1;

for chunk in v.chunks_mut(2) {
    for elem in chunk.iter_mut() {
        *elem += count;
    }
    count += 1;
}
assert_eq!(v, &[1, 1, 2, 2, 3]);
```

<a id="method.chunks_exact"></a>

1.31.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1263)

#### `pub fn chunks_exact(&self, chunk_size: usize) -> ChunksExact<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the beginning of the slice.

The chunks are slices and do not overlap. If `chunk_size` does not divide the length of the slice, then the last up to `chunk_size-1` elements will be omitted and can be retrieved from the `remainder` function of the iterator.

Due to each chunk having exactly `chunk_size` elements, the compiler can often optimize the resulting code better than in the case of [`chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks "method slice::chunks").

See [`chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks "method slice::chunks") for a variant of this iterator that also returns the remainder as a smaller chunk, and [`rchunks_exact`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks_exact "method slice::rchunks_exact") for the same iterator but starting at the end of the slice.

If your `chunk_size` is a constant, consider using [`as_chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_chunks "method slice::as_chunks") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics if `chunk_size` is zero.

<a id="examples-32"></a>

##### [§](#examples-32)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.chunks_exact(2);
assert_eq!(iter.next().unwrap(), &['l', 'o']);
assert_eq!(iter.next().unwrap(), &['r', 'e']);
assert!(iter.next().is_none());
assert_eq!(iter.remainder(), &['m']);
```

<a id="method.chunks_exact_mut"></a>

1.31.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1311)

#### `pub fn chunks_exact_mut(&mut self, chunk_size: usize) -> ChunksExactMut<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the beginning of the slice.

The chunks are mutable slices, and do not overlap. If `chunk_size` does not divide the length of the slice, then the last up to `chunk_size-1` elements will be omitted and can be retrieved from the `into_remainder` function of the iterator.

Due to each chunk having exactly `chunk_size` elements, the compiler can often optimize the resulting code better than in the case of [`chunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_mut "method slice::chunks_mut").

See [`chunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_mut "method slice::chunks_mut") for a variant of this iterator that also returns the remainder as a smaller chunk, and [`rchunks_exact_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks_exact_mut "method slice::rchunks_exact_mut") for the same iterator but starting at the end of the slice.

If your `chunk_size` is a constant, consider using [`as_chunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_chunks_mut "method slice::as_chunks_mut") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-11"></a>

##### [§](#panics-11)Panics

Panics if `chunk_size` is zero.

<a id="examples-33"></a>

##### [§](#examples-33)Examples

``` rust
let v = &mut [0, 0, 0, 0, 0];
let mut count = 1;

for chunk in v.chunks_exact_mut(2) {
    for elem in chunk.iter_mut() {
        *elem += count;
    }
    count += 1;
}
assert_eq!(v, &[1, 1, 2, 2, 0]);
```

<a id="method.as_chunks_unchecked"></a>

1.88.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1359-1361)

#### `pub unsafe fn as_chunks_unchecked<const N: usize>(&self) -> &[[T; N]]`

Splits the slice into a slice of `N`-element arrays, assuming that there’s no remainder.

This is the inverse operation to [`as_flattened`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_flattened "method slice::as_flattened").

As this is `unsafe`, consider whether you could use [`as_chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_chunks "method slice::as_chunks") or [`as_rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_rchunks "method slice::as_rchunks") instead, perhaps via something like `if let (chunks, []) = slice.as_chunks()` or `let (chunks, []) = slice.as_chunks() else { unreachable!() };`.

<a id="safety-3"></a>

##### [§](#safety-3)Safety

This may only be called when

- The slice splits exactly into `N`-element chunks (aka `self.len() % N == 0`).
- `N != 0`.

<a id="examples-34"></a>

##### [§](#examples-34)Examples

``` rust
let slice: &[char] = &['l', 'o', 'r', 'e', 'm', '!'];
let chunks: &[[char; 1]] =
    // SAFETY: 1-element chunks never have remainder
    unsafe { slice.as_chunks_unchecked() };
assert_eq!(chunks, &[['l'], ['o'], ['r'], ['e'], ['m'], ['!']]);
let chunks: &[[char; 3]] =
    // SAFETY: The slice length (6) is a multiple of 3
    unsafe { slice.as_chunks_unchecked() };
assert_eq!(chunks, &[['l', 'o', 'r'], ['e', 'm', '!']]);

// These would be unsound:
// let chunks: &[[_; 5]] = slice.as_chunks_unchecked() // The slice length is not a multiple of 5
// let chunks: &[[_; 0]] = slice.as_chunks_unchecked() // Zero-length chunks are never allowed
```

<a id="method.as_chunks"></a>

1.88.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1419)

#### `pub fn as_chunks<const N: usize>(&self) -> (&[[T; N]], &[T])`

Splits the slice into a slice of `N`-element arrays, starting at the beginning of the slice, and a remainder slice with length strictly less than `N`.

The remainder is meaningful in the division sense. Given `let (chunks, remainder) = slice.as_chunks()`, then:

- `chunks.len()` equals `slice.len() / N`,
- `remainder.len()` equals `slice.len() % N`, and
- `slice.len()` equals `chunks.len() * N + remainder.len()`.

You can flatten the chunks back into a slice-of-`T` with [`as_flattened`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_flattened "method slice::as_flattened").

<a id="panics-12"></a>

##### [§](#panics-12)Panics

Panics if `N` is zero.

Note that this check is against a const generic parameter, not a runtime value, and thus a particular monomorphization will either always panic or it will never panic.

<a id="examples-35"></a>

##### [§](#examples-35)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let (chunks, remainder) = slice.as_chunks();
assert_eq!(chunks, &[['l', 'o'], ['r', 'e']]);
assert_eq!(remainder, &['m']);
```

If you expect the slice to be an exact multiple, you can combine `let`-`else` with an empty slice pattern:

``` rust
let slice = ['R', 'u', 's', 't'];
let (chunks, []) = slice.as_chunks::<2>() else {
    panic!("slice didn't have even length")
};
assert_eq!(chunks, &[['R', 'u'], ['s', 't']]);
```

<a id="method.as_rchunks"></a>

1.88.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1466)

#### `pub fn as_rchunks<const N: usize>(&self) -> (&[T], &[[T; N]])`

Splits the slice into a slice of `N`-element arrays, starting at the end of the slice, and a remainder slice with length strictly less than `N`.

The remainder is meaningful in the division sense. Given `let (remainder, chunks) = slice.as_rchunks()`, then:

- `remainder.len()` equals `slice.len() % N`,
- `chunks.len()` equals `slice.len() / N`, and
- `slice.len()` equals `chunks.len() * N + remainder.len()`.

You can flatten the chunks back into a slice-of-`T` with [`as_flattened`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_flattened "method slice::as_flattened").

<a id="panics-13"></a>

##### [§](#panics-13)Panics

Panics if `N` is zero.

Note that this check is against a const generic parameter, not a runtime value, and thus a particular monomorphization will either always panic or it will never panic.

<a id="examples-36"></a>

##### [§](#examples-36)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let (remainder, chunks) = slice.as_rchunks();
assert_eq!(remainder, &['l']);
assert_eq!(chunks, &[['o', 'r'], ['e', 'm']]);
```

<a id="method.as_chunks_unchecked_mut"></a>

1.88.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1521-1523)

#### `pub unsafe fn as_chunks_unchecked_mut<const N: usize>( &mut self, ) -> &mut [[T; N]]`

Splits the slice into a slice of `N`-element arrays, assuming that there’s no remainder.

This is the inverse operation to [`as_flattened_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_flattened_mut "method slice::as_flattened_mut").

As this is `unsafe`, consider whether you could use [`as_chunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_chunks_mut "method slice::as_chunks_mut") or [`as_rchunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_rchunks_mut "method slice::as_rchunks_mut") instead, perhaps via something like `if let (chunks, []) = slice.as_chunks_mut()` or `let (chunks, []) = slice.as_chunks_mut() else { unreachable!() };`.

<a id="safety-4"></a>

##### [§](#safety-4)Safety

This may only be called when

- The slice splits exactly into `N`-element chunks (aka `self.len() % N == 0`).
- `N != 0`.

<a id="examples-37"></a>

##### [§](#examples-37)Examples

``` rust
let slice: &mut [char] = &mut ['l', 'o', 'r', 'e', 'm', '!'];
let chunks: &mut [[char; 1]] =
    // SAFETY: 1-element chunks never have remainder
    unsafe { slice.as_chunks_unchecked_mut() };
chunks[0] = ['L'];
assert_eq!(chunks, &[['L'], ['o'], ['r'], ['e'], ['m'], ['!']]);
let chunks: &mut [[char; 3]] =
    // SAFETY: The slice length (6) is a multiple of 3
    unsafe { slice.as_chunks_unchecked_mut() };
chunks[1] = ['a', 'x', '?'];
assert_eq!(slice, &['L', 'o', 'r', 'a', 'x', '?']);

// These would be unsound:
// let chunks: &[[_; 5]] = slice.as_chunks_unchecked_mut() // The slice length is not a multiple of 5
// let chunks: &[[_; 0]] = slice.as_chunks_unchecked_mut() // Zero-length chunks are never allowed
```

<a id="method.as_chunks_mut"></a>

1.88.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1577-1579)

#### `pub fn as_chunks_mut<const N: usize>(&mut self) -> (&mut [[T; N]], &mut [T])`

Splits the slice into a slice of `N`-element arrays, starting at the beginning of the slice, and a remainder slice with length strictly less than `N`.

The remainder is meaningful in the division sense. Given `let (chunks, remainder) = slice.as_chunks_mut()`, then:

- `chunks.len()` equals `slice.len() / N`,
- `remainder.len()` equals `slice.len() % N`, and
- `slice.len()` equals `chunks.len() * N + remainder.len()`.

You can flatten the chunks back into a slice-of-`T` with [`as_flattened_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_flattened_mut "method slice::as_flattened_mut").

<a id="panics-14"></a>

##### [§](#panics-14)Panics

Panics if `N` is zero.

Note that this check is against a const generic parameter, not a runtime value, and thus a particular monomorphization will either always panic or it will never panic.

<a id="examples-38"></a>

##### [§](#examples-38)Examples

``` rust
let v = &mut [0, 0, 0, 0, 0];
let mut count = 1;

let (chunks, remainder) = v.as_chunks_mut();
remainder[0] = 9;
for chunk in chunks {
    *chunk = [count; 2];
    count += 1;
}
assert_eq!(v, &[1, 1, 2, 2, 9]);
```

<a id="method.as_rchunks_mut"></a>

1.88.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1632-1634)

#### `pub fn as_rchunks_mut<const N: usize>(&mut self) -> (&mut [T], &mut [[T; N]])`

Splits the slice into a slice of `N`-element arrays, starting at the end of the slice, and a remainder slice with length strictly less than `N`.

The remainder is meaningful in the division sense. Given `let (remainder, chunks) = slice.as_rchunks_mut()`, then:

- `remainder.len()` equals `slice.len() % N`,
- `chunks.len()` equals `slice.len() / N`, and
- `slice.len()` equals `chunks.len() * N + remainder.len()`.

You can flatten the chunks back into a slice-of-`T` with [`as_flattened_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_flattened_mut "method slice::as_flattened_mut").

<a id="panics-15"></a>

##### [§](#panics-15)Panics

Panics if `N` is zero.

Note that this check is against a const generic parameter, not a runtime value, and thus a particular monomorphization will either always panic or it will never panic.

<a id="examples-39"></a>

##### [§](#examples-39)Examples

``` rust
let v = &mut [0, 0, 0, 0, 0];
let mut count = 1;

let (remainder, chunks) = v.as_rchunks_mut();
remainder[0] = 9;
for chunk in chunks {
    *chunk = [count; 2];
    count += 1;
}
assert_eq!(v, &[9, 1, 1, 2, 2]);
```

<a id="method.array_windows"></a>

1.94.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1675-1677)

#### `pub fn array_windows<const N: usize>(&self) -> ArrayWindows<'_, T, N> ⓘ`

Returns an iterator over overlapping windows of `N` elements of a slice, starting at the beginning of the slice.

This is the const generic equivalent of [`windows`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.windows "method slice::windows").

If `N` is greater than the size of the slice, it will return no windows.

<a id="panics-16"></a>

##### [§](#panics-16)Panics

Panics if `N` is zero.

Note that this check is against a const generic parameter, not a runtime value, and thus a particular monomorphization will either always panic or it will never panic.

<a id="examples-40"></a>

##### [§](#examples-40)Examples

``` rust
let slice = [0, 1, 2, 3];
let mut iter = slice.array_windows();
assert_eq!(iter.next().unwrap(), &[0, 1]);
assert_eq!(iter.next().unwrap(), &[1, 2]);
assert_eq!(iter.next().unwrap(), &[2, 3]);
assert!(iter.next().is_none());
```

<a id="method.rchunks"></a>

1.31.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1717)

#### `pub fn rchunks(&self, chunk_size: usize) -> RChunks<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the end of the slice.

The chunks are slices and do not overlap. If `chunk_size` does not divide the length of the slice, then the last chunk will not have length `chunk_size`.

See [`rchunks_exact`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks_exact "method slice::rchunks_exact") for a variant of this iterator that returns chunks of always exactly `chunk_size` elements, and [`chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks "method slice::chunks") for the same iterator but starting at the beginning of the slice.

If your `chunk_size` is a constant, consider using [`as_rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_rchunks "method slice::as_rchunks") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-17"></a>

##### [§](#panics-17)Panics

Panics if `chunk_size` is zero.

<a id="examples-41"></a>

##### [§](#examples-41)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.rchunks(2);
assert_eq!(iter.next().unwrap(), &['e', 'm']);
assert_eq!(iter.next().unwrap(), &['o', 'r']);
assert_eq!(iter.next().unwrap(), &['l']);
assert!(iter.next().is_none());
```

<a id="method.rchunks_mut"></a>

1.31.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1761)

#### `pub fn rchunks_mut(&mut self, chunk_size: usize) -> RChunksMut<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the end of the slice.

The chunks are mutable slices, and do not overlap. If `chunk_size` does not divide the length of the slice, then the last chunk will not have length `chunk_size`.

See [`rchunks_exact_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks_exact_mut "method slice::rchunks_exact_mut") for a variant of this iterator that returns chunks of always exactly `chunk_size` elements, and [`chunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_mut "method slice::chunks_mut") for the same iterator but starting at the beginning of the slice.

If your `chunk_size` is a constant, consider using [`as_rchunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_rchunks_mut "method slice::as_rchunks_mut") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-18"></a>

##### [§](#panics-18)Panics

Panics if `chunk_size` is zero.

<a id="examples-42"></a>

##### [§](#examples-42)Examples

``` rust
let v = &mut [0, 0, 0, 0, 0];
let mut count = 1;

for chunk in v.rchunks_mut(2) {
    for elem in chunk.iter_mut() {
        *elem += count;
    }
    count += 1;
}
assert_eq!(v, &[3, 2, 2, 1, 1]);
```

<a id="method.rchunks_exact"></a>

1.31.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1806)

#### `pub fn rchunks_exact(&self, chunk_size: usize) -> RChunksExact<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the end of the slice.

The chunks are slices and do not overlap. If `chunk_size` does not divide the length of the slice, then the last up to `chunk_size-1` elements will be omitted and can be retrieved from the `remainder` function of the iterator.

Due to each chunk having exactly `chunk_size` elements, the compiler can often optimize the resulting code better than in the case of [`rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks "method slice::rchunks").

See [`rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks "method slice::rchunks") for a variant of this iterator that also returns the remainder as a smaller chunk, and [`chunks_exact`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_exact "method slice::chunks_exact") for the same iterator but starting at the beginning of the slice.

If your `chunk_size` is a constant, consider using [`as_rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_rchunks "method slice::as_rchunks") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-19"></a>

##### [§](#panics-19)Panics

Panics if `chunk_size` is zero.

<a id="examples-43"></a>

##### [§](#examples-43)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.rchunks_exact(2);
assert_eq!(iter.next().unwrap(), &['e', 'm']);
assert_eq!(iter.next().unwrap(), &['o', 'r']);
assert!(iter.next().is_none());
assert_eq!(iter.remainder(), &['l']);
```

<a id="method.rchunks_exact_mut"></a>

1.31.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1855)

#### `pub fn rchunks_exact_mut(&mut self, chunk_size: usize) -> RChunksExactMut<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the end of the slice.

The chunks are mutable slices, and do not overlap. If `chunk_size` does not divide the length of the slice, then the last up to `chunk_size-1` elements will be omitted and can be retrieved from the `into_remainder` function of the iterator.

Due to each chunk having exactly `chunk_size` elements, the compiler can often optimize the resulting code better than in the case of [`chunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_mut "method slice::chunks_mut").

See [`rchunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks_mut "method slice::rchunks_mut") for a variant of this iterator that also returns the remainder as a smaller chunk, and [`chunks_exact_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_exact_mut "method slice::chunks_exact_mut") for the same iterator but starting at the beginning of the slice.

If your `chunk_size` is a constant, consider using [`as_rchunks_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_rchunks_mut "method slice::as_rchunks_mut") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-20"></a>

##### [§](#panics-20)Panics

Panics if `chunk_size` is zero.

<a id="examples-44"></a>

##### [§](#examples-44)Examples

``` rust
let v = &mut [0, 0, 0, 0, 0];
let mut count = 1;

for chunk in v.rchunks_exact_mut(2) {
    for elem in chunk.iter_mut() {
        *elem += count;
    }
    count += 1;
}
assert_eq!(v, &[0, 2, 2, 1, 1]);
```

<a id="method.chunk_by"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1895-1897)

#### `pub fn chunk_by<F>(&self, pred: F) -> ChunkBy<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over the slice producing non-overlapping runs of elements using the predicate to separate them.

The predicate is called for every pair of consecutive elements, meaning that it is called on `slice[0]` and `slice[1]`, followed by `slice[1]` and `slice[2]`, and so on.

<a id="examples-45"></a>

##### [§](#examples-45)Examples

``` rust
let slice = &[1, 1, 1, 3, 3, 2, 2, 2];

let mut iter = slice.chunk_by(|a, b| a == b);

assert_eq!(iter.next(), Some(&[1, 1, 1][..]));
assert_eq!(iter.next(), Some(&[3, 3][..]));
assert_eq!(iter.next(), Some(&[2, 2, 2][..]));
assert_eq!(iter.next(), None);
```

This method can be used to extract the sorted subslices:

``` rust
let slice = &[1, 1, 2, 3, 2, 3, 2, 3, 4];

let mut iter = slice.chunk_by(|a, b| a <= b);

assert_eq!(iter.next(), Some(&[1, 1, 2, 3][..]));
assert_eq!(iter.next(), Some(&[2, 3][..]));
assert_eq!(iter.next(), Some(&[2, 3, 4][..]));
assert_eq!(iter.next(), None);
```

<a id="method.chunk_by_mut"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1937-1939)

#### `pub fn chunk_by_mut<F>(&mut self, pred: F) -> ChunkByMut<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over the slice producing non-overlapping mutable runs of elements using the predicate to separate them.

The predicate is called for every pair of consecutive elements, meaning that it is called on `slice[0]` and `slice[1]`, followed by `slice[1]` and `slice[2]`, and so on.

<a id="examples-46"></a>

##### [§](#examples-46)Examples

``` rust
let slice = &mut [1, 1, 1, 3, 3, 2, 2, 2];

let mut iter = slice.chunk_by_mut(|a, b| a == b);

assert_eq!(iter.next(), Some(&mut [1, 1, 1][..]));
assert_eq!(iter.next(), Some(&mut [3, 3][..]));
assert_eq!(iter.next(), Some(&mut [2, 2, 2][..]));
assert_eq!(iter.next(), None);
```

This method can be used to extract the sorted subslices:

``` rust
let slice = &mut [1, 1, 2, 3, 2, 3, 2, 3, 4];

let mut iter = slice.chunk_by_mut(|a, b| a <= b);

assert_eq!(iter.next(), Some(&mut [1, 1, 2, 3][..]));
assert_eq!(iter.next(), Some(&mut [2, 3][..]));
assert_eq!(iter.next(), Some(&mut [2, 3, 4][..]));
assert_eq!(iter.next(), None);
```

<a id="method.split_at"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1983)

#### `pub fn split_at(&self, mid: usize) -> (&[T], &[T])`

Divides one slice into two at an index.

The first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

<a id="panics-21"></a>

##### [§](#panics-21)Panics

Panics if `mid > len`. For a non-panicking alternative see [`split_at_checked`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at_checked "method slice::split_at_checked").

<a id="examples-47"></a>

##### [§](#examples-47)Examples

``` rust
let v = ['a', 'b', 'c'];

{
   let (left, right) = v.split_at(0);
   assert_eq!(left, []);
   assert_eq!(right, ['a', 'b', 'c']);
}

{
    let (left, right) = v.split_at(2);
    assert_eq!(left, ['a', 'b']);
    assert_eq!(right, ['c']);
}

{
    let (left, right) = v.split_at(3);
    assert_eq!(left, ['a', 'b', 'c']);
    assert_eq!(right, []);
}
```

<a id="method.split_at_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2017)

#### `pub fn split_at_mut(&mut self, mid: usize) -> (&mut [T], &mut [T])`

Divides one mutable slice into two at an index.

The first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

<a id="panics-22"></a>

##### [§](#panics-22)Panics

Panics if `mid > len`. For a non-panicking alternative see [`split_at_mut_checked`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at_mut_checked "method slice::split_at_mut_checked").

<a id="examples-48"></a>

##### [§](#examples-48)Examples

``` rust
let mut v = [1, 0, 3, 0, 5, 6];
let (left, right) = v.split_at_mut(2);
assert_eq!(left, [1, 0]);
assert_eq!(right, [3, 0, 5, 6]);
left[1] = 2;
right[1] = 4;
assert_eq!(v, [1, 2, 3, 4, 5, 6]);
```

<a id="method.split_at_unchecked"></a>

1.79.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2069)

#### `pub unsafe fn split_at_unchecked(&self, mid: usize) -> (&[T], &[T])`

Divides one slice into two at an index, without doing bounds checking.

The first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

For a safe alternative see [`split_at`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at "method slice::split_at").

<a id="safety-5"></a>

##### [§](#safety-5)Safety

Calling this method with an out-of-bounds index is *[undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)* even if the resulting reference is not used. The caller has to ensure that `0 <= mid <= self.len()`.

<a id="examples-49"></a>

##### [§](#examples-49)Examples

``` rust
let v = ['a', 'b', 'c'];

unsafe {
   let (left, right) = v.split_at_unchecked(0);
   assert_eq!(left, []);
   assert_eq!(right, ['a', 'b', 'c']);
}

unsafe {
    let (left, right) = v.split_at_unchecked(2);
    assert_eq!(left, ['a', 'b']);
    assert_eq!(right, ['c']);
}

unsafe {
    let (left, right) = v.split_at_unchecked(3);
    assert_eq!(left, ['a', 'b', 'c']);
    assert_eq!(right, []);
}
```

<a id="method.split_at_mut_unchecked"></a>

1.79.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2123)

#### `pub unsafe fn split_at_mut_unchecked( &mut self, mid: usize, ) -> (&mut [T], &mut [T])`

Divides one mutable slice into two at an index, without doing bounds checking.

The first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

For a safe alternative see [`split_at_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at_mut "method slice::split_at_mut").

<a id="safety-6"></a>

##### [§](#safety-6)Safety

Calling this method with an out-of-bounds index is *[undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)* even if the resulting reference is not used. The caller has to ensure that `0 <= mid <= self.len()`.

<a id="examples-50"></a>

##### [§](#examples-50)Examples

``` rust
let mut v = [1, 0, 3, 0, 5, 6];
// scoped to restrict the lifetime of the borrows
unsafe {
    let (left, right) = v.split_at_mut_unchecked(2);
    assert_eq!(left, [1, 0]);
    assert_eq!(right, [3, 0, 5, 6]);
    left[1] = 2;
    right[1] = 4;
}
assert_eq!(v, [1, 2, 3, 4, 5, 6]);
```

<a id="method.split_at_checked"></a>

1.80.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2184)

#### `pub fn split_at_checked(&self, mid: usize) -> Option<(&[T], &[T])>`

Divides one slice into two at an index, returning `None` if the slice is too short.

If `mid ≤ len`, returns a pair of slices where the first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

Otherwise, if `mid > len`, returns `None`.

<a id="examples-51"></a>

##### [§](#examples-51)Examples

``` rust
let v = [1, -2, 3, -4, 5, -6];

{
   let (left, right) = v.split_at_checked(0).unwrap();
   assert_eq!(left, []);
   assert_eq!(right, [1, -2, 3, -4, 5, -6]);
}

{
    let (left, right) = v.split_at_checked(2).unwrap();
    assert_eq!(left, [1, -2]);
    assert_eq!(right, [3, -4, 5, -6]);
}

{
    let (left, right) = v.split_at_checked(6).unwrap();
    assert_eq!(left, [1, -2, 3, -4, 5, -6]);
    assert_eq!(right, []);
}

assert_eq!(None, v.split_at_checked(7));
```

<a id="method.split_at_mut_checked"></a>

1.80.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2223)

#### `pub fn split_at_mut_checked( &mut self, mid: usize, ) -> Option<(&mut [T], &mut [T])>`

Divides one mutable slice into two at an index, returning `None` if the slice is too short.

If `mid ≤ len`, returns a pair of slices where the first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

Otherwise, if `mid > len`, returns `None`.

<a id="examples-52"></a>

##### [§](#examples-52)Examples

``` rust
let mut v = [1, 0, 3, 0, 5, 6];

if let Some((left, right)) = v.split_at_mut_checked(2) {
    assert_eq!(left, [1, 0]);
    assert_eq!(right, [3, 0, 5, 6]);
    left[1] = 2;
    right[1] = 4;
}
assert_eq!(v, [1, 2, 3, 4, 5, 6]);

assert_eq!(None, v.split_at_mut_checked(7));
```

<a id="method.split"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2275-2277)

#### `pub fn split<F>(&self, pred: F) -> Split<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred`. The matched element is not contained in the subslices.

<a id="examples-53"></a>

##### [§](#examples-53)Examples

``` rust
let slice = [10, 40, 33, 20];
let mut iter = slice.split(|num| num % 3 == 0);

assert_eq!(iter.next().unwrap(), &[10, 40]);
assert_eq!(iter.next().unwrap(), &[20]);
assert!(iter.next().is_none());
```

If the first element is matched, an empty slice will be the first item returned by the iterator. Similarly, if the last element in the slice is matched, an empty slice will be the last item returned by the iterator:

``` rust
let slice = [10, 40, 33];
let mut iter = slice.split(|num| num % 3 == 0);

assert_eq!(iter.next().unwrap(), &[10, 40]);
assert_eq!(iter.next().unwrap(), &[]);
assert!(iter.next().is_none());
```

If two matched elements are directly adjacent, an empty slice will be present between them:

``` rust
let slice = [10, 6, 33, 20];
let mut iter = slice.split(|num| num % 3 == 0);

assert_eq!(iter.next().unwrap(), &[10]);
assert_eq!(iter.next().unwrap(), &[]);
assert_eq!(iter.next().unwrap(), &[20]);
assert!(iter.next().is_none());
```

<a id="method.split_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2297-2299)

#### `pub fn split_mut<F>(&mut self, pred: F) -> SplitMut<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over mutable subslices separated by elements that match `pred`. The matched element is not contained in the subslices.

<a id="examples-54"></a>

##### [§](#examples-54)Examples

``` rust
let mut v = [10, 40, 30, 20, 60, 50];

for group in v.split_mut(|num| *num % 3 == 0) {
    group[0] = 1;
}
assert_eq!(v, [1, 40, 30, 1, 60, 1]);
```

<a id="method.split_inclusive"></a>

1.51.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2333-2335)

#### `pub fn split_inclusive<F>(&self, pred: F) -> SplitInclusive<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred`. The matched element is contained in the end of the previous subslice as a terminator.

<a id="examples-55"></a>

##### [§](#examples-55)Examples

``` rust
let slice = [10, 40, 33, 20];
let mut iter = slice.split_inclusive(|num| num % 3 == 0);

assert_eq!(iter.next().unwrap(), &[10, 40, 33]);
assert_eq!(iter.next().unwrap(), &[20]);
assert!(iter.next().is_none());
```

If the last element of the slice is matched, that element will be considered the terminator of the preceding slice. That slice will be the last item returned by the iterator.

``` rust
let slice = [3, 10, 40, 33];
let mut iter = slice.split_inclusive(|num| num % 3 == 0);

assert_eq!(iter.next().unwrap(), &[3]);
assert_eq!(iter.next().unwrap(), &[10, 40, 33]);
assert!(iter.next().is_none());
```

<a id="method.split_inclusive_mut"></a>

1.51.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2357-2359)

#### `pub fn split_inclusive_mut<F>(&mut self, pred: F) -> SplitInclusiveMut<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over mutable subslices separated by elements that match `pred`. The matched element is contained in the previous subslice as a terminator.

<a id="examples-56"></a>

##### [§](#examples-56)Examples

``` rust
let mut v = [10, 40, 30, 20, 60, 50];

for group in v.split_inclusive_mut(|num| *num % 3 == 0) {
    let terminator_idx = group.len()-1;
    group[terminator_idx] = 1;
}
assert_eq!(v, [10, 40, 1, 20, 1, 1]);
```

<a id="method.rsplit"></a>

1.27.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2393-2395)

#### `pub fn rsplit<F>(&self, pred: F) -> RSplit<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred`, starting at the end of the slice and working backwards. The matched element is not contained in the subslices.

<a id="examples-57"></a>

##### [§](#examples-57)Examples

``` rust
let slice = [11, 22, 33, 0, 44, 55];
let mut iter = slice.rsplit(|num| *num == 0);

assert_eq!(iter.next().unwrap(), &[44, 55]);
assert_eq!(iter.next().unwrap(), &[11, 22, 33]);
assert_eq!(iter.next(), None);
```

As with `split()`, if the first or last element is matched, an empty slice will be the first (or last) item returned by the iterator.

``` rust
let v = &[0, 1, 1, 2, 3, 5, 8];
let mut it = v.rsplit(|n| *n % 2 == 0);
assert_eq!(it.next().unwrap(), &[]);
assert_eq!(it.next().unwrap(), &[3, 5]);
assert_eq!(it.next().unwrap(), &[1, 1]);
assert_eq!(it.next().unwrap(), &[]);
assert_eq!(it.next(), None);
```

<a id="method.rsplit_mut"></a>

1.27.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2419-2421)

#### `pub fn rsplit_mut<F>(&mut self, pred: F) -> RSplitMut<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over mutable subslices separated by elements that match `pred`, starting at the end of the slice and working backwards. The matched element is not contained in the subslices.

<a id="examples-58"></a>

##### [§](#examples-58)Examples

``` rust
let mut v = [100, 400, 300, 200, 600, 500];

let mut count = 0;
for group in v.rsplit_mut(|num| *num % 3 == 0) {
    count += 1;
    group[0] = count;
}
assert_eq!(v, [3, 400, 300, 2, 600, 1]);
```

<a id="method.splitn"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2447-2449)

#### `pub fn splitn<F>(&self, n: usize, pred: F) -> SplitN<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred`, limited to returning at most `n` items. The matched element is not contained in the subslices.

The last element returned, if any, will contain the remainder of the slice.

<a id="examples-59"></a>

##### [§](#examples-59)Examples

Print the slice split once by numbers divisible by 3 (i.e., `[10, 40]`, `[20, 60, 50]`):

``` rust
let v = [10, 40, 30, 20, 60, 50];

for group in v.splitn(2, |num| *num % 3 == 0) {
    println!("{group:?}");
}
```

<a id="method.splitn_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2473-2475)

#### `pub fn splitn_mut<F>(&mut self, n: usize, pred: F) -> SplitNMut<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over mutable subslices separated by elements that match `pred`, limited to returning at most `n` items. The matched element is not contained in the subslices.

The last element returned, if any, will contain the remainder of the slice.

<a id="examples-60"></a>

##### [§](#examples-60)Examples

``` rust
let mut v = [10, 40, 30, 20, 60, 50];

for group in v.splitn_mut(2, |num| *num % 3 == 0) {
    group[0] = 1;
}
assert_eq!(v, [1, 40, 30, 1, 60, 50]);
```

<a id="method.rsplitn"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2502-2504)

#### `pub fn rsplitn<F>(&self, n: usize, pred: F) -> RSplitN<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred` limited to returning at most `n` items. This starts at the end of the slice and works backwards. The matched element is not contained in the subslices.

The last element returned, if any, will contain the remainder of the slice.

<a id="examples-61"></a>

##### [§](#examples-61)Examples

Print the slice split once, starting from the end, by numbers divisible by 3 (i.e., `[50]`, `[10, 40, 30, 20]`):

``` rust
let v = [10, 40, 30, 20, 60, 50];

for group in v.rsplitn(2, |num| *num % 3 == 0) {
    println!("{group:?}");
}
```

<a id="method.rsplitn_mut"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2529-2531)

#### `pub fn rsplitn_mut<F>(&mut self, n: usize, pred: F) -> RSplitNMut<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred` limited to returning at most `n` items. This starts at the end of the slice and works backwards. The matched element is not contained in the subslices.

The last element returned, if any, will contain the remainder of the slice.

<a id="examples-62"></a>

##### [§](#examples-62)Examples

``` rust
let mut s = [10, 40, 30, 20, 60, 50];

for group in s.rsplitn_mut(2, |num| *num % 3 == 0) {
    group[0] = 1;
}
assert_eq!(s, [1, 40, 30, 20, 60, 1]);
```

<a id="method.split_once"></a>

1.101.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2555-2557)

#### `pub fn split_once<F>(&self, pred: F) -> Option<(&[T], &[T])>`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Splits the slice on the first element that matches the specified predicate.

If any matching elements are present in the slice, returns the prefix before the match and suffix after. The matching element itself is not included. If no elements match, returns `None`.

<a id="examples-63"></a>

##### [§](#examples-63)Examples

``` rust
let s = [1, 2, 3, 2, 4];
assert_eq!(s.split_once(|&x| x == 2), Some((
    &[1][..],
    &[3, 2, 4][..]
)));
assert_eq!(s.split_once(|&x| x == 0), None);
```

<a id="method.rsplit_once"></a>

1.101.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2583-2585)

#### `pub fn rsplit_once<F>(&self, pred: F) -> Option<(&[T], &[T])>`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Splits the slice on the last element that matches the specified predicate.

If any matching elements are present in the slice, returns the prefix before the match and suffix after. The matching element itself is not included. If no elements match, returns `None`.

<a id="examples-64"></a>

##### [§](#examples-64)Examples

``` rust
let s = [1, 2, 3, 2, 4];
assert_eq!(s.rsplit_once(|&x| x == 2), Some((
    &[1, 2, 3][..],
    &[4][..]
)));
assert_eq!(s.rsplit_once(|&x| x == 0), None);
```

<a id="method.contains"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2620-2622)

#### `pub fn contains(&self, x: &T) -> bool`

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

Returns `true` if the slice contains an element with the given value.

This operation is *O*(*n*).

Note that if you have a sorted slice, [`binary_search`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search "method slice::binary_search") may be faster.

<a id="examples-65"></a>

##### [§](#examples-65)Examples

``` rust
let v = [10, 40, 30];
assert!(v.contains(&30));
assert!(!v.contains(&50));
```

If you do not have a `&T`, but some other value that you can compare with one (for example, `String` implements `PartialEq<str>`), you can use `iter().any`:

``` rust
let v = [String::from("hello"), String::from("world")]; // slice of `String`
assert!(v.iter().any(|e| e == "hello")); // search with `&str`
assert!(!v.iter().any(|e| e == "hi"));
```

<a id="method.starts_with"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2650-2652)

#### `pub fn starts_with(&self, needle: &[T]) -> bool`

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

Returns `true` if `needle` is a prefix of the slice or equal to the slice.

<a id="examples-66"></a>

##### [§](#examples-66)Examples

``` rust
let v = [10, 40, 30];
assert!(v.starts_with(&[10]));
assert!(v.starts_with(&[10, 40]));
assert!(v.starts_with(&v));
assert!(!v.starts_with(&[50]));
assert!(!v.starts_with(&[10, 50]));
```

Always returns `true` if `needle` is an empty slice:

``` rust
let v = &[10, 40, 30];
assert!(v.starts_with(&[]));
let v: &[u8] = &[];
assert!(v.starts_with(&[]));
```

<a id="method.ends_with"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2681-2683)

#### `pub fn ends_with(&self, needle: &[T]) -> bool`

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

Returns `true` if `needle` is a suffix of the slice or equal to the slice.

<a id="examples-67"></a>

##### [§](#examples-67)Examples

``` rust
let v = [10, 40, 30];
assert!(v.ends_with(&[30]));
assert!(v.ends_with(&[40, 30]));
assert!(v.ends_with(&v));
assert!(!v.ends_with(&[50]));
assert!(!v.ends_with(&[50, 30]));
```

Always returns `true` if `needle` is an empty slice:

``` rust
let v = &[10, 40, 30];
assert!(v.ends_with(&[]));
let v: &[u8] = &[];
assert!(v.ends_with(&[]));
```

<a id="method.strip_prefix"></a>

1.51.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2713-2715)

#### `pub fn strip_prefix<P>(&self, prefix: &P) -> Option<&[T]>`

where P: [SlicePattern](https://doc.rust-lang.org/nightly/core/slice/trait.SlicePattern.html)\<Item = T\> + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

Returns a subslice with the prefix removed.

If the slice starts with `prefix`, returns the subslice after the prefix, wrapped in `Some`. If `prefix` is empty, simply returns the original slice. If `prefix` is equal to the original slice, returns an empty slice.

If the slice does not start with `prefix`, returns `None`.

<a id="examples-68"></a>

##### [§](#examples-68)Examples

``` rust
let v = &[10, 40, 30];
assert_eq!(v.strip_prefix(&[10]), Some(&[40, 30][..]));
assert_eq!(v.strip_prefix(&[10, 40]), Some(&[30][..]));
assert_eq!(v.strip_prefix(&[10, 40, 30]), Some(&[][..]));
assert_eq!(v.strip_prefix(&[50]), None);
assert_eq!(v.strip_prefix(&[10, 50]), None);

let prefix : &str = "he";
assert_eq!(b"hello".strip_prefix(prefix.as_bytes()),
           Some(b"llo".as_ref()));
```

<a id="method.strip_suffix"></a>

1.51.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2749-2751)

#### `pub fn strip_suffix<P>(&self, suffix: &P) -> Option<&[T]>`

where P: [SlicePattern](https://doc.rust-lang.org/nightly/core/slice/trait.SlicePattern.html)\<Item = T\> + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

Returns a subslice with the suffix removed.

If the slice ends with `suffix`, returns the subslice before the suffix, wrapped in `Some`. If `suffix` is empty, simply returns the original slice. If `suffix` is equal to the original slice, returns an empty slice.

If the slice does not end with `suffix`, returns `None`.

<a id="examples-69"></a>

##### [§](#examples-69)Examples

``` rust
let v = &[10, 40, 30];
assert_eq!(v.strip_suffix(&[30]), Some(&[10, 40][..]));
assert_eq!(v.strip_suffix(&[40, 30]), Some(&[10][..]));
assert_eq!(v.strip_suffix(&[10, 40, 30]), Some(&[][..]));
assert_eq!(v.strip_suffix(&[50]), None);
assert_eq!(v.strip_suffix(&[50, 30]), None);
```

<a id="method.strip_circumfix"></a>

1.98.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2789-2793)

#### `pub fn strip_circumfix<S, P>(&self, prefix: &P, suffix: &S) -> Option<&[T]>`

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html), S: [SlicePattern](https://doc.rust-lang.org/nightly/core/slice/trait.SlicePattern.html)\<Item = T\> + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), P: [SlicePattern](https://doc.rust-lang.org/nightly/core/slice/trait.SlicePattern.html)\<Item = T\> + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Returns a subslice with the prefix and suffix removed.

If the slice starts with `prefix`, ends with `suffix`, and the prefix and suffix don’t overlap, returns the subslice after the prefix and before the suffix, wrapped in `Some`.

If the slice does not start with `prefix`, does not end with `suffix`, or the prefix and suffix overlap in the slice, returns `None`.

<a id="examples-70"></a>

##### [§](#examples-70)Examples

``` rust
let v = &[10, 50, 40, 30];
assert_eq!(v.strip_circumfix(&[10], &[30]), Some(&[50, 40][..]));
assert_eq!(v.strip_circumfix(&[10], &[40, 30]), Some(&[50][..]));
assert_eq!(v.strip_circumfix(&[10, 50], &[40, 30]), Some(&[][..]));
assert_eq!(v.strip_circumfix(&[50], &[30]), None);
assert_eq!(v.strip_circumfix(&[10], &[40]), None);
assert_eq!(v.strip_circumfix(&[], &[40, 30]), Some(&[10, 50][..]));
assert_eq!(v.strip_circumfix(&[10, 50], &[]), Some(&[40, 30][..]));
assert_eq!(v.strip_circumfix(&[10, 50, 40], &[50, 40, 30]), None);
```

<a id="method.trim_prefix"></a>

1.100.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2823-2825)

#### `pub fn trim_prefix<P>(&self, prefix: &P) -> &[T]`

where P: [SlicePattern](https://doc.rust-lang.org/nightly/core/slice/trait.SlicePattern.html)\<Item = T\> + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

Returns a subslice with the optional prefix removed.

If the slice starts with `prefix`, returns the subslice after the prefix. If `prefix` is empty or the slice does not start with `prefix`, simply returns the original slice. If `prefix` is equal to the original slice, returns an empty slice.

<a id="examples-71"></a>

##### [§](#examples-71)Examples

``` rust
let v = &[10, 40, 30];

// Prefix present - removes it
assert_eq!(v.trim_prefix(&[10]), &[40, 30][..]);
assert_eq!(v.trim_prefix(&[10, 40]), &[30][..]);
assert_eq!(v.trim_prefix(&[10, 40, 30]), &[][..]);

// Prefix absent - returns original slice
assert_eq!(v.trim_prefix(&[50]), &[10, 40, 30][..]);
assert_eq!(v.trim_prefix(&[10, 50]), &[10, 40, 30][..]);

let prefix : &str = "he";
assert_eq!(b"hello".trim_prefix(prefix.as_bytes()), b"llo".as_ref());
```

<a id="method.trim_suffix"></a>

1.100.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2861-2863)

#### `pub fn trim_suffix<P>(&self, suffix: &P) -> &[T]`

where P: [SlicePattern](https://doc.rust-lang.org/nightly/core/slice/trait.SlicePattern.html)\<Item = T\> + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

Returns a subslice with the optional suffix removed.

If the slice ends with `suffix`, returns the subslice before the suffix. If `suffix` is empty or the slice does not end with `suffix`, simply returns the original slice. If `suffix` is equal to the original slice, returns an empty slice.

<a id="examples-72"></a>

##### [§](#examples-72)Examples

``` rust
let v = &[10, 40, 30];

// Suffix present - removes it
assert_eq!(v.trim_suffix(&[30]), &[10, 40][..]);
assert_eq!(v.trim_suffix(&[40, 30]), &[10][..]);
assert_eq!(v.trim_suffix(&[10, 40, 30]), &[][..]);

// Suffix absent - returns original slice
assert_eq!(v.trim_suffix(&[50]), &[10, 40, 30][..]);
assert_eq!(v.trim_suffix(&[50, 30]), &[10, 40, 30][..]);
```

<a id="method.binary_search"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2948-2950)

#### `pub fn binary_search(&self, x: &T) -> Result<usize, usize>`

where T: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Binary searches this slice for a given element. If the slice is not sorted, the returned result is unspecified and meaningless.

If the value is found then [`Result::Ok`](https://doc.rust-lang.org/nightly/core/result/enum.Result.html#variant.Ok "variant core::result::Result::Ok") is returned, containing the index of the matching element. If there are multiple matches, then any one of the matches could be returned. The index is chosen deterministically, but is subject to change in future versions of Rust. If the value is not found then [`Result::Err`](https://doc.rust-lang.org/nightly/core/result/enum.Result.html#variant.Err "variant core::result::Result::Err") is returned, containing the index where a matching element could be inserted while maintaining sorted order.

See also [`binary_search_by`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search_by "method slice::binary_search_by"), [`binary_search_by_key`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search_by_key "method slice::binary_search_by_key"), and [`partition_point`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.partition_point "method slice::partition_point").

<a id="examples-73"></a>

##### [§](#examples-73)Examples

Looks up a series of four elements. The first is found, with a uniquely determined position; the second and third are not found; the fourth could match any position in `[1, 4]`.

``` rust
let s = [0, 1, 1, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55];

assert_eq!(s.binary_search(&13),  Ok(9));
assert_eq!(s.binary_search(&4),   Err(7));
assert_eq!(s.binary_search(&100), Err(13));
let r = s.binary_search(&1);
assert!(match r { Ok(1..=4) => true, _ => false, });
```

If you want to find that whole *range* of matching items, rather than an arbitrary matching one, that can be done using [`partition_point`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.partition_point "method slice::partition_point"):

``` rust
let s = [0, 1, 1, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55];

let low = s.partition_point(|x| x < &1);
assert_eq!(low, 1);
let high = s.partition_point(|x| x <= &1);
assert_eq!(high, 5);
let r = s.binary_search(&1);
assert!((low..high).contains(&r.unwrap()));

assert!(s[..low].iter().all(|&x| x < 1));
assert!(s[low..high].iter().all(|&x| x == 1));
assert!(s[high..].iter().all(|&x| x > 1));

// For something not found, the "range" of equal items is empty
assert_eq!(s.partition_point(|x| x < &11), 9);
assert_eq!(s.partition_point(|x| x <= &11), 9);
assert_eq!(s.binary_search(&11), Err(9));
```

If you want to insert an item to a sorted vector, while maintaining sort order, consider using [`partition_point`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.partition_point "method slice::partition_point"):

``` rust
let mut s = vec![0, 1, 1, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55];
let num = 42;
let idx = s.partition_point(|&x| x <= num);
// If `num` is unique, `s.partition_point(|&x| x < num)` (with `<`) is equivalent to
// `s.binary_search(&num).unwrap_or_else(|x| x)`, but using `<=` will allow `insert`
// to shift less elements.
s.insert(idx, num);
assert_eq!(s, [0, 1, 1, 1, 1, 2, 3, 5, 8, 13, 21, 34, 42, 55]);
```

<a id="method.binary_search_by"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3000-3002)

#### `pub fn binary_search_by<'a, F>(&'a self, f: F) -> Result<usize, usize>`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [Ordering](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html),

Binary searches this slice with a comparator function.

The comparator function should return an order code that indicates whether its argument is `Less`, `Equal` or `Greater` the desired target. If the slice is not sorted or if the comparator function does not implement an order consistent with the sort order of the underlying slice, the returned result is unspecified and meaningless.

If the value is found then [`Result::Ok`](https://doc.rust-lang.org/nightly/core/result/enum.Result.html#variant.Ok "variant core::result::Result::Ok") is returned, containing the index of the matching element. If there are multiple matches, then any one of the matches could be returned. The index is chosen deterministically, but is subject to change in future versions of Rust. If the value is not found then [`Result::Err`](https://doc.rust-lang.org/nightly/core/result/enum.Result.html#variant.Err "variant core::result::Result::Err") is returned, containing the index where a matching element could be inserted while maintaining sorted order.

See also [`binary_search`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search "method slice::binary_search"), [`binary_search_by_key`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search_by_key "method slice::binary_search_by_key"), and [`partition_point`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.partition_point "method slice::partition_point").

<a id="examples-74"></a>

##### [§](#examples-74)Examples

Looks up a series of four elements. The first is found, with a uniquely determined position; the second and third are not found; the fourth could match any position in `[1, 4]`.

``` rust
let s = [0, 1, 1, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55];

let seek = 13;
assert_eq!(s.binary_search_by(|probe| probe.cmp(&seek)), Ok(9));
let seek = 4;
assert_eq!(s.binary_search_by(|probe| probe.cmp(&seek)), Err(7));
let seek = 100;
assert_eq!(s.binary_search_by(|probe| probe.cmp(&seek)), Err(13));
let seek = 1;
let r = s.binary_search_by(|probe| probe.cmp(&seek));
assert!(match r { Ok(1..=4) => true, _ => false, });
```

<a id="method.binary_search_by_key"></a>

1.10.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3102-3105)

#### `pub fn binary_search_by_key<'a, B, F>( &'a self, b: &B, f: F, ) -> Result<usize, usize>`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> B, B: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Binary searches this slice with a key extraction function.

Assumes that the slice is sorted by the key, for instance with [`sort_by_key`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_by_key "method slice::sort_by_key") using the same key extraction function. If the slice is not sorted by the key, the returned result is unspecified and meaningless.

If the value is found then [`Result::Ok`](https://doc.rust-lang.org/nightly/core/result/enum.Result.html#variant.Ok "variant core::result::Result::Ok") is returned, containing the index of the matching element. If there are multiple matches, then any one of the matches could be returned. The index is chosen deterministically, but is subject to change in future versions of Rust. If the value is not found then [`Result::Err`](https://doc.rust-lang.org/nightly/core/result/enum.Result.html#variant.Err "variant core::result::Result::Err") is returned, containing the index where a matching element could be inserted while maintaining sorted order.

See also [`binary_search`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search "method slice::binary_search"), [`binary_search_by`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search_by "method slice::binary_search_by"), and [`partition_point`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.partition_point "method slice::partition_point").

<a id="examples-75"></a>

##### [§](#examples-75)Examples

Looks up a series of four elements in a slice of pairs sorted by their second elements. The first is found, with a uniquely determined position; the second and third are not found; the fourth could match any position in `[1, 4]`.

``` rust
let s = [(0, 0), (2, 1), (4, 1), (5, 1), (3, 1),
         (1, 2), (2, 3), (4, 5), (5, 8), (3, 13),
         (1, 21), (2, 34), (4, 55)];

assert_eq!(s.binary_search_by_key(&13, |&(a, b)| b),  Ok(9));
assert_eq!(s.binary_search_by_key(&4, |&(a, b)| b),   Err(7));
assert_eq!(s.binary_search_by_key(&100, |&(a, b)| b), Err(13));
let r = s.binary_search_by_key(&1, |&(a, b)| b);
assert!(match r { Ok(1..=4) => true, _ => false, });
```

<a id="method.sort_unstable"></a>

1.20.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3164-3166)

#### `pub fn sort_unstable(&mut self)`

where T: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Sorts the slice in ascending order **without** preserving the initial order of equal elements.

This sort is unstable (i.e., may reorder equal elements), in-place (i.e., does not allocate), and *O*(*n* \* log(*n*)) worst-case.

If the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `T` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), the function may panic; even if the function exits normally, the resulting order of elements in the slice is unspecified. See also the note on panicking below.

For example `|a, b| (a - b).cmp(a)` is a comparison function that is neither transitive nor reflexive nor total, `a < b < c < a` with `a = 1, b = 2, c = 3`. For more information and examples see the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") documentation.

All original elements will remain in the slice and any possible modifications via interior mutability are observed in the input. Same is true if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `T` panics.

Sorting types that only implement [`PartialOrd`](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html "trait core::cmp::PartialOrd") such as [`f32`](https://doc.rust-lang.org/nightly/std/primitive.f32.html "primitive f32") and [`f64`](https://doc.rust-lang.org/nightly/std/primitive.f64.html "primitive f64") require additional precautions. For example, `f32::NAN != f32::NAN`, which doesn’t fulfill the reflexivity requirement of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord"). By using an alternative comparison function with `slice::sort_unstable_by` such as [`f32::total_cmp`](https://doc.rust-lang.org/nightly/std/primitive.f32.html#method.total_cmp "method f32::total_cmp") or [`f64::total_cmp`](https://doc.rust-lang.org/nightly/std/primitive.f64.html#method.total_cmp "method f64::total_cmp") that defines a [total order](https://en.wikipedia.org/wiki/Total_order) users can sort slices containing floating-point values. Alternatively, if all values in the slice are guaranteed to be in a subset for which [`PartialOrd::partial_cmp`](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#tymethod.partial_cmp "method core::cmp::PartialOrd::partial_cmp") forms a [total order](https://en.wikipedia.org/wiki/Total_order), it’s possible to sort the slice with `sort_unstable_by(|a, b| a.partial_cmp(b).unwrap())`.

<a id="current-implementation"></a>

##### [§](#current-implementation)Current implementation

The current implementation is based on [ipnsort](https://github.com/Voultapher/sort-research-rs/tree/main/ipnsort) by Lukas Bergdoll and Orson Peters, which combines the fast average case of quicksort with the fast worst case of heapsort, achieving linear time on fully sorted and reversed inputs. On inputs with k distinct elements, the expected time to sort the data is *O*(*n* \* log(*k*)).

It is typically faster than stable sorting, except in a few special cases, e.g., when the slice is partially sorted.

<a id="panics-23"></a>

##### [§](#panics-23)Panics

May panic if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `T` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), or if the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") implementation panics.

<a id="examples-76"></a>

##### [§](#examples-76)Examples

``` rust
let mut v = [4, -5, 1, -3, 2];

v.sort_unstable();
assert_eq!(v, [-5, -3, 1, 2, 4]);
```

<a id="method.sort_unstable_by"></a>

1.20.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3219-3221)

#### `pub fn sort_unstable_by<F>(&mut self, compare: F)`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [Ordering](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html),

Sorts the slice in ascending order with a comparison function, **without** preserving the initial order of equal elements.

This sort is unstable (i.e., may reorder equal elements), in-place (i.e., does not allocate), and *O*(*n* \* log(*n*)) worst-case.

If the comparison function `compare` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), the function may panic; even if the function exits normally, the resulting order of elements in the slice is unspecified. See also the note on panicking below.

For example `|a, b| (a - b).cmp(a)` is a comparison function that is neither transitive nor reflexive nor total, `a < b < c < a` with `a = 1, b = 2, c = 3`. For more information and examples see the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") documentation.

All original elements will remain in the slice and any possible modifications via interior mutability are observed in the input. Same is true if `compare` panics.

<a id="current-implementation-1"></a>

##### [§](#current-implementation-1)Current implementation

The current implementation is based on [ipnsort](https://github.com/Voultapher/sort-research-rs/tree/main/ipnsort) by Lukas Bergdoll and Orson Peters, which combines the fast average case of quicksort with the fast worst case of heapsort, achieving linear time on fully sorted and reversed inputs. On inputs with k distinct elements, the expected time to sort the data is *O*(*n* \* log(*k*)).

It is typically faster than stable sorting, except in a few special cases, e.g., when the slice is partially sorted.

<a id="panics-24"></a>

##### [§](#panics-24)Panics

May panic if the `compare` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), or if the `compare` itself panics.

<a id="examples-77"></a>

##### [§](#examples-77)Examples

``` rust
let mut v = [4, -5, 1, -3, 2];
v.sort_unstable_by(|a, b| a.cmp(b));
assert_eq!(v, [-5, -3, 1, 2, 4]);

// reverse sorting
v.sort_unstable_by(|a, b| b.cmp(a));
assert_eq!(v, [4, 2, 1, -3, -5]);
```

<a id="method.sort_unstable_by_key"></a>

1.20.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3271-3274)

#### `pub fn sort_unstable_by_key<K, F>(&mut self, f: F)`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> K, K: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Sorts the slice in ascending order with a key extraction function, **without** preserving the initial order of equal elements.

This sort is unstable (i.e., may reorder equal elements), in-place (i.e., does not allocate), and *O*(*n* \* log(*n*)) worst-case.

If the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `K` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), the function may panic; even if the function exits normally, the resulting order of elements in the slice is unspecified. See also the note on panicking below.

For example `|a, b| (a - b).cmp(a)` is a comparison function that is neither transitive nor reflexive nor total, `a < b < c < a` with `a = 1, b = 2, c = 3`. For more information and examples see the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") documentation.

All original elements will remain in the slice and any possible modifications via interior mutability are observed in the input. Same is true if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `K` panics.

<a id="current-implementation-2"></a>

##### [§](#current-implementation-2)Current implementation

The current implementation is based on [ipnsort](https://github.com/Voultapher/sort-research-rs/tree/main/ipnsort) by Lukas Bergdoll and Orson Peters, which combines the fast average case of quicksort with the fast worst case of heapsort, achieving linear time on fully sorted and reversed inputs. On inputs with k distinct elements, the expected time to sort the data is *O*(*n* \* log(*k*)).

It is typically faster than stable sorting, except in a few special cases, e.g., when the slice is partially sorted.

<a id="panics-25"></a>

##### [§](#panics-25)Panics

May panic if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `K` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), or if the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") implementation panics.

<a id="examples-78"></a>

##### [§](#examples-78)Examples

``` rust
let mut v = [4i32, -5, 1, -3, 2];

v.sort_unstable_by_key(|k| k.abs());
assert_eq!(v, [1, 2, -3, 4, -5]);
```

<a id="method.partial_sort_unstable"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3341-3344)

#### `pub fn partial_sort_unstable<R>(&mut self, range: R)`

where T: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html), R: [RangeBounds](https://doc.rust-lang.org/nightly/core/ops/range/trait.RangeBounds.html)\<[usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\>,

🔬This is a nightly-only experimental API. (`slice_partial_sort_unstable`)

Partially sorts the slice in ascending order **without** preserving the initial order of equal elements.

Upon completion, for the specified range `start..end`, it’s guaranteed that:

1.  Every element in `self[..start]` is smaller than or equal to
2.  Every element in `self[start..end]`, which is sorted, and smaller than or equal to
3.  Every element in `self[end..]`.

This partial sort is unstable, meaning it may reorder equal elements in the specified range. It may reorder elements outside the specified range as well, but the guarantees above still hold.

This partial sort is in-place (i.e., does not allocate), and *O*(*n* + *k* \* log(*k*)) worst-case, where *n* is the length of the slice and *k* is the length of the specified range.

See the documentation of [`sort_unstable`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_unstable "method slice::sort_unstable") for implementation notes.

<a id="panics-26"></a>

##### [§](#panics-26)Panics

May panic if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `T` does not implement a total order, or if the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") implementation panics, or if the specified range is out of bounds.

<a id="examples-79"></a>

##### [§](#examples-79)Examples

``` rust
#![feature(slice_partial_sort_unstable)]

let mut v = [4, -5, 1, -3, 2];

// empty range at the beginning, nothing changed
v.partial_sort_unstable(0..0);
assert_eq!(v, [4, -5, 1, -3, 2]);

// empty range in the middle, partitioning the slice
v.partial_sort_unstable(2..2);
for i in 0..2 {
   assert!(v[i] <= v[2]);
}
for i in 3..v.len() {
  assert!(v[2] <= v[i]);
}

// single element range, same as select_nth_unstable
v.partial_sort_unstable(2..3);
for i in 0..2 {
   assert!(v[i] <= v[2]);
}
for i in 3..v.len() {
  assert!(v[2] <= v[i]);
}

// partial sort a subrange
v.partial_sort_unstable(1..4);
assert_eq!(&v[1..4], [-3, 1, 2]);

// partial sort the whole range, same as sort_unstable
v.partial_sort_unstable(..);
assert_eq!(v, [-5, -3, 1, 2, 4]);
```

<a id="method.partial_sort_unstable_by"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3412-3415)

#### `pub fn partial_sort_unstable_by<F, R>(&mut self, range: R, compare: F)`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [Ordering](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html), R: [RangeBounds](https://doc.rust-lang.org/nightly/core/ops/range/trait.RangeBounds.html)\<[usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\>,

🔬This is a nightly-only experimental API. (`slice_partial_sort_unstable`)

Partially sorts the slice in ascending order with a comparison function, **without** preserving the initial order of equal elements.

Upon completion, for the specified range `start..end`, it’s guaranteed that:

1.  Every element in `self[..start]` is smaller than or equal to
2.  Every element in `self[start..end]`, which is sorted, and smaller than or equal to
3.  Every element in `self[end..]`.

This partial sort is unstable, meaning it may reorder equal elements in the specified range. It may reorder elements outside the specified range as well, but the guarantees above still hold.

This partial sort is in-place (i.e., does not allocate), and *O*(*n* + *k* \* log(*k*)) worst-case, where *n* is the length of the slice and *k* is the length of the specified range.

See the documentation of [`sort_unstable_by`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_unstable_by "method slice::sort_unstable_by") for implementation notes.

<a id="panics-27"></a>

##### [§](#panics-27)Panics

May panic if the `compare` does not implement a total order, or if the `compare` itself panics, or if the specified range is out of bounds.

<a id="examples-80"></a>

##### [§](#examples-80)Examples

``` rust
#![feature(slice_partial_sort_unstable)]

let mut v = [4, -5, 1, -3, 2];

// empty range at the beginning, nothing changed
v.partial_sort_unstable_by(0..0, |a, b| b.cmp(a));
assert_eq!(v, [4, -5, 1, -3, 2]);

// empty range in the middle, partitioning the slice
v.partial_sort_unstable_by(2..2, |a, b| b.cmp(a));
for i in 0..2 {
   assert!(v[i] >= v[2]);
}
for i in 3..v.len() {
  assert!(v[2] >= v[i]);
}

// single element range, same as select_nth_unstable
v.partial_sort_unstable_by(2..3, |a, b| b.cmp(a));
for i in 0..2 {
   assert!(v[i] >= v[2]);
}
for i in 3..v.len() {
  assert!(v[2] >= v[i]);
}

// partial sort a subrange
v.partial_sort_unstable_by(1..4, |a, b| b.cmp(a));
assert_eq!(&v[1..4], [2, 1, -3]);

// partial sort the whole range, same as sort_unstable
v.partial_sort_unstable_by(.., |a, b| b.cmp(a));
assert_eq!(v, [4, 2, 1, -3, -5]);
```

<a id="method.partial_sort_unstable_by_key"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3483-3487)

#### `pub fn partial_sort_unstable_by_key<K, F, R>(&mut self, range: R, f: F)`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> K, K: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html), R: [RangeBounds](https://doc.rust-lang.org/nightly/core/ops/range/trait.RangeBounds.html)\<[usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\>,

🔬This is a nightly-only experimental API. (`slice_partial_sort_unstable`)

Partially sorts the slice in ascending order with a key extraction function, **without** preserving the initial order of equal elements.

Upon completion, for the specified range `start..end`, it’s guaranteed that:

1.  Every element in `self[..start]` is smaller than or equal to
2.  Every element in `self[start..end]`, which is sorted, and smaller than or equal to
3.  Every element in `self[end..]`.

This partial sort is unstable, meaning it may reorder equal elements in the specified range. It may reorder elements outside the specified range as well, but the guarantees above still hold.

This partial sort is in-place (i.e., does not allocate), and *O*(*n* + *k* \* log(*k*)) worst-case, where *n* is the length of the slice and *k* is the length of the specified range.

See the documentation of [`sort_unstable_by_key`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_unstable_by_key "method slice::sort_unstable_by_key") for implementation notes.

<a id="panics-28"></a>

##### [§](#panics-28)Panics

May panic if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `K` does not implement a total order, or if the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") implementation panics, or if the specified range is out of bounds.

<a id="examples-81"></a>

##### [§](#examples-81)Examples

``` rust
#![feature(slice_partial_sort_unstable)]

let mut v = [4i32, -5, 1, -3, 2];

// empty range at the beginning, nothing changed
v.partial_sort_unstable_by_key(0..0, |k| k.abs());
assert_eq!(v, [4, -5, 1, -3, 2]);

// empty range in the middle, partitioning the slice
v.partial_sort_unstable_by_key(2..2, |k| k.abs());
for i in 0..2 {
   assert!(v[i].abs() <= v[2].abs());
}
for i in 3..v.len() {
  assert!(v[2].abs() <= v[i].abs());
}

// single element range, same as select_nth_unstable
v.partial_sort_unstable_by_key(2..3, |k| k.abs());
for i in 0..2 {
   assert!(v[i].abs() <= v[2].abs());
}
for i in 3..v.len() {
  assert!(v[2].abs() <= v[i].abs());
}

// partial sort a subrange
v.partial_sort_unstable_by_key(1..4, |k| k.abs());
assert_eq!(&v[1..4], [2, -3, 4]);

// partial sort the whole range, same as sort_unstable
v.partial_sort_unstable_by_key(.., |k| k.abs());
assert_eq!(v, [1, 2, -3, 4, -5]);
```

<a id="method.select_nth_unstable"></a>

1.49.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3547-3549)

#### `pub fn select_nth_unstable( &mut self, index: usize, ) -> (&mut [T], &mut T, &mut [T])`

where T: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Reorders the slice such that the element at `index` is at a sort-order position. All elements before `index` will be `<=` to this value, and all elements after will be `>=` to it.

This reordering is unstable (i.e. any element that compares equal to the nth element may end up at that position), in-place (i.e. does not allocate), and runs in *O*(*n*) time. This function is also known as “kth element” in other libraries.

Returns a triple that partitions the reordered slice:

- The unsorted subslice before `index`, whose elements all satisfy `x <= self[index]`.

- The element at `index`.

- The unsorted subslice after `index`, whose elements all satisfy `x >= self[index]`.

<a id="current-implementation-3"></a>

##### [§](#current-implementation-3)Current implementation

The current algorithm is an introselect implementation based on [ipnsort](https://github.com/Voultapher/sort-research-rs/tree/main/ipnsort) by Lukas Bergdoll and Orson Peters, which is also the basis for [`sort_unstable`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_unstable "method slice::sort_unstable"). The fallback algorithm is Median of Medians using Tukey’s Ninther for pivot selection, which guarantees linear runtime for all inputs.

<a id="panics-29"></a>

##### [§](#panics-29)Panics

Panics when `index >= len()`, and so always panics on empty slices.

May panic if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `T` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order).

<a id="examples-82"></a>

##### [§](#examples-82)Examples

``` rust
let mut v = [-5i32, 4, 2, -3, 1];

// Find the items `<=` to the median, the median itself, and the items `>=` to it.
let (lesser, median, greater) = v.select_nth_unstable(2);

assert!(lesser == [-3, -5] || lesser == [-5, -3]);
assert_eq!(median, &mut 1);
assert!(greater == [4, 2] || greater == [2, 4]);

// We are only guaranteed the slice will be one of the following, based on the way we sort
// about the specified index.
assert!(v == [-3, -5, 1, 2, 4] ||
        v == [-5, -3, 1, 2, 4] ||
        v == [-3, -5, 1, 4, 2] ||
        v == [-5, -3, 1, 4, 2]);
```

<a id="method.select_nth_unstable_by"></a>

1.49.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3612-3618)

#### `pub fn select_nth_unstable_by<F>( &mut self, index: usize, compare: F, ) -> (&mut [T], &mut T, &mut [T])`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [Ordering](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html),

Reorders the slice with a comparator function such that the element at `index` is at a sort-order position. All elements before `index` will be `<=` to this value, and all elements after will be `>=` to it, according to the comparator function.

This reordering is unstable (i.e. any element that compares equal to the nth element may end up at that position), in-place (i.e. does not allocate), and runs in *O*(*n*) time. This function is also known as “kth element” in other libraries.

Returns a triple partitioning the reordered slice:

- The unsorted subslice before `index`, whose elements all satisfy `compare(x, self[index]).is_le()`.

- The element at `index`.

- The unsorted subslice after `index`, whose elements all satisfy `compare(x, self[index]).is_ge()`.

<a id="current-implementation-4"></a>

##### [§](#current-implementation-4)Current implementation

The current algorithm is an introselect implementation based on [ipnsort](https://github.com/Voultapher/sort-research-rs/tree/main/ipnsort) by Lukas Bergdoll and Orson Peters, which is also the basis for [`sort_unstable`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_unstable "method slice::sort_unstable"). The fallback algorithm is Median of Medians using Tukey’s Ninther for pivot selection, which guarantees linear runtime for all inputs.

<a id="panics-30"></a>

##### [§](#panics-30)Panics

Panics when `index >= len()`, and so always panics on empty slices.

May panic if `compare` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order).

<a id="examples-83"></a>

##### [§](#examples-83)Examples

``` rust
let mut v = [-5i32, 4, 2, -3, 1];

// Find the items `>=` to the median, the median itself, and the items `<=` to it, by using
// a reversed comparator.
let (before, median, after) = v.select_nth_unstable_by(2, |a, b| b.cmp(a));

assert!(before == [4, 2] || before == [2, 4]);
assert_eq!(median, &mut 1);
assert!(after == [-3, -5] || after == [-5, -3]);

// We are only guaranteed the slice will be one of the following, based on the way we sort
// about the specified index.
assert!(v == [2, 4, 1, -5, -3] ||
        v == [2, 4, 1, -3, -5] ||
        v == [4, 2, 1, -5, -3] ||
        v == [4, 2, 1, -3, -5]);
```

<a id="method.select_nth_unstable_by_key"></a>

1.49.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3679-3686)

#### `pub fn select_nth_unstable_by_key<K, F>( &mut self, index: usize, f: F, ) -> (&mut [T], &mut T, &mut [T])`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> K, K: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Reorders the slice with a key extraction function such that the element at `index` is at a sort-order position. All elements before `index` will have keys `<=` to the key at `index`, and all elements after will have keys `>=` to it.

This reordering is unstable (i.e. any element that compares equal to the nth element may end up at that position), in-place (i.e. does not allocate), and runs in *O*(*n*) time. This function is also known as “kth element” in other libraries.

Returns a triple partitioning the reordered slice:

- The unsorted subslice before `index`, whose elements all satisfy `f(x) <= f(self[index])`.

- The element at `index`.

- The unsorted subslice after `index`, whose elements all satisfy `f(x) >= f(self[index])`.

<a id="current-implementation-5"></a>

##### [§](#current-implementation-5)Current implementation

The current algorithm is an introselect implementation based on [ipnsort](https://github.com/Voultapher/sort-research-rs/tree/main/ipnsort) by Lukas Bergdoll and Orson Peters, which is also the basis for [`sort_unstable`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_unstable "method slice::sort_unstable"). The fallback algorithm is Median of Medians using Tukey’s Ninther for pivot selection, which guarantees linear runtime for all inputs.

<a id="panics-31"></a>

##### [§](#panics-31)Panics

Panics when `index >= len()`, meaning it always panics on empty slices.

May panic if `K: Ord` does not implement a total order.

<a id="examples-84"></a>

##### [§](#examples-84)Examples

``` rust
let mut v = [-5i32, 4, 1, -3, 2];

// Find the items `<=` to the absolute median, the absolute median itself, and the items
// `>=` to it.
let (lesser, median, greater) = v.select_nth_unstable_by_key(2, |a| a.abs());

assert!(lesser == [1, 2] || lesser == [2, 1]);
assert_eq!(median, &mut -3);
assert!(greater == [4, -5] || greater == [-5, 4]);

// We are only guaranteed the slice will be one of the following, based on the way we sort
// about the specified index.
assert!(v == [1, 2, -3, 4, -5] ||
        v == [1, 2, -3, -5, 4] ||
        v == [2, 1, -3, 4, -5] ||
        v == [2, 1, -3, -5, 4]);
```

<a id="method.partition_dedup"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3713-3715)

#### `pub fn partition_dedup(&mut self) -> (&mut [T], &mut [T])`

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

🔬This is a nightly-only experimental API. (`slice_partition_dedup`)

Moves all consecutive repeated elements to the end of the slice according to the [`PartialEq`](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html "trait core::cmp::PartialEq") trait implementation.

Returns two slices. The first contains no consecutive repeated elements. The second contains all the duplicates in no specified order.

If the slice is sorted, the first returned slice contains no duplicates.

<a id="examples-85"></a>

##### [§](#examples-85)Examples

``` rust
#![feature(slice_partition_dedup)]

let mut slice = [1, 2, 2, 3, 3, 2, 1, 1];

let (dedup, duplicates) = slice.partition_dedup();

assert_eq!(dedup, [1, 2, 3, 2, 1]);
assert_eq!(duplicates, [2, 3, 1]);
```

<a id="method.partition_dedup_by"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3751-3753)

#### `pub fn partition_dedup_by<F>(&mut self, same_bucket: F) -> (&mut [T], &mut [T])`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

🔬This is a nightly-only experimental API. (`slice_partition_dedup`)

Moves all but the first of consecutive elements to the end of the slice that are “equal” according to the given predicate function.

Returns two slices. The first contains no consecutive repeated elements. The second contains all the duplicates in no specified order.

The predicate `same_bucket(x, p)` is passed references to two elements from the slice and must determine if the elements compare equal. The element `p` occurs *before* `x` in the slice (`[.., p, .., x, ..]`), so `same_bucket(x, p)` is receiving them in reversed order.

If the slice is sorted, the first returned slice contains no duplicates. For more complicated predicates however, the order (ascending vs. descending) can matter.

Both references passed to `same_bucket` are mutable. This allows merged elements in the first slice by mutating `p` and returning `true`.

<a id="examples-86"></a>

##### [§](#examples-86)Examples

``` rust
#![feature(slice_partition_dedup)]

let mut slice = ["foo", "Foo", "BAZ", "Bar", "bar", "baz", "BAZ"];

let (dedup, duplicates) = slice.partition_dedup_by(|x, p| x.eq_ignore_ascii_case(p));

assert_eq!(dedup, ["foo", "BAZ", "Bar", "baz"]);
assert_eq!(duplicates, ["bar", "Foo", "BAZ"]);
```

<a id="method.partition_dedup_by_key"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3877-3880)

#### `pub fn partition_dedup_by_key<K, F>(&mut self, key: F) -> (&mut [T], &mut [T])`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;mut T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> K, K: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

🔬This is a nightly-only experimental API. (`slice_partition_dedup`)

Moves all but the first of consecutive elements to the end of the slice that resolve to the same key.

Returns two slices. The first contains no consecutive repeated elements. The second contains all the duplicates in no specified order.

If the slice is sorted, the first returned slice contains no duplicates.

<a id="examples-87"></a>

##### [§](#examples-87)Examples

``` rust
#![feature(slice_partition_dedup)]

let mut slice = [10, 20, 21, 30, 30, 20, 11, 13];

let (dedup, duplicates) = slice.partition_dedup_by_key(|i| *i / 10);

assert_eq!(dedup, [10, 20, 30, 20, 11]);
assert_eq!(duplicates, [21, 30, 13]);
```

<a id="method.rotate_left"></a>

1.26.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3919)

#### `pub fn rotate_left(&mut self, mid: usize)`

Rotates the slice in-place such that the first `mid` elements of the slice move to the end while the last `self.len() - mid` elements move to the front.

After calling `rotate_left`, the element previously at index `mid` will become the first element in the slice.

<a id="panics-32"></a>

##### [§](#panics-32)Panics

This function will panic if `mid` is greater than the length of the slice. Note that `mid == self.len()` does *not* panic and is a no-op rotation.

<a id="complexity"></a>

##### [§](#complexity)Complexity

Takes linear (in `self.len()`) time.

<a id="examples-88"></a>

##### [§](#examples-88)Examples

``` rust
let mut a = ['a', 'b', 'c', 'd', 'e', 'f'];
a.rotate_left(2);
assert_eq!(a, ['c', 'd', 'e', 'f', 'a', 'b']);
```

Rotating a subslice:

``` rust
let mut a = ['a', 'b', 'c', 'd', 'e', 'f'];
a[1..5].rotate_left(1);
assert_eq!(a, ['a', 'c', 'd', 'e', 'b', 'f']);
```

<a id="method.rotate_right"></a>

1.26.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#3965)

#### `pub fn rotate_right(&mut self, k: usize)`

Rotates the slice in-place such that the first `self.len() - k` elements of the slice move to the end while the last `k` elements move to the front.

After calling `rotate_right`, the element previously at index `self.len() - k` will become the first element in the slice.

<a id="panics-33"></a>

##### [§](#panics-33)Panics

This function will panic if `k` is greater than the length of the slice. Note that `k == self.len()` does *not* panic and is a no-op rotation.

<a id="complexity-1"></a>

##### [§](#complexity-1)Complexity

Takes linear (in `self.len()`) time.

<a id="examples-89"></a>

##### [§](#examples-89)Examples

``` rust
let mut a = ['a', 'b', 'c', 'd', 'e', 'f'];
a.rotate_right(2);
assert_eq!(a, ['e', 'f', 'a', 'b', 'c', 'd']);
```

Rotating a subslice:

``` rust
let mut a = ['a', 'b', 'c', 'd', 'e', 'f'];
a[1..5].rotate_right(1);
assert_eq!(a, ['a', 'e', 'b', 'c', 'd', 'f']);
```

<a id="method.shift_left"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4039)

#### `pub fn shift_left<const N: usize>(&mut self, inserted: [T; N]) -> [T; N]`

🔬This is a nightly-only experimental API. (`slice_shift`)

Moves the elements of this slice `N` places to the left, returning the ones that “fall off” the front, and putting `inserted` at the end.

Equivalently, you can think of concatenating `self` and `inserted` into one long sequence, then returning the left-most `N` items and the rest into `self`:

``` text
          self (before)    inserted
          vvvvvvvvvvvvvvv  vvv
          [1, 2, 3, 4, 5]  [9]
       ↙   ↙  ↙  ↙  ↙   ↙
     [1]  [2, 3, 4, 5, 9]
     ^^^  ^^^^^^^^^^^^^^^
returned  self (after)
```

See also [`Self::shift_right`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.shift_right "method slice::shift_right") and compare [`Self::rotate_left`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rotate_left "method slice::rotate_left").

<a id="examples-90"></a>

##### [§](#examples-90)Examples

``` rust
#![feature(slice_shift)]

// Same as the diagram above
let mut a = [1, 2, 3, 4, 5];
let inserted = [9];
let returned = a.shift_left(inserted);
assert_eq!(returned, [1]);
assert_eq!(a, [2, 3, 4, 5, 9]);

// You can shift multiple items at a time
let mut a = *b"Hello world";
assert_eq!(a.shift_left(*b" peace"), *b"Hello ");
assert_eq!(a, *b"world peace");

// The name comes from this operation's similarity to bitshifts
let mut a: u8 = 0b10010110;
a <<= 3;
assert_eq!(a, 0b10110000_u8);
let mut a: [_; 8] = [1, 0, 0, 1, 0, 1, 1, 0];
a.shift_left([0; 3]);
assert_eq!(a, [1, 0, 1, 1, 0, 0, 0, 0]);

// Remember you can sub-slice to affect less that the whole slice.
// For example, this is similar to `.remove(1)` + `.insert(4, 'Z')`
let mut a = ['a', 'b', 'c', 'd', 'e', 'f'];
assert_eq!(a[1..=4].shift_left(['Z']), ['b']);
assert_eq!(a, ['a', 'c', 'd', 'e', 'Z', 'f']);

// If the size matches it's equivalent to `mem::replace`
let mut a = [1, 2, 3];
assert_eq!(a.shift_left([7, 8, 9]), [1, 2, 3]);
assert_eq!(a, [7, 8, 9]);

// Some of the "inserted" elements end up returned if the slice is too short
let mut a = [];
assert_eq!(a.shift_left([1, 2, 3]), [1, 2, 3]);
let mut a = [9];
assert_eq!(a.shift_left([1, 2, 3]), [9, 1, 2]);
assert_eq!(a, [3]);
```

<a id="method.shift_right"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4143)

#### `pub fn shift_right<const N: usize>(&mut self, inserted: [T; N]) -> [T; N]`

🔬This is a nightly-only experimental API. (`slice_shift`)

Moves the elements of this slice `N` places to the right, returning the ones that “fall off” the back, and putting `inserted` at the beginning.

Equivalently, you can think of concatenating `inserted` and `self` into one long sequence, then returning the right-most `N` items and the rest into `self`:

``` text
inserted  self (before)
     vvv  vvvvvvvvvvvvvvv
     [0]  [5, 6, 7, 8, 9]
       ↘   ↘  ↘  ↘  ↘   ↘
          [0, 5, 6, 7, 8]  [9]
          ^^^^^^^^^^^^^^^  ^^^
          self (after)     returned
```

See also [`Self::shift_left`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.shift_left "method slice::shift_left") and compare [`Self::rotate_right`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rotate_right "method slice::rotate_right").

<a id="examples-91"></a>

##### [§](#examples-91)Examples

``` rust
#![feature(slice_shift)]

// Same as the diagram above
let mut a = [5, 6, 7, 8, 9];
let inserted = [0];
let returned = a.shift_right(inserted);
assert_eq!(returned, [9]);
assert_eq!(a, [0, 5, 6, 7, 8]);

// The name comes from this operation's similarity to bitshifts
let mut a: u8 = 0b10010110;
a >>= 3;
assert_eq!(a, 0b00010010_u8);
let mut a: [_; 8] = [1, 0, 0, 1, 0, 1, 1, 0];
a.shift_right([0; 3]);
assert_eq!(a, [0, 0, 0, 1, 0, 0, 1, 0]);

// Remember you can sub-slice to affect less that the whole slice.
// For example, this is similar to `.remove(4)` + `.insert(1, 'Z')`
let mut a = ['a', 'b', 'c', 'd', 'e', 'f'];
assert_eq!(a[1..=4].shift_right(['Z']), ['e']);
assert_eq!(a, ['a', 'Z', 'b', 'c', 'd', 'f']);

// If the size matches it's equivalent to `mem::replace`
let mut a = [1, 2, 3];
assert_eq!(a.shift_right([7, 8, 9]), [1, 2, 3]);
assert_eq!(a, [7, 8, 9]);

// Some of the "inserted" elements end up returned if the slice is too short
let mut a = [];
assert_eq!(a.shift_right([1, 2, 3]), [1, 2, 3]);
let mut a = [9];
assert_eq!(a.shift_right([1, 2, 3]), [2, 3, 9]);
assert_eq!(a, [1]);
```

<a id="method.fill"></a>

1.50.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4201-4203)

#### `pub fn fill(&mut self, value: T)`

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

Fills `self` with elements by cloning `value`.

<a id="examples-92"></a>

##### [§](#examples-92)Examples

``` rust
let mut buf = vec![0; 10];
buf.fill(1);
assert_eq!(buf, vec![1; 10]);
```

<a id="method.fill_with"></a>

1.51.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4225-4227)

#### `pub fn fill_with<F>(&mut self, f: F)`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)() -\> T,

Fills `self` with elements returned by calling a closure repeatedly.

This method uses a closure to create new values. If you’d rather [`Clone`](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html "trait core::clone::Clone") a given value, use [`fill`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.fill "method slice::fill"). If you want to use the [`Default`](https://doc.rust-lang.org/nightly/core/default/trait.Default.html "trait core::default::Default") trait to generate values, you can pass [`Default::default`](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default "associated function core::default::Default::default") as the argument.

<a id="examples-93"></a>

##### [§](#examples-93)Examples

``` rust
let mut buf = vec![1; 10];
buf.fill_with(Default::default);
assert_eq!(buf, vec![0; 10]);
```

<a id="method.clone_from_slice"></a>

1.7.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4289-4291)

#### `pub fn clone_from_slice(&mut self, src: &[T])`

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

Copies the elements from `src` into `self`.

The length of `src` must be the same as `self`.

<a id="panics-34"></a>

##### [§](#panics-34)Panics

This function will panic if the two slices have different lengths.

<a id="examples-94"></a>

##### [§](#examples-94)Examples

Cloning two elements from a slice into another:

``` rust
let src = [1, 2, 3, 4];
let mut dst = [0, 0];

// Because the slices have to be the same length,
// we slice the source slice from four elements
// to two. It will panic if we don't do this.
dst.clone_from_slice(&src[2..]);

assert_eq!(src, [1, 2, 3, 4]);
assert_eq!(dst, [3, 4]);
```

Rust enforces that there can only be one mutable reference with no immutable references to a particular piece of data in a particular scope. Because of this, attempting to use `clone_from_slice` on a single slice will result in a compile failure:

[ⓘ](struct.HasManyThrough.md)

``` rust
let mut slice = [1, 2, 3, 4, 5];

slice[..2].clone_from_slice(&slice[3..]); // compile fail!
```

To work around this, we can use [`split_at_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at_mut "method slice::split_at_mut") to create two distinct sub-slices from a slice:

``` rust
let mut slice = [1, 2, 3, 4, 5];

{
    let (left, right) = slice.split_at_mut(2);
    left.clone_from_slice(&right[1..]);
}

assert_eq!(slice, [4, 5, 3, 4, 5]);
```

<a id="method.copy_from_slice"></a>

1.9.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4355-4357)

#### `pub fn copy_from_slice(&mut self, src: &[T])`

where T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

Copies all elements from `src` into `self`, using a memcpy.

The length of `src` must be the same as `self`.

If `T` does not implement `Copy`, use [`clone_from_slice`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.clone_from_slice "method slice::clone_from_slice").

<a id="panics-35"></a>

##### [§](#panics-35)Panics

This function will panic if the two slices have different lengths.

<a id="examples-95"></a>

##### [§](#examples-95)Examples

Copying two elements from a slice into another:

``` rust
let src = [1, 2, 3, 4];
let mut dst = [0, 0];

// Because the slices have to be the same length,
// we slice the source slice from four elements
// to two. It will panic if we don't do this.
dst.copy_from_slice(&src[2..]);

assert_eq!(src, [1, 2, 3, 4]);
assert_eq!(dst, [3, 4]);
```

Rust enforces that there can only be one mutable reference with no immutable references to a particular piece of data in a particular scope. Because of this, attempting to use `copy_from_slice` on a single slice will result in a compile failure:

[ⓘ](struct.HasManyThrough.md)

``` rust
let mut slice = [1, 2, 3, 4, 5];

slice[..2].copy_from_slice(&slice[3..]); // compile fail!
```

To work around this, we can use [`split_at_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at_mut "method slice::split_at_mut") to create two distinct sub-slices from a slice:

``` rust
let mut slice = [1, 2, 3, 4, 5];

{
    let (left, right) = slice.split_at_mut(2);
    left.copy_from_slice(&right[1..]);
}

assert_eq!(slice, [4, 5, 3, 4, 5]);
```

<a id="method.copy_within"></a>

1.37.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4390-4392)

#### `pub fn copy_within<R>(&mut self, src: R, dest: usize)`

where R: [RangeBounds](https://doc.rust-lang.org/nightly/core/ops/range/trait.RangeBounds.html)\<[usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\>, T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

Copies elements from one part of the slice to another part of itself, using a memmove.

`src` is the range within `self` to copy from. `dest` is the starting index of the range within `self` to copy to, which will have the same length as `src`. The two ranges may overlap. The ends of the two ranges must be less than or equal to `self.len()`.

<a id="panics-36"></a>

##### [§](#panics-36)Panics

This function will panic if either range exceeds the end of the slice, or if the end of `src` is before the start.

<a id="examples-96"></a>

##### [§](#examples-96)Examples

Copying four bytes within a slice:

``` rust
let mut bytes = *b"Hello, World!";

bytes.copy_within(1..5, 8);

assert_eq!(&bytes, b"Hello, Wello!");
```

<a id="method.swap_with_slice"></a>

1.27.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4458)

#### `pub fn swap_with_slice(&mut self, other: &mut [T])`

Swaps all elements in `self` with those in `other`.

The length of `other` must be the same as `self`.

<a id="panics-37"></a>

##### [§](#panics-37)Panics

This function will panic if the two slices have different lengths.

<a id="example"></a>

##### [§](#example)Example

Swapping two elements across slices:

``` rust
let mut slice1 = [0, 0];
let mut slice2 = [1, 2, 3, 4];

slice1.swap_with_slice(&mut slice2[2..]);

assert_eq!(slice1, [3, 4]);
assert_eq!(slice2, [1, 2, 0, 0]);
```

Rust enforces that there can only be one mutable reference to a particular piece of data in a particular scope. Because of this, attempting to use `swap_with_slice` on a single slice will result in a compile failure:

[ⓘ](struct.HasManyThrough.md)

``` rust
let mut slice = [1, 2, 3, 4, 5];
slice[..2].swap_with_slice(&mut slice[3..]); // compile fail!
```

To work around this, we can use [`split_at_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at_mut "method slice::split_at_mut") to create two distinct mutable sub-slices from a slice:

``` rust
let mut slice = [1, 2, 3, 4, 5];

{
    let (left, right) = slice.split_at_mut(2);
    left.swap_with_slice(&mut right[1..]);
}

assert_eq!(slice, [4, 5, 3, 1, 2]);
```

<a id="method.align_to"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4535)

#### `pub unsafe fn align_to<U>(&self) -> (&[T], &[U], &[T])`

Transmutes the slice to a slice of another type, ensuring alignment of the types is maintained.

This method splits the slice into three distinct slices: prefix, correctly aligned middle slice of a new type, and the suffix slice. The middle part will be as big as possible under the given alignment constraint and element size.

This method has no purpose when either input element `T` or output element `U` are zero-sized and will return the original slice without splitting anything.

<a id="safety-7"></a>

##### [§](#safety-7)Safety

This method is essentially a `transmute` with respect to the elements in the returned middle slice, so all the usual caveats pertaining to `transmute::<T, U>` also apply here.

<a id="examples-97"></a>

##### [§](#examples-97)Examples

Basic usage:

``` rust
unsafe {
    let bytes: [u8; 7] = [1, 2, 3, 4, 5, 6, 7];
    let (prefix, shorts, suffix) = bytes.align_to::<u16>();
    // less_efficient_algorithm_for_bytes(prefix);
    // more_efficient_algorithm_for_aligned_shorts(shorts);
    // less_efficient_algorithm_for_bytes(suffix);
}
```

<a id="method.align_to_mut"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4600)

#### `pub unsafe fn align_to_mut<U>(&mut self) -> (&mut [T], &mut [U], &mut [T])`

Transmutes the mutable slice to a mutable slice of another type, ensuring alignment of the types is maintained.

This method splits the slice into three distinct slices: prefix, correctly aligned middle slice of a new type, and the suffix slice. The middle part will be as big as possible under the given alignment constraint and element size.

This method has no purpose when either input element `T` or output element `U` are zero-sized and will return the original slice without splitting anything.

<a id="safety-8"></a>

##### [§](#safety-8)Safety

This method is essentially a `transmute` with respect to the elements in the returned middle slice, so all the usual caveats pertaining to `transmute::<T, U>` also apply here.

<a id="examples-98"></a>

##### [§](#examples-98)Examples

Basic usage:

``` rust
unsafe {
    let mut bytes: [u8; 7] = [1, 2, 3, 4, 5, 6, 7];
    let (prefix, shorts, suffix) = bytes.align_to_mut::<u16>();
    // less_efficient_algorithm_for_bytes(prefix);
    // more_efficient_algorithm_for_aligned_shorts(shorts);
    // less_efficient_algorithm_for_bytes(suffix);
}
```

<a id="method.as_simd"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4691-4694)

#### `pub fn as_simd<const LANES: usize>(&self) -> (&[T], &[Simd<T, LANES>], &[T])`

where [Simd](https://doc.rust-lang.org/nightly/core/core_simd/vector/struct.Simd.html)\<T, LANES\>: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[[T; LANES]](https://doc.rust-lang.org/nightly/std/primitive.array.html)\>, T: [SimdElement](https://doc.rust-lang.org/nightly/core/core_simd/vector/trait.SimdElement.html),

🔬This is a nightly-only experimental API. (`portable_simd`)

Splits a slice into a prefix, a middle of aligned SIMD types, and a suffix.

This is a safe wrapper around [`slice::align_to`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.align_to "method slice::align_to"), so inherits the same guarantees as that method.

<a id="panics-38"></a>

##### [§](#panics-38)Panics

This will panic if the size of the SIMD type is different from `LANES` times that of the scalar.

At the time of writing, the trait restrictions on `Simd<T, LANES>` keeps that from ever happening, as only power-of-two numbers of lanes are supported. It’s possible that, in the future, those restrictions might be lifted in a way that would make it possible to see panics from this method for something like `LANES == 3`.

<a id="examples-99"></a>

##### [§](#examples-99)Examples

``` rust
#![feature(portable_simd)]
use core::simd::prelude::*;

let short = &[1, 2, 3];
let (prefix, middle, suffix) = short.as_simd::<4>();
assert_eq!(middle, []); // Not enough elements for anything in the middle

// They might be split in any possible way between prefix and suffix
let it = prefix.iter().chain(suffix).copied();
assert_eq!(it.collect::<Vec<_>>(), vec![1, 2, 3]);

fn basic_simd_sum(x: &[f32]) -> f32 {
    use std::ops::Add;
    let (prefix, middle, suffix) = x.as_simd();
    let sums = f32x4::from_array([
        prefix.iter().copied().sum(),
        0.0,
        0.0,
        suffix.iter().copied().sum(),
    ]);
    let sums = middle.iter().copied().fold(sums, f32x4::add);
    sums.reduce_sum()
}

let numbers: Vec<f32> = (1..101).map(|x| x as _).collect();
assert_eq!(basic_simd_sum(&numbers[1..99]), 4949.0);
```

<a id="method.as_simd_mut"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4726-4729)

#### `pub fn as_simd_mut<const LANES: usize>( &mut self, ) -> (&mut [T], &mut [Simd<T, LANES>], &mut [T])`

where [Simd](https://doc.rust-lang.org/nightly/core/core_simd/vector/struct.Simd.html)\<T, LANES\>: [AsMut](https://doc.rust-lang.org/nightly/core/convert/trait.AsMut.html)\<[[T; LANES]](https://doc.rust-lang.org/nightly/std/primitive.array.html)\>, T: [SimdElement](https://doc.rust-lang.org/nightly/core/core_simd/vector/trait.SimdElement.html),

🔬This is a nightly-only experimental API. (`portable_simd`)

Splits a mutable slice into a mutable prefix, a middle of aligned SIMD types, and a mutable suffix.

This is a safe wrapper around [`slice::align_to_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.align_to_mut "method slice::align_to_mut"), so inherits the same guarantees as that method.

This is the mutable version of [`slice::as_simd`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_simd "method slice::as_simd"); see that for examples.

<a id="panics-39"></a>

##### [§](#panics-39)Panics

This will panic if the size of the SIMD type is different from `LANES` times that of the scalar.

At the time of writing, the trait restrictions on `Simd<T, LANES>` keeps that from ever happening, as only power-of-two numbers of lanes are supported. It’s possible that, in the future, those restrictions might be lifted in a way that would make it possible to see panics from this method for something like `LANES == 3`.

<a id="method.is_sorted"></a>

1.82.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4764-4766)

#### `pub fn is_sorted(&self) -> bool`

where T: [PartialOrd](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html),

Checks if the elements of this slice are sorted.

That is, for each element `a` and its following element `b`, `a <= b` must hold. If the slice yields exactly zero or one element, `true` is returned.

Note that if `Self::Item` is only `PartialOrd`, but not `Ord`, the above definition implies that this function returns `false` if any two consecutive items are not comparable.

<a id="examples-100"></a>

##### [§](#examples-100)Examples

``` rust
let empty: [i32; 0] = [];

assert!([1, 2, 2, 9].is_sorted());
assert!(![1, 3, 2, 4].is_sorted());
assert!([0].is_sorted());
assert!(empty.is_sorted());
assert!(![0.0, 1.0, f32::NAN].is_sorted());
```

<a id="method.is_sorted_by"></a>

1.82.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4807-4809)

#### `pub fn is_sorted_by<'a, F>(&'a self, compare: F) -> bool`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Checks if the elements of this slice are sorted using the given comparator function.

Instead of using `PartialOrd::partial_cmp`, this function uses the given `compare` function to determine whether two elements are to be considered in sorted order.

<a id="examples-101"></a>

##### [§](#examples-101)Examples

``` rust
assert!([1, 2, 2, 9].is_sorted_by(|a, b| a <= b));
assert!(![1, 2, 2, 9].is_sorted_by(|a, b| a < b));

assert!([0].is_sorted_by(|a, b| true));
assert!([0].is_sorted_by(|a, b| false));

let empty: [i32; 0] = [];
assert!(empty.is_sorted_by(|a, b| false));
assert!(empty.is_sorted_by(|a, b| true));
```

<a id="method.is_sorted_by_key"></a>

1.82.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4831-4834)

#### `pub fn is_sorted_by_key<'a, F, K>(&'a self, f: F) -> bool`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> K, K: [PartialOrd](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html),

Checks if the elements of this slice are sorted using the given key extraction function.

Instead of comparing the slice’s elements directly, this function compares the keys of the elements, as determined by `f`. Apart from that, it’s equivalent to [`is_sorted`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.is_sorted "method slice::is_sorted"); see its documentation for more information.

<a id="examples-102"></a>

##### [§](#examples-102)Examples

``` rust
assert!(["c", "bb", "aaa"].is_sorted_by_key(|s| s.len()));
assert!(![-2i32, -1, 0, 3].is_sorted_by_key(|n| n.abs()));
```

<a id="method.partition_point"></a>

1.52.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4891-4893)

#### `pub fn partition_point<P>(&self, pred: P) -> usize`

where P: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns the index of the partition point according to the given predicate (the index of the first element of the second partition).

The slice is assumed to be partitioned according to the given predicate. This means that all elements for which the predicate returns true are at the start of the slice and all elements for which the predicate returns false are at the end. For example, `[7, 15, 3, 5, 4, 12, 6]` is partitioned under the predicate `x % 2 != 0` (all odd numbers are at the start, all even at the end).

If this slice is not partitioned, the returned result is unspecified and meaningless, as this method performs a kind of binary search.

See also [`binary_search`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search "method slice::binary_search"), [`binary_search_by`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search_by "method slice::binary_search_by"), and [`binary_search_by_key`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.binary_search_by_key "method slice::binary_search_by_key").

<a id="examples-103"></a>

##### [§](#examples-103)Examples

``` rust
let v = [1, 2, 3, 3, 5, 6, 7];
let i = v.partition_point(|&x| x < 5);

assert_eq!(i, 4);
assert!(v[..i].iter().all(|&x| x < 5));
assert!(v[i..].iter().all(|&x| !(x < 5)));
```

If all elements of the slice match the predicate, including if the slice is empty, then the length of the slice will be returned:

``` rust
let a = [2, 4, 8];
assert_eq!(a.partition_point(|x| x < &100), a.len());
let a: [i32; 0] = [];
assert_eq!(a.partition_point(|x| x < &100), 0);
```

If you want to insert an item to a sorted vector, while maintaining sort order:

``` rust
let mut s = vec![0, 1, 1, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55];
let num = 42;
let idx = s.partition_point(|&x| x <= num);
s.insert(idx, num);
assert_eq!(s, [0, 1, 1, 1, 1, 2, 3, 5, 8, 13, 21, 34, 42, 55]);
```

<a id="method.split_off"></a>

1.87.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4944-4947)

#### `pub fn split_off<'a, R>(self: &mut &'a [T], range: R) -> Option<&'a [T]>`

where R: [OneSidedRange](https://doc.rust-lang.org/nightly/core/ops/range/trait.OneSidedRange.html)\<[usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\>,

Removes the subslice corresponding to the given range and returns a reference to it.

Returns `None` and does not modify the slice if the given range is out of bounds.

Note that this method only accepts one-sided ranges such as `2..` or `..6`, but not `2..6`.

<a id="examples-104"></a>

##### [§](#examples-104)Examples

Splitting off the first three elements of a slice:

``` rust
let mut slice: &[_] = &['a', 'b', 'c', 'd'];
let mut first_three = slice.split_off(..3).unwrap();

assert_eq!(slice, &['d']);
assert_eq!(first_three, &['a', 'b', 'c']);
```

Splitting off a slice starting with the third element:

``` rust
let mut slice: &[_] = &['a', 'b', 'c', 'd'];
let mut tail = slice.split_off(2..).unwrap();

assert_eq!(slice, &['a', 'b']);
assert_eq!(tail, &['c', 'd']);
```

Getting `None` when `range` is out of bounds:

``` rust
let mut slice: &[_] = &['a', 'b', 'c', 'd'];

assert_eq!(None, slice.split_off(5..));
assert_eq!(None, slice.split_off(..5));
assert_eq!(None, slice.split_off(..=4));
let expected: &[char] = &['a', 'b', 'c', 'd'];
assert_eq!(Some(expected), slice.split_off(..4));
```

<a id="method.split_off_mut"></a>

1.87.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5010-5013)

#### `pub fn split_off_mut<'a, R>( self: &mut &'a mut [T], range: R, ) -> Option<&'a mut [T]>`

where R: [OneSidedRange](https://doc.rust-lang.org/nightly/core/ops/range/trait.OneSidedRange.html)\<[usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\>,

Removes the subslice corresponding to the given range and returns a mutable reference to it.

Returns `None` and does not modify the slice if the given range is out of bounds.

Note that this method only accepts one-sided ranges such as `2..` or `..6`, but not `2..6`.

<a id="examples-105"></a>

##### [§](#examples-105)Examples

Splitting off the first three elements of a slice:

``` rust
let mut slice: &mut [_] = &mut ['a', 'b', 'c', 'd'];
let mut first_three = slice.split_off_mut(..3).unwrap();

assert_eq!(slice, &mut ['d']);
assert_eq!(first_three, &mut ['a', 'b', 'c']);
```

Splitting off a slice starting with the third element:

``` rust
let mut slice: &mut [_] = &mut ['a', 'b', 'c', 'd'];
let mut tail = slice.split_off_mut(2..).unwrap();

assert_eq!(slice, &mut ['a', 'b']);
assert_eq!(tail, &mut ['c', 'd']);
```

Getting `None` when `range` is out of bounds:

``` rust
let mut slice: &mut [_] = &mut ['a', 'b', 'c', 'd'];

assert_eq!(None, slice.split_off_mut(5..));
assert_eq!(None, slice.split_off_mut(..5));
assert_eq!(None, slice.split_off_mut(..=4));
let expected: &mut [_] = &mut ['a', 'b', 'c', 'd'];
assert_eq!(Some(expected), slice.split_off_mut(..4));
```

<a id="method.split_off_first"></a>

1.87.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5048)

#### `pub fn split_off_first<'a>(self: &mut &'a [T]) -> Option<&'a T>`

Removes the first element of the slice and returns a reference to it.

Returns `None` if the slice is empty.

<a id="examples-106"></a>

##### [§](#examples-106)Examples

``` rust
let mut slice: &[_] = &['a', 'b', 'c'];
let first = slice.split_off_first().unwrap();

assert_eq!(slice, &['b', 'c']);
assert_eq!(first, &'a');
```

<a id="method.split_off_first_mut"></a>

1.87.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5073)

#### `pub fn split_off_first_mut<'a>(self: &mut &'a mut [T]) -> Option<&'a mut T>`

Removes the first element of the slice and returns a mutable reference to it.

Returns `None` if the slice is empty.

<a id="examples-107"></a>

##### [§](#examples-107)Examples

``` rust
let mut slice: &mut [_] = &mut ['a', 'b', 'c'];
let first = slice.split_off_first_mut().unwrap();
*first = 'd';

assert_eq!(slice, &['b', 'c']);
assert_eq!(first, &'d');
```

<a id="method.split_off_last"></a>

1.87.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5098)

#### `pub fn split_off_last<'a>(self: &mut &'a [T]) -> Option<&'a T>`

Removes the last element of the slice and returns a reference to it.

Returns `None` if the slice is empty.

<a id="examples-108"></a>

##### [§](#examples-108)Examples

``` rust
let mut slice: &[_] = &['a', 'b', 'c'];
let last = slice.split_off_last().unwrap();

assert_eq!(slice, &['a', 'b']);
assert_eq!(last, &'c');
```

<a id="method.split_off_last_mut"></a>

1.87.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5123)

#### `pub fn split_off_last_mut<'a>(self: &mut &'a mut [T]) -> Option<&'a mut T>`

Removes the last element of the slice and returns a mutable reference to it.

Returns `None` if the slice is empty.

<a id="examples-109"></a>

##### [§](#examples-109)Examples

``` rust
let mut slice: &mut [_] = &mut ['a', 'b', 'c'];
let last = slice.split_off_last_mut().unwrap();
*last = 'd';

assert_eq!(slice, &['a', 'b']);
assert_eq!(last, &'d');
```

<a id="method.get_disjoint_unchecked_mut"></a>

1.86.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5180-5185)

#### `pub unsafe fn get_disjoint_unchecked_mut<I, const N: usize>( &mut self, indices: [I; N], ) -> [&mut <I as SliceIndex<[T]>>::Output; N]`

where I: [GetDisjointMutIndex](https://doc.rust-lang.org/nightly/core/slice/trait.GetDisjointMutIndex.html) + [SliceIndex](https://doc.rust-lang.org/nightly/core/slice/index/trait.SliceIndex.html)\<[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\>,

Returns mutable references to many indices at once, without doing any checks.

An index can be either a `usize`, a [`Range`](https://doc.rust-lang.org/nightly/core/ops/range/struct.Range.html "struct core::ops::range::Range") or a [`RangeInclusive`](https://doc.rust-lang.org/nightly/core/ops/range/struct.RangeInclusive.html "struct core::ops::range::RangeInclusive"). Note that this method takes an array, so all indices must be of the same type. If passed an array of `usize`s this method gives back an array of mutable references to single elements, while if passed an array of ranges it gives back an array of mutable references to slices.

For a safe alternative see [`get_disjoint_mut`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.get_disjoint_mut "method slice::get_disjoint_mut").

<a id="safety-9"></a>

##### [§](#safety-9)Safety

Calling this method with overlapping or out-of-bounds indices is *[undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)* even if the resulting references are not used.

<a id="examples-110"></a>

##### [§](#examples-110)Examples

``` rust
let x = &mut [1, 2, 4];

unsafe {
    let [a, b] = x.get_disjoint_unchecked_mut([0, 2]);
    *a *= 10;
    *b *= 100;
}
assert_eq!(x, &[10, 2, 400]);

unsafe {
    let [a, b] = x.get_disjoint_unchecked_mut([0..1, 1..3]);
    a[0] = 8;
    b[0] = 88;
    b[1] = 888;
}
assert_eq!(x, &[8, 88, 888]);

unsafe {
    let [a, b] = x.get_disjoint_unchecked_mut([1..=2, 0..=0]);
    a[0] = 11;
    a[1] = 111;
    b[0] = 1;
}
assert_eq!(x, &[1, 11, 111]);
```

<a id="method.get_disjoint_mut"></a>

1.86.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5247-5252)

#### `pub fn get_disjoint_mut<I, const N: usize>( &mut self, indices: [I; N], ) -> Result<[&mut <I as SliceIndex<[T]>>::Output; N], GetDisjointMutError>`

where I: [GetDisjointMutIndex](https://doc.rust-lang.org/nightly/core/slice/trait.GetDisjointMutIndex.html) + [SliceIndex](https://doc.rust-lang.org/nightly/core/slice/index/trait.SliceIndex.html)\<[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\>,

Returns mutable references to many indices at once.

An index can be either a `usize`, a [`Range`](https://doc.rust-lang.org/nightly/core/ops/range/struct.Range.html "struct core::ops::range::Range") or a [`RangeInclusive`](https://doc.rust-lang.org/nightly/core/ops/range/struct.RangeInclusive.html "struct core::ops::range::RangeInclusive"). Note that this method takes an array, so all indices must be of the same type. If passed an array of `usize`s this method gives back an array of mutable references to single elements, while if passed an array of ranges it gives back an array of mutable references to slices.

Returns an error if any index is out-of-bounds, or if there are overlapping indices. An empty range is not considered to overlap if it is located at the beginning or at the end of another range, but is considered to overlap if it is located in the middle.

This method does a O(n^2) check to check that there are no overlapping indices, so be careful when passing many indices.

<a id="examples-111"></a>

##### [§](#examples-111)Examples

``` rust
let v = &mut [1, 2, 3];
if let Ok([a, b]) = v.get_disjoint_mut([0, 2]) {
    *a = 413;
    *b = 612;
}
assert_eq!(v, &[413, 2, 612]);

if let Ok([a, b]) = v.get_disjoint_mut([0..1, 1..3]) {
    a[0] = 8;
    b[0] = 88;
    b[1] = 888;
}
assert_eq!(v, &[8, 88, 888]);

if let Ok([a, b]) = v.get_disjoint_mut([1..=2, 0..=0]) {
    a[0] = 11;
    a[1] = 111;
    b[0] = 1;
}
assert_eq!(v, &[1, 11, 111]);
```

<a id="method.element_offset"></a>

1.94.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5298)

#### `pub fn element_offset(&self, element: &T) -> Option<usize>`

Returns the index that an element reference points to.

Returns `None` if `element` does not point to the start of an element within the slice.

This method is useful for extending slice iterators like [`slice::split`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split "method slice::split").

Note that this uses pointer arithmetic and **does not compare elements**. To find the index of an element via comparison, use [`.iter().position()`](https://doc.rust-lang.org/nightly/core/iter/traits/iterator/trait.Iterator.html#method.position "method core::iter::traits::iterator::Iterator::position") instead.

<a id="panics-40"></a>

##### [§](#panics-40)Panics

Panics if `T` is zero-sized.

<a id="examples-112"></a>

##### [§](#examples-112)Examples

Basic usage:

``` rust
let nums: &[u32] = &[1, 7, 1, 1];
let num = &nums[2];

assert_eq!(num, &1);
assert_eq!(nums.element_offset(num), Some(2));
```

Returning `None` with an unaligned element:

``` rust
let arr: &[[u32; 2]] = &[[0, 1], [2, 3]];
let flat_arr: &[u32] = arr.as_flattened();

let ok_elm: &[u32; 2] = flat_arr[0..2].try_into().unwrap();
let weird_elm: &[u32; 2] = flat_arr[1..3].try_into().unwrap();

assert_eq!(ok_elm, &[0, 1]);
assert_eq!(weird_elm, &[1, 2]);

assert_eq!(arr.element_offset(ok_elm), Some(0)); // Points to element 0
assert_eq!(arr.element_offset(weird_elm), None); // Points between element 0 and 1
```

<a id="method.subslice_range"></a>

1.98.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5378)

#### `pub fn subslice_range(&self, subslice: &[T]) -> Option<Range<usize>>`

Returns the range of indices that a subslice points to.

Returns `None` if `subslice` does not point within the slice or if it is not aligned with the elements in the slice.

This method **does not compare elements**. Instead, this method finds the location in the slice that `subslice` was obtained from. To find the index of a subslice via comparison, instead use [`.windows()`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.windows "method slice::windows")[`.position()`](https://doc.rust-lang.org/nightly/core/iter/traits/iterator/trait.Iterator.html#method.position "method core::iter::traits::iterator::Iterator::position").

This method is useful for extending slice iterators like [`slice::split`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split "method slice::split").

Note that this may return a false positive (either `Some(0..0)` or `Some(self.len()..self.len())`) if `subslice` has a length of zero and points to the beginning or end of another, separate, slice.

<a id="panics-41"></a>

##### [§](#panics-41)Panics

Panics if `T` is zero-sized.

<a id="examples-113"></a>

##### [§](#examples-113)Examples

Basic usage:

``` rust
use core::range::Range;

let nums = &[0, 5, 10, 0, 0, 5];

let mut iter = nums
    .split(|t| *t == 0)
    .map(|n| nums.subslice_range(n).unwrap());

assert_eq!(iter.next(), Some(Range { start: 0, end: 0 }));
assert_eq!(iter.next(), Some(Range { start: 1, end: 3 }));
assert_eq!(iter.next(), Some(Range { start: 4, end: 4 }));
assert_eq!(iter.next(), Some(Range { start: 5, end: 6 }));
```

Returning `None` with a slice not aligned to the elements of the base array:

``` rust
use core::range::Range;
use core::slice::from_ref;

let arr: &[[u8; 4]] = &[[0, 1, 2, 3], [4, 5, 6, 7]];
let flattened: &[u8] = arr.as_flattened();

// This sub-slice is aligned with the first element of `arr`:
// &[[0, 1, 2, 3], [4, 5, 6, 7]]
// &[[0, 1, 2, 3]]
let aligned_elem: &[u8; 4] = flattened[0..4].try_into().unwrap();
let aligned_slice: &[[u8; 4]] = from_ref(aligned_elem);

// `aligned_slice` is `&arr[0..1]`
assert_eq!(arr.subslice_range(aligned_slice), Some(Range { start: 0, end: 1 }));

// This sub-slice is **not** aligned to the elements of `arr`, despite pointing inside it:
// &[[0, 1, 2, 3], [4, 5, 6, 7]]
//    &[[1, 2, 3,   4]]
let misaligned_elem: &[u8; 4] = flattened[1..5].try_into().unwrap();
let misaligned_slice: &[[u8; 4]] = from_ref(misaligned_elem);

// `misaligned_slice` has no corresponding slice of `arr`
assert_eq!(arr.subslice_range(misaligned_slice), None);
```

<a id="method.as_slice"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5409)

#### `pub fn as_slice(&self) -> &[T]`

🔬This is a nightly-only experimental API. (`str_as_str`)

Returns the same slice `&[T]`.

This method is redundant when used directly on `&[T]`, but it helps dereferencing other “container” types to slices, for example `Box<[T]>` or `Arc<[T]>`.

<a id="method.as_mut_slice"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5420)

#### `pub fn as_mut_slice(&mut self) -> &mut [T]`

🔬This is a nightly-only experimental API. (`str_as_str`)

Returns the same slice `&mut [T]`.

This method is redundant when used directly on `&mut [T]`, but it helps dereferencing other “container” types to slices, for example `Box<[T]>` or `MutexGuard<[T]>`.

<a id="method.sort"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#131-133)

#### `pub fn sort(&mut self)`

where T: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Sorts the slice in ascending order, preserving initial order of equal elements.

This sort is stable (i.e., does not reorder equal elements) and *O*(*n* \* log(*n*)) worst-case.

If the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `T` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), the function may panic; even if the function exits normally, the resulting order of elements in the slice is unspecified. See also the note on panicking below.

When applicable, unstable sorting is preferred because it is generally faster than stable sorting and it doesn’t allocate auxiliary memory. See [`sort_unstable`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_unstable "method slice::sort_unstable"). The exception are partially sorted slices, which may be better served with `slice::sort`.

Sorting types that only implement [`PartialOrd`](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html "trait core::cmp::PartialOrd") such as [`f32`](https://doc.rust-lang.org/nightly/std/primitive.f32.html "primitive f32") and [`f64`](https://doc.rust-lang.org/nightly/std/primitive.f64.html "primitive f64") require additional precautions. For example, `f32::NAN != f32::NAN`, which doesn’t fulfill the reflexivity requirement of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord"). By using an alternative comparison function with `slice::sort_by` such as [`f32::total_cmp`](https://doc.rust-lang.org/nightly/std/primitive.f32.html#method.total_cmp "method f32::total_cmp") or [`f64::total_cmp`](https://doc.rust-lang.org/nightly/std/primitive.f64.html#method.total_cmp "method f64::total_cmp") that defines a [total order](https://en.wikipedia.org/wiki/Total_order) users can sort slices containing floating-point values. Alternatively, if all values in the slice are guaranteed to be in a subset for which [`PartialOrd::partial_cmp`](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#tymethod.partial_cmp "method core::cmp::PartialOrd::partial_cmp") forms a [total order](https://en.wikipedia.org/wiki/Total_order), it’s possible to sort the slice with `sort_by(|a, b| a.partial_cmp(b).unwrap())`.

<a id="current-implementation-6"></a>

##### [§](#current-implementation-6)Current implementation

The current implementation is based on [driftsort](https://github.com/Voultapher/driftsort) by Orson Peters and Lukas Bergdoll, which combines the fast average case of quicksort with the fast worst case and partial run detection of mergesort, achieving linear time on fully sorted and reversed inputs. On inputs with k distinct elements, the expected time to sort the data is *O*(*n* \* log(*k*)).

The auxiliary memory allocation behavior depends on the input length. Short slices are handled without allocation, medium sized slices allocate `self.len()` and beyond that it clamps at `self.len() / 2`.

<a id="panics-42"></a>

##### [§](#panics-42)Panics

May panic if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `T` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), or if the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") implementation itself panics.

All safe functions on slices preserve the invariant that even if the function panics, all original elements will remain in the slice and any possible modifications via interior mutability are observed in the input. This ensures that recovery code (for instance inside of a `Drop` or following a `catch_unwind`) will still have access to all the original elements. For instance, if the slice belongs to a `Vec`, the `Vec::drop` method will be able to dispose of all contained elements.

<a id="examples-114"></a>

##### [§](#examples-114)Examples

``` rust
let mut v = [4, -5, 1, -3, 2];

v.sort();
assert_eq!(v, [-5, -3, 1, 2, 4]);
```

<a id="method.sort_by"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#192-194)

#### `pub fn sort_by<F>(&mut self, compare: F)`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [Ordering](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html),

Sorts the slice in ascending order with a comparison function, preserving initial order of equal elements.

This sort is stable (i.e., does not reorder equal elements) and *O*(*n* \* log(*n*)) worst-case.

If the comparison function `compare` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), the function may panic; even if the function exits normally, the resulting order of elements in the slice is unspecified. See also the note on panicking below.

For example `|a, b| (a - b).cmp(a)` is a comparison function that is neither transitive nor reflexive nor total, `a < b < c < a` with `a = 1, b = 2, c = 3`. For more information and examples see the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") documentation.

<a id="current-implementation-7"></a>

##### [§](#current-implementation-7)Current implementation

The current implementation is based on [driftsort](https://github.com/Voultapher/driftsort) by Orson Peters and Lukas Bergdoll, which combines the fast average case of quicksort with the fast worst case and partial run detection of mergesort, achieving linear time on fully sorted and reversed inputs. On inputs with k distinct elements, the expected time to sort the data is *O*(*n* \* log(*k*)).

The auxiliary memory allocation behavior depends on the input length. Short slices are handled without allocation, medium sized slices allocate `self.len()` and beyond that it clamps at `self.len() / 2`.

<a id="panics-43"></a>

##### [§](#panics-43)Panics

May panic if `compare` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), or if `compare` itself panics.

All safe functions on slices preserve the invariant that even if the function panics, all original elements will remain in the slice and any possible modifications via interior mutability are observed in the input. This ensures that recovery code (for instance inside of a `Drop` or following a `catch_unwind`) will still have access to all the original elements. For instance, if the slice belongs to a `Vec`, the `Vec::drop` method will be able to dispose of all contained elements.

<a id="examples-115"></a>

##### [§](#examples-115)Examples

``` rust
let mut v = [4, -5, 1, -3, 2];
v.sort_by(|a, b| a.cmp(b));
assert_eq!(v, [-5, -3, 1, 2, 4]);

// reverse sorting
v.sort_by(|a, b| b.cmp(a));
assert_eq!(v, [4, 2, 1, -3, -5]);
```

<a id="method.sort_by_key"></a>

1.7.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#247-250)

#### `pub fn sort_by_key<K, F>(&mut self, f: F)`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> K, K: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Sorts the slice in ascending order with a key extraction function, preserving initial order of equal elements.

This sort is stable (i.e., does not reorder equal elements) and *O*(*m* \* *n* \* log(*n*)) worst-case, where the key function is *O*(*m*).

If the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `K` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), the function may panic; even if the function exits normally, the resulting order of elements in the slice is unspecified. See also the note on panicking below.

<a id="current-implementation-8"></a>

##### [§](#current-implementation-8)Current implementation

The current implementation is based on [driftsort](https://github.com/Voultapher/driftsort) by Orson Peters and Lukas Bergdoll, which combines the fast average case of quicksort with the fast worst case and partial run detection of mergesort, achieving linear time on fully sorted and reversed inputs. On inputs with k distinct elements, the expected time to sort the data is *O*(*n* \* log(*k*)).

The auxiliary memory allocation behavior depends on the input length. Short slices are handled without allocation, medium sized slices allocate `self.len()` and beyond that it clamps at `self.len() / 2`.

<a id="panics-44"></a>

##### [§](#panics-44)Panics

May panic if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `K` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), or if the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") implementation or the key-function `f` panics.

All safe functions on slices preserve the invariant that even if the function panics, all original elements will remain in the slice and any possible modifications via interior mutability are observed in the input. This ensures that recovery code (for instance inside of a `Drop` or following a `catch_unwind`) will still have access to all the original elements. For instance, if the slice belongs to a `Vec`, the `Vec::drop` method will be able to dispose of all contained elements.

<a id="examples-116"></a>

##### [§](#examples-116)Examples

``` rust
let mut v = [4i32, -5, 1, -3, 2];

v.sort_by_key(|k| k.abs());
assert_eq!(v, [1, 2, -3, 4, -5]);
```

<a id="method.sort_by_cached_key"></a>

1.34.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#312-315)

#### `pub fn sort_by_cached_key<K, F>(&mut self, f: F)`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> K, K: [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

Sorts the slice in ascending order with a key extraction function, preserving initial order of equal elements.

This sort is stable (i.e., does not reorder equal elements) and *O*(*m* \* *n* + *n* \* log(*n*)) worst-case, where the key function is *O*(*m*).

During sorting, the key function is called at most once per element, by using temporary storage to remember the results of key evaluation. The order of calls to the key function is unspecified and may change in future versions of the standard library.

If the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `K` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), the function may panic; even if the function exits normally, the resulting order of elements in the slice is unspecified. See also the note on panicking below.

For simple key functions (e.g., functions that are property accesses or basic operations), [`sort_by_key`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.sort_by_key "method slice::sort_by_key") is likely to be faster.

<a id="current-implementation-9"></a>

##### [§](#current-implementation-9)Current implementation

The current implementation is based on [instruction-parallel-network sort](https://github.com/Voultapher/sort-research-rs/tree/main/ipnsort) by Lukas Bergdoll, which combines the fast average case of randomized quicksort with the fast worst case of heapsort, while achieving linear time on fully sorted and reversed inputs. And *O*(*k* \* log(*n*)) where *k* is the number of distinct elements in the input. It leverages superscalar out-of-order execution capabilities commonly found in CPUs, to efficiently perform the operation.

In the worst case, the algorithm allocates temporary storage in a `Vec<(K, usize)>` the length of the slice.

<a id="panics-45"></a>

##### [§](#panics-45)Panics

May panic if the implementation of [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") for `K` does not implement a [total order](https://en.wikipedia.org/wiki/Total_order), or if the [`Ord`](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html "trait core::cmp::Ord") implementation panics.

All safe functions on slices preserve the invariant that even if the function panics, all original elements will remain in the slice and any possible modifications via interior mutability are observed in the input. This ensures that recovery code (for instance inside of a `Drop` or following a `catch_unwind`) will still have access to all the original elements. For instance, if the slice belongs to a `Vec`, the `Vec::drop` method will be able to dispose of all contained elements.

<a id="examples-117"></a>

##### [§](#examples-117)Examples

``` rust
let mut v = [4i32, -5, 1, -3, 2, 10];

// Strings are sorted by lexicographical order.
v.sort_by_cached_key(|k| k.to_string());
assert_eq!(v, [-3, -5, 1, 10, 2, 4]);
```

<a id="method.to_vec"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#372-374)

#### `pub fn to_vec(&self) -> Vec<T>`

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

Copies `self` into a new `Vec`.

<a id="examples-118"></a>

##### [§](#examples-118)Examples

``` rust
let s = [10, 40, 30];
let x = s.to_vec();
// Here, `s` and `x` can be modified independently.
```

<a id="method.to_vec_in"></a>

[Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#396-398)

#### `pub fn to_vec_in<A>(&self, alloc: A) -> Vec<T, A>`

where A: [Allocator](https://doc.rust-lang.org/nightly/core/alloc/trait.Allocator.html), T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

🔬This is a nightly-only experimental API. (`allocator_ext`)

Copies `self` into a new `Vec` with an allocator.

<a id="examples-119"></a>

##### [§](#examples-119)Examples

``` rust
#![feature(allocator_ext)]

use std::alloc::System;

let s = [10, 40, 30];
let x = s.to_vec_in(System);
// Here, `s` and `x` can be modified independently.
```

<a id="method.repeat"></a>

1.40.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#512-514)

#### `pub fn repeat(&self, n: usize) -> Vec<T>`

where T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

Creates a vector by copying a slice `n` times.

<a id="panics-46"></a>

##### [§](#panics-46)Panics

This function will panic if the capacity would overflow.

<a id="examples-120"></a>

##### [§](#examples-120)Examples

``` rust
assert_eq!([1, 2].repeat(3), vec![1, 2, 1, 2, 1, 2]);
```

A panic upon overflow:

[ⓘ](struct.HasManyThrough.md)

``` rust
// this will panic at runtime
b"0123456789abcdef".repeat(usize::MAX);
```

<a id="method.concat"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#596-598)

#### `pub fn concat<Item>(&self) -> <[T] as Concat<Item>>::Output ⓘ`

where [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html): [Concat](https://doc.rust-lang.org/nightly/alloc/slice/trait.Concat.html)\<Item\>, Item: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Flattens a slice of `T` into a single value `Self::Output`.

<a id="examples-121"></a>

##### [§](#examples-121)Examples

``` rust
assert_eq!(["hello", "world"].concat(), "helloworld");
assert_eq!([[1, 2], [3, 4]].concat(), [1, 2, 3, 4]);
```

<a id="method.join"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#615-617)

#### `pub fn join<Separator>( &self, sep: Separator, ) -> <[T] as Join<Separator>>::Output ⓘ`

where [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html): [Join](https://doc.rust-lang.org/nightly/alloc/slice/trait.Join.html)\<Separator\>,

Flattens a slice of `T` into a single value `Self::Output`, placing a given separator between each.

<a id="examples-122"></a>

##### [§](#examples-122)Examples

``` rust
assert_eq!(["hello", "world"].join(" "), "hello world");
assert_eq!([[1, 2], [3, 4]].join(&0), [1, 2, 0, 3, 4]);
assert_eq!([[1, 2], [3, 4]].join(&[0, 0][..]), [1, 2, 0, 0, 3, 4]);
```

<a id="method.connect"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#635-637)

#### `pub fn connect<Separator>( &self, sep: Separator, ) -> <[T] as Join<Separator>>::Output ⓘ`

where [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html): [Join](https://doc.rust-lang.org/nightly/alloc/slice/trait.Join.html)\<Separator\>,

👎Deprecated since 1.3.0:

renamed to join

Flattens a slice of `T` into a single value `Self::Output`, placing a given separator between each.

<a id="examples-123"></a>

##### [§](#examples-123)Examples

``` rust
assert_eq!(["hello", "world"].connect(" "), "hello world");
assert_eq!([[1, 2], [3, 4]].connect(&0), [1, 2, 0, 3, 4]);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [HasManyThrough](struct.HasManyThrough.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn clone(&self) -> HasManyThrough<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [HasManyThrough](struct.HasManyThrough.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [HasManyThrough](struct.HasManyThrough.md)\<T\>

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn default() -> HasManyThrough<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [HasManyThrough](struct.HasManyThrough.md)\<T\>

Reads the loaded models.

<a id="panics-47"></a>

#### [§](#panics-47)Panics

Panics when the relation isn’t loaded, with a message that names the `with` call that loads it.

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `type Target = [T]`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn deref(&self) -> &<HasManyThrough<T> as Deref>::Target`

Dereferences the value.

<a id="impl-DerefMut-for-HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [HasManyThrough](struct.HasManyThrough.md)\<T\>

Gives mutable access to the loaded models, such as to count or load their own relations.

<a id="panics-48"></a>

#### [§](#panics-48)Panics

Panics when the relation isn’t loaded, the same way reading the relation does.

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn deref_mut(&mut self) -> &mut <HasManyThrough<T> as Deref>::Target`

Mutably dereferences the value.

<a id="impl-IntoIterator-for-%26HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<'a, T\> [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html) for &'a [HasManyThrough](struct.HasManyThrough.md)\<T\>

<a id="associatedtype.Item"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `type Item = &'a T`

The type of the elements being iterated over.

<a id="associatedtype.IntoIter"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `type IntoIter = Iter<'a, T>`

Which kind of iterator are we turning this into?

<a id="method.into_iter"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn into_iter(self) -> <&'a HasManyThrough<T> as IntoIterator>::IntoIter`

Creates an iterator from a value. [Read more](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#tymethod.into_iter)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<'a, T\> [Notifiables](../notification/trait.Notifiables.md)\<'a, T\> for &'a [HasManyThrough](struct.HasManyThrough.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Notifiables](../notification/trait.Notifiables.md)\<'a, T\>,

Converts the loaded models into notifiables, so callers can write `notification::to(&team.members)`.

<a id="method.into_notifiables"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn into_notifiables(self) -> Vec<&'a T>`

The notifiables, in order.

<a id="impl-PartialEq-for-HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [HasManyThrough](struct.HasManyThrough.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn eq(&self, other: &HasManyThrough<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Recipients-for-%26HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<'a, T\> [Recipients](../mail/trait.Recipients.md) for &'a [HasManyThrough](struct.HasManyThrough.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Recipients](../mail/trait.Recipients.md),

Converts the loaded models into mail recipients through each model’s own `Address` conversion, so callers can write `mail::to(&team.members)`.

<a id="method.into_addresses"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

#### `fn into_addresses(self) -> Vec<Address>`

Returns the recipients’ addresses.
