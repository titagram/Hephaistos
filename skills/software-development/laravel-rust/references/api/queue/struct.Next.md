> Laravel Rust 0.1.4 · `laravel::queue::Next` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.Next.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#56)

[laravel](../index.md)::[queue](index.md)

# Struct Next 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#56)

``` rust
pub struct Next(/* private fields */);
```

The rest of a job’s middleware, and its `handle`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Next"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#58)

### `impl Next`

<a id="method.run"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#67)

#### `pub async fn run(self) -> Result<(), Error>`

Run the rest of the job.

Code after this call runs however the rest of the job ends.

<a id="errors"></a>

##### [§](#errors)Errors

Returns the error from the remaining middleware or from `handle`. A panic in either one becomes an error too.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Next"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#72)

### `impl Debug for Next`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#73)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
