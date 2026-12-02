> Laravel Rust 0.1.4 · `laravel::db::expr` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.expr.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#44)

[laravel](../index.md)::[db](index.md)

# Function expr 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#44)

``` rust
pub fn expr(value: impl IntoExpr) -> Expr
```

Turn a value or a subquery into an expression, so that it may be the left side of a comparison.

``` rust
use laravel::db::{self, col};

let plan = db::table("plans")
    .select(["name"])
    .filter(col("plans.id").eq(col("users.plan_id")));

let pro_users = db::table("users").filter(db::expr(plan).eq("Pro"));

let in_range = db::table("products")
    .filter(db::expr(100).between(col("min_price"), col("max_price")));
```
