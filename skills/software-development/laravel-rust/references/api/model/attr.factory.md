> Laravel Rust 0.1.4 · `laravel::model::factory` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/attr.factory.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#44)

[laravel](../index.md)::[model](index.md)

# Attribute Macro factory 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#44)

``` rust
#[factory]
```

Makes a unit struct the factory of a model, which builds the model’s default row for tests and seeders.

The struct’s `definition` returns the row, usually as a [`create!`](macro.create.md "macro laravel::model::create") literal, and its other methods are states. `#[factory(User)]` adds `User::factory()`, which returns the factory:

``` rust
use laravel::model::{Faker, IntoCreate, create, factory, model};
use laravel::time::Timestamp;

#[model]
pub struct User {
    pub id: i64,
    pub name: String,
    pub email: String,
    pub email_verified_at: Option<Timestamp>,
}

#[factory(User)]
pub struct UserFactory;

impl UserFactory {
    fn definition(fake: &mut Faker) -> impl IntoCreate<User> {
        create!(User { name: fake.name(), email: fake.unique().email(), email_verified_at: laravel::now() })
    }

    pub fn unverified(self) -> Self {
        self.state(|user, _| user.email_verified_at(None::<Timestamp>))
    }
}

let user = User::factory().create().await?;
let users = User::factory().unverified().count(3).create().await?;
let taylor = create!(User::factory() { name: "Taylor" }).await?;
```

The macro gives the struct [`Factory`](struct.Factory.md "struct laravel::model::Factory")’s methods: `state`, `has`, `for_`, `recycle`, `after_creating`, `count`, and `create`. It also implements these traits for the factory:

- [`IntoParent`](trait.IntoParent.md "trait laravel::model::IntoParent"), so a definition may give a `#[belongs_to]` field another factory, as in `user: User::factory()`.
- [`ForParent`](trait.ForParent.md "trait laravel::model::ForParent"), so `for_` accepts the factory.
- [`IntoChildren`](trait.IntoChildren.md "trait laravel::model::IntoChildren"), so `has` accepts the factory.

The compiler checks a factory’s relations. `has` only accepts factories of the relation’s model:

[ⓘ](attr.factory.md)

``` rust
User::factory().has(User::posts, Tag::factory());
```

`for_` only accepts a `#[belongs_to]` relation:

[ⓘ](attr.factory.md)

``` rust
Post::factory().for_(Post::comments, Comment::factory());
```

`for_` accepts a model or a factory, but not a create, which would make one model for every `create`:

[ⓘ](attr.factory.md)

``` rust
Post::factory().for_(Post::user, create!(User { name: "Taylor" }));
```

Through a `#[has_one]` relation, `has` accepts one factory, but not `count` of one:

[ⓘ](attr.factory.md)

``` rust
User::factory().has(User::profile, Profile::factory().count(2));
```

These checks read the related model’s path as written. `#[model]` treats two paths as the same model when one ends with the other, so `User` and `crate::models::User` match. When a model relates to two different models with the same name, such as `Account` and `billing::Account`, write both paths in full, as `auth::Account` and `billing::Account`. Otherwise, `for_` and `has` through the second relation fail to compile.

Like any [`create!`](macro.create.md "macro laravel::model::create"), a definition must set every column that has no default:

[ⓘ](attr.factory.md)

``` rust
#[factory(User)]
pub struct UserFactory;

impl UserFactory {
    fn definition(fake: &mut Faker) -> impl IntoCreate<User> {
        create!(User { name: fake.name() })
    }
}
```

A factory runs inside the application, which holds the values that [`Faker::unique`](struct.Faker.md#method.unique "method laravel::model::Faker::unique") has returned and the hash of each password that the factory’s definitions and states set. Every user that sets `password: "password"` shares one hash.
