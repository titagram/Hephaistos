> Laravel Rust 0.1.4 · `laravel::model::create` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro.create.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#90)

[laravel](../index.md)::[model](index.md)

# Macro create 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#90)

``` rust
create!() { /* proc-macro */ }
```

Creates models with struct syntax.

The macro returns the model’s create builder, so you may chain `.quietly()`. Awaiting the builder inserts the row and returns the model.

``` rust
use laravel::model::create;

let post = create!(Post { title: "Hello", body, user: &user }).await?;
let post = create!(Post { user: &user, ..input }).await?;
let post = create!(user.posts() { ..other }).quietly().await?;
let posts = create!([user.posts() { title: "One" }, user.posts() { title: "Two" }]).await?;
let user = create!(User { name: "Taylor", posts: [Post { title: "One" }] }).await?;
let post = create!(Post { title: "Hi", user: User { name: "Abigail" } }).await?;
```

| Syntax                             | Builder call                                                                                    |
|------------------------------------|-------------------------------------------------------------------------------------------------|
| `Post { .. }`                      | `Post::create()`                                                                                |
| `user.posts() { .. }`              | `user.posts().create()`, which sets the foreign key, or attaches through a join table           |
| `title: "Hello"`                   | `.title("Hello")`                                                                               |
| `body`                             | `.body(body)`                                                                                   |
| `user: &user`                      | `.user(&user)`, which sets `user_id`                                                            |
| `..input`                          | `.fill(input)`, before the other fields, so they replace its values                             |
| `..&input`                         | `.fill(&input)`, which clones the filled fields and leaves `input` usable                       |
| `title, ..`, with a bare `..` last | `.title(title)`, without the compile-time check for required columns                            |
| `posts: [Post { .. }, ..]`         | `.posts([..])`, which creates the posts after the user                                          |
| `user: User { .. }`                | `.user(..)`, which creates the user before the post                                             |
| `[Post { .. }, ..]`                | [`CreateMany`](struct.CreateMany.md "struct laravel::model::CreateMany"), which returns a `Vec` |

A create with related models runs in one transaction, and so does a list of creates. Inside an existing transaction, the create runs in a savepoint. To give a field the value of a struct literal, put the value in parentheses.

Leaving out a required column is a compile error, such as `` can't create a `Post` without `user` (or `user_id`) and `title`  ``. The check runs when you await the create instead in these cases: the model has `hooks`, the create goes through a relationship, or the fields end with `..input` or a bare `..`. The create then fails before it inserts the row.

[ⓘ](macro.create.md)

``` rust
let post = create!(Post { body: "No title" }).await?;
```
