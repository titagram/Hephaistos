> Laravel Rust 0.1.4 · `laravel::model::update` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro.update.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#100)

[laravel](../index.md)::[model](index.md)

# Macro update 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#100)

``` rust
update!() { /* proc-macro */ }
```

Updates a model, or the rows of a model query, with struct syntax.

For a model, the macro returns the model’s update builder, so you may chain `.quietly()`. Awaiting the builder writes the columns that changed.

``` rust
use laravel::model::update;

update!(post { title: "New title" }).await?;
update!(post { published_at: laravel::now(), ..input }).await?;
update!(post { views += 1 }).quietly().await?;
```

`title: "New title"` calls `.title("New title")`, and `..input` calls `.fill(input)` before the other fields. `..&input` calls `.fill(&input)`, which leaves `input` usable. `views += 1` and `views -= 1` add and subtract in the database, as `views = views + 1`, like `increment` and `decrement`.

If the `updating` hook or the write returns an error, the model keeps its previous values. After a constraint violation, you can resolve the conflict and retry on the same instance. If the connection drops during the write, check the row on the write connection before retrying because the database may already have applied the update. Once the database confirms the write, the model holds the new values even if an [`Updated`](struct.Updated.md "struct laravel::model::Updated") listener returns an error.

When you pass a model query instead of a model, the macro updates every row the query matches without loading the rows, and returns the number of rows it changed. The fields work the same way as for a model, and the update also sets `updated_at`. It runs no hooks and dispatches no events:

``` rust
use laravel::model::update;

let published: u64 = update!(user.posts().filter(Post::published_at.is_null()) {
    published_at: laravel::now(),
})
.await?;
update!(Post::query().filter(Post::views.gt(1000)) { views -= 1, user: &editor }).await?;
```

As with a model, a misspelled column or a value of the wrong type fails to compile:

[ⓘ](macro.update.md)

``` rust
update!(Post::query() { views: "many" }).await?;
```

[ⓘ](macro.update.md)

``` rust
update!(Post::query() { veiws: 1 }).await?;
```
