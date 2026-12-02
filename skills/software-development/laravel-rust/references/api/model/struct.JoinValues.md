> Laravel Rust 0.1.4 · `laravel::model::JoinValues` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.JoinValues.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#268)

[laravel](../index.md)::[model](index.md)

# Struct JoinValues 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#268)

``` rust
pub struct JoinValues<J> { /* private fields */ }
```

Values for the columns of a join row `J`, for the writes of a relation whose join row is `J`.

`joined!` builds these values. The writes also accept the builder that `Membership::values()` returns.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JoinValues%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#311)

### impl\<J\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [JoinValues](struct.JoinValues.md)\<J\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#312)

#### `fn clone(&self) -> JoinValues<J>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-JoinValues%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#320)

### impl\<J\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [JoinValues](struct.JoinValues.md)\<J\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#321)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#707)

### impl\<N, J, T, W\> [IntoKeys](trait.IntoKeys.md)\<N, [JoinValues](struct.JoinValues.md)\<J\>\> for [(T, W)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md), T: [IntoKeys](trait.IntoKeys.md)\<N, [JoinValues](struct.JoinValues.md)\<J\>\>, W: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[JoinValues](struct.JoinValues.md)\<J\>\>,

Related models with the values of their join rows, through a relation with the join row `J`.

The values come from `joined!` or from the builder that the join row’s `values()` starts. When `W` is neither, the compiler error names `IntoKeys` instead of `From`, whose implementations point at the join row’s derive.
