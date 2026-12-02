> Laravel Rust 0.1.4 · `laravel::validation::Validate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/trait.Validate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#290)

[laravel](../index.md)::[validation](index.md)

# Trait Validate 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#290)

``` rust
pub trait Validate: Project {
    // Required method
    fn declared_rules() -> Rules;

    // Provided methods
    fn form() -> &'static str { ... }
    fn validate(
        &self,
    ) -> impl Future<Output = Result<(), ValidationError>> + Send
       where Self: Sync { ... }
}
```

The rules an input type declares, validated against the decoded value.

Derive this trait, or implement it by hand for rules or field paths that the derive can’t express. To validate a request with the type, also implement [`ValidatesRequest`](trait.ValidatesRequest.md "trait laravel::validation::ValidatesRequest").

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.declared_rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#293)

#### `fn declared_rules() -> Rules`

Returns the input’s rules, in declaration order. A parent type applies these rules to its nested fields, list fields, and map fields of this type.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.form"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#299)

#### `fn form() -> &'static str`

Returns the name of the form the input’s errors belong to: `default`, unless the derive names another with `#[validate(form = "login")]`. Errors without a form name that a handler returns after validating the input, such as with \[`invalid!`\], belong to this form too.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#331)

#### `fn validate(&self) -> impl Future<Output = Result<(), ValidationError>> + Send`

where Self: [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

Validates this value against its declared rules without an HTTP request.

Rules check the struct’s fields directly, including nested `Validate` structs, collections, custom rules, and database rules such as `unique` and `exists`. `Option::None` counts as missing, so `required` rejects it while non-implicit rules skip it; `Sometimes::Missing` skips all of its rules, including `required`.

<a id="errors"></a>

##### [§](#errors)Errors

Returns [`ValidationError::Invalid`](enum.ValidationError.md#variant.Invalid "variant laravel::validation::ValidationError::Invalid") with the field errors when rules fail, or [`ValidationError::Failed`](enum.ValidationError.md#variant.Failed "variant laravel::validation::ValidationError::Failed") when a rule cannot run (such as a failed database query or a request-only rule like `current_password`).

``` rust
use laravel::validation::{Validate, ValidationError};

#[derive(Validate)]
struct ImportedPost {
    #[validate(required, max_length(255))]
    title: String,
    #[validate(required)]
    body: String,
}

async fn check(post: &ImportedPost) -> Result<(), ValidationError> {
    post.validate().await
}
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types



### impl\<K, V, S\> [Validate](trait.Validate.md) for [HashMap](https://doc.rust-lang.org/nightly/std/collections/hash/map/struct.HashMap.html)\<K, V, S\>

where K: [Project](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/decoded/trait.Project.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html), V: [Validate](trait.Validate.md), S: [BuildHasher](https://doc.rust-lang.org/nightly/core/hash/trait.BuildHasher.html),

<a id="method.declared_rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#487)

#### `fn declared_rules() -> Rules`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#506)

### impl\<K, V, S\> [Validate](trait.Validate.md) for [IndexMap](https://docs.rs/indexmap/2.14.2/x86_64-unknown-linux-gnu/indexmap/map/struct.IndexMap.html)\<K, V, S\>

where K: [Project](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/decoded/trait.Project.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html), V: [Validate](trait.Validate.md), S: [BuildHasher](https://doc.rust-lang.org/nightly/core/hash/trait.BuildHasher.html),

<a id="method.declared_rules-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#507)

#### `fn declared_rules() -> Rules`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#496)

### impl\<K, V\> [Validate](trait.Validate.md) for [BTreeMap](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)\<K, V\>

where K: [Project](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/decoded/trait.Project.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html), V: [Validate](trait.Validate.md),

<a id="method.declared_rules-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#497)

#### `fn declared_rules() -> Rules`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#456)

### impl\<T, S\> [Validate](trait.Validate.md) for [HashSet](https://doc.rust-lang.org/nightly/std/collections/hash/set/struct.HashSet.html)\<T, S\>

where T: [Validate](trait.Validate.md) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html), S: [BuildHasher](https://doc.rust-lang.org/nightly/core/hash/trait.BuildHasher.html),

<a id="method.declared_rules-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#457)

#### `fn declared_rules() -> Rules`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#476)

### impl\<T, S\> [Validate](trait.Validate.md) for [IndexSet](https://docs.rs/indexmap/2.14.2/x86_64-unknown-linux-gnu/indexmap/set/struct.IndexSet.html)\<T, S\>

where T: [Validate](trait.Validate.md) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html), S: [BuildHasher](https://doc.rust-lang.org/nightly/core/hash/trait.BuildHasher.html),

<a id="method.declared_rules-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#477)

#### `fn declared_rules() -> Rules`

<a id="impl-Validate-for-BTreeSet%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#466)

### impl\<T\> [Validate](trait.Validate.md) for [BTreeSet](https://doc.rust-lang.org/nightly/alloc/collections/btree/set/struct.BTreeSet.html)\<T\>

where T: [Validate](trait.Validate.md) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Ord](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html),

<a id="method.declared_rules-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#467)

#### `fn declared_rules() -> Rules`

<a id="impl-Validate-for-Box%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#408)

### impl\<T\> [Validate](trait.Validate.md) for [Box](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)\<T\>

where T: [Validate](trait.Validate.md) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="method.declared_rules-6"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#409)

#### `fn declared_rules() -> Rules`

<a id="method.form-1"></a>



#### `fn form() -> &'static str`

<a id="impl-Validate-for-Option%3CT%3E"></a>



### impl\<T\> [Validate](trait.Validate.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [Validate](trait.Validate.md),

<a id="method.declared_rules-7"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#427)

#### `fn declared_rules() -> Rules`

<a id="impl-Validate-for-Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#446)

### impl\<T\> [Validate](trait.Validate.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [Validate](trait.Validate.md),

<a id="method.declared_rules-8"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#447)

#### `fn declared_rules() -> Rules`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Validate-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#516)

### `impl Validate for Password`

<a id="impl-Validate-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#436)

### impl\<T\> [Validate](trait.Validate.md) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [Validate](trait.Validate.md),
