> Laravel Rust 0.1.4 · `laravel::model::morph` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/attr.morph.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#54)

[laravel](../index.md)::[model](index.md)

# Attribute Macro morph 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#54)

``` rust
#[morph]
```

Declares the models that a `#[morph_to]` relation may hold, as an enum with one variant for each model, such as the posts and videos that a comment belongs to.

``` rust
use laravel::model::{MorphMany, MorphTo, MorphType, model, morph};

#[morph]
pub enum Commentable {
    Post(Post),
    Video(Video),
}

#[model]
pub struct Comment {
    pub id: i64,
    pub body: String,
    pub commentable_type: MorphType<Commentable>,
    pub commentable_id: i64,
    #[morph_to]
    pub commentable: MorphTo<Commentable>,
}

#[model]
pub struct Post {
    pub id: i64,
    #[morph_many(Comment::commentable)]
    pub comments: MorphMany<Comment>,
}

#[model]
pub struct Video {
    pub id: i64,
    #[morph_many(Comment::commentable)]
    pub comments: MorphMany<Comment>,
}
```

The enum is the relation’s morph map. The relation’s type column stores each model’s morph name, such as `post` for `Post`. The name defaults to the struct’s name in snake case, and `#[model(morph = "..")]` sets a different one. Every variant’s model must have the same key type, and no two variants may share a morph name.

Like `#[model]`, the attribute derives `Clone`, `Debug`, and serde’s `Serialize`. A value serializes as the model it holds, with no tag, because the row’s type column says which model it is. When a model derives `Deserialize`, its `#[morph_to]` enum must derive it too. The enum reads each value as the first variant whose model matches it.

[ⓘ](attr.morph.md)

``` rust
#[morph]
pub enum Commentable {
    Post(Post),
    Video(Video),
}
```
