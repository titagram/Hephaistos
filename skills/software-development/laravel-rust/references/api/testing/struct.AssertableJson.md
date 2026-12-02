> Laravel Rust 0.1.4 · `laravel::testing::AssertableJson` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.AssertableJson.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#267)

[laravel](../index.md)::[testing](index.md)

# Struct AssertableJson 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#267)

``` rust
pub struct AssertableJson { /* private fields */ }
```

JSON under test, which [`TestResponse::assert_json_matches`](struct.TestResponse.md#method.assert_json_matches "method laravel::testing::TestResponse::assert_json_matches") passes to its closure.

Each assertion returns the JSON, so assertions chain. When an assertion fails, it panics with a message that says what it expected and shows the JSON.

Paths use dot notation, such as `data.0.name`, where list items are numbered from `0`. Inside a [`scope`](#method.scope "method laravel::testing::AssertableJson::scope"), paths start at the scoped value, and the empty path `""` is the scoped value itself. Each closure must assert on every key of the object or list it scopes, or call [`etc`](#method.etc "method laravel::testing::AssertableJson::etc") to allow the keys it doesn’t check.

``` rust
app.get("/api/users").await.assert_json_matches(|json| {
    json.has_count("data", 2)
        .first("data", |user| user.equals("name", "Taylor").missing("password").etc())
        .each("data", |user| user.satisfies("id", |id: u64| id > 0).etc())
        .scope("meta", |meta| meta.equals("total", 2))
});
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-AssertableJson"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#280)

### `impl AssertableJson`

<a id="method.prop"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#300)

#### `pub fn prop(&self, path: &str) -> Option<&Value>`

The value at the path, or `None` when the path has no value.

Reading a value counts as asserting on it, so the closure doesn’t need [`etc`](#method.etc "method laravel::testing::AssertableJson::etc") to allow that key.

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#335)

#### `pub fn has(&self, path: &str) -> &Self`

Assert that the path has a value, which may be `null`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the assertion fails.

<a id="method.has_any"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#346)

#### `pub fn has_any(&self, paths: &[&str]) -> &Self`

Assert that at least one of the paths has a value.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the assertion fails.

<a id="method.has_count"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#361)

#### `pub fn has_count(&self, path: &str, count: usize) -> &Self`

Assert that the value at the path is a list or object with the given number of items.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the assertion fails.

<a id="method.has_count_in"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#372)

#### `pub fn has_count_in( &self, path: &str, counts: impl RangeBounds<usize> + Debug, ) -> &Self`

Assert that the value at the path is a list or object whose number of items is in the range, such as `1..=3`.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the assertion fails.

<a id="method.missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#406)

#### `pub fn missing(&self, path: &str) -> &Self`

Assert that the path has no value. A `null` is a value.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the assertion fails.

<a id="method.equals"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#424)

#### `pub fn equals(&self, path: &str, expected: impl Serialize) -> &Self`

Assert that the value at the path equals the given value.

Objects match with their keys in any order. Lists must have their items in the same order.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the assertion fails, or the expected value can’t be serialized.

<a id="method.satisfies"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#446)

#### `pub fn satisfies<T: DeserializeOwned>( &self, path: &str, check: impl FnOnce(T) -> bool, ) -> &Self`

Assert that the value at the path reads as a `T` that passes the check.

Name the type in the closure, as in `|age: u32| age >= 18`. To assert only the type, return `true`, as in `|_: Option<String>| true`.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when the path has no value, the value doesn’t read as a `T`, or the check fails.

<a id="method.contains"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#459)

#### `pub fn contains(&self, path: &str, item: impl Serialize) -> &Self`

Assert that the list or object at the path has an item equal to the given value.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when the assertion fails, or the expected value can’t be serialized.

<a id="method.scope"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#485)

#### `pub fn scope( &self, path: &str, assertions: impl for<'a> FnOnce(&'a Self) -> &'a Self, ) -> &Self`

Assert on the object or list at the path, in a closure whose paths start there.

The closure must assert on every key in the scope, or call [`etc`](#method.etc "method laravel::testing::AssertableJson::etc") to allow the keys it doesn’t check.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics when the assertion fails.

<a id="method.first"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#497)

#### `pub fn first( &self, path: &str, assertions: impl for<'a> FnOnce(&'a Self) -> &'a Self, ) -> &Self`

Assert on the first item of the list or object at the path, in a closure that works as it does with [`scope`](#method.scope "method laravel::testing::AssertableJson::scope").

<a id="panics-9"></a>

##### [§](#panics-9)Panics

Panics when the assertion fails.

<a id="method.each"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#513)

#### `pub fn each( &self, path: &str, assertions: impl for<'a> FnMut(&'a Self) -> &'a Self, ) -> &Self`

Assert on each item of the list or object at the path, in a closure that works as it does with [`scope`](#method.scope "method laravel::testing::AssertableJson::scope").

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics when the assertion fails.

<a id="method.etc"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#526)

#### `pub fn etc(&self) -> &Self`

Allow the keys in this scope that the closure doesn’t assert on.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-AssertableJson"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#580)

### `impl Debug for AssertableJson`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/json.rs#581)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
