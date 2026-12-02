> Laravel Rust 0.1.4 · `laravel::workflow::Token` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.Token.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#50)

[laravel](../index.md)::[workflow](index.md)

# Struct Token 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#50)

``` rust
pub struct Token<T> { /* private fields */ }
```

A token that names the type of the values it takes.

A typed token keeps the wait and the code that resumes it from disagreeing about the value’s type. Define the token once, such as in a function next to the workflow, and use it on both sides:

``` rust
use laravel::workflow::{self, Run, Token};

#[derive(serde::Serialize, serde::Deserialize)]
pub enum Decision {
    Approved,
    Rejected,
}

pub fn decision(expense_id: i64) -> Token<Decision> {
    Token::new(format!("expenses.{expense_id}.decision"))
}

// In the workflow...
let decided = run.wait_for(decision(7)).await?;

// In a controller...
workflow::resume(decision(7), Decision::Approved).await?;
```

Resuming a typed token with a value of another type doesn’t compile:

[ⓘ](struct.Token.md)

``` rust
let decision: Token<Decision> = Token::new("expenses.7.decision");
workflow::resume(decision, "approved").await?;
```

A string converts into a token of any type, so `run.wait_for::<Decision>("expenses.7.decision")` and `workflow::resume("expenses.7.decision", Decision::Approved)` also work. With a string, the run checks the type only when it decodes the value. A token serializes as its string, so a workflow struct or a model may hold one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#55)

### impl\<T\> [Token](struct.Token.md)\<T\>

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#57)

#### `pub fn new(name: impl Into<String>) -> Token<T>`

Create a token with this name, such as `expenses.7.decision`.

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#66)

#### `pub fn as_str(&self) -> &str`

The token’s name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-AsRef%3Cstr%3E-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#107)

### impl\<T\> [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [Token](struct.Token.md)\<T\>

<a id="method.as_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#108)

#### `fn as_ref(&self) -> &str`

Converts this type into a shared reference of the (usually inferred) input type.

<a id="impl-Clone-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#113)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Token](struct.Token.md)\<T\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#114)

#### `fn clone(&self) -> Token<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#133)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Token](struct.Token.md)\<T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#134)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#151)

### impl\<'de, T\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Token](struct.Token.md)\<T\>

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#152)

#### `fn deserialize<D>( deserializer: D, ) -> Result<Token<T>, <D as Deserializer<'de>>::Error>`

where D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Display-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#139)

### impl\<T\> [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [Token](struct.Token.md)\<T\>

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#140)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#125)

### impl\<T\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [Token](struct.Token.md)\<T\>

<a id="impl-From%3C%26String%3E-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#83)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [Token](struct.Token.md)\<T\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#84)

#### `fn from(name: &String) -> Token<T>`

Converts to this type from the input type.

<a id="impl-From%3C%26Token%3CT%3E%3E-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#89)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[Token](struct.Token.md)\<T\>\> for [Token](struct.Token.md)\<T\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#90)

#### `fn from(token: &Token<T>) -> Token<T>`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#77)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [Token](struct.Token.md)\<T\>

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#78)

#### `fn from(name: &str) -> Token<T>`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#71)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [Token](struct.Token.md)\<T\>

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#72)

#### `fn from(name: String) -> Token<T>`

Converts to this type from the input type.

<a id="impl-Hash-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#127)

### impl\<T\> [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html) for [Token](struct.Token.md)\<T\>

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#128)

#### `fn hash<H>(&self, state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#119)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Token](struct.Token.md)\<T\>

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#120)

#### `fn eq(&self, other: &Token<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Token%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#145)

### impl\<T\> [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) for [Token](struct.Token.md)\<T\>

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/token.rs#146)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
