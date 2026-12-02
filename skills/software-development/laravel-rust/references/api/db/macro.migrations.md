> Laravel Rust 0.1.4 · `laravel::db::migrations` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/macro.migrations.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#58)

[laravel](../index.md)::[db](index.md)

# Macro migrations 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#58)

``` rust
migrations!() { /* proc-macro */ }
```

Compile a directory of migrations into the binary, returning [`Migrations`](struct.Migrations.md "struct laravel::db::Migrations").

The path is relative to the crate’s `Cargo.toml`. Each `.rs` file in the directory, but not in its subdirectories, is a migration named after the file, such as `2026_10_27_143000_create_posts_table`. Migrations run in name order.

A migration has one public `migrate` function. Migrations only run forward, so a file that defines `up` or `down` is a compile error. To change or undo a migration that has run, add a new one. `migrate` takes one parameter, which decides how it runs:

- `&mut AnyTransaction<'_>` runs it in a transaction, which also records it in the `migrations` table. If it fails, neither its changes nor the record are kept. On MySQL, a DDL statement commits everything before it and ends the transaction, so changes up to the failure can stay.
- `&AnyConnection` runs it without a transaction, for statements that can’t run in one, such as PostgreSQL’s `CREATE INDEX CONCURRENTLY`. The record is written once it succeeds.

[ⓘ](macro.migrations.md)

``` rust
// database/migrations/2026_10_27_143000_create_posts_table.rs
use laravel::db::AnyTransaction;

pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.query("CREATE TABLE posts (id BIGSERIAL PRIMARY KEY, title TEXT NOT NULL)").statement().await?;

    Ok(())
}
```

A migration may instead define `migrate` with a macro, such as one that creates the tables a framework driver uses. Its `migrate` runs in a transaction:

[ⓘ](macro.migrations.md)

``` rust
// database/migrations/0001_01_01_000001_create_cache_table.rs
laravel::cache::tables!();
```

Editing a migration rebuilds the crate. Adding or removing one doesn’t, because Cargo can’t watch a directory for a macro. Have the crate’s `build.rs` print `cargo::rerun-if-changed=database/migrations`, as the [migrations guide](../../manual/migrations.md#rebuilding-after-adding-a-migration) shows.
