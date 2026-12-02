> Laravel Rust 0.1.4 · `laravel::db::Vector` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Vector.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#89)

[laravel](../index.md)::[db](index.md)

# Struct Vector 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#89)

``` rust
pub struct Vector(/* private fields */);
```

An embedding stored in a vector column.

A `Vector` decodes from a row and writes as a value. It derefs to its components, so you may pass it to the vector search methods as an embedding.

``` rust
use laravel::db::{self, Vector, col, values};

let embedding: Option<Vector> = db::table("documents")
    .filter(col("id").eq(1))
    .value("embedding")
    .await?;

if let Some(embedding) = embedding {
    let similar = db::table("documents").similar_to("embedding", &embedding, 0.8).limit(5);

    db::table("drafts")
        .insert(values! { title: "Copy", embedding: embedding })
        .await?;
}
```

<a id="deref-methods-%5Bf32%5D"></a>

## Methods from [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html)\<Target = \[[f32](https://doc.rust-lang.org/nightly/std/primitive.f32.html)\]\>

<a id="deref-methods-%5Bf32%5D-1"></a>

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

<a id="method.split_first"></a>

1.5.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#202)

#### `pub fn split_first(&self) -> Option<(&T, &[T])>`

Returns the first and all the rest of the elements of the slice, or `None` if it is empty.

<a id="examples-3"></a>

##### [§](#examples-3)Examples

``` rust
let many = &[0, 1, 2];
assert_eq!(many.split_first(), Some((&0, &[1, 2][..])));

let one = &[42];
assert_eq!(one.split_first(), Some((&42, &[][..])));

let none: &[i32] = &[];
assert_eq!(none.split_first(), None);
```

<a id="method.split_last"></a>

1.5.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#254)

#### `pub fn split_last(&self) -> Option<(&T, &[T])>`

Returns the last and all the rest of the elements of the slice, or `None` if it is empty.

<a id="examples-4"></a>

##### [§](#examples-4)Examples

``` rust
let many = &[0, 1, 2];
assert_eq!(many.split_last(), Some((&2, &[0, 1][..])));

let one = &[42];
assert_eq!(one.split_last(), Some((&42, &[][..])));

let none: &[i32] = &[];
assert_eq!(none.split_last(), None);
```

<a id="method.last"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#303)

#### `pub fn last(&self) -> Option<&T>`

Returns the last element of the slice, or `None` if it is empty.

<a id="examples-5"></a>

##### [§](#examples-5)Examples

``` rust
let v = [10, 40, 30];
assert_eq!(Some(&30), v.last());

let w: &[i32] = &[];
assert_eq!(None, w.last());
```

<a id="method.first_chunk"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#349)

#### `pub fn first_chunk<const N: usize>(&self) -> Option<&[T; N]>`

Returns an array reference to the first `N` items in the slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-6"></a>

##### [§](#examples-6)Examples

``` rust
let u = [10, 40, 30];
assert_eq!(Some(&[10, 40]), u.first_chunk::<2>());

let v: &[i32] = &[10];
assert_eq!(None, v.first_chunk::<2>());

let w: &[i32] = &[];
assert_eq!(Some(&[]), w.first_chunk::<0>());
```

<a id="method.split_first_chunk"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#409)

#### `pub fn split_first_chunk<const N: usize>(&self) -> Option<(&[T; N], &[T])>`

Returns an array reference to the first `N` items in the slice and the remaining slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-7"></a>

##### [§](#examples-7)Examples

``` rust
let x = &[0, 1, 2];

if let Some((first, elements)) = x.split_first_chunk::<2>() {
    assert_eq!(first, &[0, 1]);
    assert_eq!(elements, &[2]);
}

assert_eq!(None, x.split_first_chunk::<4>());
```

<a id="method.split_last_chunk"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#469)

#### `pub fn split_last_chunk<const N: usize>(&self) -> Option<(&[T], &[T; N])>`

Returns an array reference to the last `N` items in the slice and the remaining slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-8"></a>

