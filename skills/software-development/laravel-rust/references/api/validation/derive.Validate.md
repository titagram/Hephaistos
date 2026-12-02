> Laravel Rust 0.1.4 · `laravel::validation::Validate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/derive.Validate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-validation-macros/0.1.4/source/src/lib.rs#10)

[laravel](../index.md)::[validation](index.md)

# Derive Macro Validate 

[Source](https://docs.rs/crate/laravel-rust-validation-macros/0.1.4/source/src/lib.rs#10)

``` rust
#[derive(Validate)]
{
    // Attributes available to this derive:
    #[validate]
    #[transform]
    #[serde]
}
```

Derives [`Validate`](trait.Validate.md "trait laravel::validation::Validate") from `#[validate(..)]` attributes on a named struct’s fields.

A `String` field accepts only strings, and an `Option` field accepts null. The derive reads serde’s field names and aliases, and a field attribute may name a custom rule expression. A field whose type implements `Validate` (including nested structs, `Option`, `Box`, `Vec`, `HashSet`, `BTreeSet`, `IndexSet`, `HashMap`, `BTreeMap`, `IndexMap`, and type aliases of them) applies that type’s rules recursively. `#[laravel::input]` derives `Validate` together with `Deserialize`.

Every field’s type must be one that validation can read: text, numbers, `bool`, `Decimal`, the `jiff` date and time types, `Uuid`, `Ulid`, IP addresses, `Password`, `UploadedFile`, `serde_json::Value`, a type that derives `Validate`, `Enum`, `Newtype`, or `db::Json`, or one of the containers above holding them. Any other field type, such as a tuple, fails to compile with an error that names the derive to add.

These attributes go on the struct itself:

- `#[validate(anyone)]`, `#[validate(authenticated)]`, and `#[validate(authorize(..))]` implement [`ValidatesRequest`](trait.ValidatesRequest.md "trait laravel::validation::ValidatesRequest").
- `#[validate(form = "login")]` sets [`Validate::form`](trait.Validate.md#method.form "associated function laravel::validation::Validate::form").

``` rust
use laravel::validation::Validate;

#[derive(serde::Deserialize, Validate)]
struct Address {
    #[validate(required)]
    city: String,
}

#[derive(serde::Deserialize, Validate)]
struct Profile {
    #[validate(required)]
    address: Option<Address>,
    previous_addresses: Vec<Address>,
}
```

Chain `.message("...")` onto any rule to replace its failure message, set `label = "..."` on a field to change its `:attribute` name, and set `invalid = "..."` to replace the message for a value that doesn’t fit the field’s type (such as text for a `u32`, a malformed `Uuid`, `IpAddr`, `Date`, or `Timestamp`, or a `Password` over 72 bytes). Rules declared on the field, such as `required` or `uuid(7)`, keep their own messages. For lists and maps, chain `.label("...")` and `.invalid("...")` onto `each(...)`.

When a field fails decoding, implicit rules (such as `required`) and format rules (such as `uuid`, `ip`, `date`, or `file`) supply field-specific messages while value and custom rules skip the failed field.

A bare `#[validate]` requires the field’s type to implement `Validate`, such as a field whose type is a generic type parameter:

[ⓘ](derive.Validate.md)

``` rust
#[derive(laravel::validation::Validate)]
struct Profile {
    #[validate]
    address: Address,
}
struct Address {
    city: String,
}
```

Nested field references check every segment at compile time, so a misspelled nested field fails to compile:

[ⓘ](derive.Validate.md)

``` rust
#[derive(laravel::validation::Validate)]
struct Address {
    country: String,
}

#[derive(laravel::validation::Validate)]
struct StoreOrder {
    shipping: Address,
    #[validate(required_if(shipping.contry, "US"))]
    phone: Option<String>,
}
```

Stepping into a field whose type doesn’t derive `Validate` also fails to compile:

[ⓘ](derive.Validate.md)

``` rust
#[derive(laravel::validation::Validate)]
struct StoreOrder {
    country: String,
    #[validate(required_if(country.code, "US"))]
    phone: Option<String>,
}
```

Generic fields automatically require `Validate`, so a wrapper can’t silently skip a nested type’s rules:

[ⓘ](derive.Validate.md)

``` rust
use laravel::validation::Validate;

#[derive(Validate)]
struct Wrapper<T> {
    inner: T,
}

let _ = Wrapper::<String>::declared_rules();
```
