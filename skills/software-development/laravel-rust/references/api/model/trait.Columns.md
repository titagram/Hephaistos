> Laravel Rust 0.1.4 · `laravel::model::Columns` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.Columns.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#472)

[laravel](../index.md)::[model](index.md)

# Trait Columns 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#472)

``` rust
pub trait Columns<M> {
    // Required method
    fn names(self) -> Vec<&'static str>;
}
```

Columns of model `M`, which a model’s `upsert` accepts for `unique_by` and `updates`.

The columns are either an array of columns of one type, or a tuple of up to six columns, such as `(User::email, User::votes)`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.names"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#474)

#### `fn names(self) -> Vec<&'static str>`

Returns the columns’ names.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

### impl\<M, A, B, C, D, E, F\> [Columns](trait.Columns.md)\<M\> for ([Column](struct.Column.md)\<M, A\>, [Column](struct.Column.md)\<M, B\>, [Column](struct.Column.md)\<M, C\>, [Column](struct.Column.md)\<M, D\>, [Column](struct.Column.md)\<M, E\>, [Column](struct.Column.md)\<M, F\>)

<a id="method.names"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

#### `fn names(self) -> Vec<&'static str>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

### impl\<M, A, B, C, D, E\> [Columns](trait.Columns.md)\<M\> for ([Column](struct.Column.md)\<M, A\>, [Column](struct.Column.md)\<M, B\>, [Column](struct.Column.md)\<M, C\>, [Column](struct.Column.md)\<M, D\>, [Column](struct.Column.md)\<M, E\>)

<a id="method.names-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

#### `fn names(self) -> Vec<&'static str>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

### impl\<M, A, B, C, D\> [Columns](trait.Columns.md)\<M\> for ([Column](struct.Column.md)\<M, A\>, [Column](struct.Column.md)\<M, B\>, [Column](struct.Column.md)\<M, C\>, [Column](struct.Column.md)\<M, D\>)

<a id="method.names-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

#### `fn names(self) -> Vec<&'static str>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

### impl\<M, A, B, C\> [Columns](trait.Columns.md)\<M\> for ([Column](struct.Column.md)\<M, A\>, [Column](struct.Column.md)\<M, B\>, [Column](struct.Column.md)\<M, C\>)

<a id="method.names-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

#### `fn names(self) -> Vec<&'static str>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

### impl\<M, A, B\> [Columns](trait.Columns.md)\<M\> for ([Column](struct.Column.md)\<M, A\>, [Column](struct.Column.md)\<M, B\>)

<a id="method.names-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

#### `fn names(self) -> Vec<&'static str>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

### impl\<M, A\> [Columns](trait.Columns.md)\<M\> for ([Column](struct.Column.md)\<M, A\>,)

<a id="method.names-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#493)

#### `fn names(self) -> Vec<&'static str>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#477)

### impl\<M, T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [Columns](trait.Columns.md)\<M\> for \[[Column](struct.Column.md)\<M, T\>; [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

<a id="method.names-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#478)

#### `fn names(self) -> Vec<&'static str>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