##### [§](#examples-8)Examples

``` rust
let x = &[0, 1, 2];

if let Some((elements, last)) = x.split_last_chunk::<2>() {
    assert_eq!(elements, &[0]);
    assert_eq!(last, &[1, 2]);
}

assert_eq!(None, x.split_last_chunk::<4>());
```

<a id="method.last_chunk"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#531)

#### `pub fn last_chunk<const N: usize>(&self) -> Option<&[T; N]>`

Returns an array reference to the last `N` items in the slice.

If the slice is not at least `N` in length, this will return `None`.

<a id="examples-9"></a>

##### [§](#examples-9)Examples

``` rust
let u = [10, 40, 30];
assert_eq!(Some(&[40, 30]), u.last_chunk::<2>());

let v: &[i32] = &[10];
assert_eq!(None, v.last_chunk::<2>());

let w: &[i32] = &[];
assert_eq!(Some(&[]), w.last_chunk::<0>());
```

<a id="method.get"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#594-596)

#### `pub fn get<I>(&self, index: I) -> Option<&<I as SliceIndex<[T]>>::Output>`

where I: [SliceIndex](https://doc.rust-lang.org/nightly/core/slice/index/trait.SliceIndex.html)\<[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\>,

Returns a reference to an element or subslice depending on the type of index.

- If given a position, returns a reference to the element at that position or `None` if out of bounds.
- If given a range, returns the subslice corresponding to that range, or `None` if out of bounds.

<a id="examples-10"></a>

##### [§](#examples-10)Examples

``` rust
let v = [10, 40, 30];
assert_eq!(Some(&40), v.get(1));
assert_eq!(Some(&[10, 40][..]), v.get(0..2));
assert_eq!(None, v.get(3));
assert_eq!(None, v.get(0..4));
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

<a id="examples-11"></a>

##### [§](#examples-11)Examples

``` rust
let x = &[1, 2, 4];

unsafe {
    assert_eq!(x.get_unchecked(1), &2);
}
```

<a id="method.as_ptr"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#750)

#### `pub fn as_ptr(&self) -> *const T`

Returns a raw pointer to the slice’s buffer.

The caller must ensure that the slice outlives the pointer this function returns, or else it will end up dangling.

The caller must also ensure that the memory the pointer (non-transitively) points to is never written to (except inside an `UnsafeCell`) using this pointer or any pointer derived from it. If you need to mutate the contents of the slice, use [`as_mut_ptr`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_mut_ptr "method slice::as_mut_ptr").

Modifying the container referenced by this slice may cause its buffer to be reallocated, which would also make any pointers to it invalid.

<a id="examples-12"></a>

##### [§](#examples-12)Examples

``` rust
let x = &[1, 2, 4];
let x_ptr = x.as_ptr();

unsafe {
    for i in 0..x.len() {
        assert_eq!(x.get_unchecked(i), &*x_ptr.add(i));
    }
}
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

<a id="method.as_array"></a>

1.93.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#875)

#### `pub fn as_array<const N: usize>(&self) -> Option<&[T; N]>`

Gets a reference to the underlying array.

If `N` is not exactly equal to the length of `self`, then this method returns `None`.

<a id="method.iter"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1061)

#### `pub fn iter(&self) -> Iter<'_, T> ⓘ`

Returns an iterator over the slice.

The iterator yields all items from start to end.

<a id="examples-13"></a>

##### [§](#examples-13)Examples

``` rust
let x = &[1, 2, 4];
let mut iterator = x.iter();

assert_eq!(iterator.next(), Some(&1));
assert_eq!(iterator.next(), Some(&2));
assert_eq!(iterator.next(), Some(&4));
assert_eq!(iterator.next(), None);
```

<a id="method.windows"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1136)

#### `pub fn windows(&self, size: usize) -> Windows<'_, T> ⓘ`

Returns an iterator over all contiguous windows of length `size`. The windows overlap. If the slice is shorter than `size`, the iterator returns no values.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if `size` is zero.

