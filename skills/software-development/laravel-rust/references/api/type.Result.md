> Laravel Rust 0.1.4 · `laravel::Result` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/type.Result.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#17)

[laravel](index.md)

# Type Alias Result 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#17)

``` rust
pub type Result<T, E = Error> = Result<T, E>;
```

A `Result` whose error renders as an HTTP response.

<a id="aliased-type"></a>

## Aliased Type

``` rust
pub enum Result<T, E = Error> {
    Ok(T),
    Err(E),
}
```

<a id="variants"></a>

## Variants

<a id="variant.Ok"></a>

1.0.0

### Ok(T)

Contains the success value

<a id="variant.Err"></a>

1.0.0

### Err(E)

Contains the error value
