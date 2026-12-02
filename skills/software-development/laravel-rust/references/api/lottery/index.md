> Laravel Rust 0.1.4 · `laravel::lottery` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/lottery/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/lottery.rs#1)

[laravel](../index.md)

# Module lottery 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/lottery.rs#1)

Odds of something happening, such as cleaning up expired sessions on 2 requests in 100, or giving a user a feature during a gradual rollout.

``` rust
use laravel::lottery::Lottery;

if Lottery::odds(1, 100).draw() {
    // One draw in a hundred gets here...
}
```

Tests decide the results for their application with [`Lottery::always_win`](struct.Lottery.md#method.always_win "associated function laravel::lottery::Lottery::always_win"), [`Lottery::always_lose`](struct.Lottery.md#method.always_lose "associated function laravel::lottery::Lottery::always_lose"), and [`Lottery::fix`](struct.Lottery.md#method.fix "associated function laravel::lottery::Lottery::fix"). See [Lottery](../../manual/lottery.md).

<a id="structs"></a>

## Structs

[Lottery](struct.Lottery.md)  
Odds of `wins` in `out_of`. `Lottery { wins: 2, out_of: 100 }`, or `Lottery::odds(2, 100)`, is 2 in 100. Odds of zero wins, or out of zero, never win. Odds whose `wins` is at least `out_of` always win.
