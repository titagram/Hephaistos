> Laravel Rust 0.1.4 · `laravel::str::uuid7` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/str/fn.uuid7.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#120)

[laravel](../index.md)::[str](index.md)

# Function uuid7 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#120)

``` rust
pub fn uuid7() -> Uuid
```

Generates a version 7 UUID, which holds the system time in milliseconds followed by random bits.

IDs sort by the millisecond they were created in, and IDs from the same millisecond sort in random order.

``` rust
let first = laravel::str::uuid7();
std::thread::sleep(std::time::Duration::from_millis(2));

assert!(laravel::str::uuid7() > first);
```

<a id="panics"></a>

## [§](#panics)Panics

Panics when the operating system can’t provide random bytes.
