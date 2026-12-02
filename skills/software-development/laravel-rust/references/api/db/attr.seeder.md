> Laravel Rust 0.1.4 · `laravel::db::seeder` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/attr.seeder.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#93)

[laravel](../index.md)::[db](index.md)

# Attribute Macro seeder 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#93)

``` rust
#[seeder]
```

Mark an async function as a seeder, which fills the database with rows.

A seeder takes no parameters and returns [`laravel::Result<()>`](../type.Result.md "type laravel::Result"). Its name is the function’s name. The application discovers the seeders in its `app` crate. `db:seed` runs one by name, or runs the one marked `default` when you don’t give a name:

``` rust
use laravel::db::seeder;

#[seeder]
pub async fn roles() -> laravel::Result<()> {
    laravel::db::query!("INSERT INTO roles (name) VALUES ('admin'), ('editor')")
        .insert()
        .await?;

    Ok(())
}

#[seeder(default, without_events)]
pub async fn database() -> laravel::Result<()> {
    roles().await?;

    Ok(())
}
```

`db:seed`, `migrate --seed`, and the testing helpers start a seeding run, which is one transaction on the default connection. A failure rolls back the whole run. Within a run, a seeder that has already run returns `Ok(())` without running again, so each seeder may call the seeders it depends on. A seeder called outside a run, such as from a console command, runs every time.

The attribute takes these options:

- `default` marks the seeder that `db:seed` and `migrate --seed` run without a name.
- `without_events` runs the seeder, and every seeder it calls, inside [`model::without_events`](../model/fn.without_events.md "fn laravel::model::without_events").

The application doesn’t discover a package’s seeders, even when the package’s provider calls [`Registrar::discover`](../container/struct.Registrar.md#method.discover). Call them from the application’s seeders, or pass them to the testing helpers. To discover another crate’s seeders, such as an application’s with another library name, use [`with_seeders`](../foundation/struct.ApplicationBuilder.md#method.with_seeders). The application fails to start when two discovered seeders share a name, or when two are marked `default`.
