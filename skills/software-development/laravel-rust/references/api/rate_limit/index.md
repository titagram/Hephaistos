> Laravel Rust 0.1.4 · `laravel::rate_limit` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/rate_limit/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/rate_limit.rs#1)

[laravel](../index.md)

# Module rate_limit 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/rate_limit.rs#1)

Rate limits for your own code, such as how many messages a user may send a minute or how many times someone may guess a password.

[`attempt`](fn.attempt.md "fn laravel::rate_limit::attempt") counts an attempt for a key and returns whether it was within a [`Limit`](struct.Limit.md "struct laravel::rate_limit::Limit"). When you count only some attempts, such as failed logins, [`check`](fn.check.md "fn laravel::rate_limit::check"), [`hit`](fn.hit.md "fn laravel::rate_limit::hit"), and [`clear`](fn.clear.md "fn laravel::rate_limit::clear") do the same work in separate steps. Counts live in the default cache store. To limit requests to a route, use the [`Throttle`](../http/middleware/struct.Throttle.md "struct laravel::http::middleware::Throttle") middleware. To learn more, check out the [rate limiting guide](../../manual/rate-limiting.md).

``` rust
use laravel::rate_limit::{self, Limit};

let quota = rate_limit::attempt(&format!("messages:{user_id}"), Limit::per_minute(5)).await??;
```

A limit allows its attempts all at once, then gives them back one at a time. For example, a limit of 60 a minute allows a burst of 60, then one more each second. Over time, a key averages the limit, but within one span it may use the burst and the attempts it gets back meanwhile, almost twice the limit. A key that uses up `Limit::per_hour(1)` gets its next attempt exactly an hour later. An attempt over the limit doesn’t count, so retrying doesn’t make the wait longer.

A key may be any string, and it has one count. When its limit changes, such as when a team’s plan changes, the share of the limit the key has used carries over. A key that used half of 4 a minute has then used half of 2 a minute. To count one thing against two limits, use a key for each.

Limits need a store that can [compare and swap](../cache/trait.Store.md#method.compare_and_swap "method laravel::cache::Store::compare_and_swap"), as the memory, database, and Redis stores can.

<a id="structs"></a>

## Structs

[Limit](struct.Limit.md)  
A number of attempts allowed within a span of time, such as 60 a minute.

[Quota](struct.Quota.md)  
What’s left of a [`Limit`](struct.Limit.md "struct laravel::rate_limit::Limit") after an attempt within it.

[TooManyAttempts](struct.TooManyAttempts.md)  
The error for an attempt over a [`Limit`](struct.Limit.md "struct laravel::rate_limit::Limit"). It responds with a `429 Too Many Requests` and the `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` headers. `Retry-After` is the number of seconds until the next attempt is allowed, and `X-RateLimit-Reset` is that time as a Unix timestamp.

<a id="functions"></a>

## Functions

[attempt](fn.attempt.md)  
Count an attempt for the key if it’s within the limit.

[check](fn.check.md)  
Say whether an attempt for the key would be within the limit, without counting one.

[clear](fn.clear.md)  
Forget the key’s attempts, such as after a successful login.

[hit](fn.hit.md)  
Count an attempt for the key, whether or not it’s within the limit.
