> Laravel Rust 0.1.4 · `laravel::db::Binding` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Binding.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#16)

[laravel](../index.md)::[db](index.md)

# Struct Binding 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#16)

``` rust
#[non_exhaustive]pub struct Binding {
    pub type_name: &'static str,
    pub value: Option<String>,
}
```

A bound value as query listeners see it.

A listener always sees the value’s Rust type. It sees the value itself only when the query bound it with `bind_visible`.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.type_name"></a>

[§](#structfield.type_name)`type_name: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The Rust type of the bound value, as `std::any::type_name` reports it.

<a id="structfield.value"></a>

[§](#structfield.value)`value: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The value’s `Debug` output, or `None` unless the query bound it with `bind_visible`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Binding"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#14)

### `impl Clone for Binding`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#14)

#### `fn clone(&self) -> Binding`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Binding"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#14)

### `impl Debug for Binding`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#14)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
