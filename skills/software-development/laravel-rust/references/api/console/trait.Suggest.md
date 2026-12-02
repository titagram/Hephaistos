> Laravel Rust 0.1.4 · `laravel::console::Suggest` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/trait.Suggest.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#80)

[laravel](../index.md)::[console](index.md)

# Trait Suggest 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#80)

``` rust
pub trait Suggest:
    Send
    + Sync
    + 'static {
    // Required method
    fn suggest(&self, input: &str) -> Vec<String>;
}
```

Autocomplete suggestions for [`Prompt::autocomplete`](struct.Prompt.md#method.autocomplete "method laravel::console::Prompt::autocomplete").

Pass a vector, an array, or a closure that takes the current input. A vector or an array suggests the values that match the input. A closure runs on the prompt’s blocking thread, so a slow closure delays the prompt. Suggestions don’t restrict the answer, so the user may still type any text.

``` rust
let queue = console.ask("Queue?").autocomplete(["default", "emails"]).await?;

let email = console
    .ask("Email?")
    .autocomplete(|input: &str| vec![format!("{input}@example.com")])
    .await?;
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.suggest"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#82)

#### `fn suggest(&self, input: &str) -> Vec<String>`

Return suggestions for the current input.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#93)

### impl\<S, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [Suggest](trait.Suggest.md) for [[S; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where S: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="method.suggest"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#94)

#### `fn suggest(&self, input: &str) -> Vec<String>`

<a id="impl-Suggest-for-Vec%3CS%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#85)

### impl\<S\> [Suggest](trait.Suggest.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<S\>

where S: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="method.suggest-1"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#86)

#### `fn suggest(&self, input: &str) -> Vec<String>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Suggest-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#101)

### impl\<F\> [Suggest](trait.Suggest.md) for F

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)) -\> [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,
