> Laravel Rust 0.1.4 · `laravel::str::uuid` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/str/fn.uuid.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#99)

[laravel](../index.md)::[str](index.md)

# Function uuid 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#99)

``` rust
pub fn uuid() -> Uuid
```

Generates a random version 4 UUID.

``` rust
let id = laravel::str::uuid();

assert_eq!(id.get_version_num(), 4);
```

<a id="panics"></a>

## [§](#panics)Panics

Panics when the operating system can’t provide random bytes.
