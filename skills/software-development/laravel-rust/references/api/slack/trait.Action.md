> Laravel Rust 0.1.4 · `laravel::slack::Action` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/trait.Action.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#31)

[laravel](../index.md)::[slack](index.md)

# Trait Action 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#31)

``` rust
pub trait Action:
    Serialize
    + DeserializeOwned
    + Send
    + 'static {
    const NAME: &'static str;

    // Required method
    fn handle(
        self,
        interaction: &Interaction,
    ) -> impl Future<Output = Result<(), Error>> + Send;

    // Provided method
    fn options() -> JobOptions { ... }
}
```

What a [button](struct.Button.md "struct laravel::slack::Button") or menu does when someone uses it.

An action is a serializable struct with an async `handle` method. Implement it with [`#[slack::action]`](attr.action.md "attr laravel::slack::action").

The action’s fields are stored inside the message, and Slack sends them back with each click. Keep the fields to IDs, such as an invoice ID, because a button holds at most 2,000 characters and a menu option holds at most 150. Anyone who can see the message can use the button or menu, so check in `handle` that the [user](struct.Interaction.md#method.user_id "method laravel::slack::Interaction::user_id") is allowed to do what the action does.

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#36)

#### `const NAME: &'static str`

The name that Slack sends back and that the queue stores the action’s jobs under.

The name defaults to the type’s path. If you rename it, the buttons and menus in messages that were already sent stop working.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#50)

#### `fn handle( self, interaction: &Interaction, ) -> impl Future<Output = Result<(), Error>> + Send`

Run the action for this interaction.

<a id="errors"></a>

##### [§](#errors)Errors

Return any error that keeps the action from finishing. The job retries the action as [`options`](#method.options "associated function laravel::slack::Action::options") allow.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.options"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#40)

#### `fn options() -> JobOptions`

The queue, retries, and timeout of the job that runs the action.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
