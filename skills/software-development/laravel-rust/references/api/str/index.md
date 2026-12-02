> Laravel Rust 0.1.4 · `laravel::str` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/str/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/str.rs#1)

[laravel](../index.md)

# Module str 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/str.rs#1)

String helpers, random strings, and identifiers.

Applications often turn a post’s title into a slug, a model’s name into a table name, or a long comment into a preview. [`Str`](../prelude/trait.Str.md "trait laravel::str::Str") adds those helpers as methods on every string, and this module’s functions make random strings, passwords, UUIDs, and ULIDs:

``` rust
use laravel::str::Str;

assert_eq!("userName".snake(), "user_name");
assert_eq!("user_name".studly(), "UserName");
assert_eq!("Hello World!".slug(), "hello-world");
assert_eq!(Str::kebab("userName"), "user-name");
assert_eq!("photo".plural(), "photos");

let token = laravel::str::random(40);
```

[`Str`](../prelude/trait.Str.md "trait laravel::str::Str") is in the [prelude](../prelude/index.md "mod laravel::prelude") too, and works on `String`s through `&str`. See [Strings](../../manual/strings.md).

<a id="structs"></a>

## Structs

[Ulid](https://docs.rs/laravel-rust/0.1.4/laravel/str/struct.Ulid.html)  
A Ulid is a unique 128-bit lexicographically sortable identifier

[Uuid](https://docs.rs/laravel-rust/0.1.4/laravel/str/struct.Uuid.html)  
A Universally Unique Identifier (UUID).

<a id="traits"></a>

## Traits

[Str](trait.Str.md)  
String helpers for every `str`, such as case conversions, slugs, substrings, shortening, padding, and plurals.

<a id="functions"></a>

## Functions

[password](fn.password.md)  
Generates a random password of `length` characters from letters, digits, and symbols.

[random](fn.random.md)  
Generates a random string of `length` letters and digits.

[ulid](fn.ulid.md)  
Generates a ULID, a 26-character ID that holds the system time in milliseconds followed by random bits.

[uuid](fn.uuid.md)  
Generates a random version 4 UUID.

[uuid7](fn.uuid7.md)  
Generates a version 7 UUID, which holds the system time in milliseconds followed by random bits.
