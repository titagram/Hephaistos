> Laravel Rust 0.1.4 · `laravel::db::excluded` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.excluded.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#343)

[laravel](../index.md)::[db](index.md)

# Function excluded 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#343)

``` rust
pub fn excluded(column: impl Into<String>) -> Expr
```

Read the incoming row’s value of `column` in the updates of an [`upsert`](struct.Builder.md#method.upsert "method laravel::db::Builder::upsert").

``` rust
use laravel::db::{self, col};

db::table("stock")
    .upsert(
        db::values! { sku: "A-1", quantity: 5 },
        ["sku"],
        db::values! { quantity: col("stock.quantity") + db::excluded("quantity") },
    )
    .await?;
```
