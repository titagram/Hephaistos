> Laravel Rust 0.1.4 · `laravel::db::Backend` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.Backend.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/backend.rs#13)

[laravel](../index.md)::[db](index.md)

# Trait Backend 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/backend.rs#13)

``` rust
pub trait Backend:
    Database
    + HasStatementCache
    + Sync
    + Sealedwhere
    Self::Connection: Sync,
    Self::Arguments: Clone,{ }
```

A `SQLx` backend that [`Connection`](struct.Connection.md "struct laravel::db::Connection") supports: `sqlx::Postgres`, `sqlx::MySql`, or `sqlx::Sqlite`, each behind its `database-*` Cargo feature.

The trait is sealed, so applications can’t implement it.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Backend-for-MySql"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/backend.rs#159)

### `impl Backend for MySql`

Available on **crate feature `database-mysql`** only.

<a id="impl-Backend-for-Postgres"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/backend.rs#117)

### `impl Backend for Postgres`

Available on **crate feature `database-postgres`** only.

<a id="impl-Backend-for-Sqlite"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/backend.rs#209)

### `impl Backend for Sqlite`

Available on **crate feature `database-sqlite`** only.
