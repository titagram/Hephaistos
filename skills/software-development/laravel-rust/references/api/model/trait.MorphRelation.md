> Laravel Rust 0.1.4 · `laravel::model::MorphRelation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.MorphRelation.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#669)

[laravel](../index.md)::[model](index.md)

# Trait MorphRelation 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#669)

``` rust
pub trait MorphRelation<M>:
    Copy
    + Send
    + Sync
    + 'staticwhere
    M: Model,{
    // Provided methods
    fn morph_with<N, R>(self, relations: R) -> MorphEager<Self::Field>
       where N: Model,
             R: IntoEager<N>,
             <Self::Field as MorphField>::Enum: Variant<N> { ... }
    fn query<N>(
        self,
        clauses: impl FnOnce(Builder<N>) -> Builder<N>,
    ) -> MorphEager<Self::Field>
       where N: Model,
             <Self::Field as MorphField>::Enum: Variant<N> { ... }
    fn of<N>(self) -> MorphOf<Self::Field, N>
       where N: Model,
             <Self::Field as MorphField>::Enum: Variant<N> { ... }
    fn is<N>(self, model: &N) -> Condition
       where N: Model,
             <Self::Field as MorphField>::Enum: Variant<N> { ... }
    fn exists(self) -> Condition { ... }
}
```

The methods of a `#[morph_to]` relation method used as a value, such as `Comment::commentable`.

Pass the relation to `with` and `has`, or call this trait’s methods to load each variant’s own relations and to filter by the model the relation refers to:

``` rust
let comments = Comment::query()
    .with(Comment::commentable.morph_with(Post::user))
    .has_where(Comment::commentable.of::<Post>(), Post::title.starts_with("Laravel"))
    .get()
    .await?;

let on_post = Comment::query().filter(Comment::commentable.is(&post)).get().await?;
```

The `laravel::prelude` module brings the trait into scope.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.morph_with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#678)

#### `fn morph_with<N, R>(self, relations: R) -> MorphEager<Self::Field>`

where N: [Model](trait.Model.md), R: [IntoEager](trait.IntoEager.md)\<N\>, \<Self::Field as MorphField\>::Enum: Variant\<N\>,

Loads this relation, and loads `relations` into each model of the variant that holds an `N`.

The `relations` are one relation of `N` or a tuple of them, such as `Post::user` or `(Post::user, Post::tags)`. Chain calls to load relations for other variants.

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#689)

#### `fn query<N>( self, clauses: impl FnOnce(Builder<N>) -> Builder<N>, ) -> MorphEager<Self::Field>`

where N: [Model](trait.Model.md), \<Self::Field as MorphField\>::Enum: Variant\<N\>,

Loads this relation with clauses for the query of the variant that holds an `N`, such as `Comment::commentable.query::<Post>(|posts| posts.with(Post::user))`.

<a id="method.of"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#702)

#### `fn of<N>(self) -> MorphOf<Self::Field, N>`

where N: [Model](trait.Model.md), \<Self::Field as MorphField\>::Enum: Variant\<N\>,

Returns this relation narrowed to an `N`, which `has`, `has_where`, `doesnt_have`, and `doesnt_have_where` accept.

`doesnt_have` keeps the rows whose type column names `N` and whose `N` no longer exists. It doesn’t keep the rows that refer to another model.

<a id="method.is"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#712)

#### `fn is<N>(self, model: &N) -> Condition`

where N: [Model](trait.Model.md), \<Self::Field as MorphField\>::Enum: Variant\<N\>,

Returns the condition that the relation refers to `model`, which means its type column holds the model’s morph name and its key column holds the model’s key.

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#723)

#### `fn exists(self) -> Condition`

Returns the condition that the relation refers to an existing row of any of the enum’s models.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-MorphRelation%3CM%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#728)

### impl\<M, K, F\> [MorphRelation](trait.MorphRelation.md)\<M\> for F

where M: [Model](trait.Model.md), K: MorphField\<Parent = M\>, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [MorphQuery](struct.MorphQuery.md)\<K\> + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,
