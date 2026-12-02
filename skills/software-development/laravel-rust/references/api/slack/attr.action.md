> Laravel Rust 0.1.4 · `laravel::slack::action` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/attr.action.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#79)

[laravel](../index.md)::[slack](index.md)

# Attribute Macro action 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#79)

``` rust
#[action]
```

Implement Slack’s [`Action`](trait.Action.md "trait laravel::slack::Action") for a serializable struct, from the impl that holds its async `handle` method.

Write the attribute as `#[slack::action]`, or pass [`#[job]`](../queue/attr.job.md "attr laravel::queue::job")’s options, as in `#[slack::action(name = "..", queue = "slack")]`.

`handle` takes `self`. It may also take an `&`[`Interaction`](struct.Interaction.md "struct laravel::slack::Interaction"), `Inject<T>` services, and [`config::Section<T>`](../config/struct.Section.md "struct laravel::config::Section") config sections. It returns `()` or a `laravel::Result<()>`:

``` rust
use laravel::slack::{self, Interaction};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
pub struct Acknowledge {
    pub incident: u64,
}

#[slack::action]
impl Acknowledge {
    async fn handle(self, interaction: &Interaction) -> laravel::Result<()> {
        let text = slack::markdown!("{} acknowledged incident #{}", slack::mention(interaction.user_id()), self.incident);

        interaction.update(text).await
    }
}
```

The attribute registers the action and the queued job that runs it. When `handle` returns an error, the job retries as its options allow.
