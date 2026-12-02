> Laravel Rust 0.1.4 · `laravel::time::today` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/time/fn.today.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#161)

[laravel](../index.md)::[time](index.md)

# Function today 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#161)

``` rust
pub fn today() -> Date
```

Returns today’s date in UTC, on the application’s clock.

``` rust
let today = laravel::time::today();

assert_eq!(today, laravel::now().date());
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application, as [`now`](../fn.now.md "fn laravel::now") does.
