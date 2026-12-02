> Laravel Rust 0.1.4 · `laravel::db::raw` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/macro.raw.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#53)

[laravel](../index.md)::[db](index.md)

# Macro raw 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#53)

``` rust
raw!() { /* proc-macro */ }
```

Write SQL that the query builder doesn’t model, binding captured values.

A string literal follows `db::query!`’s template rules. `{value}` binds a borrowed value, `{...values}` binds each item of a collection, and `{{` and `}}` are literal braces. The builder writes the placeholders for the connection’s driver. The macro returns a [`Raw`](struct.Raw.md "struct laravel::db::Raw"), which you may use as a condition, a value, a selected column, an ordering, or a table.

``` rust
use laravel::db;

let minimum = 100;
let roles = ["admin", "editor"];
let query = db::table("users")
    .add_select([db::raw!("upper(email)").alias("email")])
    .filter(db::raw!("votes + bonus > {minimum}"))
    .filter(db::raw!("role in ({...roles})"));
```

An argument that isn’t a string literal must implement `sqlx::SqlSafeStr`, so wrap SQL built at run time in [`AssertSqlSafe`](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.AssertSqlSafe.html "struct laravel::db::sqlx::AssertSqlSafe"). The builder copies that SQL as written, without bindings, so it may use PostgreSQL’s `?` operators:

``` rust
use laravel::db::{self, sqlx::AssertSqlSafe};

let function = "max";
let latest = db::raw!(AssertSqlSafe(format!("{function}(created_at)")));
```

A capture inside SQL quotes is a compile error. So are `?` placeholders and row expansions, which only `db::query!` accepts, and a run-time `String` without `AssertSqlSafe`:

[ⓘ](macro.raw.md)

``` rust
let name = "Taylor";
let fragment = laravel::db::raw!("name = '{name}'");
```

[ⓘ](macro.raw.md)

``` rust
let fragment = laravel::db::raw!("votes > ?");
```

[ⓘ](macro.raw.md)

``` rust
let users = vec![("Taylor",)];
let fragment = laravel::db::raw!("({...users(0)})");
```

[ⓘ](macro.raw.md)

``` rust
let fragment = laravel::db::raw!(String::from("votes > 1"));
```
