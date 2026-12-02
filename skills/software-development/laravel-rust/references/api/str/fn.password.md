> Laravel Rust 0.1.4 · `laravel::str::password` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/str/fn.password.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#71)

[laravel](../index.md)::[str](index.md)

# Function password 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#71)

``` rust
pub fn password(length: usize) -> String
```

Generates a random password of `length` characters from letters, digits, and symbols.

When `length` is 3 or more, the password has at least one of each.

``` rust
let password = laravel::str::password(32);

assert_eq!(password.chars().count(), 32);
assert!(password.chars().any(|c| c.is_ascii_digit()));
```

<a id="panics"></a>

## [§](#panics)Panics

Panics when the operating system can’t provide random bytes.