<a id="examples-14"></a>

##### [§](#examples-14)Examples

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

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics if `chunk_size` is zero.

<a id="examples-15"></a>

##### [§](#examples-15)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.chunks(2);
assert_eq!(iter.next().unwrap(), &['l', 'o']);
assert_eq!(iter.next().unwrap(), &['r', 'e']);
assert_eq!(iter.next().unwrap(), &['m']);
assert!(iter.next().is_none());
```

<a id="method.chunks_exact"></a>

1.31.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1263)

#### `pub fn chunks_exact(&self, chunk_size: usize) -> ChunksExact<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the beginning of the slice.

The chunks are slices and do not overlap. If `chunk_size` does not divide the length of the slice, then the last up to `chunk_size-1` elements will be omitted and can be retrieved from the `remainder` function of the iterator.

Due to each chunk having exactly `chunk_size` elements, the compiler can often optimize the resulting code better than in the case of [`chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks "method slice::chunks").

See [`chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks "method slice::chunks") for a variant of this iterator that also returns the remainder as a smaller chunk, and [`rchunks_exact`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks_exact "method slice::rchunks_exact") for the same iterator but starting at the end of the slice.

If your `chunk_size` is a constant, consider using [`as_chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_chunks "method slice::as_chunks") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics if `chunk_size` is zero.

<a id="examples-16"></a>

##### [§](#examples-16)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.chunks_exact(2);
assert_eq!(iter.next().unwrap(), &['l', 'o']);
assert_eq!(iter.next().unwrap(), &['r', 'e']);
assert!(iter.next().is_none());
assert_eq!(iter.remainder(), &['m']);
```

<a id="method.as_chunks_unchecked"></a>

1.88.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1359-1361)

#### `pub unsafe fn as_chunks_unchecked<const N: usize>(&self) -> &[[T; N]]`

Splits the slice into a slice of `N`-element arrays, assuming that there’s no remainder.

This is the inverse operation to [`as_flattened`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_flattened "method slice::as_flattened").

As this is `unsafe`, consider whether you could use [`as_chunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_chunks "method slice::as_chunks") or [`as_rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_rchunks "method slice::as_rchunks") instead, perhaps via something like `if let (chunks, []) = slice.as_chunks()` or `let (chunks, []) = slice.as_chunks() else { unreachable!() };`.

<a id="safety-1"></a>

##### [§](#safety-1)Safety

This may only be called when

- The slice splits exactly into `N`-element chunks (aka `self.len() % N == 0`).
- `N != 0`.

<a id="examples-17"></a>

##### [§](#examples-17)Examples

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

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics if `N` is zero.

Note that this check is against a const generic parameter, not a runtime value, and thus a particular monomorphization will either always panic or it will never panic.

<a id="examples-18"></a>

##### [§](#examples-18)Examples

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

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics if `N` is zero.

Note that this check is against a const generic parameter, not a runtime value, and thus a particular monomorphization will either always panic or it will never panic.

<a id="examples-19"></a>

##### [§](#examples-19)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let (remainder, chunks) = slice.as_rchunks();
assert_eq!(remainder, &['l']);
assert_eq!(chunks, &[['o', 'r'], ['e', 'm']]);
```

<a id="method.array_windows"></a>

1.94.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1675-1677)

#### `pub fn array_windows<const N: usize>(&self) -> ArrayWindows<'_, T, N> ⓘ`

Returns an iterator over overlapping windows of `N` elements of a slice, starting at the beginning of the slice.

This is the const generic equivalent of [`windows`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.windows "method slice::windows").

If `N` is greater than the size of the slice, it will return no windows.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics if `N` is zero.

Note that this check is against a const generic parameter, not a runtime value, and thus a particular monomorphization will either always panic or it will never panic.

<a id="examples-20"></a>

##### [§](#examples-20)Examples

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

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics if `chunk_size` is zero.

<a id="examples-21"></a>

