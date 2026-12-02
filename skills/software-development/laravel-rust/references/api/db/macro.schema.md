> Laravel Rust 0.1.4 · `laravel::db::schema` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/macro.schema.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#88)

[laravel](../index.md)::[db](index.md)

# Macro schema 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#88)

``` rust
schema!() { /* proc-macro */ }
```

Compile a directory’s schema dumps into the binary, returning [`SchemaDumps`](struct.SchemaDumps.md "struct laravel::db::SchemaDumps").

The path is relative to the crate’s `Cargo.toml`. The macro embeds each `<connection>-schema.sql` and `<connection>-schema.dump` file in the directory, which `schema:dump` writes, under its connection’s name. When a connection has both, the `.dump` file wins. A missing or empty directory embeds no dumps. Register the dumps with [`ApplicationBuilder::with_schema`](../foundation/struct.ApplicationBuilder.md#method.with_schema "method laravel::foundation::ApplicationBuilder::with_schema"):

[ⓘ](macro.schema.md)

``` rust
laravel::Application::configure()
    .with_migrations(laravel::db::migrations!("database/migrations"))
    .with_schema(laravel::db::schema!("database/schema"));
```

Changing a dump rebuilds the crate. Adding the first one doesn’t, so have the crate’s `build.rs` print `cargo::rerun-if-changed=database/schema`, as the [migrations guide](../../manual/migrations.md#squashing-migrations) shows.
