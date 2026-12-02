> Laravel Rust 0.1.4 · `laravel::db::query` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/macro.query.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#48)

[laravel](../index.md)::[db](index.md)

# Macro query 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#48)

``` rust
query!() { /* proc-macro */ }
```

Build a raw SQL query that binds the values it captures, returning an [`AnyQuery`](enum.AnyQuery.md "enum laravel::db::AnyQuery") or [`Query`](struct.Query.md "struct laravel::db::Query").

`{value}` or `{user.id}` binds a borrowed value. `{...values}` or `{...user.roles}` binds each item of a borrowed collection, separated by commas. `{...users(name, email)}` expands one parenthesized row per item from those fields. The macro writes each driver’s placeholders. An empty expansion fails when the query runs, before it acquires a connection. Write `{{` and `}}` for literal braces, including inside quoted SQL and comments.

Bindings can’t appear inside quotes or comments. `--`, `/* */`, and `#` start comments, except that `#>`, `#>>`, and `#-` are JSON operators. The macro also rejects `?` and `$1` placeholders. For SQL that uses `?` as an operator, call `query` on a connection and bind the values with `bind`.

The first argument may be a connection or a transaction. The macro evaluates it once and borrows it, so a transaction stays mutably borrowed until the query runs or drops. Without one, the query uses the current default connection. If that connection can’t be resolved, running the query returns the error, so the calling function doesn’t need to return a `Result`. A query on a connection with a transaction open in this task joins the transaction. To run beside it, pass `connection.outside_transaction()`.

The database checks the SQL when the query runs. Nothing checks it against your schema at compile time.

``` rust
use laravel::db::{self, sqlx::Sqlite};

let connection = db::default_connection_for::<Sqlite>()?;
let email = String::from("taylor@example.com");
let roles = vec!["admin", "editor"];

let users = db::query!(
    connection,
    "SELECT * FROM users WHERE email = {email} AND role IN ({...roles})"
)
.select()
.await?;

let mut transaction = connection.begin().await?;
let active = true;

db::query!(transaction, "UPDATE users SET active = {active} WHERE email = {email}")
    .update()
    .await?;

transaction.commit().await?;

// The macro only borrowed `email` and `roles`, so they're still usable...
println!("{email}: {} roles", roles.len());
```

``` rust
let email = "taylor@example.com";

let user = laravel::db::query!("SELECT id FROM users WHERE email = {email}")
    .select_one()
    .await?;

if let Some(user) = user {
    let id: i64 = user.try_get("id")?;
}
```

``` rust
use laravel::db;

let inserted = db::query!("INSERT INTO users (name, email) VALUES {...users(name, email)}")
    .insert()
    .await?;

println!("{} users inserted", inserted.rows_affected());
```

[ⓘ](macro.query.md)

``` rust
use laravel::db::{self, Connection, sqlx::Sqlite};
fn invalid(connection: Connection<Sqlite>, email: String) {
    db::query!(connection, "SELECT '{email}'");
}
```