##### [§](#examples-21)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.rchunks(2);
assert_eq!(iter.next().unwrap(), &['e', 'm']);
assert_eq!(iter.next().unwrap(), &['o', 'r']);
assert_eq!(iter.next().unwrap(), &['l']);
assert!(iter.next().is_none());
```

<a id="method.rchunks_exact"></a>

1.31.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1806)

#### `pub fn rchunks_exact(&self, chunk_size: usize) -> RChunksExact<'_, T> ⓘ`

Returns an iterator over `chunk_size` elements of the slice at a time, starting at the end of the slice.

The chunks are slices and do not overlap. If `chunk_size` does not divide the length of the slice, then the last up to `chunk_size-1` elements will be omitted and can be retrieved from the `remainder` function of the iterator.

Due to each chunk having exactly `chunk_size` elements, the compiler can often optimize the resulting code better than in the case of [`rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks "method slice::rchunks").

See [`rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.rchunks "method slice::rchunks") for a variant of this iterator that also returns the remainder as a smaller chunk, and [`chunks_exact`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.chunks_exact "method slice::chunks_exact") for the same iterator but starting at the beginning of the slice.

If your `chunk_size` is a constant, consider using [`as_rchunks`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.as_rchunks "method slice::as_rchunks") instead, which will give references to arrays of exactly that length, rather than slices.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics if `chunk_size` is zero.

<a id="examples-22"></a>

##### [§](#examples-22)Examples

``` rust
let slice = ['l', 'o', 'r', 'e', 'm'];
let mut iter = slice.rchunks_exact(2);
assert_eq!(iter.next().unwrap(), &['e', 'm']);
assert_eq!(iter.next().unwrap(), &['o', 'r']);
assert!(iter.next().is_none());
assert_eq!(iter.remainder(), &['l']);
```

<a id="method.chunk_by"></a>

1.77.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1895-1897)

#### `pub fn chunk_by<F>(&self, pred: F) -> ChunkBy<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html), [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over the slice producing non-overlapping runs of elements using the predicate to separate them.

The predicate is called for every pair of consecutive elements, meaning that it is called on `slice[0]` and `slice[1]`, followed by `slice[1]` and `slice[2]`, and so on.

<a id="examples-23"></a>

##### [§](#examples-23)Examples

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

<a id="method.split_at"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#1983)

#### `pub fn split_at(&self, mid: usize) -> (&[T], &[T])`

Divides one slice into two at an index.

The first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics if `mid > len`. For a non-panicking alternative see [`split_at_checked`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at_checked "method slice::split_at_checked").

<a id="examples-24"></a>

##### [§](#examples-24)Examples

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

<a id="method.split_at_unchecked"></a>

1.79.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2069)

#### `pub unsafe fn split_at_unchecked(&self, mid: usize) -> (&[T], &[T])`

Divides one slice into two at an index, without doing bounds checking.

The first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

For a safe alternative see [`split_at`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split_at "method slice::split_at").

<a id="safety-2"></a>

##### [§](#safety-2)Safety

Calling this method with an out-of-bounds index is *[undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html)* even if the resulting reference is not used. The caller has to ensure that `0 <= mid <= self.len()`.

<a id="examples-25"></a>

##### [§](#examples-25)Examples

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

<a id="method.split_at_checked"></a>

1.80.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2184)

#### `pub fn split_at_checked(&self, mid: usize) -> Option<(&[T], &[T])>`

Divides one slice into two at an index, returning `None` if the slice is too short.

If `mid ≤ len`, returns a pair of slices where the first will contain all indices from `[0, mid)` (excluding the index `mid` itself) and the second will contain all indices from `[mid, len)` (excluding the index `len` itself).

Otherwise, if `mid > len`, returns `None`.

<a id="examples-26"></a>

##### [§](#examples-26)Examples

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

<a id="method.split"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2275-2277)

#### `pub fn split<F>(&self, pred: F) -> Split<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred`. The matched element is not contained in the subslices.

