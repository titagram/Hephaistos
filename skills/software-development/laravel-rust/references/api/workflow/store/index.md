> Laravel Rust 0.1.4 · `laravel::workflow::store` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#27)

[laravel](../../index.md)::[workflow](../index.md)

# Module store 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#27)

Where workflow runs are kept: the [`Store`](trait.Store.md "trait laravel::workflow::store::Store") trait, and the values a store saves and hands out.

The framework replays a run, retries its steps, encodes its values, and dispatches its jobs. A store only keeps runs. It saves inputs, outputs, and resume values as the JSON text it receives.

A token belongs to one unfinished run at a time. A run claims a token when it starts with the token in [`NewRun::tokens`](struct.NewRun.md#structfield.tokens "field laravel::workflow::store::NewRun::tokens"), or when it first [waits](trait.Store.md#tymethod.wait "method laravel::workflow::store::Store::wait") for the token, and gives up its tokens when it completes, fails, or is cancelled. A [`resume`](trait.Store.md#tymethod.resume "method laravel::workflow::store::Store::resume") adds its value to the list that the token’s owner keeps for that token, numbered from 1 in the order the values arrived. When no unfinished run owns the token, the store keeps nothing. A wait reads value 1, and an inbox reads values 1, 2, 3, and so on. Reading doesn’t remove a value, so a run that crashed after reading a value reads it again.

A store must make four operations atomic, and fence every in-advance write with the [`Lease`](struct.Lease.md "struct laravel::workflow::store::Lease") token that [`claim`](trait.Store.md#tymethod.claim "method laravel::workflow::store::Store::claim") returned:

- Of two [`claim`](trait.Store.md#tymethod.claim "method laravel::workflow::store::Store::claim") calls for one run, only one gets the lease, with a distinct [`Lease`](struct.Lease.md "struct laravel::workflow::store::Lease") token.
- Of two unfinished runs that claim one token, with [`create`](trait.Store.md#tymethod.create "method laravel::workflow::store::Store::create") or [`wait`](trait.Store.md#tymethod.wait "method laravel::workflow::store::Store::wait"), only one owns it. The other gets the owner’s ID.
- Two [`resume`](trait.Store.md#tymethod.resume "method laravel::workflow::store::Store::resume") calls for one token give their values different numbers.
- A [`wait`](trait.Store.md#tymethod.wait "method laravel::workflow::store::Store::wait") and a [`resume`](trait.Store.md#tymethod.resume "method laravel::workflow::store::Store::resume") for one token can’t miss each other. Either the `resume` returns [`Delivery::Due`](enum.Delivery.md#variant.Due "variant laravel::workflow::store::Delivery::Due"), or the `wait` returns the value.

Register a store by name with [`Drivers::extend`](../struct.Drivers.md#method.extend "method laravel::workflow::Drivers::extend").

<a id="structs"></a>

## Structs

[Entry](struct.Entry.md)  
One line of a run’s journal: a step, a sleep, a wait, or an inbox value, and how far it has come.

[Filter](struct.Filter.md)  
Which runs [`Store::list`](trait.Store.md#tymethod.list "method laravel::workflow::store::Store::list") returns.

[Lease](struct.Lease.md)  
Identifies one advance’s lease on a workflow run.

[NewRun](struct.NewRun.md)  
A run to save, which [`Store::create`](trait.Store.md#tymethod.create "method laravel::workflow::store::Store::create") receives.

[RunRecord](struct.RunRecord.md)  
A run as a store keeps it, without its [entries](struct.Entry.md "struct laravel::workflow::store::Entry").

<a id="enums"></a>

## Enums

[Claim](enum.Claim.md)  
What [`Store::claim`](trait.Store.md#tymethod.claim "method laravel::workflow::store::Store::claim") found.

[Created](enum.Created.md)  
What [`Store::create`](trait.Store.md#tymethod.create "method laravel::workflow::store::Store::create") did.

[Delivery](enum.Delivery.md)  
What [`Store::resume`](trait.Store.md#tymethod.resume "method laravel::workflow::store::Store::resume") did with a value.

[EntryStatus](enum.EntryStatus.md)  
How far a journal entry has come.

[Kind](enum.Kind.md)  
What a journal entry records.

[Outcome](enum.Outcome.md)  
How an advance of a run ended, which [`Store::release`](trait.Store.md#tymethod.release "method laravel::workflow::store::Store::release") saves.

[Waited](enum.Waited.md)  
What [`Store::wait`](trait.Store.md#tymethod.wait "method laravel::workflow::store::Store::wait") found.

<a id="traits"></a>

## Traits

[Store](trait.Store.md)  
Keeps workflow runs: their input, their journal, and the values they wait for.
