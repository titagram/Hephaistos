> Laravel Rust 0.1.4 · `laravel::config::database` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/database/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#14)

[laravel](../../index.md)::[config](../index.md)

# Module database 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#14)

The `database` configuration section, which holds the named database connections and their pool settings.

<a id="structs"></a>

## Structs

[ConnectionConfig](struct.ConnectionConfig.md)  
A database connection: what it connects to, the SQL that starts each session, and its pool settings.

[Database](struct.Database.md)  
The named database connections, each to SQLite, PostgreSQL, MySQL, or MariaDB.

[Endpoint](struct.Endpoint.md)  
Where a connection’s reads or writes go instead of the connection’s source: one or more hosts, tried in random order.

<a id="enums"></a>

## Enums

[Host](enum.Host.md)  
One host of an [`Endpoint`](struct.Endpoint.md "struct laravel::config::database::Endpoint").

[Source](enum.Source.md)  
What a connection connects to, as a URL or as `SQLx`’s typed options for one driver.