<a id="examples-27"></a>

##### [§](#examples-27)Examples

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

<a id="method.split_inclusive"></a>

1.51.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2333-2335)

#### `pub fn split_inclusive<F>(&self, pred: F) -> SplitInclusive<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred`. The matched element is contained in the end of the previous subslice as a terminator.

<a id="examples-28"></a>

##### [§](#examples-28)Examples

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

<a id="method.rsplit"></a>

1.27.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2393-2395)

#### `pub fn rsplit<F>(&self, pred: F) -> RSplit<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred`, starting at the end of the slice and working backwards. The matched element is not contained in the subslices.

<a id="examples-29"></a>

##### [§](#examples-29)Examples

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

<a id="method.splitn"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2447-2449)

#### `pub fn splitn<F>(&self, n: usize, pred: F) -> SplitN<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred`, limited to returning at most `n` items. The matched element is not contained in the subslices.

The last element returned, if any, will contain the remainder of the slice.

<a id="examples-30"></a>

##### [§](#examples-30)Examples

Print the slice split once by numbers divisible by 3 (i.e., `[10, 40]`, `[20, 60, 50]`):

``` rust
let v = [10, 40, 30, 20, 60, 50];

for group in v.splitn(2, |num| *num % 3 == 0) {
    println!("{group:?}");
}
```

<a id="method.rsplitn"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2502-2504)

#### `pub fn rsplitn<F>(&self, n: usize, pred: F) -> RSplitN<'_, T, F> ⓘ`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Returns an iterator over subslices separated by elements that match `pred` limited to returning at most `n` items. This starts at the end of the slice and works backwards. The matched element is not contained in the subslices.

The last element returned, if any, will contain the remainder of the slice.

<a id="examples-31"></a>

##### [§](#examples-31)Examples

Print the slice split once, starting from the end, by numbers divisible by 3 (i.e., `[50]`, `[10, 40, 30, 20]`):

``` rust
let v = [10, 40, 30, 20, 60, 50];

for group in v.rsplitn(2, |num| *num % 3 == 0) {
    println!("{group:?}");
}
```

<a id="method.split_once"></a>

1.101.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#2555-2557)

#### `pub fn split_once<F>(&self, pred: F) -> Option<(&[T], &[T])>`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html),

Splits the slice on the first element that matches the specified predicate.

If any matching elements are present in the slice, returns the prefix before the match and suffix after. The matching element itself is not included. If no elements match, returns `None`.

<a id="examples-32"></a>

##### [§](#examples-32)Examples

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

<a id="examples-33"></a>

##### [§](#examples-33)Examples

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

<a id="examples-34"></a>

##### [§](#examples-34)Examples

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

<a id="examples-35"></a>

##### [§](#examples-35)Examples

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

<a id="examples-36"></a>

##### [§](#examples-36)Examples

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

<a id="examples-37"></a>

##### [§](#examples-37)Examples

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

<a id="examples-38"></a>

##### [§](#examples-38)Examples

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

<a id="examples-39"></a>

##### [§](#examples-39)Examples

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

<a id="examples-40"></a>

##### [§](#examples-40)Examples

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

<a id="examples-41"></a>

##### [§](#examples-41)Examples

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

<a id="examples-42"></a>

##### [§](#examples-42)Examples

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

<a id="examples-43"></a>

##### [§](#examples-43)Examples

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

<a id="examples-44"></a>

##### [§](#examples-44)Examples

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

<a id="method.align_to"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4535)

#### `pub unsafe fn align_to<U>(&self) -> (&[T], &[U], &[T])`

Transmutes the slice to a slice of another type, ensuring alignment of the types is maintained.

This method splits the slice into three distinct slices: prefix, correctly aligned middle slice of a new type, and the suffix slice. The middle part will be as big as possible under the given alignment constraint and element size.

This method has no purpose when either input element `T` or output element `U` are zero-sized and will return the original slice without splitting anything.

<a id="safety-3"></a>

##### [§](#safety-3)Safety

