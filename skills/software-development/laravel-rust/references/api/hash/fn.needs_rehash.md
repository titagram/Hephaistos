> Laravel Rust 0.1.4 · `laravel::hash::needs_rehash` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/hash/fn.needs_rehash.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#122)

[laravel](../index.md)::[hash](index.md)

# Function needs_rehash 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#122)

``` rust
pub fn needs_rehash(hash: impl AsRef<str>) -> bool
```

Returns whether a stored hash should be replaced.

It returns `true` unless the hash is a `$2y$` bcrypt hash with the configured rounds. After [`check`](fn.check.md "fn laravel::hash::check") accepts the password, hash the password again with [`make`](fn.make.md "fn laravel::hash::make") and store the new hash.

``` rust
if laravel::hash::check(password, &stored).await && laravel::hash::needs_rehash(&stored) {
    let rehashed = laravel::hash::make(password).await?;
    // Store the new hash...
}
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application, as described for [`Context`](../context/struct.Context.md "struct laravel::context::Context").
