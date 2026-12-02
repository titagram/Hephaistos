> Laravel Rust 0.1.4 · `laravel::db::schema` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#20)

[laravel](../../index.md)::[db](../index.md)

# Module schema 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#20)

Create, change, and inspect tables without writing SQL for each database.

Each database writes `CREATE TABLE` and `ALTER TABLE` a little differently. With this module, a migration describes a table once, as a [`Blueprint`](struct.Blueprint.md "struct laravel::db::schema::Blueprint"), and the module writes the DDL for the connection’s database. Call `schema()` on a connection or on a migration’s transaction, describe the table, and `.await` the change. The [schema guide](../../../manual/schema.md) lists the column types and modifiers.

``` rust
use laravel::db::AnyTransaction;

pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("flights", |table| {
            table.id();
            table.string("name");
            table.string("airline").index();
            table.timestamps();
        })
        .await
}
```

<a id="structs"></a>

## Structs

[Blueprint](struct.Blueprint.md)  
The columns, indexes, and constraints of a table that \[`Schema::create`\] creates, or the changes that \[`Schema::alter`\] makes to a table.

[Change](struct.Change.md)  
A schema change that a [`Schema`](struct.Schema.md "struct laravel::db::schema::Schema") method returns.

[Column](struct.Column.md)  
A column that [`Schema::columns`](struct.Schema.md#method.columns "method laravel::db::schema::Schema::columns") returns.

[ColumnDefinition](struct.ColumnDefinition.md)  
One column that a blueprint adds, or changes with [`Self::change`](struct.ColumnDefinition.md#method.change "method laravel::db::schema::ColumnDefinition::change"). Each modifier returns the column, so you may chain modifiers.

[DropColumns](struct.DropColumns.md)  
The columns that [`Blueprint::drop_column`](struct.Blueprint.md#method.drop_column "method laravel::db::schema::Blueprint::drop_column") drops.

[ForeignColumns](struct.ForeignColumns.md)  
The columns of a foreign key that [`Blueprint::foreign`](struct.Blueprint.md#method.foreign "method laravel::db::schema::Blueprint::foreign") starts. Call [`references`](struct.ForeignColumns.md#method.references "method laravel::db::schema::ForeignColumns::references") to name the table and columns they reference.

[ForeignKey](struct.ForeignKey.md)  
A foreign key that [`Schema::foreign_keys`](struct.Schema.md#method.foreign_keys "method laravel::db::schema::Schema::foreign_keys") returns.

[ForeignKeyDefinition](struct.ForeignKeyDefinition.md)  
A foreign key. Unless you name it, the foreign key is named `{table}_{columns}_foreign`.

[Index](struct.Index.md)  
An index or a primary key that [`Schema::indexes`](struct.Schema.md#method.indexes "method laravel::db::schema::Schema::indexes") returns.

[IndexDefinition](struct.IndexDefinition.md)  
An index or a primary key that one of [`Blueprint`](struct.Blueprint.md "struct laravel::db::schema::Blueprint")’s index methods adds.

[Schema](struct.Schema.md)  
Creates, changes, and inspects the tables of a connection or a transaction.

[Table](struct.Table.md)  
A table that [`Schema::tables`](struct.Schema.md#method.tables "method laravel::db::schema::Schema::tables") returns.

[Timestamps](struct.Timestamps.md)  
The `created_at` and `updated_at` columns that [`Blueprint::timestamps`](struct.Blueprint.md#method.timestamps "method laravel::db::schema::Blueprint::timestamps") adds.

[UserType](struct.UserType.md)  
A user-defined PostgreSQL type that [`Schema::types`](struct.Schema.md#method.types "method laravel::db::schema::Schema::types") returns.

[View](struct.View.md)  
A view that [`Schema::views`](struct.Schema.md#method.views "method laravel::db::schema::Schema::views") returns.

<a id="enums"></a>

## Enums

[Lock](enum.Lock.md)  
How much of a table a MySQL or MariaDB schema change may lock while it runs.

[ReferentialAction](enum.ReferentialAction.md)  
What a foreign key does to a row when the row it references is deleted or its key changes.

[TypeKind](enum.TypeKind.md)  
What kind of type a [`UserType`](struct.UserType.md "struct laravel::db::schema::UserType") is.

<a id="traits"></a>

## Traits

[IntoColumns](trait.IntoColumns.md)  
One column name or several column names, as a string, or as an array, slice, or `Vec` of strings.

[IntoIndexName](trait.IntoIndexName.md)  
An index to drop or find. A string is the index’s name. An array or `Vec` lists the index’s columns, which give it the conventional name `{table}_{columns}_{kind}`.