This method is essentially a `transmute` with respect to the elements in the returned middle slice, so all the usual caveats pertaining to `transmute::<T, U>` also apply here.

<a id="examples-45"></a>

##### [§](#examples-45)Examples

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

<a id="method.as_simd"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4691-4694)

#### `pub fn as_simd<const LANES: usize>(&self) -> (&[T], &[Simd<T, LANES>], &[T])`

where [Simd](https://doc.rust-lang.org/nightly/core/core_simd/vector/struct.Simd.html)\<T, LANES\>: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[[T; LANES]](https://doc.rust-lang.org/nightly/std/primitive.array.html)\>, T: [SimdElement](https://doc.rust-lang.org/nightly/core/core_simd/vector/trait.SimdElement.html),

🔬This is a nightly-only experimental API. (`portable_simd`)

Splits a slice into a prefix, a middle of aligned SIMD types, and a suffix.

This is a safe wrapper around [`slice::align_to`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.align_to "method slice::align_to"), so inherits the same guarantees as that method.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

This will panic if the size of the SIMD type is different from `LANES` times that of the scalar.

At the time of writing, the trait restrictions on `Simd<T, LANES>` keeps that from ever happening, as only power-of-two numbers of lanes are supported. It’s possible that, in the future, those restrictions might be lifted in a way that would make it possible to see panics from this method for something like `LANES == 3`.

<a id="examples-46"></a>

##### [§](#examples-46)Examples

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

<a id="method.is_sorted"></a>

1.82.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#4764-4766)

#### `pub fn is_sorted(&self) -> bool`

where T: [PartialOrd](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html),

Checks if the elements of this slice are sorted.

That is, for each element `a` and its following element `b`, `a <= b` must hold. If the slice yields exactly zero or one element, `true` is returned.

Note that if `Self::Item` is only `PartialOrd`, but not `Ord`, the above definition implies that this function returns `false` if any two consecutive items are not comparable.

<a id="examples-47"></a>

##### [§](#examples-47)Examples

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

<a id="examples-48"></a>

##### [§](#examples-48)Examples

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

<a id="examples-49"></a>

##### [§](#examples-49)Examples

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

<a id="examples-50"></a>

##### [§](#examples-50)Examples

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

<a id="method.element_offset"></a>

1.94.0 · [Source](https://doc.rust-lang.org/nightly/src/core/slice/mod.rs.html#5298)

#### `pub fn element_offset(&self, element: &T) -> Option<usize>`

Returns the index that an element reference points to.

Returns `None` if `element` does not point to the start of an element within the slice.

This method is useful for extending slice iterators like [`slice::split`](https://doc.rust-lang.org/nightly/std/primitive.slice.html#method.split "method slice::split").

Note that this uses pointer arithmetic and **does not compare elements**. To find the index of an element via comparison, use [`.iter().position()`](https://doc.rust-lang.org/nightly/core/iter/traits/iterator/trait.Iterator.html#method.position "method core::iter::traits::iterator::Iterator::position") instead.

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics if `T` is zero-sized.

<a id="examples-51"></a>

##### [§](#examples-51)Examples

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

<a id="panics-11"></a>

##### [§](#panics-11)Panics

Panics if `T` is zero-sized.

<a id="examples-52"></a>

##### [§](#examples-52)Examples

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

<a id="method.to_vec"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#372-374)

#### `pub fn to_vec(&self) -> Vec<T>`

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

Copies `self` into a new `Vec`.

<a id="examples-53"></a>

##### [§](#examples-53)Examples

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

<a id="examples-54"></a>

##### [§](#examples-54)Examples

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

<a id="panics-12"></a>

##### [§](#panics-12)Panics

This function will panic if the capacity would overflow.

<a id="examples-55"></a>

##### [§](#examples-55)Examples

``` rust
assert_eq!([1, 2].repeat(3), vec![1, 2, 1, 2, 1, 2]);
```

A panic upon overflow:

[ⓘ](struct.Vector.md)

``` rust
// this will panic at runtime
b"0123456789abcdef".repeat(usize::MAX);
```

<a id="method.concat"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#596-598)

#### `pub fn concat<Item>(&self) -> <[T] as Concat<Item>>::Output ⓘ`

where [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html): [Concat](https://doc.rust-lang.org/nightly/alloc/slice/trait.Concat.html)\<Item\>, Item: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Flattens a slice of `T` into a single value `Self::Output`.

<a id="examples-56"></a>

##### [§](#examples-56)Examples

``` rust
assert_eq!(["hello", "world"].concat(), "helloworld");
assert_eq!([[1, 2], [3, 4]].concat(), [1, 2, 3, 4]);
```

<a id="method.join"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/alloc/slice.rs.html#615-617)

#### `pub fn join<Separator>( &self, sep: Separator, ) -> <[T] as Join<Separator>>::Output ⓘ`

where [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html): [Join](https://doc.rust-lang.org/nightly/alloc/slice/trait.Join.html)\<Separator\>,

Flattens a slice of `T` into a single value `Self::Output`, placing a given separator between each.

<a id="examples-57"></a>

##### [§](#examples-57)Examples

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

<a id="examples-58"></a>

##### [§](#examples-58)Examples

``` rust
assert_eq!(["hello", "world"].connect(" "), "hello world");
assert_eq!([[1, 2], [3, 4]].connect(&0), [1, 2, 0, 3, 4]);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

### `impl Clone for Vector`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

#### `fn clone(&self) -> Vector`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

### `impl Debug for Vector`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Decode-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#514)

### `impl Decode for Vector`

pgvector sends a vector as its dimension count, an unused word, and big-endian floats, and MariaDB as packed little-endian floats.

<a id="method.decode"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#523)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Vector, Error>`

Decode the column at the zero-based position `index`. [Read more](trait.Decode.md#tymethod.decode)

<a id="associatedconstant.NULLABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#324)

#### `const NULLABLE: bool = false`

Whether SQL NULL decodes into this type, as it does into `Option<T>`. When `false`, `AnyRow::try_get` fails on NULL without calling [`Decode::decode`](trait.Decode.md#tymethod.decode "associated function laravel::db::Decode::decode").

<a id="impl-Default-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

### `impl Default for Vector`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

#### `fn default() -> Vector`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#103)

### `impl Deref for Vector`

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#104)

#### `type Target = [f32]`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#106)

#### `fn deref(&self) -> &[f32]`

Dereferences the value.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Vector](struct.Vector.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<Vector, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#393)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Vector](struct.Vector.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#394)

#### `fn from(value: &&'a Vector) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#387)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Vector](struct.Vector.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#388)

#### `fn from(value: &'a Vector) -> Value<'a>`

Converts to this type from the input type.

<a id="impl-From%3CVec%3Cf32%3E%3E-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#91)

### `impl From<Vec<f32>> for Vector`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#92)

#### `fn from(components: Vec<f32>) -> Vector`

Converts to this type from the input type.

<a id="impl-From%3CVector%3E-for-Vec%3Cf32%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#97)

### `impl From<Vector> for Vec<f32>`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#98)

#### `fn from(vector: Vector) -> Vec<f32>`

Converts to this type from the input type.

<a id="impl-From%3CVector%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#111)

### `impl From<Vector> for Expr`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#112)

#### `fn from(vector: Vector) -> Expr`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#381)

### `impl From<Vector> for Value<'_>`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#382)

#### `fn from(value: Vector) -> Value<'_>`

Converts to this type from the input type.

<a id="impl-Nullable-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#375)

### `impl Nullable for Vector`

<a id="method.null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#376)

#### `fn null() -> Value<'static>`

SQL NULL with this type’s encoding.

<a id="impl-PartialEq-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

### `impl PartialEq for Vector`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

#### `fn eq(&self, other: &Vector) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

### `impl Serialize for Vector`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#87)

### `impl StructuralPartialEq for Vector`
