> Laravel Rust 0.1.4 · `laravel::str::random` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/str/fn.random.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#23)

[laravel](../index.md)::[str](index.md)

# Function random 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#23)

``` rust
pub fn random(length: usize) -> String
```

Generates a random string of `length` letters and digits.

``` rust
let token = laravel::str::random(40);

assert_eq!(token.len(), 40);
assert!(token.chars().all(|c| c.is_ascii_alphanumeric()));
```

<a id="panics"></a>

## [§](#panics)Panics

Panics when the operating system can’t provide random bytes.
