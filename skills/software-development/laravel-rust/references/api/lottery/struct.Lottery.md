> Laravel Rust 0.1.4 · `laravel::lottery::Lottery` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/lottery/struct.Lottery.html)

[laravel](../index.md)::[lottery](index.md)

# Struct Lottery 



``` rust
pub struct Lottery {
    pub wins: u32,
    pub out_of: u32,
}
```

Odds of `wins` in `out_of`. `Lottery { wins: 2, out_of: 100 }`, or `Lottery::odds(2, 100)`, is 2 in 100. Odds of zero wins, or out of zero, never win. Odds whose `wins` is at least `out_of` always win.

<a id="fields"></a>

## Fields

<a id="structfield.wins"></a>

[§](#structfield.wins)`wins: `[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)

The draws that win.

<a id="structfield.out_of"></a>

[§](#structfield.out_of)`out_of: `[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)

Out of how many.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Lottery"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/lottery.rs#19)

### `impl Lottery`

<a id="method.odds"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/lottery.rs#22)

#### `pub const fn odds(wins: u32, out_of: u32) -> Lottery`

Odds of `wins` in `out_of`.

<a id="method.draw"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/lottery.rs#29)

#### `pub fn draw(self) -> bool`

Whether this draw wins. In an application whose test decided the results, it’s the next decided result. Otherwise it’s random, with these odds.

<a id="method.always_win"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/lottery.rs#57)

#### `pub fn always_win()`

Make every draw in the application win, whatever its odds, until [`determine_results_normally`](#method.determine_results_normally "associated function laravel::lottery::Lottery::determine_results_normally"). Meant for tests, where each test gets an application of its own.

``` rust
use laravel::lottery::Lottery;

app.scope(async || Lottery::always_win()).await;
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside the application.

<a id="method.always_lose"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/lottery.rs#68)

#### `pub fn always_lose()`

Make every draw in the application lose, whatever its odds, until [`determine_results_normally`](#method.determine_results_normally "associated function laravel::lottery::Lottery::determine_results_normally").

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside the application.

<a id="method.fix"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/lottery.rs#86)

#### `pub fn fix(results: impl IntoIterator<Item = bool>)`

Decide the application’s next draws, in order. Once they run out, draws are random again.

``` rust
use laravel::lottery::Lottery;

app.scope(async || Lottery::fix([true, false, true])).await;
```

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics outside the application.

<a id="method.determine_results_normally"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/lottery.rs#99)

#### `pub fn determine_results_normally()`

Make the application’s draws random again.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics outside the application.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Lottery"></a>



### `impl Clone for Lottery`

<a id="method.clone"></a>



#### `fn clone(&self) -> Lottery`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Lottery"></a>



### `impl Copy for Lottery`

<a id="impl-Debug-for-Lottery"></a>



### `impl Debug for Lottery`

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Lottery"></a>



### `impl Eq for Lottery`

<a id="impl-PartialEq-for-Lottery"></a>



### `impl PartialEq for Lottery`

<a id="method.eq"></a>



#### `fn eq(&self, other: &Lottery) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Lottery"></a>



### `impl StructuralPartialEq for Lottery`
