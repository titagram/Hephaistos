> Laravel Rust 0.1.4 · `laravel::db::schema::Blueprint` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.Blueprint.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#33)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct Blueprint 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#33)

``` rust
pub struct Blueprint { /* private fields */ }
```

The columns, indexes, and constraints of a table that \[`Schema::create`\] creates, or the changes that \[`Schema::alter`\] makes to a table.

Each column method returns the new column, so you may chain modifiers onto it.

``` rust
use laravel::db::col;

tx.schema().create("posts", |table| {
    table.id();
    table.foreign_id("user_id").constrained().cascade_on_delete();
    table.string("title");
    table.text("body").nullable();
    table.integer("votes").unsigned().default(0);
    table.timestamps();

    table.index(["user_id", "created_at"]);
    table.check("posts_votes_check", col("votes").ge(0));
}).await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Blueprint"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#67)

### `impl Blueprint`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#109)

#### `pub fn id(&mut self) -> &mut ColumnDefinition`

Add an auto-incrementing `id` column that is the table’s primary key, as an unsigned big integer.

<a id="method.increments"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#114)

#### `pub fn increments(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add an auto-incrementing unsigned integer column that is the primary key.

<a id="method.big_increments"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#119)

#### `pub fn big_increments( &mut self, name: impl Into<String>, ) -> &mut ColumnDefinition`

Add an auto-incrementing unsigned big integer column that is the primary key.

<a id="method.medium_increments"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#124)

#### `pub fn medium_increments( &mut self, name: impl Into<String>, ) -> &mut ColumnDefinition`

Add an auto-incrementing unsigned medium integer column that is the primary key.

<a id="method.small_increments"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#129)

#### `pub fn small_increments( &mut self, name: impl Into<String>, ) -> &mut ColumnDefinition`

Add an auto-incrementing unsigned small integer column that is the primary key.

<a id="method.tiny_increments"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#134)

#### `pub fn tiny_increments( &mut self, name: impl Into<String>, ) -> &mut ColumnDefinition`

Add an auto-incrementing unsigned tiny integer column that is the primary key.

<a id="method.integer"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#139)

#### `pub fn integer(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a 32-bit integer column.

<a id="method.big_integer"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#144)

#### `pub fn big_integer(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a 64-bit integer column.

<a id="method.medium_integer"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#150)

#### `pub fn medium_integer( &mut self, name: impl Into<String>, ) -> &mut ColumnDefinition`

Add a medium integer column, which is 24 bits on MySQL and MariaDB and 32 bits on other databases.

<a id="method.small_integer"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#155)

#### `pub fn small_integer( &mut self, name: impl Into<String>, ) -> &mut ColumnDefinition`

Add a 16-bit integer column.

<a id="method.tiny_integer"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#161)

#### `pub fn tiny_integer(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a tiny integer column, which is 8 bits on MySQL and MariaDB, 16 bits on PostgreSQL, and `integer` on SQLite.

<a id="method.float"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#169)

#### `pub fn float(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a float column with 53 bits of precision, which every database stores as a double.

For a single-precision float on PostgreSQL, MySQL, and MariaDB, set 24 bits or fewer with [`ColumnDefinition::precision`](struct.ColumnDefinition.md#method.precision "method laravel::db::schema::ColumnDefinition::precision").

<a id="method.double"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#174)

#### `pub fn double(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a double-precision float column.

<a id="method.decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#180)

#### `pub fn decimal( &mut self, name: impl Into<String>, total: u8, places: u8, ) -> &mut ColumnDefinition`

Add an exact decimal column with `total` digits, of which `places` digits come after the decimal point.

<a id="method.boolean"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#185)

#### `pub fn boolean(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a boolean column. MySQL, MariaDB, and SQLite store it as `tinyint(1)`.

<a id="method.char"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#191)

#### `pub fn char(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a fixed-length text column of 255 characters. Set another length with [`ColumnDefinition::length`](struct.ColumnDefinition.md#method.length "method laravel::db::schema::ColumnDefinition::length").

<a id="method.string"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#197)

#### `pub fn string(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a text column of up to 255 characters, as `varchar(255)`. Set another length with [`ColumnDefinition::length`](struct.ColumnDefinition.md#method.length "method laravel::db::schema::ColumnDefinition::length").

<a id="method.tiny_text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#203)

#### `pub fn tiny_text(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a text column that holds up to 255 bytes on MySQL and MariaDB, and that is `text` on other databases.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#209)

#### `pub fn text(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a text column that holds up to 64 KiB on MySQL and MariaDB, and unlimited text on other databases.

<a id="method.medium_text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#215)

#### `pub fn medium_text(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a text column that holds up to 16 MiB on MySQL and MariaDB, and unlimited text on other databases.

<a id="method.long_text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#221)

#### `pub fn long_text(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a text column that holds up to 4 GiB on MySQL and MariaDB, and unlimited text on other databases.

<a id="method.enumeration"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#227)

#### `pub fn enumeration( &mut self, name: impl Into<String>, values: impl IntoColumns, ) -> &mut ColumnDefinition`

Add a text column whose value must be one of `values`. It is an `enum` on MySQL and MariaDB, and a `varchar` with a check constraint on other databases.

<a id="method.set"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#233)

#### `pub fn set( &mut self, name: impl Into<String>, values: impl IntoColumns, ) -> &mut ColumnDefinition`

Add a MySQL or MariaDB `set` column, which holds any combination of `values`. On other databases, the change fails.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#238)

#### `pub fn json(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a JSON column, which is `json` on PostgreSQL, MySQL, and MariaDB, and `text` on SQLite.

<a id="method.jsonb"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#244)

#### `pub fn jsonb(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a binary JSON column, which is `jsonb` on PostgreSQL and the same as [`Self::json`](#method.json "method laravel::db::schema::Blueprint::json") on other databases.

<a id="method.date"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#249)

#### `pub fn date(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a calendar date column.

<a id="method.date_time"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#260)

#### `pub fn date_time(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a date and time column for a wall-clock time without a time zone, such as a [`civil::DateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.DateTime.html "struct laravel::time::civil::DateTime"). For a moment in time, use [`Self::timestamp`](#method.timestamp "method laravel::db::schema::Blueprint::timestamp").

The column keeps the connection’s [`time_precision`](../../config/database/struct.ConnectionConfig.md#method.time_precision "method laravel::config::database::ConnectionConfig::time_precision"), which is microseconds by default. Set another precision with [`ColumnDefinition::precision`](struct.ColumnDefinition.md#method.precision "method laravel::db::schema::ColumnDefinition::precision").

<a id="method.time"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#270)

#### `pub fn time(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a time of day column, which keeps the connection’s time precision.

<a id="method.time_tz"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#282)

#### `pub fn time_tz(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a time of day column with a time zone on PostgreSQL. On other databases, it is the same as [`Self::time`](#method.time "method laravel::db::schema::Blueprint::time").

<a id="method.timestamp"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#298)

#### `pub fn timestamp(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a timestamp column, for a moment in time such as a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"). It keeps the connection’s time precision.

It is `timestamp without time zone` on PostgreSQL, and `datetime` on MySQL and MariaDB, whose `timestamp` type ends in 2038 and converts values through the session’s time zone, and on SQLite. Laravel writes times to them in UTC and reads them back in UTC.

<a id="method.timestamps"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#318)

#### `pub fn timestamps(&mut self) -> Timestamps<'_>`

Add nullable `created_at` and `updated_at` timestamp columns, which keep the connection’s time precision.

``` rust
tx.schema().create("events", |table| {
    table.id();
    table.timestamps().precision(3);
}).await?;
```

<a id="method.soft_deletes"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#333)

#### `pub fn soft_deletes(&mut self) -> &mut ColumnDefinition`

Add a nullable `deleted_at` timestamp column, for models that mark a row as deleted by setting the column instead of deleting the row.

<a id="method.year"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#338)

#### `pub fn year(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a year column, which is `year` on MySQL and MariaDB and an integer on other databases.

<a id="method.binary"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#348)

#### `pub fn binary(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a binary data column, which is `blob` on MySQL, MariaDB, and SQLite, and `bytea` on PostgreSQL.

If you set a [`length`](struct.ColumnDefinition.md#method.length "method laravel::db::schema::ColumnDefinition::length"), MySQL and MariaDB store up to that many bytes as `varbinary`. Add [`fixed`](struct.ColumnDefinition.md#method.fixed "method laravel::db::schema::ColumnDefinition::fixed") to store exactly that many bytes as `binary`.

<a id="method.uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#360)

#### `pub fn uuid(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a UUID column, which is `uuid` on PostgreSQL and MariaDB, `char(36)` on MySQL, and text on SQLite.

<a id="method.ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#365)

#### `pub fn ulid(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a ULID column, which is `char(26)`, or text on SQLite.

<a id="method.foreign_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#371)

#### `pub fn foreign_id(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add an unsigned big integer column that holds a key of another table. Add the foreign key constraint with [`ColumnDefinition::constrained`](struct.ColumnDefinition.md#method.constrained "method laravel::db::schema::ColumnDefinition::constrained") or [`ColumnDefinition::references`](struct.ColumnDefinition.md#method.references "method laravel::db::schema::ColumnDefinition::references").

<a id="method.foreign_uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#376)

#### `pub fn foreign_uuid(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a UUID column that holds a key of another table.

<a id="method.foreign_ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#381)

#### `pub fn foreign_ulid(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a ULID column that holds a key of another table.

<a id="method.ip_address"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#387)

#### `pub fn ip_address(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a column for an IPv4 or IPv6 address, as `varchar(45)` text. An [`IpAddr`](https://doc.rust-lang.org/nightly/core/net/ip_addr/enum.IpAddr.html "enum core::net::ip_addr::IpAddr") reads and writes the column on every database.

<a id="method.mac_address"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#392)

#### `pub fn mac_address(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a column for a MAC address, as `varchar(17)` text.

<a id="method.geometry"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#397)

#### `pub fn geometry(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a geometry column. PostgreSQL needs the PostGIS extension.

<a id="method.geography"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#403)

#### `pub fn geography(&mut self, name: impl Into<String>) -> &mut ColumnDefinition`

Add a geography column, which holds a point, line, or shape on the earth in WGS 84 coordinates. PostgreSQL needs the PostGIS extension.

<a id="method.vector"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#411)

#### `pub fn vector( &mut self, name: impl Into<String>, dimensions: u32, ) -> &mut ColumnDefinition`

Add a vector column that holds an embedding of `dimensions` floats.

Vector columns work on PostgreSQL with the pgvector extension and on MariaDB 11.7 or later. Calling [`ColumnDefinition::index`](struct.ColumnDefinition.md#method.index "method laravel::db::schema::ColumnDefinition::index") on the column adds a vector index.

<a id="method.morphs"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#417)

#### `pub fn morphs(&mut self, name: &str)`

Add `{name}_type` and `{name}_id` columns, and an index on both, for a reference to a row of any of several tables.

<a id="method.nullable_morphs"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#422)

#### `pub fn nullable_morphs(&mut self, name: &str)`

Add the same columns as [`Self::morphs`](#method.morphs "method laravel::db::schema::Blueprint::morphs"), but nullable.

<a id="method.uuid_morphs"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#427)

#### `pub fn uuid_morphs(&mut self, name: &str)`

Add the same columns as [`Self::morphs`](#method.morphs "method laravel::db::schema::Blueprint::morphs"), with a UUID key.

<a id="method.nullable_uuid_morphs"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#432)

#### `pub fn nullable_uuid_morphs(&mut self, name: &str)`

Add the same columns as [`Self::uuid_morphs`](#method.uuid_morphs "method laravel::db::schema::Blueprint::uuid_morphs"), but nullable.

<a id="method.ulid_morphs"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#437)

#### `pub fn ulid_morphs(&mut self, name: &str)`

Add the same columns as [`Self::morphs`](#method.morphs "method laravel::db::schema::Blueprint::morphs"), with a ULID key.

<a id="method.nullable_ulid_morphs"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#442)

#### `pub fn nullable_ulid_morphs(&mut self, name: &str)`

Add the same columns as [`Self::ulid_morphs`](#method.ulid_morphs "method laravel::db::schema::Blueprint::ulid_morphs"), but nullable.

<a id="method.remember_token"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#453)

#### `pub fn remember_token(&mut self) -> &mut ColumnDefinition`

Add a nullable `remember_token` column of 100 characters, for “remember me” logins.

<a id="method.primary"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#466)

#### `pub fn primary(&mut self, columns: impl IntoColumns) -> &mut IndexDefinition`

Make `columns` the primary key.

<a id="method.unique"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#472)

#### `pub fn unique(&mut self, columns: impl IntoColumns) -> &mut IndexDefinition`

Add a unique index on `columns`. Unless you name it, the index is named `{table}_{columns}_unique`.

<a id="method.index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#477)

#### `pub fn index(&mut self, columns: impl IntoColumns) -> &mut IndexDefinition`

Add an index on `columns`. Unless you name it, the index is named `{table}_{columns}_index`.

<a id="method.full_text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#484)

#### `pub fn full_text(&mut self, columns: impl IntoColumns) -> &mut IndexDefinition`

Add a full-text index on `columns` for [`db::search`](../fn.search.md "fn laravel::db::search"), on PostgreSQL, MySQL, and MariaDB. On PostgreSQL, the index covers the same expression that the search compiles to.

<a id="method.spatial_index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#489)

#### `pub fn spatial_index( &mut self, columns: impl IntoColumns, ) -> &mut IndexDefinition`

Add a spatial index on a geometry or geography column. SQLite has no spatial indexes.

<a id="method.vector_index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#495)

#### `pub fn vector_index( &mut self, column: impl Into<String>, ) -> &mut IndexDefinition`

Add a cosine-distance index on a vector column, for [`Expr::cosine_distance`](../struct.Expr.md#method.cosine_distance "method laravel::db::Expr::cosine_distance"). The index works on PostgreSQL with pgvector, as an HNSW index, and on MariaDB 11.7 or later.

<a id="method.foreign"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#512)

#### `pub fn foreign(&mut self, columns: impl IntoColumns) -> ForeignColumns<'_>`

Add a foreign key on `columns`. Name the table and columns it references with [`ForeignColumns::references`](struct.ForeignColumns.md#method.references "method laravel::db::schema::ForeignColumns::references"). For a foreign key on a single column, use [`ColumnDefinition::constrained`](struct.ColumnDefinition.md#method.constrained "method laravel::db::schema::ColumnDefinition::constrained") instead.

``` rust
tx.schema().create("line_items", |table| {
    table.string("order_number");
    table.integer("line");
    table.foreign(["order_number"]).references("orders", ["number"]).cascade_on_delete();
}).await?;
```

<a id="method.check"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#521)

#### `pub fn check( &mut self, name: impl Into<String>, condition: impl Into<Condition>, )`

Add a check constraint named `name`, which every row must meet. The condition is an expression, such as `col("price").ge(0)`, and its values become SQL literals.

<a id="method.temporary"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#530)

#### `pub const fn temporary(&mut self)`

Create the table as a temporary table, which only this database session sees and which the database drops when the session ends.

<a id="method.engine"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#535)

#### `pub fn engine(&mut self, engine: impl Into<String>)`

Set the table’s MySQL or MariaDB storage engine, such as `InnoDB`.

<a id="method.charset"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#540)

#### `pub fn charset(&mut self, charset: impl Into<String>)`

Set the MySQL or MariaDB default character set for the table’s text columns.

<a id="method.collation"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#545)

#### `pub fn collation(&mut self, collation: impl Into<String>)`

Set the MySQL or MariaDB default collation for the table’s text columns.

<a id="method.comment"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#550)

#### `pub fn comment(&mut self, comment: impl Into<String>)`

Set a comment on the table, on PostgreSQL, MySQL, and MariaDB.

<a id="method.drop_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#555)

#### `pub fn drop_column(&mut self, columns: impl IntoColumns) -> &mut DropColumns`

Drop one or more columns, and the indexes on them.

<a id="method.rename_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#568)

#### `pub fn rename_column(&mut self, from: impl Into<String>, to: impl Into<String>)`

Rename a column.

<a id="method.drop_timestamps"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#576)

#### `pub fn drop_timestamps(&mut self)`

Drop the `created_at` and `updated_at` columns.

<a id="method.drop_soft_deletes"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#581)

#### `pub fn drop_soft_deletes(&mut self)`

Drop the `deleted_at` column.

<a id="method.drop_remember_token"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#586)

#### `pub fn drop_remember_token(&mut self)`

Drop the `remember_token` column.

<a id="method.drop_morphs"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#591)

#### `pub fn drop_morphs(&mut self, name: &str)`

Drop the `{name}_type` and `{name}_id` columns of [`Self::morphs`](#method.morphs "method laravel::db::schema::Blueprint::morphs") and their index.

<a id="method.after"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#611)

#### `pub fn after( &mut self, column: impl Into<String>, columns: impl FnOnce(&mut Blueprint), )`

On MySQL and MariaDB, place the columns that the `columns` closure adds after `column`, in the order that the closure adds them. A column that sets its own position keeps that position.

``` rust
tx.schema().alter("users", |table| {
    table.after("password", |table| {
        table.string("address_line1");
        table.string("address_line2").nullable();
        table.string("city");
    });
}).await?;
```

<a id="method.drop_primary"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#622)

#### `pub fn drop_primary(&mut self)`

Drop the primary key.

<a id="method.drop_unique"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#633)

#### `pub fn drop_unique(&mut self, index: impl IntoIndexName)`

Drop a unique index by its name, or by its columns, which give the index its conventional name.

<a id="method.drop_index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#639)

#### `pub fn drop_index(&mut self, index: impl IntoIndexName)`

Drop an index by its name, such as `"posts_slug_index"`, or by its columns, such as `["slug"]`.

<a id="method.drop_full_text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#644)

#### `pub fn drop_full_text(&mut self, index: impl IntoIndexName)`

Drop a full-text index by its name or by its columns.

<a id="method.drop_spatial_index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#649)

#### `pub fn drop_spatial_index(&mut self, index: impl IntoIndexName)`

Drop a spatial index by its name or by its columns.

<a id="method.drop_vector_index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#654)

#### `pub fn drop_vector_index(&mut self, index: impl IntoIndexName)`

Drop a vector index by its name or by its column.

<a id="method.drop_foreign"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#660)

#### `pub fn drop_foreign(&mut self, index: impl IntoIndexName)`

Drop a foreign key by its name, or by its columns, which give the foreign key the name `{table}_{columns}_foreign`.

<a id="method.drop_constrained_foreign_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#675)

#### `pub fn drop_constrained_foreign_id( &mut self, column: impl Into<String>, ) -> &mut DropColumns`

Drop the foreign key that [`ColumnDefinition::constrained`](struct.ColumnDefinition.md#method.constrained "method laravel::db::schema::ColumnDefinition::constrained") added on `column`, using its conventional name, and then drop the column.

``` rust
tx.schema().alter("posts", |table| {
    table.drop_constrained_foreign_id("user_id");
}).await?;
```

<a id="method.drop_check"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#682)

#### `pub fn drop_check(&mut self, name: impl Into<String>)`

Drop a check constraint by its name.

<a id="method.rename_index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#687)

#### `pub fn rename_index(&mut self, from: impl Into<String>, to: impl Into<String>)`

Rename an index.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Blueprint"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#32)

### `impl Clone for Blueprint`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#32)

#### `fn clone(&self) -> Blueprint`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Blueprint"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#32)

### `impl Debug for Blueprint`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#32)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
