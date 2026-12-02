> Laravel Rust 0.1.4 · `laravel::model::JoinRow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.JoinRow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#82)

[laravel](../index.md)::[model](index.md)

# Trait JoinRow 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#82)

``` rust
pub trait JoinRow:
    Clone
    + Send
    + Sync
    + 'static {
    const TABLE: &'static str;
}
```

The columns of a join table that a `#[belongs_to_many]` relation reads with its related models, such as when a user’s role expires.

Mark a struct that has a field for each column with [`#[join_row]`](crate::model::join_row), and name the struct as the relation field’s second type parameter:

``` rust
use laravel::model::{BelongsToMany, join_row, model};
use laravel::time::Timestamp;

#[join_row(table = "role_user")]
pub struct Membership {
    pub expires_at: Option<Timestamp>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}

#[model]
pub struct User {
    pub id: i64,
    #[belongs_to_many]
    pub roles: BelongsToMany<Role, Membership>,
}

#[model]
pub struct Role {
    pub id: i64,
    pub name: String,
}

let user = User::query().with(User::roles).find_or_fail(1).await?;

for role in &user.roles {
    println!("{} until {:?}", role.name, role.join.expires_at);
}
```

The table name defaults to the struct’s name in snake case, such as `role_user` for `RoleUser`. `#[join_row(table = "..")]` sets a different one. `#[column("..")]` reads a field from a column with another name, and `#[default]` marks a column that has a database default.

Like `#[model]`, the attribute derives `Clone`, `Debug`, and serde’s `Serialize`. It also adds a typed [`Column`](struct.Column.md "struct laravel::model::Column") constant for each field, such as `Membership::expires_at`. These columns filter and order the queries that join the table: the relation’s own query, the clauses of an eager load, `has_where`, and `with_count`.

Writes take the row’s values from `joined!`, or from the builder that the attribute’s `values()` method starts, such as `Membership::values()`. When `attach` or `sync` inserts a join row, a `created_at` or `updated_at` field gets `laravel::now()`. When `update_join_row` or `sync` changes a join row, `updated_at` gets a new value. In both cases, a value that the write sets itself takes precedence.

`attach` returns an error before running the query when a join row lacks a required column. A column is required unless it’s an `Option`, `#[default]`, a timestamp, or an `id` that the database generates.

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.TABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#84)

#### `const TABLE: &'static str`

The name of the join table.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
