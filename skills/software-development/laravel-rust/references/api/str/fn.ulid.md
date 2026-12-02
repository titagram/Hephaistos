> Laravel Rust 0.1.4 · `laravel::str::ulid` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/str/fn.ulid.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#142)

[laravel](../index.md)::[str](index.md)

# Function ulid 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/random.rs#142)

``` rust
pub fn ulid() -> Ulid
```

Generates a ULID, a 26-character ID that holds the system time in milliseconds followed by random bits.

IDs sort by the millisecond they were created in, and IDs from the same millisecond sort in random order.

``` rust
let id = laravel::str::ulid();

assert_eq!(id.to_string().len(), 26);
```

<a id="panics"></a>

## [§](#panics)Panics

Panics when the operating system can’t provide random bytes.
